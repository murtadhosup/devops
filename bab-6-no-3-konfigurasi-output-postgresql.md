# Bab 6 No. 3 — Konfigurasi Output

> Sumber: `Bab 6 No. 3 — Konfigurasi Output PostgreSQL.pdf`  
> Konversi otomatis dari PDF; periksa kembali kode, tabel, dan simbol sebelum digunakan.


---

## Halaman 1


Bab 6 No. 3 — Konfigurasi Output  

PostgreSQL  



Langkah implementasi  



Semua perintah dijalankan dari folder lab Portal PMB. Tidak ada file yang diubah; semua  

langkah hanya membaca konfigurasi dan database.  



Langkah 1 — Tunjukkan konfigurasi output  



```bash
cd ~/docker-lab/bab-6/PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202707/pmb-
```


devsecops-lab  

```bash
cat fluent-bit/fluent-bit.conf
```




Tunjuk blok [OUTPUT] Name pgsql : Host log-db , User ${FLUENTBIT_DB_USER} ,  

Database ${LOG_DB_NAME} , dan Table fluentbit tanpa parameter schema.  



Langkah 2 — SHOW search_path sebagai akun ingest  



Perintah ini memakai variabel env milik container log-db , jadi tidak perlu mengetik  

password.  



```bash
docker compose exec -T log-db sh -c 'psql -U "$FLUENTBIT_DB_USER" -d
```


"$POSTGRES_DB" -c "SELECT current_user, current_database();" -c "SHOW  

search_path;"'  



Langkah 3 — Tunjukkan di mana search_path diatur  



```bash
cat init-log/01-init-log.sh
```




```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB" -c "SELECT r.rolname, d.datname, s.setconfig FROM  

pg_db_role_setting s LEFT JOIN pg_roles r ON r.oid=s.setrole LEFT JOIN  

pg_database d ON d.oid=s.setdatabase;"'  



Cari baris ALTER ROLE ... IN DATABASE ... SET search_path TO logs, public di  

script. Query kedua membuktikan setting itu tersimpan di katalog PostgreSQL.  



Page 1 of 8  


---

## Halaman 2


Langkah 4 — Buktikan nama fluentbit resolve ke logs.fluentbit  



```bash
docker compose exec -T log-db sh -c 'psql -U "$FLUENTBIT_DB_USER" -d
```


"$POSTGRES_DB" -c "SELECT to_regclass('"'"'fluentbit'"'"') AS tanpa_schema,  

to_regclass('"'"'logs.fluentbit'"'"') AS dengan_schema;"'  



Reproduksi penyebab galat pada sesi ini saja, tanpa mengubah konfigurasi role:  



```bash
docker compose exec -T log-db sh -c 'psql -U "$FLUENTBIT_DB_USER" -d
```


"$POSTGRES_DB" -c "SET search_path = public; SELECT  

to_regclass('"'"'fluentbit'"'"') AS hasil;"'  



Langkah 5 — Bukti dari log Fluent Bit  



```bash
docker compose logs fluent-bit | grep -iE "pgsql|fluentbit" | head
```




Langkah 6 (opsional) — Tampilkan galat aslinya  



```bash
docker compose exec -T log-db sh -c 'psql -U "$FLUENTBIT_DB_USER" -d
```


"$POSTGRES_DB"' <<'SQL'  

SET search_path = public;  

```bash
SELECT * FROM fluentbit LIMIT 1;
 SELECT to_regclass('logs.fluentbit') AS dengan_schema_eksplisit;
