## Soal 23: Tahap C, Recovery dan Transaksi yang Gagal (Portal PMB)

Soal:

- Demonstrasi: kembalikan mode ke none dan kirim transaksi baru. Tunjukkan transaksi baru VERIFIED , sementara transaksi insiden tetap FAILED . Jelaskan mengapa, lalu usulkan strategi retry terkontrol atau dead-letter queue.

- Pertanyaan lanjutan: Apa risikonya jika transaksi FAILED diproses ulang otomatis tanpa idempotensi?

Target waktu: sekitar 5 menit. Cheatsheet boleh dibuka, tetapi penjelasan harus dengan kata- kata sendiri, dan evidence harus dari lab saat sesi.

## Alur besar:

- ý. Persiapan (Langkah 1-2)

- ý. Demonstrasi (Langkah 3-6)

- ý. Verifikasi kode worker (Langkah 7)

- ý. Menjawab "mengapa" (Bagian C)

- ý. Mengusulkan retry terkontrol atau DLQ (Bagian D, Langkah 8)

- ý. Menjawab pertanyaan lanjutan (Bagian E)

## A. Persiapan

## Langkah 1: masuk folder lab dan cek stack

```
bash
cd ~/docker-lab/bab-6/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707/pmb-
devsecops-lab
source scripts/lib.sh && load_env
docker compose ps
```

Penjelasan: registration-api, verification-worker, auth-service, app-db, log-db, dan fluent-bit semuanya Up. Status container saja belum membuktikan bisnis berjalan, jadi buktinya nanti dari database dan log.

## Langkah 2: buat transaksi insiden yang segar (Tahap B)

Insiden lama dibuat 29 Oktober. Buat yang baru agar evidence berasal dari sesi ujian.

```
bash
./scripts/demo-incident.sh | tee /tmp/incident.txt
OLD_REQ=$(grep -o 'REQ-[a-f0-9]*' /tmp/incident.txt | head -1)
echo "INSIDEN: $OLD_REQ"
Hasil yang diharapkan: FAILED , attempt 3, VERIFY-TIMEOUT . Script ini otomatis mengaktiýan
mode timeout .
```

## B. Demonstrasi


```
bash
./scripts/set-incident.sh none
```

Tunjukkan baris incident_mode | none pada output.

```
bash
./scripts/demo-normal.sh | tee /tmp/normal.txt
NEW_REQ=$(grep -o 'REQ-[a-f0-9]*' /tmp/normal.txt | head -1)
echo "BARU: $NEW_REQ | INSIDEN: $OLD_REQ"
bash
docker compose exec -T app-db psql \
--username "$APP_DB_ADMIN_USER" --dbname "$APP_DB_NAME" \
--set=new_req="$NEW_REQ" --set=old_req="$OLD_REQ" <<'SQL'
SELECT public_id, status, attempt, failure_code, request_id, submitted_at
FROM registrations
WHERE request_id IN (:'new_req', :'old_req')
ORDER BY submitted_at;
SQL
```

Penjelasan: transaksi baru VERIFIED di attempt 1. Transaksi insiden tetap FAILED dengan VERIFY-TIMEOUT , tidak berubah walaupun mode sudah none .

bash


```
sleep 5
docker compose exec -T log-db psql \
--username "$LOG_DB_ADMIN_USER" --dbname "$LOG_DB_NAME" \
--set=new_req="$NEW_REQ" --set=old_req="$OLD_REQ" <<'SQL'
WITH events AS (
SELECT time, tag, (data ->> 'log')::jsonb AS event
FROM logs.fluentbit
WHERE tag LIKE 'pmb.%' AND left(ltrim(data ->> 'log'), 1) = '{'
)
SELECT time, event ->> 'request_id' AS request_id, event ->> 'service' AS
service,
event ->> 'event' AS event_name, event ->> 'severity' AS severity,
event ->> 'attempt' AS attempt, event ->> 'error_code' AS error_code
FROM events
WHERE event ->> 'request_id' IN (:'new_req', :'old_req')
ORDER BY event ->> 'request_id', time;
SQL
```

## Penjelasan:

- Transaksi baru: registration_submitted → verification_started → verification_completed (semua INFO).

- Transaksi insiden: verification_retry tiga kali (WARN), lalu dependency_timeout (ERROR, VERIFY-TIMEOUT ).

- Waktu log hanya sampai detik, jadi urutan event dalam detik yang sama bisa tampak keterbatasan resolusi waktu, bukan kesalahan data. terbalik (misalnya verification_retry sebelum verification_started ). Itu

## Langkah 7: verifikasi dari kode worker

Tujuannya membuktikan bahwa FAILED memang tidak diproses ulang.

```
bash
grep -n "FAILED\|PROCESSING\|VERIFY-TIMEOUT\|retry\|attempt" app/worker.py
docker compose logs --tail 40 verification-worker
```

## Cari dua hal di output:

- Query atau kondisi yang hanya mengambil transaksi berstatus PROCESSING .

- Batas retry (3) dan pemberian status FAILED setelah batas habis.

Jika hasilnya berbeda dari penjelasan di Bagian C, sesuaikan penjelasan Anda dengan kode.

## C. Langkah menjawab: "Jelaskan mengapa transaksi insiden tetap FAILED"

Susun jawaban dalam empat kalimat:

