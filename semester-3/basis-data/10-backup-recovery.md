# Backup dan Recovery Database
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** backup, recovery, restore, mysqldump, pg_dump, replication, point-in-time recovery, disaster recovery, high availability

---

## 1. Pengantar Backup dan Recovery

### 1.1 Mengapa Backup Penting?

```
PENTINGNYA BACKUP DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SKENARIO KEHILANGAN DATA:                                             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  1. HARDWARE FAILURE                                              │ │
│  │     • Hard disk rusak                                             │ │
│  │     • Server mati total                                           │ │
│  │     • Storage corruption                                          │ │
│  │                                                                   │ │
│  │  2. SOFTWARE ERROR                                                │ │
│  │     • Bug di aplikasi yang merusak data                          │ │
│  │     • Upgrade database gagal                                      │ │
│  │     • Corruption karena crash                                     │ │
│  │                                                                   │ │
│  │  3. HUMAN ERROR                                                   │ │
│  │     • DELETE tanpa WHERE                                          │ │
│  │     • DROP TABLE yang salah                                       │ │
│  │     • UPDATE yang salah mengubah banyak data                     │ │
│  │                                                                   │ │
│  │  4. MALICIOUS ATTACK                                              │ │
│  │     • Ransomware                                                  │ │
│  │     • SQL Injection                                               │ │
│  │     • Insider threat                                              │ │
│  │                                                                   │ │
│  │  5. NATURAL DISASTER                                              │ │
│  │     • Banjir, kebakaran                                           │ │
│  │     • Gempa bumi                                                  │ │
│  │     • Pemadaman listrik berkepanjangan                           │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  "Data yang tidak di-backup adalah data yang tidak penting"           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Konsep Recovery

```
KONSEP BACKUP DAN RECOVERY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TERMINOLOGI PENTING:                                                   │
│                                                                         │
│  BACKUP = Salinan data untuk pemulihan                                 │
│  RESTORE = Mengembalikan data dari backup                              │
│  RECOVERY = Proses pemulihan ke kondisi konsisten                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  METRIK RECOVERY:                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  RPO (Recovery Point Objective)                                   │ │
│  │  = Berapa banyak data yang boleh hilang?                         │ │
│  │  = Toleransi kehilangan data                                      │ │
│  │                                                                   │ │
│  │  Contoh: RPO = 1 jam → Backup setiap 1 jam                       │ │
│  │          Worst case: kehilangan data 1 jam terakhir              │ │
│  │                                                                   │ │
│  │  ─────────────────────────────────────────────────────────────   │ │
│  │                                                                   │ │
│  │  RTO (Recovery Time Objective)                                    │ │
│  │  = Berapa lama sistem boleh down?                                │ │
│  │  = Target waktu pemulihan                                         │ │
│  │                                                                   │ │
│  │  Contoh: RTO = 4 jam → Sistem harus up dalam 4 jam               │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Timeline Disaster:                                                     │
│                                                                         │
│  ◄─────── RPO ───────►◄──────────── RTO ────────────►                  │
│  |                    |                              |                  │
│  Last Backup       Disaster                      Recovery              │
│  (data aman)       Terjadi                       Selesai               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis-Jenis Backup

### 2.1 Berdasarkan Cakupan

