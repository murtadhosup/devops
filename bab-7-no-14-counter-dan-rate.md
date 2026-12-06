# Bab 7 No. 14 — Counter dan rate()

> Sumber: `Bab 7 No. 14 — Counter dan rate().pdf`  
> Konversi otomatis dari PDF; periksa kembali kode, tabel, dan simbol sebelum digunakan.


---

## Halaman 1


Bab 7 No. 14 — Counter dan rate()  



Langkah implementasi  



Semua perintah dijalankan dari folder ~/docker-lab/bab-7 . Langkah 1 dan 2 sebaiknya  

dijalankan berurutan tepat setelah stack menyala.  



Langkah 1 — Nyalakan stack dan catat waktunya  



```bash
cd ~/docker-lab/bab-7
 docker compose up -d && date
 docker compose ps
```




Langkah 2 — Cek scrape interval dan siapkan fungsi query  



```bash
grep -rn "scrape_interval" --include=*.yml .
```




```bash
# Fungsi bantu: q '<query>' [unix_time]
 q() { curl -fsS 'http://127.0.0.1:9090/api/v1/query' --data-urlencode
```


"query=$1" ${2:+--data-urlencode "time=$2"}; }  



Langkah 3 — Asal jumlah series  



```bash
q 'count(count by (cpu) (node_cpu_seconds_total))'  | python3 -c "import
```


sys,json; print('jumlah CPU :', json.load(sys.stdin)['data']['result'][0]  

['value'][1])"  

```bash
q 'count(count by (mode) (node_cpu_seconds_total))' | python3 -c "import
```


sys,json; print('jumlah mode:', json.load(sys.stdin)['data']['result'][0]  

['value'][1])"  



Langkah 4 — Bukti rate() kosong sesaat setelah start  



Parameter time membuat Prometheus menghitung query pada detik ke-10 setelah  

container Prometheus menyala, jadi bukti ini bisa diambil kapan saja.  



Page 1 of 6  


---

## Halaman 2


```bash
START=$(docker inspect -f '{{.State.StartedAt}}' $(docker compose ps -q
```


prometheus))  

```bash
T=$(( $(date -d "$START" +%s) + 10 ))
 echo "Prometheus start: $START  | dicek pada: $(date -d @$T)"
 q 'rate(node_cpu_seconds_total[5m])' $T | python3 -c "import sys,json;
```


print('rate() di detik ke-10:', len(json.load(sys.stdin)['data']['result']),  

'series')"  

```bash
q 'count_over_time(node_cpu_seconds_total{cpu="0",mode="idle"}[5m])' $T |
```


python3 -c "import sys,json; print('sampel di detik ke-10:', [r['value'][1]  

for r in json.load(sys.stdin)['data']['result']])"  



Langkah 5 — Bukti rate() terisi setelah sampel cukup  



```bash
sleep 45; date
 q 'rate(node_cpu_seconds_total[5m])' | python3 -c "import sys,json;
```


print('jumlah series rate():', len(json.load(sys.stdin)['data']['result']))"  

```bash
q 'count_over_time(node_cpu_seconds_total{cpu="0",mode="idle"}[5m])' |
```


python3 -c "import sys,json; print('jumlah sampel 5m terakhir:', [r['value']  

[1] for r in json.load(sys.stdin)['data']['result']])"  



```bash
# Pembanding: jendela lebih pendek dari scrape interval selalu kosong
 q 'rate(node_cpu_seconds_total[10s])' | python3 -c "import sys,json;
```


print('rate([10s]) sekarang:', len(json.load(sys.stdin)['data']['result']),  

'series')"  



Langkah 6 — Demonstrasi di Prometheus Graph  



Buka http://127.0.0.1:9090/graph , pilih tab Graph dengan rentang 15m, lalu jalankan  

dan screenshot satu per satu:  



1. node_cpu_seconds_total

2. rate(node_cpu_seconds_total[5m])

3. sum by (mode) (rate(node_cpu_seconds_total[5m]))

4. 100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))



Demonstrasi no. 14 dikerjakan di Prometheus Graph, bukan di Grafana, karena soal  

menyebut Prometheus Graph. Prometheus Graph menampilkan hasil PromQL mentah  

