# 📘 SESI 2: SUBNETTING DEEP DIVE
## Cloud Engineer Bootcamp — Fundamental Jaringan

---

## 🎯 Tujuan Sesi
- Paham CIDR & subnetmask secara detail
- Bisa hitung subnet manual
- Paham VLSM (Variable Length Subnet Mask)
- Bisa bagi jaringan kantor jadi beberapa segmen

---

## 1️⃣ REVIEW: APA ITU SUBNETTING?

### 🏠 Analogi: Perumahan

Ingat analogi perumahan dari Sesi 1:

| Komponen | Jaringan |
|----------|----------|
| **Perumahan** | Jaringan (Network) |
| **Blok A, B, C** | Subnet-subnet |
| **Alamat rumah** | IP Address |
| **RT/RW** | Subnetmask |
| **Pintu gerbang tiap blok** | Gateway |

**Subnetting = Memotong jaringan besar jadi beberapa jaringan kecil.**

Kenapa? Bayangin kalo 1 RT punya 10.000 rumah — ribut semua, surat nyasar, ga karuan!

---

## 2️⃣ BINARY — BAHASA MESIN DI BALIK IP

IP Address sebenernya bilangan **BINARY** 32-bit yang dibagi 4 oktet.

### 📐 Konversi Binary ke Decimal

| Nilai bit | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|-----------|-----|----|----|-----|---|---|---|---|
| **Contoh** | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |

`11000000` = 128 + 64 = **192**

### 🛠️ PRAKTEK: IP ke Binary

```
192.168.1.10 = ?
192 → 11000000
168 → 10101000
1   → 00000001
10  → 00001010

Jadi: 11000000.10101000.00000001.00001010
```

### Latihan Cepat:

| Decimal | Binary |
|---------|--------|
| 255 | ? |
| 0 | ? |
| 128 | ? |
| 192 | ? |
| 224 | ? |
| 240 | ? |
| 248 | ? |
| 252 | ? |
| 254 | ? |

**Jawaban:**
```
255 = 11111111
0   = 00000000
128 = 10000000
192 = 11000000
224 = 11100000
240 = 11110000
248 = 11111000
252 = 11111100
254 = 11111110
```

---

## 3️⃣ SUBNETMASK & CIDR

Subnetmask = 32-bit yang nentuin mana **network** dan mana **host**.

### Cara Kerja:

```
IP:     192.168.1.10
Mask:   255.255.255.0  (/24)

Binary:
IP:     11000000.10101000.00000001.00001010
MASK:   11111111.11111111.11111111.00000000
        ╔═════════════╗╔════════╗
        ║  NETWORK    ║║  HOST  ║ (yang ini bebas dipake)
        ╚═════════════╝╚════════╝
```

### Tabel Subnet Lengkap

| CIDR | Subnetmask | Jumlah Subnet | Jumlah Host |
|------|-----------|---------------|-------------|
| `/8` | 255.0.0.0 | 1 | 16.777.214 |
| `/9` | 255.128.0.0 | 2 | 8.388.606 |
| `/10` | 255.192.0.0 | 4 | 4.194.302 |
| `/11` | 255.224.0.0 | 8 | 2.097.150 |
| `/12` | 255.240.0.0 | 16 | 1.048.574 |
| `/13` | 255.248.0.0 | 32 | 524.286 |
| `/14` | 255.252.0.0 | 64 | 262.142 |
| `/15` | 255.254.0.0 | 128 | 131.070 |
| `/16` | 255.255.0.0 | 256 | 65.534 |
| `/17` | 255.255.128.0 | 512 | 32.766 |
| `/18` | 255.255.192.0 | 1.024 | 16.382 |
| `/19` | 255.255.224.0 | 2.048 | 8.190 |
| `/20` | 255.255.240.0 | 4.096 | 4.094 |
| `/21` | 255.255.248.0 | 8.192 | 2.046 |
| `/22` | 255.255.252.0 | 16.384 | 1.022 |
| `/23` | 255.255.254.0 | 32.768 | 510 |
| `/24` | 255.255.255.0 | 65.536 | **254** ← PALING UMUM |
| `/25` | 255.255.255.128 | 131.072 | 126 |
| `/26` | 255.255.255.192 | 262.144 | 62 |
| `/27` | 255.255.255.224 | 524.288 | 30 |
| `/28` | 255.255.255.240 | 1.048.576 | 14 |
| `/29` | 255.255.255.248 | 2.097.152 | 6 |
| `/30` | 255.255.255.252 | 4.194.304 | 2 |

### 🔑 Rumus Cepat:

```
Jumlah IP host = 2^(32 - CIDR) - 2
                ├─────────────┘
                └ Dikurang 2 (network + broadcast)
```

Contoh: `/24` → `2^(32-24) - 2` = `2^8 - 2` = `256 - 2` = **254 IP**

---

## 4️⃣ PRAKTEK: HITUNG SUBNET LANGKAH DEMI LANGKAH

