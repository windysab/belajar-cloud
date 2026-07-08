# SESI 8: HIGH AVAILABILITY & CLUSTER

> **Penulis:** Hermes AI — untuk Inko (PA Amuntai)
> **Gaya:** Santai, analogi Indonesia, langsung command

---

## 🧠 Analogi: Cluster = Tim Kerja

Bayangin lo punya **tim kerja 3 orang** (namanya A, B, C). Masing-masing bisa ngerjain tugas yang sama (ngehost aplikasi, nyimpen data, handle network).

- **Kerja normal:** A dan B kerja bareng nanganin request user. C stand-by.
- **A sakit (mati):** B dan C langsung gantiin. User nggak ngerasa apa-apa.
- **B lagi lembur (kelebihan beban):** request otomatis dibagi rata ke A dan C.
- **Semua sehat:** balance, kerja bareng, performa maksimal.

Nah, cluster yang kita bangun ini **tidak ada single point of failure**. Kalo satu node mati, **otomatis pindah** — user nggak ngeh, aplikasi tetap jalan.

---

## 📐 Topology Diagram (ASCII)

```
                            ┌──────────────┐
                            │   Internet   │
                            └──────┬───────┘
                                   │
                            ┌──────▼───────┐
                            │   HAProxy    │
                            │ reverse proxy│
                            │  Round Robin │
                            └──────┬───────┘
                                   │
            ┌──────────────────────┼──────────────────────┐
            │                      │                      │
     ┌──────▼───────┐      ┌──────▼───────┐      ┌──────▼───────┐
     │  Node 1      │      │  Node 2      │      │  Node 3      │
     │  microcloud  │      │  microcloud  │      │  microcloud  │
     │  LXD + Ceph  │◄────►│  LXD + Ceph  │◄────►│  LXD + Ceph  │
     │  MicroOVN    │      │  MicroOVN    │      │  MicroOVN    │
     └──────┬───────┘      └──────┬───────┘      └──────┬───────┘
            │                      │                      │
            └──────────────────────┼──────────────────────┘
                                   │
                          ┌────────▼────────┐
                          │  Shared Storage │
                          │  (Ceph Cluster) │
                          └─────────────────┘

    ═══════════════════════════════════════════════════════
    LEGENDA:
    ──►  = Traffic/Data flow
    ◄──► = Cluster communication (internal)
    Node = 1 server fisik / VM
    ═══════════════════════════════════════════════════════
```

### 🔄 Cara Kerja Failover

```
Normal:          [User] ──► [HAProxy] ──┬──► [Node 1 ✅]
                                         ├──► [Node 2 ✅]
                                         └──► [Node 3 ✅]

Node 1 mati:     [User] ──► [HAProxy] ──┬──► [Node 1 ❌ (skip)]
                                         ├──► [Node 2 ✅]
                                         └──► [Node 3 ✅]
                               │
                               └──► Node 2 & 3 handle semua request

Node 1 balik:    [User] ──► [HAProxy] ──┬──► [Node 1 ✅ (kembali)]
                                         ├──► [Node 2 ✅]
                                         └──► [Node 3 ✅]
```

---

## 1️⃣ Komponen Cluster Kita

### 📦 LXD — Container & VM Manager
- **Padanan:** Docker + Proxmox jadi satu
- Bisa jalanin **container (ringan)** dan **VM (full OS)**
- API REST, CLI kenceng, cocok buat cloud-native

### ☁️ MicroCloud — Orchestrator Cluster
- Bikin cluster multi-node dalam hitungan **menit**
- Otomatis setup LXD, Ceph, OVN antar node
- Command: `microcloud init` (master), `microcloud add` / `microcloud join` (worker)

### 💾 MicroCeph — Distributed Storage
- **Padanan:** AWS EBS versi self-hosted, terdistribusi
- Data otomatis di-**replicate** ke semua node (3x copy default)
- Kalo 1 node mati, data masih ada di 2 node lain
- Lebih aman daripada storage `dir` (yang cuma di 1 node)

