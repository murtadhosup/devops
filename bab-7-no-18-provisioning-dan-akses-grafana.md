# bab 7 No.18 — Provisioning dan Akses

> Sumber: `bab 7 No.18 — Provisioning dan Akses Grafana.pdf`  
> Konversi otomatis dari PDF; periksa kembali kode, tabel, dan simbol sebelum digunakan.


---

## Halaman 1


bab 7 No.18 — Provisioning dan Akses  

Grafana  

Bab 7 Monitoring · Lab: ~/docker-lab/bab-7 · Dikerjakan 2 Desember 2026  



Soal  



Demonstrasi: Tunjukkan grafana/provisioning/datasources/datasources.yml dan  

provider.yml , lalu coba edit sebuah panel lewat UI. Jelaskan hasilnya dan pengaturan  

akses Grafana.  



Pertanyaan lanjutan: Panel menampilkan No data padahal query yang sama jalan di  

Prometheus. Apa urutan diagnosis Anda?  



1. Persiapan



```bash
cd ~/docker-lab/bab-7
 docker compose up -d
 docker compose ps
```


find grafana/provisioning -type f  



Pastikan prometheus, grafana, node-exporter, dan cadvisor berstatus Up. Di lab ini folder  

grafana/provisioning awalnya belum ada ( No such file or directory ) dan service  

grafana hanya punya volume grafana-data , jadi file provisioning harus dibuat dulu.  



