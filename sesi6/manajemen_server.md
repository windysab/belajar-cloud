# SESI 6: MANAJEMEN SERVER & BACKUP/MONITORING (Private Cloud)

**Penulis:** Hermes AI — untuk Inko, staf PA Amuntai  
**Tanggal:** Juli 2026  
**Target:** Private Cloud berbasis Proxmox VE

---

## 📌 Daftar Isi

1. [Manajemen Proxmox VE](#1-manajemen-proxmox-ve)
2. [Snapshot VM/Container](#2-snapshot-vmcontainer)
3. [Backup & Restore](#3-backup--restore)
4. [Scaling Storage & Resource](#4-scaling-storage--resource)
5. [Monitoring Anomali](#5-monitoring-anomali)
6. [Deteksi Dini Serangan](#6-deteksi-dini-serangan)
7. [Incident Handling](#7-incident-handling)

---

## 1. Manajemen Proxmox VE

Proxmox VE adalah hypervisor yang menggabungkan **KVM** (Virtual Machine) dan **LXC** (Container). Ada dua cara mengelolanya: via GUI (web) dan CLI (terminal).

### 🖥️ GUI Proxmox

Akses via browser: `https://<IP_PROXMOX>:8006`

Dari GUI kamu bisa:
- Lihat **summary** node (CPU, RAM, disk usage)
- **Start/Stop/Reboot** VM atau Container
- Masuk ke **console** VM/Container langsung
- Kelola **storage**, **network**, **firewall**

> **Analogi** 🏢: GUI itu kayak dashboard CCTV satpam — semua monitor keliatan, tinggal klik.

### ⌨️ CLI Proxmox

Semua yang ada di GUI bisa dilakukan dari terminal. Berikut command inti:

#### Management VM (`qm`)

```bash
# Lihat daftar semua VM
qm list

# Start VM ID 100
qm start 100

# Stop VM (graceful)
qm stop 100

# Shutdown VM (ACPI)
qm shutdown 100

# Restart VM
qm reboot 100

# Lihat status resource VM
qm status 100 --verbose

# Masuk ke console VM via VNC
qm vncproxy 100

# Hapus VM (hati-hati!)
qm destroy 100
```

#### Management Container (`pct`)

```bash
# Lihat daftar semua container
pct list

# Start container ID 200
pct start 200

# Stop container
pct stop 200

# Shutdown container
pct shutdown 200

# Masuk shell ke dalam container
pct enter 200

# Lihat status
pct status 200
```

#### Monitoring Resource Real-time

```bash
# Resource semua VM — kayak task manager
top

# Lebih human-friendly
htop

# I/O disk per proses — lihat siapa yang boros
iotop

# Traffic jaringan real-time
nload

# Log system — cek error, warning
journalctl -xe

# Log Proxmox spesifik
journalctl -u pveproxy
journalctl -u pvedaemon

# Cek penggunaan disk
df -h

# Cek penggunaan RAM
free -h

# Load average dan uptime
uptime
```

> **Analogi** 🎮: CLI itu kayak joystick pesawat — lebih cepat, lebih powerfull, tapi harus hafal tombolnya.

---

## 2. Snapshot VM/Container

### Apa Itu Snapshot?

**Snapshot** adalah "foto" kondisi server di suatu waktu — menyimpan state disk, memory, dan konfigurasi. Kalau terjadi kesalahan setelah update/konfigurasi, kamu bisa **rollback** kembali ke kondisi snapshot.

> **Analogi** 📸: Seperti foto momen sebelum renovasi rumah — kalau hasil renovasi jelek, tinggal lihat foto dan kembalikan ke kondisi awal.

### Cara Buat Snapshot

#### Lewat GUI
1. Klik VM/Container → **Snapshot**
2. Tombol **Take Snapshot**
3. Beri nama (misal: `sebelum-update-nginx`)
4. Centang **Include RAM** (biar state memory ikut tersimpan)

#### Lewat CLI

```bash
# Buat snapshot VM 100 — simpan state
qm snapshot 100 snap-sebelum-update

# Buat snapshot tanpa RAM (lebih cepat, lebih kecil)
qm snapshot 100 snap-sebelum-update --vmstate 0

# Buat snapshot Container 200
pct snapshot 200 snap-sebelum-update
```

### Rollback Snapshot

```bash
# Rollback VM 100 ke snapshot tertentu
qm rollback 100 snap-sebelum-update

# Rollback Container 200
pct rollback 200 snap-sebelum-update
```

> ⚠️ **Peringatan:** Rollback akan **menghapus semua perubahan** setelah snapshot dibuat. Pastikan data terbaru sudah di-backup.

### Hapus Snapshot

```bash
qm delsnapshot 100 snap-sebelum-update
pct delsnapshot 200 snap-sebelum-update
```

### Tips Snapshot

| Situasi | Snapshot Name | Keterangan |
|---|---|---|
| Sebelum update paket | `pre-update-YYYYMMDD` | Aman kalau update rusak sesuatu |
| Sebelum ganti config | `pre-config-change` | Gampang rollback |
| Sebelum instal service baru | `pre-install-[service]` | Cepat bersih kalau ngaco |

---

## 3. Backup & Restore

### Kenapa Backup Penting?

Backup = **asuransi data**. Server bisa kena:
- ❌ Hack
- ❌ Human error (hapus file penting)
- ❌ Hardware failure (HDD mati)
- ❌ Korupsi database

> **Analogi** 🛡️: Backup itu kayak asuransi rumah — kamu bayar (waktu/storage) sekarang, biar gak menyesal kalau terjadi apa-apa. Banyak yang baru sadar pentingnya setelah kejadian.

### Jenis Backup: Full vs Differential vs Incremental

| Fitur | 🔴 Full Backup | 🟡 Differential Backup | 🟢 Incremental Backup |
|---|---|---|---|
| **Data yang di-backup** | Semua data dari awal | Data yang berubah sejak **full terakhir** | Data yang berubah sejak **backup terakhir** (apa pun jenisnya) |
| **Ukuran file** | Paling besar | Sedang | Paling kecil |
| **Waktu backup** | Paling lama | Sedang | Paling cepat |
| **Waktu restore** | Paling cepat (1 file) | Butuh full + differential terakhir | Butuh full + semua incremental berurutan |
| **Frekuensi** | 1x seminggu | 2-3x seminggu | Setiap hari |
| **Resiko** | Boros storage | Sedang | Tinggi — kalau satu file incremental rusak, restore gagal |
| **Kapan dipakai** | Mingguan / Bulanan | Harian dengan variasi | Harian / Jam-jaman |

### Cara Backup di Proxmox

#### Lewat GUI
1. Pilih VM/Container → **Backup**
2. Atur **Storage** tujuan
3. Pilih **Mode**: snapshot (recommended) / suspend / stop
4. Klik **Backup Now**

#### Lewat CLI

```bash
# Backup VM 100 ke storage backup (vzdump)
vzdump 100 --storage backup-storage --compress zstd --mode snapshot

# Backup semua VM
vzdump --all --storage backup-storage --compress zstd --mode snapshot

# Backup dengan nama custom
vzdump 100 --storage backup-storage --compress zstd --mode snapshot --dumpdir /var/lib/vz/dump/
```

### Cara Restore

```bash
# Restore VM dari file backup
qmrestore /var/lib/vz/dump/vzdump-qemu-100-2026_07_09-10_00_00.vma.zst 100 --storage local

# Restore Container
pct restore 200 /var/lib/vz/dump/vzdump-lxc-200-2026_07_09-10_00_00.tar.zst --storage local

# Restore ke VM ID baru (biar gak tabrakan)
qmrestore /var/lib/vz/dump/vzdump-qemu-100-2026_07_09-10_00_00.vma.zst 999 --storage local
```

### Otomatis Backup dengan Schedule (Cron)

Proxmox punya **built-in scheduler** di Datacenter → Backup, tapi kamu juga bisa pakai cron:

```bash
# Edit crontab
crontab -e

# Backup VM 100 setiap hari jam 2 pagi
0 2 * * * /usr/sbin/vzdump 100 --storage backup-storage --compress zstd --mode snapshot --quiet

# Backup semua VM setiap Minggu jam 3 pagi
0 3 * * 0 /usr/sbin/vzdump --all --storage backup-storage --compress zstd --mode snapshot --quiet
```

> 💡 **Tips:** Schedule backup di **jam sepi** (misal jam 2-4 pagi) biar gak ganggu performa server yang lagi dipakai.

---

## 4. Scaling Storage & Resource

Salah satu keunggulan private cloud: **bisa tambah resource tanpa restart server**. Ini disebut **hot-plug** / hot-add.

### 🔧 Tambah RAM (Hot-Plug)

> **Syarat:** VM harus pakem **q35** dan OS support hotplug (Linux modern, Windows Server 2012+).

```bash
# Tambah RAM ke VM 100 — tambah 2GB (total jadi 4GB)
qm set 100 --memory 4096

# Tambah RAM tanpa restart langsung efektif
# Kalau mau hotplug beneran (OS detect tanpa reboot), pastikan:
qm set 100 --hotplug disk,network,memory,cpu
```

### 🔧 Tambah CPU (Hot-Plug)

```bash
# Tambah CPU — set 4 core
qm set 100 --cores 4

# Tambah CPU socket
qm set 100 --sockets 2
```

### 🔧 Tambah Disk (Online)

```bash
# Tambah disk baru ke VM 100 — bus virtio, size 20G
qm set 100 --virtio1 local-zfs:20

# Resize disk yang sudah ada
qm resize 100 virtio0 +10G
```

> **Analogi** 🧱: Scaling itu kayak nambah lantai rumah — kamu bisa nambah kamar (RAM), nambah tukang (CPU), atau nambah gudang (disk) tanpa harus bongkar rumah.

### Verifikasi Perubahan

```bash
# Cek config VM setelah scaling
qm config 100

# Dari dalam VM — cek apakah OS detect
# Masuk dulu ke VM
qm terminal 100
# Lalu di dalam VM:
free -h            # cek RAM
nproc              # cek CPU
lsblk              # cek disk
```

> ⚠️ **Catatan:** Untuk Container (LXC), scaling lebih fleksibel — RAM, CPU, dan disk bisa diubah kapan saja tanpa syarat hotplug.

---

## 5. Monitoring Anomali

Server sehat bukan cuma yang "nyala", tapi yang performanya stabil. Berikut cara deteksi anomali umum:

### 📊 CPU Spike — Tiba-tiba High Load

```bash
# Langsung lihat proses apa yang makan CPU
htop

# Urutkan dengan F6, pilih PERCENT_CPU

# Log proses historis
journalctl -u <service-name> | grep -i "error\|oom\|killed"

# Cek load average
uptime
# Contoh output: load average: 0.50, 1.20, 2.50
# 1 menit > 5 menit = lagi spike sekarang
# 5 menit > 15 menit = spike udah lama
```

**Penyebab umum:**
- Crypto miner (hack)
- Loop error di aplikasi
- Update/service berjalan di jam sibuk
- Serangan DDoS

### 💾 Disk Penuh — No Space Left

```bash
# Cek penggunaan disk
df -h

# Cari direktori paling besar
du -sh /var/log/*
du -sh /var/lib/*

# Cek file besar di root
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null

# Bersihin log lama
journalctl --vacuum-time=7d        # simpan log 7 hari terakhir
rm -rf /var/log/*.gz               # hapus log terkompresi lama
```

**Penyebab umum:**
- Log aplikasi gak dirotate
- Backup gagal tapi file nyangkut
- Upload file besar oleh user
- Temporary file menumpuk

### 🧠 Memory Leak — RAM Terus Naik

```bash
# Cek penggunaan RAM
free -h

# Detail per proses
ps aux --sort=-%mem | head -10

# Cek swap usage — kalau swap kepake banyak, berarti RAM kurang
swapon --show

# Lihat trend memory dari waktu ke waktu
# Cek di GUI Proxmox → node → graph → Memory usage
```

**Ciri-ciri memory leak:**
- RAM terus naik meskipun traffic konstan
- Setelah restart service, RAM balik normal
- Server mulai lambat, swap mulai kepake

### 🔧 Tools Monitoring Lengkap

```bash
# Install tools (kalau belum ada)
apt install htop iotop nload net-tools -y

# htop — proses dan resource (lebih bagus dari top)
htop

# iotop — lihat I/O disk per proses (butuh root)
iotop -o       # hanya proses yang aktif I/O

# nload — traffic jaringan real-time
nload

# nethogs — lihat bandwidth per proses (bukan per interface)
nethogs

# journalctl — log semua service
journalctl -f                    # follow (real-time)
journalctl -p err                # cuma error
journalctl --since "1 hour ago"  # 1 jam terakhir
journalctl -u nginx              # log service tertentu

# dstat — ringkasan CPU, disk, network, swap dalam satu layar
dstat -c -d -n -m 5
```

---

## 6. Deteksi Dini Serangan

> **Analogi** 🚨: Deteksi dini itu kayak satpam shift malam — bukan menunggu sampai maling masuk, tapi lihat gelagat mencurigakan dari CCTV dan alarm.

### 👀 Failed Login — Brute Force

```bash
# Cek failed login SSH
journalctl -u ssh | grep "Failed password" | tail -20

# Hitung jumlah percobaan gagal
journalctl -u ssh | grep "Failed password" | wc -l

# Lihat IP mana yang paling banyak nyoba
journalctl -u ssh | grep "Failed password" | grep -oP 'from \K[0-9.]+' | sort | uniq -c | sort -rn

# Cek login sukses dari IP asing
journalctl -u ssh | grep "Accepted password" | tail -20

# Cek last login user
last -10
```

### 🌐 Unusual Traffic — Jaringan Janggal

```bash
# Lihat koneksi aktif
netstat -tunap

# Atau pakai ss (lebih modern)
ss -tunap

# Lihat koneksi ke IP asing
ss -tunap | grep -v "192.168\|10\.\|172\.1[6-9]\|172\.2[0-9]\|172\.3[0-1]"

# Cek listening port — port apa aja yang terbuka
ss -tuln

# Monitoring bandwidth real-time
nload

# Cek koneksi per IP (jumlah koneksi)
ss -tun | grep ESTAB | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn
```

**Tanda-tanda mencurigakan:**
| Indikator | Kemungkinan |
|---|---|
| Banyak koneksi dari 1 IP asing | Serangan / scraping |
| Port asing tiba-tiba terbuka | Backdoor |
| Traffic tinggi di jam 3 pagi | Exfiltrasi data / miner |
| Failed login dari 50+ IP berbeda | Distributed brute force |
| Proses bernama aneh (kworker, [kthread] palsu) | Rootkit |

### 🛡️ Automasi Proteksi

```bash
# Install fail2ban — auto-blok IP setelah gagal login berkali-kali
apt install fail2ban -y

# Cek status fail2ban
fail2ban-client status
fail2ban-client status sshd

# Whitelist IP lokal biar gak kena blok
# Edit /etc/fail2ban/jail.local
# [sshd]
# ignoreip = 192.168.1.0/24 10.0.0.0/8
```

---

## 7. Incident Handling

Ketika semua pencegahan gagal dan server kena hack, ini langkah-langkah yang harus dilakukan — **jangan panik, ikuti prosedur**.

> **Analogi** 🚒: Incident handling itu kayak pemadam kebakaran — pertama matiin sumber api, baru selamatkan barang berharga, lalu investigasi penyebabnya.

### 📋 Langkah-Langkah Saat Server Kena Hack

#### 🥇 LANGKAH 1: ISOLASI (🔥 Prioritas #1)

Putuskan server dari jaringan **secepat mungkin** untuk menghentikan:
- Exfiltrasi data
- Penyebaran malware ke server lain
- Akses attacker

```bash
# Cara paling cepat — matikan interface
ifdown vmbr0

# Atau lewat firewall Proxmox
# Masuk GUI → Node → Firewall → Enable

# Atau shutdown VM langsung
qm stop <VM_ID>
```

#### 🥈 LANGKAH 2: BACKUP BUKTI (🔒 Forensik)

Sebelum melakukan apapun, **simpan bukti**:

```bash
# Dump log sebelum dibersihkan
journalctl -u ssh --since "24 hours ago" > /tmp/forensik-ssh.log
last -100 > /tmp/forensik-last.log
ps aux > /tmp/forensik-proses.txt
netstat -tunap > /tmp/forensik-netstat.txt

# Copy file penting
cp /var/log/auth.log /tmp/forensik-auth.log
cp /var/log/syslog /tmp/forensik-syslog.txt

# Snapshot kondisi server untuk analisis
qm snapshot <VM_ID> forensik-$(date +%Y%m%d-%H%M)
```

#### 🥉 LANGKAH 3: IDENTIFIKASI (🔍 Cari Celah)

```bash
# 1. Cek proses mencurigakan
ps aux --sort=-%cpu | head -20
ps aux --sort=-%mem | head -20

# 2. Cek cron job mencurigakan
crontab -l
cat /etc/crontab
ls -la /etc/cron.*

# 3. Cek user asing
cat /etc/passwd | grep -E "/home|/bin/bash"
cat /etc/sudoers
getent group sudo

# 4. Cek file aneh di /tmp
ls -la /tmp
ls -la /dev/shm

# 5. Cek SSH key asing
cat ~/.ssh/authorized_keys
ls -la /home/*/.ssh/authorized_keys

# 6. Cek file yang dimodifikasi 24 jam terakhir
find / -mtime -1 -type f -not -path "/proc/*" -not -path "/sys/*" 2>/dev/null
```

#### LANGKAH 4: PEMBERSIHAN (🧹 Remediasi)

```bash
# Hapus user mencurigakan
userdel -r <nama_user_mencurigakan>

# Hapus cron jahat
crontab -r        # hapus semua cron user
# Atau edit manual: crontab -e

# Hapus SSH key jahat
# Edit manual: nano ~/.ssh/authorized_keys

# Hapus proses mencurigakan
kill -9 <PID>
pkill -f <nama_proses>

# Hapus file mencurigakan
rm -rf /path/mencurigakan
```

#### LANGKAH 5: RESTORE (♻️ Kembalikan ke Keadaan Aman)

**Opsi A — Restore dari Backup (Paling Aman)**

```bash
# Hapus VM yang terinfeksi
qm destroy <VM_ID>

# Restore dari backup sebelum kejadian
qmrestore /var/lib/vz/dump/vzdump-qemu-<ID>-<TANGGAL_SEBELUM_HACK>.vma.zst <VM_ID> --storage local
```

**Opsi B — Rollback Snapshot**

```bash
# Kalau ada snapshot sebelum kejadian
qm rollback <VM_ID> snap-sebelum-hack
```

#### LANGKAH 6: TAMBAH PENGAMANAN (🔐 Preventif)

Setelah server kembali normal, lakukan ini agar tidak kejadian lagi:

```bash
# 1. Ganti semua password
passwd          # ganti password root
# Ganti password semua user service

# 2. Update semua paket
apt update && apt upgrade -y

# 3. Aktifkan firewall
apt install ufw -y
ufw default deny incoming
ufw default allow outgoing
ufw allow ssh
ufw allow http
ufw allow https
ufw enable

# 4. Ganti port SSH (biar gak kena brute force default)
# Edit /etc/ssh/sshd_config → Port 2222 (ganti)
systemctl restart ssh

# 5. Pasang fail2ban
apt install fail2ban -y

# 6. Audit user dan service
# Hapus user yang gak dipake
# Matikan service yang gak perlu

# 7. Backup rutin — jadwalkan!
# Pastikan backup berjalan otomatis tiap hari
```

### ✅ Checklist Post-Incident

| No | Tugas | Status |
|---|---|---|
| 1 | Isolasi server dari jaringan | ☐ |
| 2 | Backup bukti (log, snapshot) | ☐ |
| 3 | Identifikasi celah masuk | ☐ |
| 4 | Hapus malware/user jahat | ☐ |
| 5 | Restore dari backup / rollback | ☐ |
| 6 | Ganti semua password & key | ☐ |
| 7 | Update OS & semua paket | ☐ |
| 8 | Aktifkan firewall & fail2ban | ☐ |
| 9 | Backup sekarang — jangan tunda | ☐ |
| 10 | Laporkan ke atasan / tim IT | ☐ |

---

## 🧠 Ringkasan Mental Model

| Konsep | Analogi | Ingat Saat... |
|---|---|---|
| **Snapshot** | Foto sebelum renovasi | Akan ganti config penting |
| **Backup** | Asuransi | Ada data berharga |
| **Monitoring** | CCTV satpam | Server terasa lambat |
| **Scaling** | Nambah lantai rumah | User mulai banyak |
| **Fail2ban** | Satpam shift malam | Server di internet publik |
| **Incident Response** | Pemadam kebakaran | Server kena hack |

---

## 📚 Command Cheatsheet Cepat

```bash
# === MANAJEMEN ===
qm list                           # daftar VM
pct list                          # daftar container
qm start|stop|shutdown <ID>       # kontrol VM
pct start|stop|shutdown <ID>      # kontrol container

# === SNAPSHOT ===
qm snapshot <ID> <nama>           # buat snapshot
qm rollback <ID> <nama>           # rollback
qm delsnapshot <ID> <nama>        # hapus snapshot

# === BACKUP ===
vzdump <ID> --storage <nama>      # backup VM
qmrestore <file> <ID>             # restore VM

# === SCALING ===
qm set <ID> --memory <MB>         # tambah RAM
qm set <ID> --cores <N>           # tambah CPU
qm resize <ID> <disk> <size>      # resize disk

# === MONITORING ===
htop                              # proses & CPU
iotop -o                          # I/O disk
nload                             # traffic network
journalctl -xe                    # semua log
df -h                             # disk usage
free -h                           # RAM usage
```

---

> *"Server yang baik bukan yang tidak pernah bermasalah — tapi yang siap menghadapi masalah."*
>
> — Hermes AI, untuk PA Amuntai