### Contoh 1: 192.168.1.0/24

```
Network:      192.168.1.0
First Host:   192.168.1.1    ← Gateway biasanya ini
Last Host:    192.168.1.254
Broadcast:    192.168.1.255
```

### Contoh 2: 10.10.0.0/24 (beda network)

```
Network:      10.10.0.0
First Host:   10.10.0.1
Last Host:    10.10.0.254
Broadcast:    10.10.0.255
```

### Contoh 3: 192.168.1.0/26 (subnet lebih kecil)

Step by step:

```
CIDR /26 = subnetmask 255.255.255.192
         = 11111111.11111111.11111111.11000000
         = bit network: 26, bit host: 6
         
2^6 = 64 IP per subnet (termasuk network + broadcast)
IP yang bisa dipake = 62

Subnet 0: 192.168.1.0   - 192.168.1.63   (network: .0,  bc: .63)
Subnet 1: 192.168.1.64  - 192.168.1.127  (network: .64, bc: .127)
Subnet 2: 192.168.1.128 - 192.168.1.191  (network: .128, bc: .191)
Subnet 3: 192.168.1.192 - 192.168.1.255  (network: .192, bc: .255)
```

---

## 5️⃣ VLSM — VARIABLE LENGTH SUBNET MASK

### 🤔 Kenapa VLSM?

Tiap bagian kantor butuh jumlah IP yang **beda**:
- IT Dept: 50 device → butuh 62 IP (`/26`)
- Keuangan: 20 device → butuh 30 IP (`/27`)
- HRD: 10 device → butuh 14 IP (`/28`)
- Tamu: 5 device → butuh 6 IP (`/29`)

**Tanpa VLSM:** Semua dapet `/24` (254 IP) — **BOROS!**

**Dengan VLSM:** Masing-masing dapet sesuai kebutuhan — **HEMAT IP!**

### 🛠️ Contoh VLSM untuk Kantor

Kita punya: `192.168.1.0/24` (254 IP total)

| Dept | Butuh | /CIDR | Range IP | Subnetmask |
|------|-------|-------|----------|-----------|
| **IT** | 50 | `/26` | .0 - .63 (62 host) | 255.255.255.192 |
| **Keuangan** | 20 | `/27` | .64 - .95 (30 host) | 255.255.255.224 |
| **HRD** | 10 | `/28` | .96 - .111 (14 host) | 255.255.255.240 |
| **Tamu** | 5 | `/29` | .112 - .119 (6 host) | 255.255.255.248 |
| **Server** | 2 | `/30` | .120 - .123 (2 host) | 255.255.255.252 |

**Hasil:** 254 IP dipake untuk 87 device — efisien!

---

## 6️⃣ SUBNETTING DI MIKROTIK & PROXMOX

### Di MikroTik (nanti di Sesi 3-4)

```bash
/ip address add address=192.168.1.1/24 interface=ether1
/ip address add address=10.10.0.1/16 interface=ether2
```

### Di Linux / Proxmox

```bash
# Cek IP & subnet
ip addr show

# Tambah IP
ip addr add 192.168.1.100/24 dev eth0

# Routing
ip route add 10.10.0.0/16 via 192.168.1.1
```

### Kalkulator Subnet Online

Gunakan kalo males hitung manual:
- https://www.subnet-calculator.com/
- https://jodies.de/ipcalc

CLI version:
```bash
# Install ipcalc
sudo apt install ipcalc

# Hitung subnet
ipcalc 192.168.1.0/24
ipcalc 10.10.0.0/16
```

---

## 7️⃣ LATIHAN SOAL

### Soal 1

Kamu punya IP `10.0.0.0/24`. Berapa:
- Network address?
- Broadcast address?
- Jumlah host yang bisa dipake?
- Range IP?

### Soal 2

Kamu perlu jaringan untuk 30 device. Pake CIDR berapa?
- `/26` (62 host)?
- `/27` (30 host)?
- `/28` (14 host)?

### Soal 3

Buat subnet untuk kantor dengan kebutuhan:
- Kantor Pusat: 100 device
- Cabang A: 50 device
- Cabang B: 25 device
- Cabang C: 10 device
(Total IP yang dipunya: `192.168.0.0/24`)

---

## 📌 RINGKASAN

```
SUBNETTING = Potong jaringan besar jadi kecil

RUMUS:
  Jumlah IP = 2^(32 - CIDR) - 2
  /24 = 254 IP
  /26 = 62 IP
  /28 = 14 IP
  /30 = 2 IP

VLSM = Kasih IP sesuai kebutuhan (ga boros)

INGAT:
  IP pertama = Network (ga bisa dipake)
  IP terakhir = Broadcast (ga bisa dipake)
  Sisanya = Host
```

---

**🚀 Lanjut ke Sesi 3: Proxmox VE & MikroTik Setup**

> File: `/home/hermes/belajar_cloud/sesi2/subnetting.md`