- Apa yang berubah: baru. Baris lama di registrations tidak disentuh. mode none hanya mengubah perilaku dependency untuk verifikasi

- (maksimal 3), lalu transaksi ditandai gagal. Sifat status: FAILED adalah status akhir. Retry hanya terjadi di dalam satu siklus verifikasi


- 3. Desain sengaja: sistem tidak memproses ulang otomatis. README menyebut pendaftaran FAILED sengaja tidak diproses ulang, dan transaksi baru dipakai untuk membuktikan recovery.

- memerlukan penanganan terpisah. Kesimpulan: yang pulih adalah layanan, bukan data insidennya. Pendaftar yang terdampak

## D. Langkah menjawab: "Usulkan retry terkontrol atau dead-letter gueue"

Pilih satu sebagai usulan utama, sebut yang lain sebagai pelengkap.

## Opsi 1: retry terkontrol

- ý. Hanya untuk kegagalan sementara ( VERIFY-TIMEOUT ). Error permanen tidak diulang.

- ý. Ada batas total percobaan, dengan exponential backoý dan jitter.

- ý. Cek kesehatan dependency dulu (circuit breaker), supaya tidak mengulang saat dependency masih bermasalah.

- ý. Idempotency key memakai public_id atau request_id . Transisi status atomik: UPDATE sehingga hanya satu worker yang berhasil mengambilnya. registrations SET status='PROCESSING' WHERE public_id=... AND status='FAILED' ,

- ý. Setiap percobaan dicatat di log dengan request_id yang sama.

## Opsi 2: dead-letter gueue (DLO)

- ý. Setelah batas retry habis, pindahkan transaksi ke antrean atau tabel dead-letter.

- ý. Simpan public_id , request_id , failure_code , jumlah attempt, error terakhir, dan waktu.

- ý. Pasang alert saat DLQ tidak kosong.

- ý. Operator meninjau penyebab, memperbaiki dependency, lalu melakukan redrive terkontrol.

## Langkah 8 (opsional): tunjukkan kandidat retry dari data lab

Query ini hanya membaca, tidak mengubah data.

```
bash
docker compose exec -T app-db psql \
--username "$APP_DB_ADMIN_USER" --dbname "$APP_DB_NAME" <<'SQL'
SELECT public_id, request_id, attempt, failure_code, submitted_at
FROM registrations
WHERE status = 'FAILED' AND failure_code = 'VERIFY-TIMEOUT'
ORDER BY submitted_at DESC;
SQL
```

Penjelasan: baris-baris ini adalah kandidat retry terkontrol atau isi DLQ. Kegagalannya bersifat sementara (timeout dependency), bukan data yang salah.

Contoh desain tabel DLQ (hanya usulan, tidak dijalankan di lab):

```
sql
```


```
CREATE TABLE registrations_dead_letter (
public_id uuid PRIMARY KEY,
request_id text NOT NULL,
failure_code text NOT NULL,
attempts int NOT NULL,
last_error text,
moved_at timestamptz NOT NULL DEFAULT now(),
redriven_at timestamptz
);
```

## tanpaidempotensi?" menjawab: "Apa risikonya jika FAILED diproses ulang otomatis

Struktur jawaban: definisi singkat, lima risiko, lalu mitigasi.

Idempotensi berarti memproses permintaan yang sama berkali-kali menghasilkan efek

Definisi.

yang sama seperti satu kali.

## Risiko:

- 1. verifikasi atau notifikasi terkirim dua kali, data tercatat ganda.

- Race condition: beberapa worker mengambil transaksi yang sama.

- timeout baru. Retry storm: reprocess massal membebani dependency yang baru pulih dan memicu

- Loop tanpa akhir: error permanen diulang terus dan membuang resource.

- event tidak cocok dengan jumlah transaksi. Audit dan rekonsiliasi kacau: satu request_id punya banyak event, sehingga jumlah

idempotency key, transisi status atomik, batas retry dengan backoý, DLQ, dan

Mitigasi:

pencatatan setiap percobaan di log.

## Bukti deteksi duplikasi (jika diminta)

```
bash
docker compose exec -T log-db psql \
--username "$LOG_DB_ADMIN_USER" --dbname "$LOG_DB_NAME" <<'SQL'
WITH events AS (
SELECT (data ->> 'log')::jsonb AS event
FROM logs.fluentbit
WHERE tag LIKE 'pmb.%' AND left(ltrim(data ->> 'log'), 1) = '{'
)
SELECT event ->> 'request_id' AS request_id, event ->> 'event' AS event_name,
count(*)
FROM events
WHERE event ->> 'event' IN ('registration_submitted', 'verification_started')
GROUP BY 1, 2
HAVING count(*) > 1;
SQL
```

Hasil kosong berarti tidak ada event ganda untuk registration_submitted dan


verification started .Ini cara mendeteksinya, dan hasil tidak kosong akan menunjukkan

reprocess ganda.

## Urutan waktu (sekitar 5 menit)

| Waktu | Isi |
| --- | --- |
| 0:00-1:00 | Langkah 1-2 |
| 1:00-3:00 | Langkah 3-6 |
| 3:00-3:30 | Langkah 7 |
| 3:30-4:15 | Bagian C dan D |
| 4:15-5:00 | Bagian E |

Latihan sebelum sesi: jalankan Langkah 1-8 sekali sampai lancar, lalu ulangi saat ujian dengan transaksi baru.
