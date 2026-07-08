# 📘 SESI 3: SETUP INFRASTRUKTUR SERVER & VIRTUALISASI
## (Proxmox VE + MikroTik)

---

## 🎯 Tujuan Sesi
- Paham konsep virtualisasi
- Bisa install & konfigurasi MikroTik RouterOS
- Bisa install & setup Proxmox VE
- Bikin container & VM pertama
- Install Ubuntu Server di VM

---

## 1️⃣ KONSEP VIRTUALISASI

### 🏠 Analogi: Kos-Kosan

Bayangin **1 rumah besar** yang dibagi jadi beberapa **kamar kos**:

| Konsep | Analogi | 
|--------|---------|
| **Server Fisik (Bare Metal)** | Rumah besar |
| **Hypervisor (Proxmox)** | Pemilik kos |
| **VM / Container** | Kamar-kamar kos |
| **OS di tiap VM** | Penyewa masing-masing |
| **Resource (CPU, RAM, Disk)** | Fasilitas kos (AC, listrik, air) |
| **Snapshot** | Foto kondisi kamar sebelum dibenerin |

### 🆚 Type Virtualisasi

```
┌────────────────────────────────────────────────────────┐
│                    VIRTUALISASI                          │
├──────────────────────┬─────────────────────────────────┤
│  TYPE 1 (Bare Metal) │  TYPE 2 (Hosted)                 │
│  Install langsung     │  Install di atas OS             │
│  di hardware          │                                  │
├──────────────────────┼─────────────────────────────────┤
│  Proxmox VE ✅       │  VirtualBox                      │
│  VMWare ESXi         │  VMware Workstation              │
│  KVM (OpenStack)     │                                   │
└──────────────────────┴──────────────────────────────────┘
```

### 🆚 VM vs Container (LXC)

| | **VM** | **Container (LXC)** |
|---|---|---|
| OS | Setiap VM punya OS sendiri | Pake kernel host (ringan) |
| Ukuran | 2-10 GB per VM | MB - KB |
| Boot | 1-5 menit | 1-5 detik |
| Resource | Boros (OS penuh) | Irit (sharing kernel) |
| Keamanan | Terisolasi penuh | Sedikit kurang |

> **Bootcamp ini pakai:**
> - **Proxmox VE** → Type 1 hypervisor
> - **LXC Container** → aplikasi ringan
> - **KVM VM** → butuh OS sendiri (Ubuntu Server)

---

## 2️⃣ MIKROTIK ROUTEROS

### Apa itu MikroTik?

**RouterOS** = Sistem operasi khusus buat router & firewall.
Bisa diinstall di:
- **Hardware RouterBoard** (produk MikroTik sendiri)
- **PC biasa** (x86) — disebut CHR (Cloud Hosted Router)
- **Virtual machine** di Proxmox

### 🔧 PRAKTEK: Install MikroTik CHR di Proxmox

**Step 1: Download ISO MikroTik CHR**
```bash
# Di Proxmox host
cd /var/lib/vz/template/iso/
wget https://download.mikrotik.com/routeros/7.16/chr-7.16.img.zip
unzip chr-7.16.img.zip
```

**Step 2: Buat VM di Proxmox**
```bash
# Via CLI Proxmox
qm create 100 --name "MikroTik-Router" --memory 256 --cores 1 \
  --net0 virtio,bridge=vmbr0 --net1 virtio,bridge=vmbr1
qm importdisk 100 chr-7.16.img local-lvm
qm set 100 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-100-disk-0
qm set 100 --boot order=scsi0
qm set 100 --serial0 socket --vga serial0
qm start 100
```

**Step 3: Akses MikroTik**
```bash
# Via console Proxmox atau SSH
ssh admin@10.0.0.100

# Default login: admin (kosongin password / enter aja)
```

**Step 4: Konfigurasi Dasar MikroTik**
```bash
# Set password admin
/user set admin password=PaAmuntai2026

# Set identity (nama router)
/system identity set name=PA-Router

# Set IP address
/ip address add address=192.168.1.1/24 interface=ether1
/ip address add address=10.10.0.1/16 interface=ether2

# Set DNS
/ip dns set servers=8.8.8.8,1.1.1.1

# Set NAT (biar internet)
/ip firewall nat add chain=srcnat action=masquerade out-interface=ether1

# Set DHCP server
/ip pool add name=dhcp_pool ranges=192.168.1.100-192.168.1.200
/ip dhcp-server add name=dhcp1 interface=ether1 address-pool=dhcp_pool
/ip dhcp-server network add address=192.168.1.0/24 gateway=192.168.1.1
```

