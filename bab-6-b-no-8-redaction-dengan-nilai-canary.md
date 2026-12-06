# BAb 6 b no.8 — Redaction dengan Nilai

> Sumber: `BAb 6 b no.8 — Redaction dengan Nilai Canary.pdf`  
> Konversi otomatis dari PDF; periksa kembali kode, tabel, dan simbol sebelum digunakan.


---

## Halaman 1


BAb 6 b no.8 — Redaction dengan Nilai  

Canary  



Langkah implementasi  



Semua perintah dijalankan dari folder lab Portal PMB, tempat stack fluent-bit , log-db ,  

dan service aplikasi berjalan. Generator yang dipakai adalah auth-service .  



Langkah 0 — Backup dan cek tabel  



```bash
cd ~/docker-lab/bab-6/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707/pmb-
```


devsecops-lab  



```bash
cp compose.yaml compose.yaml.bak-soal8
 cp fluent-bit/fluent-bit.conf fluent-bit/fluent-bit.conf.bak-soal8
```




```bash
# Alias psql ke log-db memakai env container (tanpa mengetik password)
```


alias logpsql='docker compose exec -T log-db sh -c "psql -U  

\"\$POSTGRES_USER\" -d \"\$POSTGRES_DB\""'  



```bash
echo '\dt logs.*' | logpsql
```




Hasil yang diharapkan: tabel logs.fluentbit muncul.  



Langkah 1 — Baseline: sisipkan canary tanpa filter  



Canary ditulis ke stdout proses utama (PID 1) auth-service , sehingga lewat jalur log  

yang sama dengan log aplikasi.  



```bash
docker compose exec auth-service sh -c 'for i in 1 2 3 4 5; do echo "
```


{\"event\":\"canary_before\",\"api_key\":\"CANARY-7f3a9c2e-PAKETC\"}" >  

/proc/1/fd/1; done'  



```bash
sleep 5
 echo "SELECT count(*) FROM logs.fluentbit WHERE data::text ILIKE '%CANARY-
 7f3a9c2e%';" | logpsql
```




Hasil di lab: 10 baris (5 dari exec , 5 dari cara cadangan docker compose run ). Artinya  

tanpa filter canary bocor ke PostgreSQL.  



Page 1 of 9  


---

## Halaman 2


Langkah 2 — Buat script redaction  



```bash
cat > fluent-bit/redact.lua <<'EOF'
```


-- Ganti nilai berpola CANARY-xxxx di semua field string record  

function redact(tag, timestamp, record)  

local changed = false  

for k, v in pairs(record) do  

if type(v) == "string" then  

local nv, n = string.gsub(v, "CANARY%-[%w%-]+", "[REDACTED]")  

if n > 0 then  

record[k] = nv  

changed = true  

end  

end  

end  

if changed then return 1, timestamp, record end  

return 0, timestamp, record  

end  

EOF  

```bash
chmod 644 fluent-bit/redact.lua
```




Return 1 berarti record diubah, 0 berarti diteruskan apa adanya. Di Lua, tanda - di-  

escape menjadi %- .  



Langkah 3 — Mount script di compose.yaml  



fluent-bit.conf di-mount sebagai satu file, jadi redact.lua butuh mount sendiri.  



```bash
sed -i 's#^      - ./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-
```


bit.conf:ro#&\n      - ./fluent-bit/redact.lua:/fluent-  

bit/etc/redact.lua:ro#' compose.yaml  



```bash
grep -n -A3 "fluent-bit.conf:/fluent-bit" compose.yaml
 docker compose config -q && echo "compose OK"
```




Page 2 of 9  


---

## Halaman 3


Langkah 4 — Pasang filter sebelum output  



```bash
awk '/^\[OUTPUT\]/ && !done {
```


print "[FILTER]"  

print "    Name    lua"  

print "    Match   pmb.*"  

print "    script  /fluent-bit/etc/redact.lua"  

print "    call    redact"  

print ""  

done=1  

} {print}' fluent-bit/fluent-bit.conf > /tmp/flb.conf && cat /tmp/flb.conf >  