```
JENIS BACKUP BERDASARKAN CAKUPAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FULL BACKUP                                                         │
│  ─────────────────                                                      │
│  • Backup SEMUA data                                                   │
│  • Paling lengkap, paling aman                                         │
│  • Waktu backup: LAMA                                                  │
│  • Storage: BESAR                                                       │
│  • Waktu restore: CEPAT (langsung restore)                             │
│                                                                         │
│  [████████████████████████████████] Full Backup                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. INCREMENTAL BACKUP                                                  │
│  ─────────────────────────                                             │
│  • Backup data yang BERUBAH sejak backup TERAKHIR                      │
│  • Waktu backup: CEPAT                                                 │
│  • Storage: KECIL                                                       │
│  • Waktu restore: LAMA (perlu semua incremental)                       │
│                                                                         │
│  [████████████] Full                                                   │
│          [████] Inc1 (sejak Full)                                      │
│              [██] Inc2 (sejak Inc1)                                    │
│                [█] Inc3 (sejak Inc2)                                   │
│                                                                         │
│  Restore: Full + Inc1 + Inc2 + Inc3                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. DIFFERENTIAL BACKUP                                                 │
│  ────────────────────────                                              │
│  • Backup data yang BERUBAH sejak FULL backup terakhir                 │
│  • Waktu backup: SEDANG (bertambah seiring waktu)                      │
│  • Storage: SEDANG                                                      │
│  • Waktu restore: SEDANG (hanya Full + Diff terbaru)                   │
│                                                                         │
│  [████████████] Full                                                   │
│          [████] Diff1 (sejak Full)                                     │
│          [██████] Diff2 (sejak Full, includes Diff1 data)              │
│          [████████] Diff3 (sejak Full, includes Diff1+2 data)          │
│                                                                         │
│  Restore: Full + Diff terbaru saja                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Berdasarkan Metode

```
JENIS BACKUP BERDASARKAN METODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. LOGICAL BACKUP                                                      │
│  ─────────────────                                                      │
│  • Export data dalam format SQL (CREATE TABLE, INSERT)                 │
│  • Human-readable                                                       │
│  • Portable antar versi/platform                                       │
│  • Tools: mysqldump, pg_dump, expdp                                    │
│                                                                         │
│  Kelebihan:                                                             │
│  ✓ Selektif (bisa backup tabel tertentu)                               │
│  ✓ Bisa edit hasil backup                                              │
│  ✓ Compatible lintas versi                                             │
│                                                                         │
│  Kekurangan:                                                            │
│  ✗ Lebih lambat untuk database besar                                   │
│  ✗ Restore lebih lambat                                                │
│  ✗ Tidak konsisten tanpa locking                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. PHYSICAL BACKUP                                                     │
│  ──────────────────                                                     │
│  • Copy file data mentah (datafiles, redo logs)                        │
│  • Lebih cepat untuk database besar                                    │
│  • Tools: cp, xtrabackup, pg_basebackup                                │
│                                                                         │
│  Kelebihan:                                                             │
│  ✓ Sangat cepat (file copy)                                            │
│  ✓ Restore lebih cepat                                                 │
│  ✓ Konsisten dengan hot backup tools                                   │
│                                                                         │
│  Kekurangan:                                                            │
│  ✗ Tidak portable antar platform/versi                                 │
│  ✗ Perlu space besar                                                   │
│  ✗ Tidak selektif (semua atau tidak sama sekali)                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. SNAPSHOT BACKUP                                                     │
│  ──────────────────                                                     │
│  • Point-in-time copy menggunakan storage-level snapshot               │
│  • Sangat cepat (copy-on-write)                                        │
│  • Memerlukan storage yang support (LVM, ZFS, SAN)                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Hot vs Cold Backup

```sql
-- COLD BACKUP (Offline Backup)
-- Database harus di-shutdown

-- 1. Stop database
sudo systemctl stop mysql

-- 2. Copy data files
cp -r /var/lib/mysql /backup/mysql_cold_$(date +%Y%m%d)

-- 3. Start database
sudo systemctl start mysql

-- Kelebihan: Konsisten 100%
-- Kekurangan: Downtime!


-- HOT BACKUP (Online Backup)
-- Database tetap berjalan

-- MySQL dengan mysqldump (dengan locking singkat)
mysqldump --single-transaction --databases mydb > backup.sql

-- MySQL dengan xtrabackup (tanpa locking)
xtrabackup --backup --target-dir=/backup/xtra_$(date +%Y%m%d)

-- PostgreSQL dengan pg_dump
pg_dump -Fc mydb > backup.dump

-- Kelebihan: Tidak ada downtime
-- Kekurangan: Lebih kompleks, perlu tools khusus
```

---

## 3. Backup MySQL

### 3.1 mysqldump - Logical Backup

