# 📘 SESI 1: DASAR JARINGAN & KONSEP CLOUD
## Cloud Engineer Bootcamp — Fundamental

---

## 🎯 Tujuan Sesi
- Paham konsep dasar jaringan komputer
- Paham apa itu cloud computing (public vs private vs open source)
- Bisa setting IP address
- Paham protokol jaringan & keamanan dasar

---

## 1️⃣ APA ITU JARINGAN KOMPUTER?

### 🏠 Analogi: Perumahan & Jalan Raya

Bayangin kompleks perumahan:

| Komponen Jaringan | Analogi Perumahan |
|------------------|-------------------|
| **Komputer / Server** | Rumah-rumah di kompleks |
| **IP Address** | Alamat rumah (Jl. Merpati No. 5) |
| **Subnetmask** | RT/RW — nentuin tetangga siapa aja |
| **Gateway** | Pintu keluar kompleks (jalan raya) |
| **DNS** | Buku telepon — "nama siapa nomor berapa" |
| **Router** | Satpam yang ngatur lalu lintas keluar-masuk |
| **Switch** | Jalan di dalam kompleks yang nyambungin rumah |

### 🔢 IP Address

IP = **I**nternet **P**rotocol — alamat unik tiap perangkat di jaringan.

**Format:** `192.168.1.1` (4 blok angka, masing-masing 0-255)

**2 jenis IP:**
```
IP PUBLIC  → alamat di internet (harus bayar / sewa)
  Contoh: 43.163.90.202 (IP VPS kita)

IP PRIVATE → alamat di jaringan lokal (gratis, bebas pake)
  Contoh: 192.168.1.1, 10.0.0.1, 172.16.0.1
```

---

## 2️⃣ SUBNETTING (Sederhana)

### 🤔 Apa itu subnetting?

**Memotong-motong jaringan besar jadi beberapa jaringan kecil.**

Bayangin kompleks perumahan:
```
Tanah 1 hektar → dipotong jadi 4 blok
  Blok A: Rumah 1-10
  Blok B: Rumah 11-20
  Blok C: Rumah 21-30
  Blok D: Rumah 31-40
```

### 🎯 Kenapa perlu subnetting?
1. **Efisiensi** — ga boros IP address
2. **Keamanan** — pisahin jaringan kantor & tamu
3. **Kinerja** — broadcast ga nyebar ke semua

### CIDR Notation — Cara Baca `/24`

| Notasi | Subnetmask | Jumlah IP | 
|--------|-----------|-----------|
| `/24` | 255.255.255.0 | 254 IP |
| `/16` | 255.255.0.0 | 65.534 IP |
| `/8` | 255.0.0.0 | 16,7 juta IP |
| `/29` | 255.255.255.248 | 6 IP |

### 🛠️ PRAKTEK: Kalkulasi Subnet

**Contoh:** IP `192.168.1.0/24`
- Network: `192.168.1.0`
- IP yang bisa dipake: `192.168.1.1` - `192.168.1.254`
- Broadcast: `192.168.1.255`

**Contoh 2:** IP `10.10.0.0/16`
- Network: `10.10.0.0`
- IP yang bisa dipake: `10.10.0.1` - `10.10.255.254`
- Broadcast: `10.10.255.255`

> 💡 **Tips:**
> - IP pertama = network address (tidak bisa dipake)
> - IP terakhir = broadcast address (tidak bisa dipake)
> - Sisanya = host (bisa dipake)

---

## 3️⃣ KONSEP CLOUD COMPUTING

### ☁️ Cloud = "Sewa" Bukan "Beli"

| Model | Analogi | Contoh |
|-------|---------|--------|
| **On-Premise** | Beli mobil sendiri (bayar full, rawat sendiri) | Server di kantor PA |
| **Public Cloud** | Naik Grab/Gojek (bayar per trip) | AWS, Google Cloud, Azure |
| **Private Cloud** | Sewa mobil + sopir (lebih eksklusif) | OpenStack, Proxmox |
| **Hybrid Cloud** | Punya mobil + naik grab kalo perlu | On-prem + AWS |