### 🛠️ PRAKTEK: Cek Konfigurasi MikroTik

```bash
# Cek interface
/interface print

# Cek IP address
/ip address print

# Cek routing table
/ip route print

# Cek firewall
/ip firewall filter print

# Cek log
/log print

# Ping test
/ping google.com

# Monitoring bandwidth
/tool bandwidth-test 10.10.0.2

# Traffic monitor
/tool traffic-monitor interface=ether1
```

### 📋 Interface MikroTik via WinBox (GUI)

WinBox = aplikasi GUI Windows/Mac/Linux buat manage MikroTik.
Download: https://mikrotik.com/download

```
WinBox → IP: 192.168.1.1 → user: admin → pass: PaAmuntai2026
```

---

## 3️⃣ PROXMOX VIRTUAL ENVIRONMENT (VE)

### Apa itu Proxmox VE?

**Platform virtualisasi open source** — gabungan:
- **KVM** → Virtual Machine (VM)
- **LXC** → Container (ringan)
- **Web GUI** → Manage lewat browser
- **ZFS / Ceph** → Storage canggih

### 🔧 PRAKTEK: Install Proxmox VE

**Spesifikasi minimal:**
- CPU: 64-bit (Intel/AMD)
- RAM: 4GB (minimal), 8GB+ (recommended)
- Disk: 50GB+
- 2 NIC (satu buat management, satu buat VM)

**Install:**
```bash
# Download ISO dari https://www.proxmox.com/en/downloads
# Burn ke USB / boot via IPMI

# Atau install di atas Debian:
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" > /etc/apt/sources.list.d/pve.list
wget -qO- http://download.proxmox.com/debian/proxmox-release-bookworm.gpg | apt-key add -
apt update && apt install proxmox-ve postfix open-iscsi -y
```

**Akses Web GUI:**
```
https://IP-PROXMOX:8006
Login: root + password yang dibuat saat install
```

### 🖥️ UI Proxmox — Penjelasan Menu

```
┌──────────────────────────────────────────────────┐
│  SERVER VIEW (kiri)                               │
├──────────────────────────────────────────────────┤
│  📁 Datacenter                                    │
│  ├── Proxmox-Node (nama server)                   │
│  │   ├── 100 (VM)       ← VM ID 100              │
│  │   ├── 101 (VM)       ← VM ID 101              │
│  │   └── 200 (CT)       ← Container ID 200       │
│  └── Storage                                        │
│      ├── local        → ISO, template, backup     │
│      └── local-lvm    → Disk untuk VM/CT          │
└──────────────────────────────────────────────────┘
```

### 🔧 PRAKTEK: Setup Dasar Proxmox

**1. Update Repository**
```bash
# Login SSH ke Proxmox
ssh root@IP-PROXMOX

# Update
apt update && apt upgrade -y

# Hapus subscription nag
sed -i "s/^deb/#deb/" /etc/apt/sources.list.d/pve-enterprise.list
```

**2. Konfigurasi Network (Bridge)**
```bash
# Cek network
cat /etc/network/interfaces

# Output:
auto lo
iface lo inet loopback

auto vmbr0        ← Bridge utama
iface vmbr0 inet static
    address 192.168.1.100/24
    gateway 192.168.1.1
    bridge-ports enp1s0
    bridge-stp off
    bridge-fd 0
```

**3. Download Template OS**
```bash
# Ubuntu 24.04 template
pveam update
pveam download local ubuntu-24.04-standard_24.04-2_amd64.tar.zst

# List template
pveam list local
```

**4. Download ISO**
```bash
cd /var/lib/vz/template/iso/
wget https://releases.ubuntu.com/24.04/ubuntu-24.04-live-server-amd64.iso
```

### 🛠️ PRAKTEK: Buat Container (LXC) Pertama

Via CLI:
```bash
# Buat container ID 200
pct create 200 /var/lib/vz/template/cache/ubuntu-24.04-standard_24.04-2_amd64.tar.zst \
  --storage local-lvm \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --hostname container-ubuntu \
  --cores 1 \
  --memory 512 \
  --swap 512 \
  --password PaAmuntai2026

# Start container
pct start 200

# Masuk ke container
pct enter 200
```