```bash
# MYSQLDUMP - Tool backup standar MySQL

# Backup satu database
mysqldump -u root -p mydb > mydb_backup.sql

# Backup dengan compress
mysqldump -u root -p mydb | gzip > mydb_backup.sql.gz

# Backup semua database
mysqldump -u root -p --all-databases > all_databases.sql

# Backup hanya struktur (tanpa data)
mysqldump -u root -p --no-data mydb > mydb_schema.sql

# Backup hanya data (tanpa struktur)
mysqldump -u root -p --no-create-info mydb > mydb_data.sql

# Backup tabel tertentu
mysqldump -u root -p mydb table1 table2 > tables_backup.sql

# Backup dengan konsisten (InnoDB)
mysqldump -u root -p --single-transaction mydb > mydb_consistent.sql

# Backup dengan master info (untuk replication)
mysqldump -u root -p --single-transaction --master-data=2 mydb > mydb_repl.sql

# Opsi penting:
# --single-transaction : Konsisten tanpa lock (InnoDB)
# --quick              : Untuk tabel besar, tidak buffer di memory
# --routines           : Include stored procedures dan functions
# --triggers           : Include triggers (default ON)
# --events             : Include scheduled events
# --add-drop-database  : Tambahkan DROP DATABASE
# --add-drop-table     : Tambahkan DROP TABLE (default ON)
```

### 3.2 mysqldump - Restore

```bash
# RESTORE dari mysqldump

# Restore ke database yang sama
mysql -u root -p mydb < mydb_backup.sql

# Restore dari file compressed
gunzip < mydb_backup.sql.gz | mysql -u root -p mydb

# Restore ke database baru
mysql -u root -p -e "CREATE DATABASE mydb_restore"
mysql -u root -p mydb_restore < mydb_backup.sql

# Restore dengan progress (pv tool)
pv mydb_backup.sql | mysql -u root -p mydb

# Restore tabel tertentu (perlu edit file atau filter)
grep -A999999 "Table structure for table \`users\`" backup.sql | \
grep -B999999 "Table structure for table \`orders\`" | \
head -n -1 | mysql -u root -p mydb
```

### 3.3 Percona XtraBackup - Physical Backup

```bash
# XTRABACKUP - Hot physical backup untuk MySQL/MariaDB

# Install
apt install percona-xtrabackup-80  # MySQL 8.0
apt install percona-xtrabackup-24  # MySQL 5.7

# Full backup
xtrabackup --backup --target-dir=/backup/full

# Prepare backup (untuk restore)
xtrabackup --prepare --target-dir=/backup/full

# Restore
systemctl stop mysql
rm -rf /var/lib/mysql/*
xtrabackup --copy-back --target-dir=/backup/full
chown -R mysql:mysql /var/lib/mysql
systemctl start mysql

# Incremental backup
xtrabackup --backup --target-dir=/backup/inc1 \
    --incremental-basedir=/backup/full

# Prepare incremental
xtrabackup --prepare --apply-log-only --target-dir=/backup/full
xtrabackup --prepare --target-dir=/backup/full \
    --incremental-dir=/backup/inc1

# Compressed backup
xtrabackup --backup --compress --target-dir=/backup/compressed
```

---

## 4. Backup PostgreSQL

### 4.1 pg_dump - Logical Backup

```bash
# PG_DUMP - Tool backup standar PostgreSQL

# Backup database (format plain SQL)
pg_dump mydb > mydb_backup.sql

# Backup dengan format custom (compressed, dapat di-restore selektif)
pg_dump -Fc mydb > mydb_backup.dump

# Backup dengan format directory (parallel backup)
pg_dump -Fd mydb -f /backup/mydb_dir -j 4

# Backup dengan format tar
pg_dump -Ft mydb > mydb_backup.tar

# Backup hanya schema
pg_dump --schema-only mydb > mydb_schema.sql

# Backup hanya data
pg_dump --data-only mydb > mydb_data.sql

# Backup tabel tertentu
pg_dump -t users -t orders mydb > tables_backup.sql

# Backup dengan compression level
pg_dump -Fc -Z9 mydb > mydb_backup.dump

# Backup semua databases
pg_dumpall > all_databases.sql

# Backup hanya roles (users)
pg_dumpall --roles-only > roles.sql
```

### 4.2 pg_dump - Restore

```bash
# RESTORE PostgreSQL

# Restore dari plain SQL
psql mydb < mydb_backup.sql

# Restore dari custom format
pg_restore -d mydb mydb_backup.dump

# Restore ke database baru
createdb mydb_restore
pg_restore -d mydb_restore mydb_backup.dump

# Restore parallel (lebih cepat)
pg_restore -d mydb -j 4 mydb_backup.dump

# Restore tabel tertentu (dari custom format)
pg_restore -d mydb -t users mydb_backup.dump

# Restore hanya data (tanpa schema)
pg_restore -d mydb --data-only mydb_backup.dump

# Restore dengan clean (drop existing objects)
pg_restore -d mydb --clean mydb_backup.dump

# List contents of backup
pg_restore --list mydb_backup.dump
```