### 🏗️ Model Layanan Cloud

```
┌──────────────────────────────────────┐
│  SAAS (Software as a Service)        │ ← Kamu pake aja
│  Google Drive, Gmail, Zoom           │
├──────────────────────────────────────┤
│  PAAS (Platform as a Service)        │ ← Kamu urus app doang
│  Google App Engine, Heroku           │
├──────────────────────────────────────┤
│  IAAS (Infrastructure as a Service)  │ ← Kamu urus OS + app
│  AWS EC2, VPS kita                   │
└──────────────────────────────────────┘
```

### 🔧 Open Source Cloud (Private)

Bootcamp ini fokus ke **Private Cloud pake open source:**
- **Proxmox VE** → virtualisasi (kayak VMWare gratisan)
- **OpenStack** → cloud platform (kayak AWS versi open source)
- **MikroTik** → router & firewall

---

## 4️⃣ PROTOKOL JARINGAN

### 📦 Apa itu Protokol?

**Aturan komunikasi** antar perangkat — kayak bahasa yang disepakati.

| Protokol | Port | Fungsi | Analogi |
|----------|------|--------|---------|
| **HTTP** | 80 | Web biasa | Kirim surat tanpa amplop |
| **HTTPS** | 443 | Web aman | Kirim surat pake amplop segel |
| **SSH** | 22 | Remote server | Kunci khusus buat masuk server |
| **DNS** | 53 | Terjemahin domain ke IP | Buku telepon |
| **DHCP** | 67/68 | Kasih IP otomatis | Resepsionis yang ngasih nomor kamar |
| **FTP** | 21 | Transfer file | Kirim paket lewat pos |

### 🔐 Aspek Keamanan Dasar

```
Firewall → Satpam yang filter siapa yang boleh masuk
  ├ Allow IP tertentu
  ├ Block port yang ga perlu
  ├ Tutup akses dari luar ke server internal
  └ Catat semua percobaan masuk
```

---

## 5️⃣ PRAKTEK: Cek Jaringan Sendiri

### Cek IP Address

```bash
# Linux / Mac
ip addr show
# atau
ifconfig

# Windows
ipconfig
```

### Cek Koneksi (Ping)

```bash
# Tes koneksi ke Google
ping google.com

# Tes ke server sendiri
ping 127.0.0.1
```

### Cek Route

```bash
# Linux
ip route show
# atau
route -n

# Windows
route print
```

### Cek DNS

```bash
# Cek DNS server yang dipake
cat /etc/resolv.conf

# Cek IP dari domain
nslookup google.com
# atau
dig google.com
```

### Cek Port Terbuka

```bash
# Cek port yang lagi listen
ss -tuln
# atau
netstat -tuln
```

---

## 🧪 UJI PEMAHAMAN

1. **Apa bedanya IP Public dan IP Private?**
2. **Subnet `/24` itu artinya berapa IP yang bisa dipake?**
3. **Apa perbedaan On-Premise vs Public Cloud?**
4. **Port berapa untuk HTTPS?**
5. **Apa fungsi Gateway dalam jaringan?**

---

## 📌 RINGKASAN

```
JARINGAN = Perumahan
  IP = Alamat rumah
  Subnet = RT/RW
  Gateway = Pintu keluar
  DNS = Buku telepon
  Router = Satpam

CLOUD = Sewa, bukan beli
  Public → bayar pemakaian (AWS, GCP)
  Private → punya sendiri (Proxmox, OpenStack)
  On-Premise → server di kantor sendiri

PROTOKOL = Aturan komunikasi
  HTTP (80), HTTPS (443), SSH (22), DNS (53)
```

---

**🚀 Lanjut ke Sesi 2: Subnetting lebih dalam**

> Script: `/home/hermes/belajar_cloud/sesi1/fundamental.md`