Atau via Web GUI:
```
1. Klik node → Create CT
2. Tab General: ID=200, Hostname=container-ubuntu, Password=***
3. Tab Template: pilih Ubuntu 24.04
4. Tab Root Disk: 8GB
5. Tab CPU: 1 core
6. Tab Memory: 512MB
7. Tab Network: bridge=vmbr0, IPv4=DHCP
8. Finish → Start
```

### 🛠️ PRAKTEK: Buat Virtual Machine (KVM)

Via CLI:
```bash
# Buat VM ID 101
qm create 101 --name "ubuntu-server" --memory 1024 --cores 2 \
  --net0 virtio,bridge=vmbr0 \
  --cdrom local:iso/ubuntu-24.04-live-server-amd64.iso \
  --scsihw virtio-scsi-pci \
  --boot order=scsi0

# Attach disk
qm set 101 --scsi0 local-lvm:20

# Start & open console
qm start 101
qm terminal 101
```

### 🛠️ PRAKTEK: Install Ubuntu Server di VM

Setelah VM nyala (via VNC console Proxmox):

```
1. Pilih "Ubuntu Server"
2. Language: English
3. Keyboard: Indonesian (atau US)
4. Network: DHCP (otomatis)
5. Proxy: kosongin
6. Mirror: pilih Indonesia → id.archive.ubuntu.com
7. Storage: Use entire disk (20GB)
8. Profile:
   - Name: admin
   - Server name: ubuntu-vm
   - Username: admin
   - Password: PaAmuntai2026
9. SSH: centang "Install OpenSSH server"
10. Install → tunggu selesai → Reboot
```

### 🛠️ PRAKTEK: Setup Dasar Ubuntu Server

```bash
# Login
ssh admin@IP-VM

# Update system
sudo apt update && sudo apt upgrade -y

# Cek IP
ip addr show

# Cek resource
htop          # (kalo ga ada: sudo apt install htop)
df -h
free -h

# Set hostname
sudo hostnamectl set-hostname ubuntu-vm
```

---

## 4️⃣ TEMPLATE CONTAINER

### 🤔 Kenapa pake template?

Template = **cetakan** — bikin container baru jadi **1 detik**!

Bikin template custom:
```bash
# 1. Buat container biasa
pct create 300 ubuntu-24.04-standard.tar.zst ...
pct start 300
pct enter 300

# 2. Install tools yg sering dipake
apt update && apt install -y curl wget git htop net-tools

# 3. Bersihin
apt clean
rm -rf /var/log/*
history -c

# 4. Stop & convert ke template
pct stop 300
pct template 300

# 5. Sekarang bisa clone dari template ini!
pct clone 300 301 --hostname app-server
```

---

## 5️⃣ REPOSITORY & UPDATE

### Pilih Mirror Optimal

Ubuntu pake repository (mirror) untuk download paket.
Pilih yang terdekat biar cepet:

```bash
# Cek repo saat ini
cat /etc/apt/sources.list

# Ganti ke mirror Indonesia
sudo sed -i 's/archive.ubuntu.com/id.archive.ubuntu.com/g' /etc/apt/sources.list

# Atau pake mirror kampus/ISP lokal
# Contoh UGM: http://repo.ugm.ac.id/ubuntu
# Contoh Telkom: http://repo.telkomuniversity.ac.id/ubuntu

# Update
sudo apt update
```

---

## 📌 RINGKASAN

```
VIRTUALISASI = 1 server fisik → banyak server virtual
  Proxmox VE = Type 1 hypervisor (bare metal)
  VM = punya OS sendiri (2-10GB)
  Container = sharing kernel (MB)

MIKROTIK = RouterOS untuk routing & firewall
  Instal di VM Proxmox
  Konfig: IP, DNS, NAT, DHCP
  Akses: SSH, WinBox, WebFig

PROXMOX = Platform virtualisasi
  Web GUI di port 8006
  Bikin CT (LXC) → container ringan
  Bikin VM (KVM) → full virtual machine
  Template → clone instant
```

---

**🚀 Lanjut ke Sesi 4: Jaringan Data Center & VPN**

> File: `/home/hermes/belajar_cloud/sesi3/proxmox_mikrotik.md`