### 4.3 pg_basebackup - Physical Backup

```bash
# PG_BASEBACKUP - Physical backup PostgreSQL

# Konfigurasi di postgresql.conf
# wal_level = replica
# max_wal_senders = 3
# archive_mode = on
# archive_command = 'cp %p /archive/%f'

# Basic backup
pg_basebackup -D /backup/base -Fp -Xs -P

# Backup dengan compression
pg_basebackup -D /backup/base -Ft -z -P

# Backup ke remote
pg_basebackup -h db-server -D /backup/base -Fp -Xs -P

# Opsi:
# -D : Target directory
# -Fp : Format plain (file biasa)
# -Ft : Format tar
# -Xs : Stream WAL during backup
# -P : Show progress
# -z : Compress output (tar format)
# --checkpoint=fast : Fast checkpoint untuk mulai backup cepat
```

---

## 5. Point-in-Time Recovery (PITR)

### 5.1 Konsep PITR

```
POINT-IN-TIME RECOVERY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PITR = Kemampuan recovery ke waktu SPESIFIK, bukan hanya ke backup    │
│                                                                         │
│  Timeline:                                                              │
│                                                                         │
│  Full     Transaction                 DELETE      Current               │
│  Backup   Logs (WAL/Binlog)          Salah!      Time                   │
│    │         │  │  │  │  │  │           │          │                    │
│    ▼         ▼  ▼  ▼  ▼  ▼  ▼           ▼          ▼                    │
│  ──●─────────●──●──●──●──●──●───────────●──────────●──                  │
│  00:00     ...  ...  ...           14:30       15:00                    │
│                                                                         │
│  Dengan PITR:                                                           │
│  1. Restore dari Full Backup (00:00)                                   │
│  2. Apply transaction logs sampai 14:29 (sebelum DELETE salah)         │
│  3. Data kembali ke kondisi 14:29                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN PITR:                                                         │
│                                                                         │
│  MySQL: Binary Log (binlog)                                            │
│  PostgreSQL: Write-Ahead Log (WAL)                                     │
│  Oracle: Redo Log + Archive Log                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 PITR di MySQL

```bash
# PITR MYSQL dengan Binary Log

# 1. Aktifkan binary log di my.cnf
# [mysqld]
# log_bin = /var/log/mysql/mysql-bin
# binlog_format = ROW
# expire_logs_days = 7

# 2. Lihat binary logs
SHOW BINARY LOGS;
SHOW MASTER STATUS;

# 3. Lihat isi binary log
mysqlbinlog /var/log/mysql/mysql-bin.000001

# 4. Backup dengan posisi binlog
mysqldump --single-transaction --master-data=2 mydb > backup.sql

# 5. Recovery ke waktu tertentu

# Restore dari backup
mysql mydb < backup.sql

# Apply binlog sampai waktu tertentu
mysqlbinlog --stop-datetime="2024-12-13 14:29:00" \
    /var/log/mysql/mysql-bin.000005 | mysql mydb

# Atau stop sebelum query tertentu
mysqlbinlog --stop-position=12345 \
    /var/log/mysql/mysql-bin.000005 | mysql mydb

# Cari posisi event di binlog
mysqlbinlog --start-datetime="2024-12-13 14:00:00" \
    --stop-datetime="2024-12-13 15:00:00" \
    /var/log/mysql/mysql-bin.000005 | grep -A5 "DELETE"
```

### 5.3 PITR di PostgreSQL

```bash
# PITR POSTGRESQL dengan WAL Archiving

# 1. Konfigurasi postgresql.conf
# wal_level = replica
# archive_mode = on
# archive_command = 'cp %p /archive/%f'

# 2. Full backup
pg_basebackup -D /backup/base -Fp -Xs -P

# 3. Recovery

# Buat recovery.signal (PostgreSQL 12+)
touch /backup/base/recovery.signal

# Edit postgresql.conf untuk recovery
# restore_command = 'cp /archive/%f %p'
# recovery_target_time = '2024-12-13 14:29:00'
# recovery_target_action = 'promote'