tanpa lapisan tambahan, sehingga cocok untuk membedakan counter dan rate() .  

Grafana baru dipakai di no. 18.  



Yang perlu terlihat di tiap screenshot (tab Graph, rentang 15m):  



Page 2 of 6  


---

## Halaman 3


Query 1: garis terus naik dengan nilai besar (detik sejak boot), satu garis per  

kombinasi cpu dan mode (32 series).  

Query 2: nilai kecil dan naik-turun, antara 0 dan 1 per CPU.  

Query 3: 8 garis, satu per mode CPU.  

Query 4: satu garis persentase utilisasi CPU host.  



Evidence dari lab  



rate() kosong 10 detik setelah Prometheus start (13:06:21 WIB) dan terisi 32 series  

sekitar 88 detik setelahnya (13:07:39 WIB).  



Bukti                                 Hasil             Arti  



scrape_interval                   15s             Satu sampel diambil tiap 15 detik  



Jumlah series rate()             32            4 CPU × 8 mode  



rate() pada detik ke-10 setelah    0 series, 0      Belum ada sampel di jendela  

start                           sampel  



rate() sekitar 88 detik setelah     32 series, 5     Sudah ada minimal 2 sampel  

start                           sampel  



rate(...[10s]) saat stack sudah   0 series         Jendela 10s lebih pendek dari scrape  

berjalan                                                     15s, paling banyak 1 sampel  



Penjelasan demonstrasi: beda kedua grafik  



Counter mentah menunjukkan total yang terus naik, sedangkan rate() menunjukkan  

beban CPU per detik yang naik-turun.  



node_cpu_seconds_total (mentah) adalah counter: total detik yang dihabiskan setiap  

CPU di setiap mode sejak host boot. Lab ini punya 32 series (4 CPU × 8 mode). Grafiknya  

selalu naik dan nilainya besar, sehingga angka absolutnya hampir tidak bermakna. Counter  

hanya turun kalau ter-reset, misalnya saat host reboot.  



rate(node_cpu_seconds_total[5m]) menghitung laju kenaikan per detik, dirata-ratakan  

dalam jendela 5 menit. Satuannya detik CPU per detik, sehingga untuk satu CPU nilainya  

antara 0 dan 1. Contohnya, mode="idle" = 0,95 berarti CPU itu 95% idle. Grafiknya  

mengikuti beban sebenarnya, dan rate() otomatis menangani counter reset.  



Page 3 of 6  


---

## Halaman 4


Agar mudah dibaca, sum by (mode) menjumlahkan semua CPU per mode. Ekspresi 100 *  

(1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))) mengubahnya menjadi  

persentase utilisasi CPU host.  



Pertanyaan lanjutan: kenapa rate([5m]) kosong sesaat setelah  

stack dinyalakan?  



rate() membutuhkan minimal 2 sampel di dalam jendela waktu untuk menghitung selisih  

per detik, dan sesaat setelah start sampel itu belum ada.  



Dengan scrape_interval 15s, pada detik ke-10 setelah Prometheus start (13:06:21 WIB)  

belum ada satu pun sampel, sehingga hasilnya 0 series. Sekitar 88 detik kemudian sudah  

ada 5 sampel dan rate() mengembalikan 32 series.  



Bukti pembanding: rate(...[10s]) tetap kosong meskipun stack sudah lama berjalan,  

karena jendela 10s lebih pendek dari scrape interval 15s. Jadi penyebabnya adalah jumlah  

sampel di dalam jendela, bukan stack yang rusak.  



Aturan praktisnya, jendela rate() sebaiknya minimal 4× scrape interval (di sini minimal  

1m), dan di Grafana gunakan $__rate_interval . Nilai rate(...[5m]) baru benar-benar  

representatif setelah sekitar 5 menit, karena sebelum itu jendelanya belum terisi penuh.  



Langkah pembuktian pertanyaan lanjutan  



Langkah berikut membuktikan bahwa rate() kosong karena jumlah sampel di jendela  

kurang dari 2, bukan karena stack rusak. Semuanya hanya membaca data, jadi bisa  

dijalankan kapan saja di Ubuntu.  



