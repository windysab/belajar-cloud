# SESI 4: JARINGAN DATA CENTER & VPN (On-Premise/Private Cloud)

> **Penulis:** Hermes AI — untuk Inko, Staf PA Amuntai
> **Level:** Beginner–Intermediate
> **Gaya:** Santai, analogi, langsung praktek

---

## 📌 Daftar Isi

1. [Apa Itu VPN? — Analogi Pipa Pribadi](#1-apa-itu-vpn--analogi-pipa-pribadi)
2. [Jenis-Jenis VPN: Tunnel, Site-to-Site, Remote Access](#2-jenis-jenis-vpn-tunnel-site-to-site-remote-access)
3. [Desain & Manajemen Jaringan Data Center](#3-desain--manajemen-jaringan-data-center)
4. [Praktek: Setting VPN Client di MikroTik (L2TP/PPTP)](#4-praktek-setting-vpn-client-di-mikrotik-l2tppptp)
5. [Praktek: Dial VPN untuk Mendapat IP Publik](#5-praktek-dial-vpn-untuk-mendapat-ip-publik)
6. [Praktek: Port Forwarding (NAT) di MikroTik](#6-praktek-port-forwarding-nat-di-mikrotik)
7. [Praktek: Firewall Rules — Allow/Block IP, Port, Protokol](#7-praktek-firewall-rules--allowblock-ip-port-protokol)
8. [Praktek: Monitoring Jaringan di MikroTik](#8-praktek-monitoring-jaringan-di-mikrotik)
9. [Cheatsheet Perintah MikroTik](#9-cheatsheet-perintah-mikrotik)

---

## 1. Apa Itu VPN? — Analogi Pipa Pribadi

Bayangkan **internet itu seperti jalan raya umum**. Setiap orang bisa lewat, setiap paket data bisa "dilihat" oleh siapapun yang ada di jalur yang sama. Kalau kamu kirim surat (data) lewat pos biasa, banyak orang bisa ngintip isinya.

**VPN (Virtual Private Network)** itu seperti **pipa pribadi** yang kamu pasang di dalam jalan raya umum itu.

```
INTERNET RAYA (public)
╔═══════════════════════════════════════════╗
║  🚗  🚌  🚚  🚐  🚙                      ║
║    ┌──────────────────────────────┐       ║
║    │  🔐 PIPA VPN (terenkripsi)   │       ║
║    │  KANTOR ────┬──── VPS/Cloud │       ║
║    └─────────────┴────────────────┘       ║
╚═══════════════════════════════════════════╝
```

**Kenapa pakai VPN?**
- **Privasi** — data kamu dienkripsi, tidak bisa dibaca orang lain
- **IP Publik** — kamu bisa "meminjam" IP publik dari VPS/server lain
- **Akses Jarak Jauh** — kamu bisa masuk ke jaringan kantor dari rumah
- **Melewati Blokir** — koneksi kamu lewat server luar, jadi seolah-olah kamu di luar negeri

---

## 2. Jenis-Jenis VPN: Tunnel, Site-to-Site, Remote Access

### 🔸 VPN Tunnel (Point-to-Point)

Koneksi langsung antara **2 titik**. Seperti selang air yang nyambung dari kran ke ember.

```
[Kantor A] ==========tunnel terenkripsi========== [Kantor B]
```

**Contoh:** L2TP, PPTP, OpenVPN, WireGuard.

### 🔸 VPN Site-to-Site

Menghubungkan **seluruh jaringan** di dua lokasi berbeda. Seperti membuat **jembatan** antara dua pulau — semua kendaraan (data) bisa lewat.

```
Jaringan 192.168.1.0/24                    Jaringan 10.0.0.0/24
┌─────────────┐         VPN Tunnel         ┌─────────────┐
│  PC-A        │───────╔══════╗───────────│  Server-X    │
│  Printer     │       ║ VPN ║            │  Database    │
│  CCTV        │───────╚══════╝───────────│  CCTV        │
└─────────────┘                           └─────────────┘
```

**Contoh:** Site-to-Site IPsec, EoIP MikroTik.

### 🔸 VPN Remote Access

Seorang user dari rumah/kafe **menyambung ke jaringan kantor**. Seperti kamu punya kunci VIP untuk masuk lewat pintu belakang.

```
[Laptop di Rumah] ───internet─── [VPN Server di Kantor]
                                  │
                                  ├── Server 1 (192.168.1.10)
                                  ├── Server 2 (192.168.1.20)
                                  └── Printer (192.168.1.30)
```

**Contoh:** L2TP/IPsec client, OpenVPN client, PPTP client.

---

## 3. Desain & Manajemen Jaringan Data Center

### 3.1 Topologi Sederhana Data Center

```
                    ┌──────────────┐
                    │   INTERNET   │
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │   MIKROTIK   │  ← Router/Firewall utama
                    │  (Gateway)   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────┴─────┐ ┌───┴────┐ ┌─────┴─────┐
       │  Switch    │ │ Switch │ │  Switch    │
       │  Core      │ │ Distrib│ │  Access    │
       └──────┬─────┘ └────────┘ └─────┬──────┘
              │                        │
    ┌─────────┼──────────┐    ┌────────┼────────┐
    │         │          │    │        │        │
  Server1  Server2   Server3  PC-1   PC-2    PC-3
```

### 3.2 Konsep Penting

| Istilah | Analogi | Penjelasan |
|---------|---------|------------|
| **Gateway** | Pintu gerbang kompleks | Perangkat yang menghubungkan jaringan lokal ke internet |
| **NAT** | Tukar alamat rumah | Menerjemahkan IP lokal (192.168.x.x) ke IP publik |
| **Subnet** | RT/RW di perumahan | Pembagian jaringan: /24 = 254 perangkat, /16 = 65.534 |
| **VLAN** | Apartemen dalam satu gedung | Memisahkan jaringan secara logis di switch yang sama |
| **DHCP** | Petugas bagi alamat rumah | Otomatis memberi IP ke perangkat yang connect |
| **DNS** | Buku telepon | Menerjemahkan nama domain (google.com) ke IP |

### 3.3 Tips Manajemen Jaringan

1. **Buat diagram jaringan** — gambar dulu sebelum pasang kabel
2. **Gunakan IP statis untuk server** — biar alamatnya tidak berubah
3. **Pisahkan jaringan** — traffic CCTV jangan campur dengan traffic server
4. **Backup konfigurasi** — selalu backup config MikroTik secara berkala
5. **Buat user dengan hak akses terbatas** — jangan semua orang jadi admin

---

## 4. Praktek: Setting VPN Client di MikroTik (L2TP/PPTP)

### 4.1 Persiapan: Cek Interface & IP

Masuk ke MikroTik via WinBox atau SSH:

```
ssh admin@192.168.1.1
```

Cek interface yang aktif:

```
/interface print
```

Hasilnya akan kelihatan seperti ini:

```
 # NAME                         TYPE       ACTIVE
 0 ether1                       ether      yes    ← ini yang ke internet/WAN
 1 ether2                       ether      yes    ← ini yang ke LAN
 2 bridge-local                 bridge     yes
```

### 4.2 Setting L2TP Client (Ke VPS Luar)

Misal kita punya VPS dengan:
- **IP Publik VPS:** 103.xxx.xxx.xxx
- **Username:** vpnuser
- **Password:** rahasia123
- **Pre-shared Key:** kunci123

**Langkah 1: Tambah interface L2TP client**

```
/interface l2tp-client
add name=l2tp-vps \
    connect-to=103.xxx.xxx.xxx \
    user=vpnuser \
    password=rahasia123 \
    ipsec-secret=kunci123 \
    disabled=no
```

**Langkah 2: Cek status koneksi**

```
/interface l2tp-client print
/interface print
```

Kalau kolom `ACTIVE` = `yes`, berarti sudah nyambung. Kalau tidak, cek log:

```
/log print where topics~"l2tp"
```

### 4.3 Setting PPTP Client (Alternatif — Lebih Sederhana)

> ⚠️ **Catatan:** PPTP sudah tidak aman untuk dipakai di produksi. Tapi untuk belajar/testing, masih oke.

```
/interface pptp-client
add name=pptp-vps \
    connect-to=103.xxx.xxx.xxx \
    user=vpnuser \
    password=rahasia123 \
    disabled=no
```

### 4.4 Beri IP ke Interface VPN

Setelah VPN nyambung, kasih IP:

```
/ip address
add address=10.0.0.2/24 interface=l2tp-vps
```

Cek:

```
/ip address print
/ping 10.0.0.1    ← ping gateway VPS untuk test koneksi
```

---

## 5. Praktek: Dial VPN untuk Mendapat IP Publik

Setelah VPN nyambung, kamu bisa **menggunakan IP publik dari VPS** untuk keluar ke internet. Ini berguna kalau:
- Kamu butuh IP publik untuk akses dari luar
- Kamu ingin IP yang tidak diblokir provider tertentu
- Kamu ingin semua traffic server keluar lewat VPS

### 5.1 Set Default Route via VPN

```
/ip route
add dst-address=0.0.0.0/0 gateway=l2tp-vps distance=1 check-gateway=ping
```

> **Penjelasan:** Semua traffic (0.0.0.0/0 = semua alamat) akan dikirim lewat interface `l2tp-vps`.

### 5.2 Route Tertentu Saja Lewat VPN (Policy Routing)

Kalau kamu hanya ingin traffic tertentu lewat VPN (misal: hanya ke Google dan YouTube):

```
/ip route
add dst-address=8.8.8.8/32 gateway=l2tp-vps
add dst-address=142.250.0.0/16 gateway=l2tp-vps
```

Cek apakah route berfungsi:

```
/tool traceroute 8.8.8.8
```

### 5.3 NAT Lewat VPN (Masquerade)

Supaya device di LAN bisa internet lewat VPN, aktifkan NAT:

```
/ip firewall nat
add chain=srcnat src-address=192.168.1.0/24 \
    out-interface=l2tp-vps action=masquerade
```

---

## 6. Praktek: Port Forwarding (NAT) di MikroTik

### 6.1 Apa Itu Port Forwarding?

**Analogi:** Kamu punya apartemen (jaringan lokal) dengan banyak kamar (server). Port forwarding seperti memberi tahu satpam (router): "Kalau ada tamu di pintu utama yang mencari pintu nomor 80 (HTTP), arahkan ke kamar 192.168.1.10."

```
INTERNET                              MIKROTIK                      SERVER WEB
┌─────┐   request ke IP publik:80     ┌──────┐   forward ke          ┌──────┐
│ User │ ───────────────────────────▶ │NAT   │──────────────────────▶│:80   │
│      │                              │Rules │                       │      │
└─────┘                               └──────┘                       └──────┘
```

### 6.2 Port Forwarding untuk Web Server (Port 80 & 443)

Misal:
- **Server web lokal:** 192.168.1.10
- **Port yang dibuka:** 80 (HTTP) dan 443 (HTTPS)

```
/ip firewall nat
add chain=dstnat \
    dst-address=IP_PUBLIK_ANDA \
    protocol=tcp \
    dst-port=80 \
    action=dst-nat \
    to-addresses=192.168.1.10 \
    to-ports=80 \
    comment="Forward HTTP ke Web Server"

add chain=dstnat \
    dst-address=IP_PUBLIK_ANDA \
    protocol=tcp \
    dst-port=443 \
    action=dst-nat \
    to-addresses=192.168.1.10 \
    to-ports=443 \
    comment="Forward HTTPS ke Web Server"
```

### 6.3 Port Forwarding untuk SSH (Port 22 → Port Tersembunyi 2222)

Biar lebih aman, SSH di server internal pakai port 2222:

```
/ip firewall nat
add chain=dstnat \
    dst-address=IP_PUBLIK_ANDA \
    protocol=tcp \
    dst-port=2222 \
    action=dst-nat \
    to-addresses=192.168.1.10 \
    to-ports=22 \
    comment="Forward SSH (port 2222 luar → port 22 dalam)"
```

### 6.4 Forward Semua Port (DMZ)

> ⚠️ **Hati-hati!** Ini memforward SEMUA port ke satu server. Hanya untuk situasi khusus.

```
/ip firewall nat
add chain=dstnat \
    dst-address=IP_PUBLIK_ANDA \
    action=dst-nat \
    to-addresses=192.168.1.10 \
    comment="DMZ — semua port ke server 10"
```

### 6.5 Cek NAT Rules

```
/ip firewall nat print
```

---

## 7. Praktek: Firewall Rules — Allow/Block IP, Port, Protokol

### 7.1 Filosofi Firewall: Allow List vs Block List

**Allow List (Whitelist):** Blokir semua, buka hanya yang diperlukan ✅ **REKOMENDASI**
**Block List (Blacklist):** Buka semua, blokir yang nakal ❌ Kurang aman

**Analogi:**
- **Allow List** = Club malam dengan daftar tamu undangan. Hanya yang namanya ada di daftar yang boleh masuk.
- **Block List** = Pintu terbuka lebar, satpam hanya menghalau orang yang sudah dikenal nakal.

### 7.2 Struktur Firewall MikroTik

Firewall di MikroTik punya 3 "rantai" (chain) utama:

| Chain | Arah | Analogi |
|-------|------|---------|
| **input** | Traffic yang menuju router itu sendiri | Paket untuk satpam |
| **output** | Traffic yang keluar dari router | Paket dari satpam |
| **forward** | Traffic yang lewat router (bukan untuk router) | Paket yang numpang lewat |

### 7.3 Rule Dasar: Allow Management dari IP Tertentu

Biar yang bisa akses MikroTik cuma dari IP kantor:

```
/ip firewall filter
add chain=input \
    src-address=192.168.1.0/24 \
    protocol=tcp \
    dst-port=22,8291 \
    action=accept \
    comment="Allow SSH & WinBox dari LAN"

add chain=input \
    protocol=tcp \
    dst-port=22,8291 \
    action=drop \
    comment="Drop SSH & WinBox dari luar"
```

> **Catatan:** Port 8291 adalah port WinBox.

### 7.4 Allow Akses Internet untuk LAN

```
/ip firewall filter
add chain=forward \
    src-address=192.168.1.0/24 \
    out-interface=ether1 \
    action=accept \
    comment="Allow LAN ke Internet"

add chain=forward \
    action=drop \
    comment="Drop semua forward lain"
```

### 7.5 Blokir IP Tertentu (Misal: China/Rusia)

Kalau ada IP mencurigakan yang terus mencoba hack:

```
/ip firewall filter
add chain=input \
    src-address=103.235.46.0/24 \
    action=drop \
    comment="Blokir IP mencurigakan"

add chain=forward \
    src-address=103.235.46.0/24 \
    action=drop \
    comment="Blokir IP mencurigakan lewat forward"
```

### 7.6 Blokir Port Tertentu (Misal: Port P2P/Torrent)

```
/ip firewall filter
add chain=forward \
    protocol=tcp \
    dst-port=6881-6889 \
    action=drop \
    comment="Blokir port BitTorrent"

add chain=forward \
    protocol=udp \
    dst-port=6881-6889 \
    action=drop \
    comment="Blokir port BitTorrent UDP"
```

### 7.7 Proteksi Dasar: Anti-Spoofing & Connection Tracking

```
# Proteksi: drop paket dengan src-address lokal dari luar
/ip firewall filter
add chain=input \
    in-interface=ether1 \
    src-address=192.168.1.0/24 \
    action=drop \
    comment="Anti-spoofing: IP lokal dari internet"

# Izinkan koneksi yang sudah established (balasan)
add chain=input \
    connection-state=established,related \
    action=accept \
    comment="Allow established connections"

add chain=forward \
    connection-state=established,related \
    action=accept \
    comment="Allow established forward"
```

### 7.8 Prioritaskan Rule

Urutan rule di MikroTik penting! Rule pertama yang cocok akan dijalankan.

Gunakan nomor untuk mengatur prioritas:

```
/ip firewall filter move [find comment="Allow established connections"] 0
/ip firewall filter move [find comment="Anti-spoofing"] 1
/ip firewall filter move [find comment="Allow SSH & WinBox dari LAN"] 2
/ip firewall filter move [find comment="Drop SSH & WinBox dari luar"] 3
```

### 7.9 Matikan / Hidupkan Firewall Rule Sementara

```
# Matikan rule nomor 5
/ip firewall filter disable 5

# Hidupkan lagi
/ip firewall filter enable 5
```

---

## 8. Praktek: Monitoring Jaringan di MikroTik

### 8.1 `/tool torch` — Lihat Traffic Real-Time

**Analogi:** Seperti CCTV yang merekam siapa saja yang lewat di jalan.

```
/tool torch interface=ether1
```

Ini akan menampilkan **live traffic** pada interface ether1. Kamu bisa lihat:
- IP source dan destination
- Port yang dipakai
- Protokol (TCP/UDP)
- Kecepatan (bps)

Untuk torch dengan filter:

```
/tool torch interface=ether1 src-address=192.168.1.100
```

### 8.2 Traffic Monitor — Pantau Bandwidth

```
/tool traffic-monitor
add name=monitor-internet \
    interface=ether1 \
    traffic=received \
    trigger=above \
    threshold=10M \
    on-event="/log info message=\"Traffic di atas 10 Mbps!\""
```

Kalau traffic masuk di atas 10 Mbps, MikroTik akan mencatat log.

### 8.3 Cek Log

```
/log print
```

Lihat log dengan filter tertentu:

```
/log print where topics~"firewall"
/log print where topics~"pptp"
/log print where message~"blocked"
```

Buat log hanya untuk firewall:

```
/log print where topics~"firewall" limit=20
```

### 8.4 Cek Koneksi Aktif (Connection Tracking)

```
/ip firewall connection print
```

Lihat koneksi dari IP tertentu:

```
/ip firewall connection print where src-address=192.168.1.100
```

Hitung total koneksi:

```
/ip firewall connection print count-only
```

### 8.5 Ping & Traceroute

```
# Tes koneksi ke Google
/ping 8.8.8.8 count=10

# Tes koneksi ke server lokal
/ping 192.168.1.10 count=5

# Lihat jalur routing
/tool traceroute 8.8.8.8
```

### 8.6 Bandwidth Test (Server to Client)

Di sisi server (MikroTik lain atau PC dengan tool BTest):

```
/tool bandwidth-server set enabled=yes
```

Di sisi client (MikroTik kita):

```
/tool bandwidth-test 192.168.1.1 \
    direction=both \
    protocol=tcp \
    duration=10s
```

### 8.7 Cek CPU & Memory

```
/system resource print
```

Lihat yang paling boros resource:

```
/tool profile
```

### 8.8 Interface Statistic

```
/interface monitor-traffic ether1 once
```

Atau untuk semua interface:

```
/interface print stats
```

---

## 9. Cheatsheet Perintah MikroTik

### 🔹 Dasar-Dasar

| Perintah | Fungsi |
|----------|--------|
| `/interface print` | Lihat semua interface |
| `/ip address print` | Lihat semua IP address |
| `/ip route print` | Lihat tabel routing |
| `/system resource print` | Cek CPU, RAM, uptime |
| `/log print` | Lihat log sistem |
| `/ping 8.8.8.8` | Tes koneksi |
| `/export` | Backup config ke terminal |
| `/export file=backup-nama` | Simpan config ke file |

### 🔹 VPN

| Perintah | Fungsi |
|----------|--------|
| `/interface l2tp-client print` | Cek status L2TP |
| `/interface pptp-client print` | Cek status PPTP |
| `/interface ovpn-client print` | Cek status OpenVPN |
| `/interface l2tp-server print` | Cek status server L2TP |
| `/ip ipsec policy print` | Cek policy IPsec |
| `/ip ipsec active-peers print` | Cek peer IPsec aktif |

### 🔹 Firewall

| Perintah | Fungsi |
|----------|--------|
| `/ip firewall filter print` | Lihat semua filter rules |
| `/ip firewall nat print` | Lihat semua NAT rules |
| `/ip firewall connection print` | Lihat koneksi aktif |
| `/ip firewall address-list print` | Lihat daftar address list |
| `/ip firewall filter enable 0` | Hidupkan rule nomor 0 |
| `/ip firewall filter disable 0` | Matikan rule nomor 0 |
| `/ip firewall filter remove 0` | Hapus rule nomor 0 |

### 🔹 NAT / Port Forwarding

| Perintah | Fungsi |
|----------|--------|
| `/ip firewall nat add chain=dstnat dst-port=80 action=dst-nat to-addresses=192.168.1.10 to-ports=80` | Forward port 80 |
| `/ip firewall nat add chain=srcnat action=masquerade` | NAT masquerade (internet sharing) |
| `/ip firewall nat add chain=dstnat dst-port=2222 protocol=tcp action=dst-nat to-addresses=192.168.1.10 to-ports=22` | Forward port 2222 → 22 |

### 🔹 Monitoring

| Perintah | Fungsi |
|----------|--------|
| `/tool torch interface=ether1` | Monitor traffic real-time |
| `/tool traffic-monitor print` | Cek traffic monitor |
| `/interface monitor-traffic ether1 once` | Statistik traffic sekali lihat |
| `/interface print stats` | Statistik semua interface |
| `/ip firewall connection print count-only` | Hitung total koneksi |
| `/tool traceroute 8.8.8.8` | Lacak jalur routing |
| `/tool bandwidth-test 192.168.1.1 duration=10s` | Tes bandwidth |

### 🔹 Address List (Grouping IP)

```
# Buat grup "blacklist"
/ip firewall address-list
add address=103.235.46.0/24 list=blacklist
add address=185.220.101.0/24 list=blacklist

# Drop semua yang ada di blacklist
/ip firewall filter
add chain=input \
    src-address-list=blacklist \
    action=drop \
    comment="Drop semua blacklist"
```

### 🔹 Backup & Restore

```
# Export config
/export file=mybackup

# Export dengan password
/export file=mybackup-encrypted show-sensitive

# Import config
/import mybackup.rsc
```

### 🔹 Reset & Reboot

```
# Reboot MikroTik
/system reboot

# Reset ke pengaturan pabrik
/system reset-configuration

# Reset tanpa default config
/system reset-configuration no-defaults=yes
```

---

## 🧠 Ringkasan Sesi 4

| Konsep | Intinya |
|--------|---------|
| **VPN** | Pipa pribadi di internet raya — data dienkripsi |
| **L2TP/IPsec** | VPN aman, standar industri |
| **PPTP** | VPN sederhana tapi sudah tidak aman |
| **NAT / Port Forwarding** | Mengarahkan tamu dari pintu utama ke kamar yang tepat |
| **Firewall Filter** | Satpam yang memeriksa siapa yang boleh lewat |
| **Allow List** | Blokir semua, buka yang perlu — lebih aman |
| **Monitoring** | CCTV digital untuk melihat traffic jaringan |

---

> **Langkah Selanjutnya:** Lanjut ke **[Sesi 5: Deploy Web Server & Container (Nginx, PHP, Docker)](../sesi5/docker_web.md)**

---

*Dibuat dengan ❤️ oleh Hermes AI untuk Cloud Engineer Bootcamp — PA Amuntai*