# Start PostgreSQL
pg_ctl start -D /backup/base

# PostgreSQL akan:
# - Restore dari base backup
# - Apply WAL files dari archive
# - Stop pada target_time

# Verifikasi
psql -c "SELECT pg_is_in_recovery();"  -- false = recovery selesai
```

---

## 6. Strategi Backup

### 6.1 Aturan 3-2-1

```
STRATEGI BACKUP 3-2-1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    ATURAN 3-2-1                                        │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │    3  =  Minimal 3 SALINAN data                                  │ │
│  │          (1 primary + 2 backup)                                  │ │
│  │                                                                   │ │
│  │    2  =  Simpan di 2 JENIS MEDIA berbeda                         │ │
│  │          (disk + tape, atau local + cloud)                       │ │
│  │                                                                   │ │
│  │    1  =  Minimal 1 salinan di LOKASI BERBEDA                     │ │
│  │          (offsite backup untuk disaster recovery)                │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  CONTOH IMPLEMENTASI:                                                   │
│                                                                         │
│  ┌─────────────────┐                                                   │
│  │   Primary DB    │ ─── Copy 1 (Primary)                              │
│  └────────┬────────┘                                                   │
│           │                                                             │
│           ▼                                                             │
│  ┌─────────────────┐                                                   │
│  │  Local Backup   │ ─── Copy 2 (Local disk/NAS)                       │
│  │  (NAS/SAN)      │                                                   │
│  └────────┬────────┘                                                   │
│           │                                                             │
│           ▼                                                             │
│  ┌─────────────────┐                                                   │
│  │  Cloud Backup   │ ─── Copy 3 (Offsite - S3, GCS, etc)              │
│  │  (AWS S3)       │                                                   │
│  └─────────────────┘                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Jadwal Backup

```
CONTOH JADWAL BACKUP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNTUK DATABASE KECIL-MEDIUM (< 100GB):                                │
│                                                                         │
│  • Full Backup    : Setiap hari, jam 02:00                             │
│  • Keep           : 7 hari terakhir                                    │
│  • Offsite copy   : Setiap hari setelah backup                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNTUK DATABASE BESAR (> 100GB):                                       │
│                                                                         │
│  • Full Backup    : Mingguan (Minggu, jam 02:00)                       │
│  • Incremental    : Harian (Senin-Sabtu, jam 02:00)                    │
│  • Binlog/WAL     : Archive terus-menerus                              │
│  • Keep Full      : 4 minggu terakhir                                  │
│  • Offsite copy   : Setiap Full backup                                 │
│                                                                         │
│  ┌────────┬────────┬────────┬────────┬────────┬────────┬────────┐     │
│  │  Min   │  Sen   │  Sel   │  Rab   │  Kam   │  Jum   │  Sab   │     │
│  ├────────┼────────┼────────┼────────┼────────┼────────┼────────┤     │
│  │  FULL  │  Inc   │  Inc   │  Inc   │  Inc   │  Inc   │  Inc   │     │
│  │   ↓    │   ↓    │   ↓    │   ↓    │   ↓    │   ↓    │   ↓    │     │
│  │ Cloud  │ Local  │ Local  │ Local  │ Local  │ Local  │ Local  │     │
│  └────────┴────────┴────────┴────────┴────────┴────────┴────────┘     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNTUK DATABASE CRITICAL (24/7, Financial):                            │
│                                                                         │
│  • Replication  : Real-time ke standby server                          │
│  • Full Backup  : Harian dari standby                                  │
│  • PITR         : WAL/Binlog archive continuous                        │
│  • RPO Target   : 0 (zero data loss)                                   │
│  • RTO Target   : < 5 menit (automatic failover)                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Script Backup Otomatis

```bash
#!/bin/bash
# backup_mysql.sh - Script backup MySQL otomatis

# Konfigurasi
BACKUP_DIR="/backup/mysql"
MYSQL_USER="backup_user"
MYSQL_PASS="secure_password"
DATABASES="mydb1 mydb2 mydb3"
RETENTION_DAYS=7
DATE=$(date +%Y%m%d_%H%M%S)
LOG_FILE="/var/log/mysql_backup.log"

# Fungsi logging
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> $LOG_FILE
}

# Mulai backup
log "Starting backup..."

# Buat direktori
mkdir -p $BACKUP_DIR