### 🌐 MicroOVN — Software Defined Networking
- **Padanan:** AWS VPC
- Bikin network virtual antar node — container di Node 1 bisa ngobrol langsung dengan container di Node 3
- Support: isolated network, floating IP, ACL, load balancer internal

### 🔄 HAProxy — Reverse Proxy + Load Balancer
- **Padanan:** AWS ALB / NLB
- Ada di front-end: nerima request user, trus nyebarin ke node-node yang sehat
- Fitur: **Round Robin**, **Failover otomatis**, **Health Check**

---

## 2️⃣ Setup Cluster 3 Node + HAProxy

### 📋 Prasyarat

| Resource | per Node | Total (3 Node) |
|---|---|---|
| CPU | 2 core | 6 core |
| RAM | 4 GB | 12 GB |
| Disk | 20 GB + 10 GB (Ceph) | 90 GB |
| OS | Ubuntu 24.04 LTS | — |
| Network | 2 NIC (mgmt + cluster) | — |

> **IP Setup (contoh):**
> - Node 1: `192.168.1.101` — hostname: `node1`
> - Node 2: `192.168.1.102` — hostname: `node2`
> - Node 3: `192.168.1.103` — hostname: `node3`
> - HAProxy: `192.168.1.100` — atau di node yang sama (bisa colok di Node 1 juga)

### 🏗️ Langkah 1 — Setup di Semua Node

Jalankan di **Node 1, 2, dan 3**:

```bash
# 1. Install snap (kalo belum)
sudo apt update
sudo apt install snapd -y

# 2. Install komponen cluster
sudo snap install lxd
sudo snap install microcloud
sudo snap install microceph
sudo snap install microovn

# 3. Inisialisasi LXD (jawab default aja)
sudo lxd init --auto

# 4. Cek status LXD
sudo lxc list  # harusnya kosong
```

### 👑 Langkah 2 — Init Cluster dari Node 1 (Master)

```bash
# Di Node 1 — kita jadi "pemimpin" cluster
sudo microcloud init

# ── Interaktif, jawab kira-kira begini: ──

# ? Would you like to use MicroCeph?          → Yes
# ? Would you like to use MicroOVN?           → Yes
# ? Select address for MicroCloud:            → 192.168.1.101
# ? Enter address of another cluster member:  → 192.168.1.102
# ? Enter address of another cluster member:  → 192.168.1.103
# ? Select local disk(s) for Ceph:            → /dev/sdb (disk khusus Ceph)
# ? Choose subnet for OVN:                    → 10.100.0.0/16
# ? Choose subnet for DNS:                    → 10.100.0.0/16
```

### 🔗 Langkah 3 — Join Node ke Cluster

```bash
# Di Node 2 (worker)
sudo microcloud join

# Di Node 3 (worker)  
sudo microcloud join

# Kembali ke Node 1 — verifikasi cluster
sudo microcloud status
sudo lxc cluster list

# Output yang diharapkan:
# +--------+--------+----------------+--------+--------+
# | NAME   | STATUS | MESSAGE        | ROLE   | …      │
# +--------+--------+----------------+--------+--------+
# | node1  | ONLINE | Fully joined   | Pending| …      │
# | node2  | ONLINE | Fully joined   | Standby| …      │
# | node3  | ONLINE | Fully joined   | Standby| …      │
# +--------+--------+----------------+--------+--------+
```

---

## 3️⃣ Storage: Dir vs Ceph

### 📁 Storage Type `dir` (Local)
- Data cuma di **1 node**
- Cepat (karena pake disk lokal langsung)
- **TAPI** — kalo node mati, container di node itu **tidak bisa pindah**
- Cocok: development / testing / single node

```bash
# Default LXD — storage lokal
sudo lxc storage create local dir
```

### 💽 Storage Ceph (Distributed)
- Data otomatis **direplicate** ke minimal 3 host
- Kalo node mati, container **otomatis migrate** ke node lain
- Lebih lambat dikit (ada overhead network + replication)
- **TAPI** — HA beneran, node mati = nggak masalah

