# SESI 7: MEMBANGUN PRIVATE CLOUD DENGAN OPENSTACK

> **Penulis:** Hermes AI — untuk Inko (PA Amuntai)
> **Gaya:** Santai, analogi Indonesia, langsung command

---

## 🧠 Analogi: OpenStack = AWS Versi Open Source

Bayangin OpenStack itu kayak **AWS versi open source** — semua layanan cloud yang ada di AWS (EC2, S3, VPC, EBS) punya padanannya di OpenStack. Bedanya: ini **gratis, self-hosted**, dan lo pegang kendali penuh.

Setiap komponen OpenStack ibarat **departemen di perusahaan besar**:

| Komponen OpenStack | Departemen | Tugas |
|---|---|---|
| **Nova** | Dept. Komputasi | Ngurus VM (bikin, hapus, restart) |
| **Glance** | Dept. Katalog Image | Nyimpen & ngelola template OS (Ubuntu, CentOS, dll) |
| **Neutron** | Dept. Jaringan | Ngatur network, subnet, IP, firewall |
| **Cinder** | Dept. Penyimpanan | Nyediain storage/volume buat VM |
| **Keystone** | Dept. HR & Security | Auth & permission — siapa bisa apa |
| **Horizon** | Dept. Front Office | Dashboard web biar gampang dioperasiin |

---

## 📐 Architecture Diagram (ASCII)

```
┌─────────────────────────────────────────────────────────────────┐
│                     OPENSTACK ARCHITECTURE                      │
│                                                                 │
│  ┌────────────┐    ┌────────────┐    ┌────────────────────┐    │
│  │  Horizon    │    │  Keystone  │    │   Glance (Image)   │    │
│  │ (Dashboard) │    │   (Auth)   │    │  ┌──────────────┐ │    │
│  └─────┬──────┘    └─────┬──────┘    │  │ Ubuntu 22.04 │ │    │
│        │                 │           │  │ CentOS 9    │ │    │
│        └────────┬────────┘           │  │ Debian 12   │ │    │
│                 │                    │  └──────────────┘ │    │
│                 ▼                    └────────┬───────────┘    │
│        ┌────────────────┐                     │               │
│        │   Nova (Compute) ◄───────────────────┘               │
│        │  ┌──────────┐   │                                     │
│        │  │  VM-001  │   │     ┌──────────────────┐           │
│        │  │  VM-002  │   │     │  Neutron (Net)   │           │
│        │  │  VM-003  │   │     │  ┌────────────┐  │           │
│        │  └──────────┘   │     │  │ internal   │  │           │
│        └────────┬────────┘     │  │ external   │  │           │
│                 │              │  │ floating IP│  │           │
│                 ▼              │  └────────────┘  │           │
│        ┌────────────────┐     └────────┬──────────┘           │
│        │  Cinder (Block)│              │                     │
│        │  ┌──────────┐  │             │                     │
│        │  │ Volume-1 │  │             │                     │
│        │  │ Volume-2 │  │             │                     │
│        │  └──────────┘  │             │                     │
│        └────────────────┘             │                     │
│                                        ▼                     │
│                              ┌──────────────────┐            │
│                              │   Internet/User  │            │
│                              └──────────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

> **Catatan:** Di setup production, komponen-komponen ini bisa dipasang di **beda server**. Tapi buat belajar, kita pasang semuanya di **1 node** (all-in-one).

---

## 1️⃣ Pengenalan OpenStack & Komponen

### ☁️ Nova — Komputasi (Compute)
- **Padanan AWS:** EC2
- Tugas: bikin, jalanin, hapus **virtual machine (VM)**
- Hypervisor default: **KVM** (bisa juga Xen, VMware)
- Butuh resource: CPU, RAM dari host

### 🖼️ Glance — Image Service
- **Padanan AWS:** AMI (Amazon Machine Image)
- Nyimpen **template OS** — kayak ISO installer tapi udah jadi
- Format: qcow2, raw, vmdk, iso
- Begitu lo register image di Glance, Nova bisa langsung cloning

### 🌐 Neutron — Jaringan (Networking)
- **Padanan AWS:** VPC, Subnet, Security Groups
- Ngatur: **network internal**, **network eksternal**, **floating IP**, **router**, **firewall**
- Bisa bikin VLAN, VXLAN, atau pakai provider network langsung
- Bikin subnet terisolasi biar VM aman dari luar

### 💾 Cinder — Block Storage
- **Padanan AWS:** EBS (Elastic Block Store)
- Nyediain **volume penyimpanan** yang bisa ditempelin ke VM
- Volume bisa dipasang-pasang ke VM mana aja (kaya flashdisk)
- Bisa **snapshot** (backup) terus di-restore

---

## 2️⃣ Instalasi Ubuntu Server + OpenStack

### 📋 Spesifikasi Minimum (All-in-One)
| Resource | Minimal | Rekomendasi |
|---|---|---|
| CPU | 4 core | 8 core |
| RAM | 8 GB | 16 GB |
| Disk | 50 GB | 100 GB+ |
| OS | Ubuntu 22.04 LTS | Ubuntu 24.04 LTS |

### 🛠️ Langkah Instalasi

```bash
# 1. Update sistem
sudo apt update && sudo apt upgrade -y