# Backup setiap database
for DB in $DATABASES; do
    BACKUP_FILE="$BACKUP_DIR/${DB}_${DATE}.sql.gz"
    
    log "Backing up $DB..."
    
    mysqldump -u$MYSQL_USER -p$MYSQL_PASS \
        --single-transaction \
        --routines \
        --triggers \
        --events \
        $DB | gzip > $BACKUP_FILE
    
    if [ $? -eq 0 ]; then
        log "SUCCESS: $DB backed up to $BACKUP_FILE"
    else
        log "ERROR: Failed to backup $DB"
    fi
done

# Hapus backup lama
log "Cleaning old backups..."
find $BACKUP_DIR -name "*.sql.gz" -mtime +$RETENTION_DAYS -delete

# Upload ke cloud (contoh: AWS S3)
# aws s3 sync $BACKUP_DIR s3://my-backup-bucket/mysql/

log "Backup completed."

# Crontab entry:
# 0 2 * * * /scripts/backup_mysql.sh
```

---

## 7. Verifikasi Backup

### 7.1 Pentingnya Verifikasi

```
VERIFIKASI BACKUP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "Backup yang tidak diuji = Tidak ada backup"                          │
│                                                                         │
│  KASUS NYATA:                                                           │
│  • Backup berjalan bertahun-tahun                                      │
│  • Saat diperlukan, file corrupt / tidak bisa di-restore              │
│  • Tidak ada yang pernah test restore!                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CHECKLIST VERIFIKASI:                                                 │
│                                                                         │
│  □ File backup tidak corrupt (checksum)                                │
│  □ Backup bisa di-restore ke server test                              │
│  □ Data di restore valid dan lengkap                                   │
│  □ Aplikasi bisa konek ke database restore                            │
│  □ Query sample berjalan dengan benar                                  │
│  □ Dokumentasi restore akurat                                          │
│                                                                         │
│  FREKUENSI TEST:                                                        │
│  • Weekly   : Automated restore test                                   │
│  • Monthly  : Manual verification                                       │
│  • Quarterly: Full disaster recovery drill                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Script Verifikasi

```bash
#!/bin/bash
# verify_backup.sh - Verifikasi backup MySQL

BACKUP_FILE=$1
TEST_DB="backup_test_$(date +%s)"

# Buat database test
mysql -e "CREATE DATABASE $TEST_DB"

# Restore
echo "Restoring to test database..."
gunzip < $BACKUP_FILE | mysql $TEST_DB

if [ $? -ne 0 ]; then
    echo "ERROR: Restore failed!"
    mysql -e "DROP DATABASE IF EXISTS $TEST_DB"
    exit 1
fi

# Verifikasi
echo "Verifying..."

# Cek jumlah tabel
TABLE_COUNT=$(mysql -N -e "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='$TEST_DB'")
echo "Tables found: $TABLE_COUNT"

# Cek jumlah row di tabel utama
ROW_COUNT=$(mysql -N -e "SELECT COUNT(*) FROM $TEST_DB.users" 2>/dev/null)
echo "Rows in users table: $ROW_COUNT"

# Cek integritas (optional: run CHECKSUM)
mysql -e "SELECT TABLE_NAME, CHECKSUM FROM information_schema.tables WHERE table_schema='$TEST_DB'" > /tmp/checksum.txt

# Cleanup
mysql -e "DROP DATABASE $TEST_DB"

echo "Verification complete!"
```

---

## 8. Disaster Recovery Plan

### 8.1 Komponen DR Plan