```bash
# Setelah microcloud init, Ceph otomatis terdaftar
sudo lxc storage list
# NAMESPACE | DRIVER | DESCRIPTION
# ceph      | ceph   | Managed by MicroCloud

# Cek status Ceph
sudo ceph status

# Output:
#   cluster:
#     id:     abc123
#     health: HEALTH_OK          ← ini yang kita mau
# 
#   services:
#     mon: 3 daemons, quorum node1,node2,node3
#     mgr: node1(active), standbys: node2, node3
#     osd: 3 osds: 3 up, 3 in
```

> **Rekomendasi:** Di production pake **Ceph**. Data aman, cluster tetap jalan walau node tumbang.

---

## 4️⃣ Deploy Aplikasi di Cluster

```bash
# ── Launch container — otomatis pake cluster network ──
sudo lxc launch ubuntu:24.04 web-1 --target node1
sudo lxc launch ubuntu:24.04 web-2 --target node2
sudo lxc launch ubuntu:24.04 web-3 --target node3

# ── Cek sebaran container ──
sudo lxc list

# ── Install Nginx di setiap container ──
for ct in web-1 web-2 web-3; do
  sudo lxc exec $ct -- bash -c "
    apt update && apt install nginx -y
    hostname > /var/www/html/index.html
    systemctl restart nginx
  "
done

# ── Dapetin IP masing-masing container ──
sudo lxc list -c n4

# Contoh output:
# +-------+-------------+------+
# | NAME  | IPv4        | TYPE |
# +-------+-------------+------+
# | web-1 | 10.100.0.2 | eth0 |
# | web-2 | 10.100.0.3 | eth0 |
# | web-3 | 10.100.0.4 | eth0 |
# +-------+-------------+------+
```

---

## 5️⃣ Setup HAProxy (Reverse Proxy + Failover)

Kita pasang HAProxy di salah satu node (atau node dedicated). Ini yang jadi **pintu masuk** user.

```bash
# ── Install HAProxy di Node 1 (atau node terpisah) ──
sudo apt install haproxy -y

# ── Konfigurasi HAProxy ──
sudo tee /etc/haproxy/haproxy.cfg << 'EOF'
# ── Global settings ──
global
    log /dev/log local0
    maxconn 4096
    user haproxy
    group haproxy

# ── Default ──
defaults
    log global
    mode http
    option httplog
    option dontlognull
    retries 3
    timeout connect 5000
    timeout client 50000
    timeout server 50000

# ── Frontend: tempat user masuk ──
frontend web-frontend
    bind *:80
    default_backend web-cluster

# ── Backend: 3 server web ──
backend web-cluster
    # ── Round Robin — request dibagi rata ──
    balance roundrobin

    # ── Health Check — 5 detik sekali cek ──
    option httpchk GET /
    http-check expect status 200

    # ── Server definitions ──
    server web-1 10.100.0.2:80 check inter 5s fall 3 rise 2
    server web-2 10.100.0.3:80 check inter 5s fall 3 rise 2
    server web-3 10.100.0.4:80 check inter 5s fall 3 rise 2
EOF

# ── Restart HAProxy ──
sudo systemctl restart haproxy

# ── Cek status HAProxy ──
sudo systemctl status haproxy --no-pager
sudo haproxy -f /etc/haproxy/haproxy.cfg -c  # validasi config
```

### 🧪 Test Round Robin

```bash
# Akses HAProxy beberapa kali — lihat gantian server-nya
curl http://192.168.1.100
# Output: web-1   (1x)
curl http://192.168.1.100
# Output: web-2   (2x)
curl http://192.168.1.100
# Output: web-3   (3x)
curl http://192.168.1.100
# Output: web-1   (4x — balik lagi, round robin!)
```

---

## 6️⃣ Uji Failover — Matiin Node, Lihat Migrasi

Sekarang kita **simulasi bencana**: salah satu node mati mendadak.

### 🔌 Test 1: Matikan Node 2

```bash
# Di Node 2 — matiin paksa
sudo poweroff

# Atau simulasi lebih halus: matiin LXD aja
sudo snap stop lxd
```

### 👀 Amati yang terjadi di Node 1 (master)