```




Query pertama menghasilkan ERROR: relation "fluentbit" does not exist . Query  

kedua tetap menemukan logs.fluentbit , jadi tabelnya ada dan hanya tidak terlihat dari  

search_path itu.  



Evidence dari lab  



Akun ingest bernama fluentbit_writer dan search_path -nya logs, public , diatur  

lewat ALTER ROLE ... IN DATABASE pada database logdb . Nama akun berasal dari  

FLUENTBIT_DB_USER di .env , jadi berbeda dari fluentbit_user di teks soal.  



Page 2 of 8  


---

## Halaman 3


Bukti                                Hasil di lab                    Arti  



[OUTPUT] pgsql di fluent-        Table fluentbit , tanpa     Fluent Bit hanya  

bit.conf                        parameter schema          mengirim nama tabel  

polos  



current_user ,                   fluentbit_writer ,         Login memakai akun  

current_database()              logdb                         ingest, bukan admin  



SHOW search_path                logs, public            Schema logs dicari  

lebih dulu  



pg_db_role_setting              fluentbit_writer ,          Setting tersimpan per  

logdb ,                        role dan per database  

search_path=logs,  

public  



to_regclass('fluentbit')        fluentbit             Nama polos ter-resolve  

ke logs.fluentbit  



SET search_path = public lalu   kosong (NULL)             Tanpa logs di path,  

to_regclass('fluentbit')                                      tabel tidak terlihat  



Log Fluent Bit                    we check that the table   Plugin memakai nama  

"fluentbit" exists , lalu    polos dan PostgreSQL  

NOTICE already exists,   menemukannya  

skipping  



Penjelasan demonstrasi  



Fluent Bit tidak tahu schema logs . Konfigurasinya hanya berisi Table fluentbit , dan  

PostgreSQL yang menentukan schema lewat search_path milik role.  



1. Saat Fluent Bit login sebagai fluentbit_writer ke database logdb , PostgreSQL

menerapkan search_path TO logs, public yang di-set lewat ALTER ROLE ... IN  

DATABASE di init-log/01-init-log.sh .  

2. Query dari plugin pgsql , misalnya INSERT INTO fluentbit ... , di-resolve ke

schema pertama di search_path yang berisi tabel itu, yaitu logs.fluentbit .  

3. Setting ini spesifik untuk role dan database, sehingga hanya berlaku saat

fluentbit_writer login ke logdb .  



Page 3 of 8  


---

## Halaman 4


Hasil to_regclass menampilkan fluentbit tanpa awalan karena PostgreSQL  

menyembunyikan nama schema yang sudah ada di search_path .  



Desain ini membuat konfigurasi Fluent Bit tidak perlu diubah kalau schema dipindah.  

Konsekuensinya, kalau search_path salah atau schema tidak terlihat, Fluent Bit langsung  

gagal menulis.  



Pertanyaan lanjutan: galat relation fluentbit does not exist, apa  

yang diperiksa?  



Pemeriksaan berurutan dari tabel, ke search_path , ke hak akses, lalu ke init script. Di lab  

ini semuanya normal, dan galat hanya muncul ketika search_path dipaksa ke public .  

Semua langkah hanya membaca data dan tidak mengubah konfigurasi.  



Langkah 1 — Lihat galat aslinya  



```bash
docker compose logs --tail 50 fluent-bit | grep -iE "error|does not
 exist|failed"
 docker compose logs --tail 50 log-db | grep -iE "does not exist|permission
```


denied"  



Catat apakah pesannya does not exist atau permission denied , karena keduanya  

mengarah ke penyebab yang berbeda.  



Langkah 2 — Tabel ada atau tidak, dan di schema mana  



```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB"' <<'SQL'  

\dt *.fluentbit  

\dn  



```bash
Hasil normal: logs | fluentbit | table . Kalau tabel tidak muncul, init script belum
```


jalan. Kalau muncul di public atau schema lain, tabel ada tetapi di tempat yang tidak  

diharapkan.  



Page 4 of 8  


---

## Halaman 5


Langkah 3 — Fluent Bit memakai database yang benar  



```bash
docker compose exec -T log-db sh -c 'echo "POSTGRES_DB=$POSTGRES_DB"; psql -U
```


"$POSTGRES_USER" -d "$POSTGRES_DB" -Atc "SELECT datname FROM pg_database  

```bash
WHERE NOT datistemplate;"'
```




```bash
docker compose logs fluent-bit | grep -E "dbname|host="
```




Nilai dbname= di log Fluent Bit harus sama dengan POSTGRES_DB . Setting search_path di  

lab ini terikat ke database logdb , sehingga login ke database lain tidak memakainya.  



Langkah 4 — search_path role sudah benar  



```bash
docker compose exec -T log-db sh -c 'psql -U "$FLUENTBIT_DB_USER" -d
```


"$POSTGRES_DB"' <<'SQL'  

```bash
SELECT current_user, current_database();
```


SHOW search_path;  

```bash
SELECT to_regclass('fluentbit') AS tanpa_schema,
```


to_regclass('logs.fluentbit') AS dengan_schema;  



```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB" -c "SELECT r.rolname, d.datname, s.setconfig FROM  

pg_db_role_setting s LEFT JOIN pg_roles r ON r.oid=s.setrole LEFT JOIN  

pg_database d ON d.oid=s.setdatabase;"'  



Hasil normal: search_path berisi logs , dan tanpa_schema terisi. Kalau tanpa_schema  

kosong padahal dengan_schema terisi, ALTER ROLE ... SET search_path belum  

diterapkan.  



Page 5 of 8  


---

## Halaman 6


Langkah 5 — Role punya hak akses ke schema logs  



```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB" -c "SELECT has_schema_privilege('"'"'fluentbit_writer'"'"',  

'"'"'logs'"'"', '"'"'USAGE'"'"') AS usage_schema,  

has_table_privilege('"'"'fluentbit_writer'"'"', '"'"'logs.fluentbit'"'"',  

'"'"'INSERT'"'"') AS insert_tabel;"'  