Langkah A — Siapkan terminal  



Fungsi bantu hanya hidup di terminal tempat ia didefinisikan, jadi definisikan ulang di  

setiap terminal baru.  



Page 4 of 6  


---

## Halaman 5


```bash
cd ~/docker-lab/bab-7
 docker compose ps
```




```bash
q() { curl -fsS 'http://127.0.0.1:9090/api/v1/query' --data-urlencode
```


"query=$1" ${2:+--data-urlencode "time=$2"}; }  

```bash
v() { python3 -c "import sys,json; r=json.load(sys.stdin)['data']['result'];
```


print(r[0]['value'][1] if r else 0)"; }  

```bash
c() { python3 -c "import sys,json; print(len(json.load(sys.stdin)['data']
```


['result']))"; }  



```bash
grep -rn "scrape_interval" --include=*.yml .
```




Hasil yang diharapkan: semua service Up , dan scrape_interval: 15s .  



Langkah B — Pastikan target scrape sehat  



```bash
curl -fsS http://127.0.0.1:9090/api/v1/targets | python3 -c "import sys,json;
```


[print(t['labels']['job'], t['health'], t['lastError'] or '-') for t in  

json.load(sys.stdin)['data']['activeTargets']]"  



Hasil yang diharapkan: tiap job berstatus up . Kalau target down , rate() kosong karena  

tidak ada sampel masuk, bukan karena stack baru menyala.  



Langkah C — Bandingkan ukuran jendela dengan jumlah sampel  



for W in 10s 15s 20s 30s 1m 5m; do  

```bash
S=$(q "count_over_time(node_cpu_seconds_total{cpu='0',mode='idle'}[$W])" |
```


v)  

```bash
R=$(q "rate(node_cpu_seconds_total{cpu='0',mode='idle'}[$W])" | c)
   echo "jendela=$W  sampel=$S  series_rate=$R"
```


done  



Hasil yang diharapkan: series_rate bernilai 0 selama sampel kurang dari 2, dan menjadi  

1 begitu sampel mencapai 2 atau lebih. Pada jendela 5m jumlah sampel mendekati 20 (300  

detik dibagi 15 detik) kalau stack sudah berjalan lebih dari 5 menit. Tabel ini adalah bukti  

inti bahwa penyebabnya jumlah sampel, bukan stack.  



Langkah D — Ulangi bukti sesaat setelah start  



Jalankan ulang Langkah 4 di bagian implementasi di atas. Hasilnya tetap 0 series selama  

sampel lama di database Prometheus lebih tua dari 5 menit sebelum waktu start. Kalau  

Anda me-restart Prometheus dalam hitungan detik, sampel sebelum restart masih  



Page 5 of 6  


---

## Halaman 6


tersimpan, sehingga rate() tidak kosong dan bukti ini tidak muncul. Untuk memaksanya,  

hentikan dulu lebih dari 5 menit:  



```bash
docker compose stop prometheus
 sleep 330
 docker compose start prometheus
```




Lalu jalankan Langkah 4 lagi.  



Langkah E — Terapkan perbaikan jendela  



```bash
q "rate(node_cpu_seconds_total{cpu='0',mode='idle'}[1m])" | c
```




Hasil yang diharapkan: 1 series. Jendela 1m (4× scrape interval) aman dipakai, dan di  

Grafana gunakan $__rate_interval .  



Kalau muncul error di Ubuntu  



Pesan                   Penyebab                     Perbaikan  



curl: (7) Failed to     Prometheus belum siap atau     docker compose ps , lalu  

connect                   mati                          docker compose logs --  

tail 20 prometheus  



q: command not found     Fungsi belum didefinisikan di    Ulangi Langkah A  

terminal ini  



IndexError: list index  Query kosong, sedangkan        Itu hasil kosong, bukan  

out of range              perintah memakai result[0]    kerusakan; pakai fungsi v  

atau c  



date: invalid date       START kosong karena          docker compose up -d  

Prometheus tidak berjalan      prometheus , lalu ulangi  



permission denied       User belum masuk grup         sudo usermod -aG docker  

pada docker              docker                       $USER , lalu logout dan login  

ulang  



Page 6 of 6