fluent-bit/fluent-bit.conf  



```bash
cat fluent-bit/fluent-bit.conf
```




```bash
docker compose up -d fluent-bit
 docker compose logs --tail 30 fluent-bit
```




Pastikan blok [FILTER] berada di antara [INPUT] dan [OUTPUT] pertama, dan log fluent-  

bit tidak menampilkan error Lua.  



Langkah 5 — Kirim canary lagi setelah filter  



```bash
docker compose exec auth-service sh -c 'for i in 1 2 3 4 5; do echo "
```


{\"event\":\"canary_after\",\"api_key\":\"CANARY-7f3a9c2e-PAKETC\"}" >  

/proc/1/fd/1; done'  



```bash
sleep 5
```




Page 3 of 9  


---

## Halaman 4


Langkah 6 — Pembuktian dengan ILIKE  



```bash
# (a) Canary tidak sampai untuk event setelah filter → harus 0
 echo "SELECT count(*) AS canary_bocor FROM logs.fluentbit
 WHERE data::text ILIKE '%canary_after%'
   AND data::text ILIKE '%CANARY-7f3a9c2e%';" | logpsql
```




```bash
# (b) Kontrol positif: event tetap sampai, sudah ter-redact → harus 5
 echo "SELECT count(*) AS redacted FROM logs.fluentbit
 WHERE data::text ILIKE '%canary_after%'
   AND data::text ILIKE '%[REDACTED]%';" | logpsql
```




```bash
# (c) Perbandingan sebelum dan sesudah
 echo "SELECT time, data->>'container_name' AS container, data->>'log' AS log
 FROM logs.fluentbit
 WHERE data::text ILIKE '%canary_%'
 ORDER BY time;" | logpsql
```




Hasil di lab: (a) 0, (b) 5, dan (c) menampilkan baris canary_before dengan token asli serta  

baris canary_after dengan [REDACTED] .  



Langkah 7 — Bukti kebocoran di luar PostgreSQL  



Perintah ini menjadi evidence untuk pertanyaan lanjutan.  



```bash
# Cache log lokal Docker: canary_after masih berisi token asli
 docker compose logs auth-service | grep CANARY
```




```bash
# Output stdout Fluent Bit: setelah filter hanya [REDACTED]
 docker compose logs fluent-bit | grep -E "CANARY|REDACTED"
```




```bash
# Data lama di DB tetap berisi canary (filter tidak berlaku mundur)
 echo "SELECT count(*) FROM logs.fluentbit WHERE data::text ILIKE '%CANARY-
 7f3a9c2e%';" | logpsql
```




```bash
# Shell history mencatat token
 history | grep CANARY
```




Hasil di lab: log lokal auth-service masih memuat 10 baris berisi token, output stdout  

Fluent Bit hanya berisi [REDACTED] , DB masih menyimpan 10 baris baseline, dan history  

mencatat token berkali-kali.  



Page 4 of 9  


---

## Halaman 5


Rollback dan bersih-bersih (opsional)  



```bash
# Kembalikan konfigurasi awal
 cp compose.yaml.bak-soal8 compose.yaml
 cp fluent-bit/fluent-bit.conf.bak-soal8 fluent-bit/fluent-bit.conf
 docker compose up -d fluent-bit
```




```bash
# Hapus baris canary dari DB
 echo "DELETE FROM logs.fluentbit WHERE data::text ILIKE '%canary_%';" |
```


logpsql  



Penjelasan demonstrasi  



Filter redaction terbukti bekerja: setelah filter dipasang, 0 baris berisi canary sampai ke  

PostgreSQL, sementara 5 event yang sama tetap tersimpan dalam bentuk [REDACTED] .  



1. Menyisipkan canary. Saya memilih token sintetis CANARY-7f3a9c2e-PAKETC yang unik

dan tidak mungkin muncul kebetulan, lalu menuliskannya ke stdout generator auth-  

service . Log mengalir lewat jalur normal: fluentd logging driver → Fluent Bit (port  

24224) → tabel logs.fluentbit di log-db .  

2. Baseline tanpa filter. Query ILIKE '%CANARY-7f3a9c2e%' menghasilkan 10 baris.

Tanpa redaction, secret di log langsung tersimpan di database.  

3. Memasang filter redaction. Script Lua redact.lua mengganti pola CANARY-xxxx di

semua field string menjadi [REDACTED] . Script di-mount ke container fluent-bit, lalu  

[FILTER] Name lua dipasang sebelum [OUTPUT] . Fluent Bit memproses record  

dengan urutan input → filter → buffer → output, sehingga output pgsql dan stdout  

sama-sama menerima record yang sudah bersih.  

4. Pembuktian dengan ILIKE . Hasilnya ada di tabel berikut.



Tahap          Kondisi query                        Hasil   Arti  



Sebelum        Berisi token canary                 10     Secret bocor ke PostgreSQL  

filter  



Sesudah       canary_after dan berisi token    0       Nilai rahasia tidak sampai  

filter  



Sesudah       canary_after dan berisi          5      Event tetap sampai (kontrol  

filter          [REDACTED]                                    positif)  



Page 5 of 9  


---

## Halaman 6


Hasil 0 saja tidak cukup sebagai bukti, karena bisa juga berarti pipeline mati. Kontrol  

positif 5 baris [REDACTED] membuktikan bahwa log tetap mengalir dan hanya nilai  

rahasianya yang diganti.  



Pertanyaan lanjutan: selain PostgreSQL, ke mana lagi canary bisa  

bocor?  



Redaction di Fluent Bit hanya melindungi tujuan setelah collector. Canary masih bisa  

ditemukan di cache log Docker, baris lama dan file fisik PostgreSQL, serta jejak operator.  

Langkah berikut membuktikan tiap tempat dengan satu perintah, dijalankan dari folder lab  

Portal PMB. Semua langkah hanya membaca data.  



Langkah 1 — Cache log lokal Docker  



```bash
docker compose logs auth-service | grep CANARY
```




Hasil di lab: 10 baris (5 canary_before dan 5 canary_after ), semuanya berisi token asli,  

termasuk event yang di PostgreSQL sudah [REDACTED] . Docker menyimpan salinan lokal  

(dual logging) sebelum log dikirim ke Fluent Bit, sehingga redaction tidak menyentuhnya.  



Langkah 2 — Baris lama di PostgreSQL  



```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB" -c "SELECT count(*) AS canary_masih_ada FROM logs.fluentbit  

```bash
WHERE data::text ILIKE '"'"'%CANARY-7f3a9c2e%'"'"';"'
```




Hasil di lab: 10, jumlah yang sama sebelum dan sesudah filter dipasang. Filter tidak berlaku  

mundur, sehingga data baseline tetap berisi token.  



Langkah 3 — File fisik PostgreSQL (data dan WAL)  



```bash
docker compose exec -T log-db sh -c 'grep -rl "CANARY-7f3a9c2e"
 /var/lib/postgresql/data 2>/dev/null | head -20'
```




Hasil yang diharapkan: daftar file di base/... (file tabel) dan pg_wal/... (WAL). Nilai itu  

tetap ada di file fisik walaupun barisnya nanti di-DELETE, sampai ruangnya ditimpa dan  

WAL didaur ulang. Salinan yang sama ikut ke backup dan replika.  



Page 6 of 9  


---

## Halaman 7


Langkah 4 — Log server PostgreSQL  



```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB" -c "SHOW log_statement;" -c "SHOW  

log_min_duration_statement;"'  

```bash
docker compose logs log-db | grep -c "CANARY"
```




Hasil yang diharapkan: log_statement bernilai none dan jumlah baris canary 0, jadi di lab  

ini bukan jalur kebocoran. Kalau log_statement diaktifkan, setiap INSERT dari Fluent Bit  

tercatat bersama isi record, dan INSERT baseline (sebelum filter) akan memuat token asli.  



Langkah 5 — Output stdout Fluent Bit  



```bash
docker compose logs fluent-bit | grep -cE "CANARY-7f3a9c2e"
 docker compose logs fluent-bit | grep -c "REDACTED"
```




Hasil di lab: tidak ada baris berisi token, dan baris [REDACTED] muncul 5 kali. Output  

stdout menerima record setelah filter, jadi sekarang bersih. Sebelum filter dipasang,  

output ini ikut mencetak canary ke log container fluent-bit. Log lama itu sudah hilang  

karena container di-recreate, tetapi di produksi stdout collector biasanya diteruskan ke  

journald atau agregator log.  



Langkah 6 — Buffer filesystem Fluent Bit  



```bash
docker volume ls | grep fluent-bit-buffer
 docker run --rm -v pmb-lab_fluent-bit-buffer:/buf:ro postgres:16-alpine sh -c
 'ls -la /buf; grep -rl "CANARY" /buf 2>/dev/null || echo "tidak ada canary di
```


buffer"'  



Hasil yang diharapkan: biasanya tidak ada canary di buffer , karena chunk dihapus  

setelah terkirim. Risiko ada saat PostgreSQL mati (soal 5), atau pada chunk yang sudah  

tersimpan sebelum filter dipasang. Kalau nama file muncul, canary ada di disk collector.  



Langkah 7 — Jejak operator  



```bash
history | grep -c CANARY
 grep -c CANARY ~/.bash_history
```




Page 7 of 9  


---

## Halaman 8


Hasil di lab: history mencatat token berkali-kali, termasuk dari percobaan canary  

sebelumnya. File ~/.bash_history baru terisi setelah sesi shell ditutup. Terminal  

scrollback dan screenshot evidence juga membawa token.  



Langkah 8 — Sumber dan konfigurasi (pembanding)  



```bash
grep -rn "7f3a9c2e" . 2>/dev/null | head
 docker inspect -f '{{.Config.Env}}' $(docker compose ps -q auth-service) |
 grep -c 7f3a9c2e
```




Hasil yang diharapkan: kosong dan 0, karena canary hanya dikirim lewat perintah, bukan  

ditulis di file atau environment. Kalau secret sungguhan ada di compose.yaml , .env , atau  

env container, ia bocor lewat repo, backup, dan docker inspect .  



Hasil pemeriksaan di lab  



Tempat                   Hasil di lab               Bocor?  



Cache log Docker        10 baris berisi token asli      Ya, terbukti  



Baris lama PostgreSQL   10 baris                      Ya, terbukti  



File data dan WAL           Isi dari output Langkah 3    Diharapkan ya  



Log server PostgreSQL    Isi dari output Langkah 4    Diharapkan tidak  



Stdout Fluent Bit       0 token, 5 [REDACTED]      Tidak sekarang  



Buffer filesystem            Isi dari output Langkah 6    Biasanya tidak  



Shell history            Token tercatat berkali-kali   Ya, terbukti  



File dan environment       Isi dari output Langkah 8    Diharapkan tidak  



Pembersihan (opsional, setelah dinilai)  



```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB" -c "DELETE FROM logs.fluentbit WHERE data::text ILIKE  

'"'"'%canary_%'"'"';" -c "VACUUM logs.fluentbit;"'  

history -c  



Page 8 of 9  


---

## Halaman 9


DELETE dan VACUUM tidak langsung menimpa file fisik maupun WAL, dan tidak  

menghapus token dari backup yang sudah dibuat. Cache log Docker auth-service baru  

hilang saat container dibuat ulang.  



Kesimpulan: redaction di collector adalah lapisan pertahanan, bukan solusi utama. Kontrol  

yang benar adalah tidak me-log secret sejak di aplikasi, dengan logging berbasis allowlist  

field dan masking di kode. Filter regex hanya menangkap pola yang sudah diketahui,  

sehingga secret dengan format lain tetap lolos.  



Page 9 of 9