# 2. Install OpenStack via Snap (versi paling gampang)
sudo snap install openstack --channel=2024.1/stable

# 3. Init OpenStack — ini akan setup semua komponen
sudo openstack.init --auto

# 4. Cek status semua service
sudo openstack status

# 5. Bikin admin credentials
sudo openstack.init --get-credentials > admin.rc
source admin.rc
```

> **Catatan:** Proses `openstack.init --auto` butuh **15-30 menit**. Dia bakal setup: database (MySQL), message queue (RabbitMQ), Keystone, Glance, Nova, Neutron, Cinder, Horizon.

### 🌐 Setup Network Provider (Minimal)

```bash
# Cek interface network yang available
ip a

# Setup provider network — misal eth0 buat external
sudo openstack network set --external --provider-physical-network physnet1 \
  --provider-network-type flat public
```

### 🔑 Dapetin Admin Password Horizon Dashboard

```bash
# Output password admin buat login ke dashboard
sudo snap get openstack passwords
```

>> Buka browser: `http://<IP-SERVER>/horizon`
>> Login: **admin** / password dari output di atas

---

## 3️⃣ Download Image OS & Upload ke Glance

```bash
# Download image Ubuntu 22.04 (qcow2)
wget https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img

# Upload ke Glance — beri nama "Ubuntu-22.04"
openstack image create "Ubuntu-22.04" \
  --file jammy-server-cloudimg-amd64.img \
  --disk-format qcow2 \
  --container-format bare \
  --public

# Cek daftar image yang udah ada
openstack image list

# Download image CentOS 9
wget https://cloud.centos.org/centos/9-stream/x86_64/images/CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2

openstack image create "CentOS-9" \
  --file CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2 \
  --disk-format qcow2 \
  --container-format bare \
  --public
```

---

## 4️⃣ Buat Network Internal & External

```bash
# ── 4a. Bikin network internal ──
openstack network create internal-net

# Bikin subnet di network internal
openstack subnet create internal-subnet \
  --network internal-net \
  --subnet-range 192.168.100.0/24 \
  --allocation-pool start=192.168.100.10,end=192.168.100.200 \
  --dns-nameserver 8.8.8.8

# ── 4b. Bikin router ──
openstack router create internal-router

# Sambungin router ke network internal dan external
openstack router add subnet internal-router internal-subnet
openstack router set --external-gateway public internal-router

# ── 4c. Bikin security group & rules ──  
openstack security group create webserver-sg

# Allow SSH (port 22), HTTP (80), HTTPS (443)
openstack security group rule create --protocol tcp --dst-port 22 webserver-sg
openstack security group rule create --protocol tcp --dst-port 80 webserver-sg
openstack security group rule create --protocol tcp --dst-port 443 webserver-sg

# Allow ICMP (ping)
openstack security group rule create --protocol icmp webserver-sg
```

---

## 5️⃣ Bikin Flavor (Custom VM — tambah core/RAM/disk)

Flavor = **spesifikasi VM**. Di AWS disebut instance type (t2.micro, t3.medium, dll).