```
DISASTER RECOVERY PLAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DOKUMENTASI                                                         │
│  ─────────────                                                          │
│  • Inventaris server dan database                                      │
│  • Lokasi backup dan credentials                                       │
│  • Prosedur recovery step-by-step                                      │
│  • Contact list (DBA, vendor, management)                              │
│  • Eskalasi prosedur                                                   │
│                                                                         │
│  2. INFRASTRUCTURE                                                      │
│  ─────────────────                                                     │
│  • Standby server (warm/hot)                                           │
│  • Offsite backup storage                                              │
│  • Network connectivity ke DR site                                     │
│  • Tools untuk recovery                                                │
│                                                                         │
│  3. PROSEDUR                                                            │
│  ────────────                                                          │
│  • Deteksi dan eskalasi                                                │
│  • Decision tree (kapan trigger DR)                                    │
│  • Step-by-step recovery                                               │
│  • Komunikasi ke stakeholder                                           │
│  • Rollback procedure                                                  │
│                                                                         │
│  4. TESTING                                                             │
│  ──────────                                                            │
│  • Jadwal DR drill regular                                             │
│  • Document lessons learned                                            │
│  • Update prosedur berdasarkan hasil test                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Recovery Procedure Template

```
PROSEDUR RECOVERY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP 1: ASSESSMENT (5 menit)                                          │
│  ─────────────────────────────                                         │
│  □ Identifikasi scope masalah                                          │
│  □ Tentukan apakah perlu DR atau perbaikan minor                       │
│  □ Notifikasi tim (DBA, DevOps, Management)                            │
│                                                                         │
│  STEP 2: PREPARATION (10 menit)                                        │
│  ──────────────────────────────                                        │
│  □ Akses ke backup storage                                             │
│  □ Siapkan server restore (atau provision baru)                        │
│  □ Download backup terbaru                                             │
│  □ Verifikasi integritas backup (checksum)                             │
│                                                                         │
│  STEP 3: RESTORE (30-60 menit, tergantung size)                        │
│  ────────────────────────────────────────────────                      │
│  □ Restore dari full backup                                            │
│  □ Apply incremental/binlog jika ada                                   │
│  □ Verifikasi data (row count, sample query)                           │
│  □ Test koneksi aplikasi                                               │
│                                                                         │
│  STEP 4: SWITCHOVER (15 menit)                                         │
│  ─────────────────────────────                                         │
│  □ Update DNS / connection string                                      │
│  □ Restart aplikasi                                                    │
│  □ Verify aplikasi berfungsi                                           │
│  □ Monitor error rate                                                  │
│                                                                         │
│  STEP 5: POST-RECOVERY                                                 │
│  ────────────────────────                                              │
│  □ Komunikasi ke stakeholder                                           │
│  □ Root cause analysis                                                 │
│  □ Document incident                                                   │
│  □ Update prosedur jika diperlukan                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Backup dan Restore
1. Buat backup database menggunakan mysqldump
2. Restore ke database baru
3. Verifikasi data hasil restore

### Latihan 2: PITR
1. Aktifkan binary log di MySQL
2. Buat beberapa transaksi
3. Simulasikan DELETE yang salah
4. Recovery ke waktu sebelum DELETE

### Latihan 3: Strategi Backup
Desain strategi backup untuk:
- E-commerce dengan 50GB database
- 99.9% uptime requirement
- Maksimal kehilangan data 1 jam

---

## 10. Ringkasan

```
RINGKASAN BACKUP DAN RECOVERY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS BACKUP                                                           │
│  • Full        : Semua data, restore cepat                             │
│  • Incremental : Perubahan sejak backup terakhir                       │
│  • Differential: Perubahan sejak full terakhir                         │
│  • Logical     : SQL format (mysqldump, pg_dump)                       │
│  • Physical    : File copy (xtrabackup, pg_basebackup)                 │
│                                                                         │
│  TOOLS                                                                  │
│  MySQL:                                                                 │
│  • mysqldump (logical)                                                 │
│  • xtrabackup (physical, hot backup)                                   │
│  • mysqlbinlog (PITR)                                                  │
│                                                                         │
│  PostgreSQL:                                                            │
│  • pg_dump / pg_dumpall (logical)                                      │
│  • pg_basebackup (physical)                                            │
│  • WAL archiving (PITR)                                                │
│                                                                         │
│  STRATEGI                                                               │
│  • Aturan 3-2-1 (3 salinan, 2 media, 1 offsite)                       │
│  • Regular testing / verification                                      │
│  • Documented procedures                                                │
│  • Disaster recovery drills                                            │
│                                                                         │
│  METRIK                                                                 │
│  • RPO: Berapa banyak data boleh hilang                                │
│  • RTO: Berapa lama boleh down                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. MySQL 8.0 Reference Manual - Backup and Recovery
2. PostgreSQL Documentation - Backup and Restore
3. Percona XtraBackup Documentation
4. The Practice of Cloud System Administration - Limoncelli et al.
5. Database Reliability Engineering - Laine Campbell & Charity Majors