Catatan: tempel perintah satu blok sekali. Baris yang diawali tanda minus ( -  

```bash
./grafana/... ) adalah isi file compose, jangan diketik langsung di terminal.
```




Page 1 of 8  


---

## Halaman 2


2. Buat file provisioning



```bash
mkdir -p grafana/provisioning/datasources grafana/provisioning/dashboards
```


grafana/dashboards  



```bash
cat > grafana/provisioning/datasources/datasources.yml <<'EOF'
 apiVersion: 1
```


datasources:  

- name: Prometheus  

uid: prometheus  

type: prometheus  

access: proxy  

url: http://prometheus:9090  

isDefault: true  

editable: false  

EOF  



```bash
cat > grafana/provisioning/dashboards/provider.yml <<'EOF'
 apiVersion: 1
```


providers:  

- name: bab7  

orgId: 1  

type: file  

disableDeletion: true  

allowUiUpdates: false  

updateIntervalSeconds: 30  

options:  

path: /var/lib/grafana/dashboards  

EOF  



```bash
cat > grafana/dashboards/cpu-host.json <<'EOF'
```


{  

"uid": "cpu-host",  

"title": "CPU Host (provisioned)",  

"schemaVersion": 39,  

"version": 1,  

"time": { "from": "now-15m", "to": "now" },  

"panels": [  

{  

"id": 1,  

"type": "timeseries",  

"title": "CPU host %",  



Page 2 of 8  


---

## Halaman 3


"datasource": { "type": "prometheus", "uid": "prometheus" },  

"gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },  

"targets": [  

{  

"refId": "A",  

"expr": "100 - avg(rate(node_cpu_seconds_total{mode=\"idle\"}[5m]))  

* 100"  

}  

]  

}  

]  

}  

EOF  

python3 -m json.tool grafana/dashboards/cpu-host.json > /dev/null && echo  

"JSON valid"  



Penjelasan isi file:  



datasources.yml : uid: prometheus dibuat tetap supaya panel bisa merujuknya.  

url memakai nama service Docker ( prometheus:9090 ), bukan localhost .  

editable: false mengunci datasource dari UI.  

provider.yml : provider bernama bab7 membaca dashboard dari folder di container.  

allowUiUpdates: false melarang simpan dari UI, disableDeletion: true  

melarang hapus dari UI, dan updateIntervalSeconds: 30 adalah interval Grafana  

memeriksa perubahan file.  



3. Mount ke container lewat file override



Cara ini tidak mengubah docker-compose.yml , sehingga tidak ada risiko salah indentasi.  



```bash
cat > docker-compose.override.yml <<'EOF'
 services:
```


grafana:  

volumes:  

- ./grafana/provisioning:/etc/grafana/provisioning:ro  

- ./grafana/dashboards:/var/lib/grafana/dashboards:ro  

EOF  

```bash
docker compose config | grep -n -E "provisioning|dashboards"
```




Hasil di lab: dua mount muncul, yaitu /etc/grafana/provisioning dan  

/var/lib/grafana/dashboards .  



Page 3 of 8  


---

## Halaman 4


4. Terapkan dan buktikan provisioning berjalan



```bash
docker compose up -d grafana
 sleep 15
 docker compose logs grafana 2>&1 | grep -i -E "inserting
 datasource|provisioning dashboard|starting to provision|finished to
```


provision"  

```bash
docker compose exec grafana ls -R /etc/grafana/provisioning/datasources
```


/etc/grafana/provisioning/dashboards /var/lib/grafana/dashboards  



Hasil di lab:  



Log: inserting datasource from configuration name=Prometheus  

uid=prometheus , lalu starting to provision dashboards dan finished to  

provision dashboards .  

ls : datasources.yml , provider.yml , dan cpu-host.json terlihat di dalam  

container.  



Bukti lewat API:  



```bash
curl -s -u 'admin:PASSWORD_ANDA' http://127.0.0.1:3000/api/datasources |
 python3 -m json.tool | grep -E '"name"|"url"|"readOnly"'
 curl -s -u 'admin:PASSWORD_ANDA'
 http://127.0.0.1:3000/api/dashboards/uid/cpu-host | python3 -m json.tool |
 grep -E '"provisioned"|"provisionedExternalId"'
```




Hasil di lab: datasource Prometheus bernilai "readOnly": true , dan dashboard cpu-  

host bernilai "provisioned": true dengan provisionedExternalId cpu-host.json .  



5. Pengaturan akses Grafana



Periksa binding port dan autentikasi:  



```bash
ss -lntp | grep 3000
 curl -s -o /dev/null -w "anonymous: %{http_code}\n"
```


http://127.0.0.1:3000/api/datasources  

```bash
curl -s -o /dev/null -w "admin: %{http_code}\n" -u 'admin:PASSWORD_ANDA'
```


http://127.0.0.1:3000/api/datasources  



Jika login admin:admin gagal (401), volume grafana-data sudah ada sejak sebelumnya  

dan password pernah berubah. Reset:  



Page 4 of 8  


---

## Halaman 5


```bash
docker compose exec grafana grafana cli admin reset-admin-password
```


'PASSWORD_BARU'  



Hasil di lab:  



Port 3000 terbuka di 0.0.0.0 dan [::] , artinya bisa dijangkau dari luar VM.  

Tanpa login: 401 . Dengan akun admin: 200 . Jadi akses memerlukan autentikasi.  

Tidak ada variabel GF_SECURITY_* di compose, sehingga password tidak dikelola  

lewat konfigurasi.  



Rekomendasi untuk produksi:  



Bind ke 127.0.0.1:3000 atau taruh di belakang reverse proxy dengan TLS.  

Simpan password lewat secret, bukan command history.  

Nonaktifkan sign-up ( GF_USERS_ALLOW_SIGN_UP=false ) dan jangan aktifkan akses  

anonim.  

Buat akun terpisah dengan role Viewer atau Editor sesuai kebutuhan, bukan semua  

orang memakai admin.  



6. Edit panel lewat UI



Langkah:  



1. Buka http://127.0.0.1:3000 dan login.

2. Buka Dashboards → CPU Host (provisioned) (uid cpu-host ). Pastikan grafik berisi

data.  

3. Klik Edit, ubah judul panel, lalu klik Save dashboard.

4. Screenshot dialog yang muncul.

5. Verifikasi di terminal:



```bash
grep '"title"' grafana/dashboards/cpu-host.json
 curl -s -u 'admin:PASSWORD_ANDA'
 http://127.0.0.1:3000/api/dashboards/uid/cpu-host | python3 -m json.tool |
 grep -E '"title"|"version"|"provisioned"'
```




Hasil di lab:  



Grafana menolak dengan pesan bahwa dashboard tidak bisa disimpan dari UI karena  

sudah di-provision dari sumber lain, dan JSON harus disalin ke file sumber lalu  

diperbarui dari sana.  



Page 5 of 8  


---

## Halaman 6


Metadata dashboard di dialog memuat grafana.app/managedBy: classic-file-  

provisioning , grafana.app/managerId: bab7 (sama dengan nama provider di  

provider.yml ), serta sourceChecksum dan sourcePath .  

Setelah percobaan, judul di file dan di database tetap CPU Host (provisioned) / CPU  

host % , version tetap 1, provisioned: true .  



Pembanding: dashboard CPU Usage Containers (uid adgcrqf ) dibuat manual lewat UI.  

Dashboard seperti ini bisa diubah dan disimpan lewat UI, tetapi tidak ada di file/Git,  

sehingga mudah menyimpang dari konfigurasi yang seharusnya (drift). Cek dengan:  



```bash
curl -s -u 'admin:LabBab7!2026'
 http://127.0.0.1:3000/api/dashboards/uid/adgcrqf | python3 -m json.tool |
 grep -E '"version"|"provisioned"'
```




Hal yang sama berlaku untuk datasource: ada dua datasource, Prometheus (provisioned,  

readOnly: true ) dan prometheus huruf kecil yang dibuat manual ( readOnly: false ).  

Duplikat manual sebaiknya dihapus agar tidak membingungkan.  



Makna hasil: sumber kebenaran konfigurasi adalah file di disk, bukan UI. Dengan begitu  

konfigurasi bisa direview, disimpan di Git, dan direproduksi di mesin lain.  



7. Pertanyaan lanjutan: urutan diagnosis "No data"



Simulasi di lab supaya ada evidence:  



```bash
docker compose stop prometheus
 sleep 20
 docker compose ps
 docker compose exec grafana wget -qO- http://prometheus:9090/-/healthy
```




Refresh dashboard dengan rentang Last 15 minutes, buka Inspect → Query, lalu Data  

sources → Prometheus → Save & test. Pulihkan:  



```bash
docker compose start prometheus
 sleep 20
 docker compose exec grafana wget -qO- http://prometheus:9090/-/healthy
```




Hasil di lab: saat Prometheus mati, docker compose ps hanya menampilkan 3 container  

dan wget menghasilkan bad address 'prometheus:9090' (DNS Docker tidak bisa me-  

resolve container yang berhenti, ini berbeda dari connection refused). Setelah dinyalakan  

lagi hasilnya Prometheus Server is Healthy.  



Page 6 of 8  


---

## Halaman 7


Urutan diagnosis, dari yang paling murah dan paling dekat dengan panel:  



1. Time range dan variabel dashboard. Rentang di luar masa hidup data atau variabel

seperti $instance yang kosong sudah cukup membuat panel kosong.  

2. Datasource dan UID yang dipakai panel. UID yang tidak ada akan menghasilkan No

data. Di lab ini panel memakai UID prometheus .  

3. Inspect → Query. Lihat request dan response asli: apakah error, atau status 200

dengan hasil kosong. Log container Grafana tidak selalu mencatat kegagalan  

datasource, jadi Query Inspector wajib dicek.  

4. Save & test datasource. URL harus memakai nama service Docker, bukan localhost ,

karena localhost di dalam container Grafana menunjuk ke Grafana sendiri.  

5. Konektivitas dari container Grafana ke Prometheus ( wget

http://prometheus:9090/-/healthy ) dan pastikan keduanya satu network.  

6. Sisi Prometheus. Cek halaman Targets ( up ), nama metric dan label, serta jendela

rate() . Dengan scrape interval 15 detik, rate(...[10s]) kosong karena hanya ada  

satu sampel di jendela, sedangkan [1m] dan [5m] terisi (dibuktikan di lab  

sebelumnya: [10s] menghasilkan 0 series, [1m] menghasilkan 1 series).  

7. Log Grafana dan Prometheus sebagai langkah terakhir. Catatan: baris status=501

pada quotas.grafana.app di log Grafana adalah request internal UI, bukan error  

datasource.  



8. Draf jawaban lisan untuk penguji



Demonstrasi. datasources.yml mendefinisikan datasource Prometheus dengan URL  

http://prometheus:9090 , UID tetap, dan editable: false . provider.yml membuat  

provider file bab7 yang membaca /var/lib/grafana/dashboards dengan  

allowUiUpdates: false . Keduanya saya mount read-only lewat docker-  

compose.override.yml . Log menunjukkan datasource dimasukkan dari konfigurasi dan  

dashboard di-provision, dan API mengonfirmasi readOnly: true serta provisioned:  

true . Saat saya mengedit panel cpu-host lewat UI dan menekan Save, Grafana menolak  

karena dashboard di-provision dari sumber lain. Versi tetap 1 dan file tidak berubah, jadi  

sumber kebenaran adalah file, bukan UI.  



Akses. Port 3000 terbuka di 0.0.0.0 . Tanpa login API menjawab 401, dengan admin 200.  

Password sudah saya reset dari kondisi sebelumnya. Untuk produksi: bind ke localhost  

atau reverse proxy dengan TLS, password lewat secret, sign-up dimatikan, dan akun  

dipisah menurut role.  



Page 7 of 8  


---

## Halaman 8


Pertanyaan lanjutan. Saya mulai dari time range dan variabel, lalu datasource dan UID,  

Query Inspector, Save & test, konektivitas container (saya simulasikan dengan  

menghentikan Prometheus dan mendapat bad address ), kemudian sisi Prometheus  

(Targets, nama metric, jendela rate() ), dan terakhir log.  



9. Checklist evidence untuk sesi ujian



Evidence harus diambil dari lab saat sesi, bukan dari catatan ini. Siapkan:  



```bash
docker compose ps (semua service Up)
    cat kedua file YAML dan ls -R di dalam container
```


Log inserting datasource dan finished to provision dashboards  

API: datasource readOnly: true , dashboard provisioned: true  

Screenshot dialog Save yang ditolak pada cpu-host  

```bash
grep judul di file dan curl versi dashboard setelah percobaan edit
    ss -lntp | grep 3000 dan kode 401 vs 200
```


Simulasi docker compose stop prometheus lalu wget gagal, Inspect → Query, dan  

pemulihan  



10. Merapikan setelah selesai



```bash
docker compose start prometheus
 docker compose ps
```




Pastikan Prometheus menyala lagi. Opsional: hapus datasource manual prometheus  

(huruf kecil) lewat UI agar hanya satu datasource yang di-provision.  



Page 8 of 8