```bash
# Bikin flavor custom: "webserver" — 2 core, 4GB RAM, 20GB disk
openstack flavor create \
  --vcpus 2 \
  --ram 4096 \
  --disk 20 \
  webserver

# Bikin flavor "database" — 4 core, 8GB RAM, 50GB disk
openstack flavor create \
  --vcpus 4 \
  --ram 8192 \
  --disk 50 \
  database

# Cek semua flavor
openstack flavor list

# ID           Name        CPU   RAM     Disk
# 123-abc      webserver   2     4096    20
# 456-def      database    4     8192    50
# 789-ghi      m1.tiny     1     512     1       ← default
# 012-jkl      m1.small    1     2048    20      ← default
```

---

## 6️⃣ Buat VM dari Image (Boot Instance)

```bash
# Bikin VM pertama — pakai image Ubuntu-22.04, flavor webserver
openstack server create \
  --image Ubuntu-22.04 \
  --flavor webserver \
  --network internal-net \
  --security-group webserver-sg \
  --key-name default \
  vm-wordpress

# Cek status VM
openstack server list

# Assign floating IP biar VM bisa diakses dari luar
openstack floating ip create public

# Output: floating_ip = 203.0.113.10 (contoh)

# Tempelin floating IP ke VM
openstack server add floating ip vm-wordpress 203.0.113.10

# Cek detail VM
openstack server show vm-wordpress
```

---

## 7️⃣ Akses VM dari Luar

Ada 2 cara akses VM yang udah punya floating IP:

### 🖥️ SSH langsung (kalo pake keypair)

```bash
# Generate keypair dulu (kalo belum)
openstack keypair create mykey > mykey.pem
chmod 600 mykey.pem

# SSH ke VM via floating IP
ssh -i mykey.pem ubuntu@203.0.113.10
```

### 🌐 Akses web (kalo VM-nya jalanin web server)
Buka browser: `http://203.0.113.10`

---

## 8️⃣ Install WordPress di VM OpenStack

Masuk ke VM via SSH, terus jalanin ini:

```bash
# ── Update & install LEMP Stack ──
sudo apt update && sudo apt upgrade -y

sudo apt install nginx mariadb-server php php-fpm php-mysql php-xml php-curl -y

# ── Setup Database ──
sudo mysql -e "CREATE DATABASE wordpress;"
sudo mysql -e "CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'password123';"
sudo mysql -e "GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';"
sudo mysql -e "FLUSH PRIVILEGES;"

# ── Download WordPress ──
cd /var/www/html
sudo wget https://wordpress.org/latest.tar.gz
sudo tar -xzf latest.tar.gz
sudo mv wordpress/* .
sudo rm -rf wordpress latest.tar.gz
sudo chown -R www-data:www-data /var/www/html

# ── Konfigurasi Nginx ──
sudo tee /etc/nginx/sites-available/default << 'EOF'
server {
    listen 80 default_server;
    root /var/www/html;
    index index.php index.html;
    
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
    }
}
EOF

sudo systemctl restart nginx

# ── Selesai! ──
echo "WordPress terinstall! Buka http://$(curl -s ifconfig.me)"
```

>> Buka browser: `http://<FLOATING-IP-VM>` — lo bakal liat **WordPress Installer** 🎉

---

## 🧪 Latihan Mandiri

1. Bikin 3 VM: `vm-web`, `vm-db`, `vm-cache` — masing-masing di network terpisah
2. Bikin volume Cinder 10GB, tempelin ke vm-db
3. Snapshot vm-web, terus deploy dari snapshot itu
4. Setting security group biar cuma vm-web yang bisa HTTP dari internet
5. Coba matiin VM paksa (`openstack server stop`), terus hidupin lagi

---

## 📚 Cheatsheet Singkat

| Perintah | Fungsi |
|---|---|
| `openstack server create` | Bikin VM baru |
| `openstack image list` | Lihat image OS yang tersedia |
| `openstack flavor create` | Bikin tipe VM kustom |
| `openstack network create` | Bikin network |
| `openstack floating ip create` | Dapetin IP publik |
| `openstack volume create` | Bikin storage volume |
| `openstack server add volume` | Pasang volume ke VM |
| `openstack server migrate` | Migrasi VM ke host lain |
| `openstack console log show` | Lihat log boot VM |

---

> **Next:** Sesi 8 — High Availability & Cluster 🔥