```bash
docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB"' <<'SQL'  

\dn+ logs  

\dp logs.fluentbit  



Hasil normal: usage_schema dan insert_tabel bernilai t . Schema tanpa USAGE dilewati  

diam-diam, sehingga yang muncul tetap does not exist dan bukan permission  

denied . Ini jebakan yang paling sering terlewat.  



Langkah 6 — Init script pernah jalan  



```bash
docker compose logs log-db | grep -iE "init|running /docker-entrypoint|01-
 init-log|skipping initialization"
 docker volume ls | grep log-db
```




Script di init-log/ hanya dieksekusi saat volume log-db-data masih kosong. Kalau  

perubahan pada script dibuat setelah volume terbentuk, perubahannya tidak pernah  

diterapkan.  



Langkah 7 — Typo, kapitalisasi, dan host  



```bash
grep -nE "Host|Database|Table" fluent-bit/fluent-bit.conf
 docker compose exec -T log-db sh -c 'psql -U "$POSTGRES_USER" -d
```


"$POSTGRES_DB" -c "SELECT schemaname, tablename FROM pg_tables WHERE  

tablename ILIKE '"'"'%fluent%'"'"';"'  



Pastikan Host log-db , bukan app-db , dan nama tabel sama persis. fluentbit berbeda  

dengan "FluentBit" karena nama yang di-quote bersifat case-sensitive.  



Langkah 8 — Reproduksi galatnya  



Hanya mengubah sesi psql itu sendiri, jadi aman dijalankan.  



Page 6 of 8  


---

## Halaman 7


```bash
docker compose exec -T log-db sh -c 'psql -U "$FLUENTBIT_DB_USER" -d
```


"$POSTGRES_DB"' <<'SQL'  

SET search_path = public;  

```bash
SELECT * FROM fluentbit LIMIT 1;
 SELECT to_regclass('logs.fluentbit') AS dengan_schema_eksplisit;
```




Query pertama menghasilkan ERROR: relation "fluentbit" does not exist . Query  

kedua tetap menemukan logs.fluentbit , jadi tabelnya ada dan hanya tidak terlihat dari  

search_path itu.  



Hasil pemeriksaan di lab  



Langkah            Hasil di lab                          Kesimpulan  



1. Log galat       Kosong untuk fluent-bit dan log-    Saat ini tidak ada galat

db  



2. Tabel dan        logs.fluentbit ada, schema logs     Tabel di schema yang benar

schema          ada  



3. Database        POSTGRES_DB=logdb , log Fluent Bit     Database sama

dbname=logdb OK  



4. search_path     logs, public , tersimpan di            Role sudah benar

pg_db_role_setting  



5. Hak akses       usage_schema = t , insert_tabel =   Bukan masalah hak akses

t ; schema UC , tabel ar  



6. Init script        Skipping initialization , volume     Script sudah jalan di start

pmb-lab_log-db-data ada            pertama  



7. Config dan       Host log-db , hanya                   Tidak ada typo atau salah host

nama             logs.fluentbit yang cocok  



8. Reproduksi      relation "fluentbit" does not       Galat muncul bila

exist , tetapi logs.fluentbit          search_path tanpa logs  

ditemukan  



Pesan Skipping initialization muncul berulang karena volume sudah berisi database  

saat container dinyalakan ulang. Ini bukan masalah. Pesan ini baru menjadi penyebab galat  

kalau 01-init-log.sh diubah setelah volume terbentuk.  



Page 7 of 8  


---

## Halaman 8


Perbaikan sesuai penyebab  



Temuan                  Perbaikan  



search_path role salah    ALTER ROLE fluentbit_writer IN DATABASE  

logdb SET search_path TO logs, public; , lalu  

restart Fluent Bit  



Role tidak punya USAGE    GRANT USAGE ON SCHEMA logs TO  

fluentbit_writer;  



Init script tidak jalan       Jalankan script secara manual, atau docker  

compose down -v (menghapus data log) lalu up -  

d  



Database atau host salah   Perbaiki .env atau fluent-bit.conf , lalu docker  

compose up -d fluent-bit  



Ringkasan jawaban untuk penguji  



Saya mulai dari "tabelnya ada di mana", lalu "role ini melihat schema yang mana", baru ke  

hak akses dan proses inisialisasi. Di lab saya, tabel ada di logs , database cocok,  

search_path berisi logs , dan role punya USAGE . Galat hanya muncul ketika  

search_path saya paksa ke public . Jadi penyebab paling mungkin di dunia nyata adalah  

search_path role yang salah atau belum diterapkan (misalnya karena init script dilewati),  

diikuti database yang salah dan hak USAGE yang hilang.  



Page 8 of 8