```bash
# Cek status cluster — Node 2 bakal merah
sudo lxc cluster list

# Output:
# +--------+----------+------------------+--------+
# | NAME   | STATUS   | MESSAGE          | ROLE   |
# +--------+----------+------------------+--------+
# | node1  | ONLINE   | Fully joined     | Pending│
# | node2  | OFFLINE  | Disconnected     | Standby│  ← MATI
# | node3  | ONLINE   | Fully joined     | Standby│
# +--------+----------+------------------+--------+
```

### 🔄 Test 2: Akses lewat HAProxy — masih jalan?

```bash
# Akses terus — pasti tetep jalan
for i in {1..5}; do curl http://192.168.1.100; done

# Output (contoh — tanpa web-2):
# web-1
# web-3
# web-1
# web-3
# web-1
```

> HAProxy otomatis **melewati** server yang mati (web-2). User nggak ngerasain apa-apa.

### ✅ Test 3: Container otomatis migrate (kalo pake Ceph)

Kalo pake **dir** storage, container di Node 2 ikut mati.
Tapi kalo pake **Ceph**, otomatis ada opsi migrate:

```bash
# Di Node 1 — force migrate container web-2 ke node lain
sudo lxc move web-2 --target node3

# Atau biarin LXD handle otomatis (kalo ada cluster evacuation)
sudo lxc cluster evacuate --yes
```

---

## 7️⃣ HAProxy Config Lebih Lanjut

### 🔄 Mode Load Balancing

```yaml
# Round Robin (default) — request dibagi rata
balance roundrobin

# Least Connections — dikirim ke yang koneksinya paling sedikit
balance leastconn

# Source — user yang sama selalu ke server yang sama (buat session sticky)
balance source
```

### ❤️ Health Check Advanced

```bash
backend web-cluster
    # HTTP check — cek kalo web server balikin 200 OK
    option httpchk GET /health
    http-check expect status 200

    # Active check tiap 5 detik, fall 3x baru dianggap mati
    server web-1 10.100.0.2:80 check inter 5s fall 3 rise 2

    # Backup server — cuma dipake kalo semua server utama mati
    server web-bck 10.100.0.99:80 check backup
```

### 🌐 Multi-port (Web + API)

```bash
frontend web-frontend
    bind *:80
    bind *:443
    acl is_api hdr_dom(host) -i api.example.com
    use_backend api-cluster if is_api
    default_backend web-cluster
```

---

## 8️⃣ Perintah Cepat Cluster

| Perintah | Fungsi |
|---|---|
| `sudo microcloud status` | Status cluster |
| `sudo lxc cluster list` | Daftar node cluster |
| `sudo lxc list` | Daftar container/VM |
| `sudo lxc launch ubuntu:24.04 nama` | Bikin container baru |
| `sudo lxc move nama --target node2` | Pindahin container ke node lain |
| `sudo ceph status` | Health status Ceph |
| `sudo ceph osd tree` | Lihat disk Ceph per node |
| `sudo systemctl status haproxy` | Status HAProxy |
| `sudo haproxy -f /etc/haproxy/haproxy.cfg -c` | Validasi config HAProxy |
| `sudo lxc cluster evacuate --yes` | Evakuasi semua container dari node rusak |

---

## 🧪 Latihan Mandiri

1. Setup cluster 3 node dari awal (hapus dan bikin lagi)
2. Deploy WordPress di 1 container, lalu scale ke 3 container
3. Setup HAProxy dengan health check endpoint `/health` kustom
4. Matikan Node 2 — pastikan HAProxy bypass & container di Node 2 migrate ke Node 3
5. Tambah Node 4 ke cluster yang sudah jalan (expand cluster)
6. Ganti balance method dari `roundrobin` ke `leastconn`, test bedanya

---

## 💡 Ringkasan

> **Cluster yang baik = semua komponen punya cadangan.**
>
> - LXD ngatur container
> - Ceph nyimpen data aman (terdistribusi)
> - OVN ngatur network antar node
> - HAProxy jadi pintu masuk & otomatis failover
>
> Kalo lo udah bisa setup ini, lo punya **private cloud** yang HA dan siap production 🚀

---

> **Next:** Lanjut ke sesi berikutnya — DevOps & CI/CD Pipeline!
