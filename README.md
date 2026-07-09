# ☁️ Belajar Cloud — Cloud Engineer Bootcamp

<p align="center">
  <strong>Dari NOL Jadi Cloud Engineer — Private Cloud, Proxmox, Docker, OpenStack & AI Monitoring</strong>
</p>

<p align="center">
  <a href="https://github.com/windysab/belajar-cloud"><img src="https://img.shields.io/badge/Version-1.0-blue?style=flat-square" alt="Version 1.0"></a>
  <a href="https://python.org"><img src="https://img.shields.io/badge/Powered%20by-Hermes%20AI-orange?style=flat-square" alt="Hermes AI"></a>
  <a href="#"><img src="https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square" alt="Active"></a>
</p>

---

## 📖 Apa Ini?

**Bootcamp Cloud Engineer** untuk staf Pengadilan Agama (PA) Amuntai — panduan lengkap dari fundamental jaringan sampai deploy cluster production-ready.

> 🎯 **Target:** Setelah selesai bootcamp ini, kamu bisa membangun & mengelola **Private Cloud** sendiri dari NOL — pakai Proxmox, Docker, OpenStack, HA Cluster, dan monitoring berbasis AI.

---

## 📚 11 Sesi Lengkap

| Sesi | Topik | Tingkat | Isi |
|:----|:------|:--------|:----|
| **1** | 🔤 **Fundamental Jaringan & Cloud** | 🟢 Pemula | IP, subnet, OSI layer, public vs private cloud |
| **2** | 🧮 **Subnetting Deep Dive** | 🟢 Pemula | CIDR, VLSM, bagi jaringan kantor |
| **3** | 🖥️ **Proxmox VE + MikroTik** | 🟡 Menengah | Install Proxmox, bikin VM, routing MikroTik |
| **4** | 🔒 **VPN & Firewall** | 🟡 Menengah | WireGuard, OpenVPN, iptables, DMZ |
| **5** | 🐳 **Docker & Web Server** | 🟡 Menengah | Nginx, PHP, Docker Compose, reverse proxy |
| **6** | 🛠️ **Manajemen Server** | 🟡 Menengah | Backup, monitoring, Ansible automation |
| **7** | ☁️ **OpenStack Private Cloud** | 🔴 Mahir | Install & deploy OpenStack |
| **8** | ⚡ **High Availability Cluster** | 🔴 Mahir | Load balancer, failover, clustering |
| **9-10** | 🤖 **AI Monitoring + Telegram Bot** | 🔴 Mahir | AI detect anomaly, otomatis alert via Telegram |
| **11** | 🛡️ **Wazuh SIEM** | 🔴 Mahir | Security monitoring & incident response |

---

## 🎯 Progres Belajar

```
🟢 Level 1 — Fundamental     [Sesi 1-2]  → Paham dasar jaringan
🟡 Level 2 — Infrastruktur   [Sesi 3-4]  → Bisa setup server
🟡 Level 3 — Container & Web [Sesi 5-6]  → Deploy aplikasi
🔴 Level 4 — Private Cloud   [Sesi 7-8]  → OpenStack + HA
🔴 Level 5 — Automation      [Sesi 9-11] → AI + Wazuh SIEM
```

---

## 🏗️ Arsitektur Akhir

Setelah selesai 11 sesi, kamu akan membangun infrastruktur seperti ini:

```
┌────────────────────────────────────────────────────────────┐
│                    PUBLIC INTERNET                          │
└────────────────────────┬───────────────────────────────────┘
                         │
┌────────────────────────┴───────────────────────────────────┐
│              MIKROTIK ROUTER (Firewall + NAT)               │
└────────────────────────┬───────────────────────────────────┘
                         │
┌────────────────────────┴───────────────────────────────────┐
│                    SWITCH / VLAN                             │
├───────────┬───────────┬───────────┬───────────┬─────────────┤
│           │           │           │           │             │
│  PROXMOX  │  PROXMOX  │  PROXMOX  │  BACKUP   │  MONITOR    │
│   Node 1  │   Node 2  │   Node 3  │   Server  │  (AI+SIEM)  │
│           │           │           │           │             │
│  VM/VMs   │  VM/VMs   │  VM/VMs   │  NAS/BDD  │  Wazuh      │
│  Docker   │  Docker   │  Docker   │           │  AI Alert   │
│  OpenStack│  OpenStack│  OpenStack│           │  Telegram   │
└───────────┴───────────┴───────────┴───────────┴─────────────┘
│                         │                                   │
┌────────────────────────┴───────────────────────────────────┐
│              OPENSTACK PRIVATE CLOUD                         │
│  (Dashboard + Compute + Storage + Network)                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

Setiap sesi adalah file markdown **self-contained** — tinggal buka & ikuti:

```bash
# Clone repo
git clone https://github.com/windysab/belajar-cloud.git
cd belajar-cloud

# Mulai dari sesi 1
cat sesi1/fundamental.md

# Atau langsung ke sesi favorit
less sesi3/proxmox_mikrotik.md
```

> 💡 **Recommended order:** 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 11 (berurutan, karena tiap sesi bangun di atas sesi sebelumnya)

---

## 🛠️ Tools & Teknologi

| Teknologi | Fungsi | Sesi |
|:----------|:-------|:-----|
| **Proxmox VE** | Virtualisasi server | 3, 6 |
| **MikroTik RouterOS** | Routing & firewall | 3, 4 |
| **WireGuard / OpenVPN** | VPN tunnel | 4 |
| **Docker** | Containerization | 5 |
| **Nginx + PHP** | Web server | 5 |
| **Ansible** | Automation | 6 |
| **OpenStack** | Private cloud platform | 7 |
| **Corosync + Pacemaker** | HA clustering | 8 |
| **Python + Telethon** | AI monitoring bot | 9-10 |
| **Wazuh SIEM** | Security monitoring | 11 |

---

## 📋 Apa yang Kamu Kuasai Setelah Ini?

| Skill | Bisa? |
|:------|:------|
| Setting IP & subnetting | ✅ |
| Install & konfigurasi Proxmox | ✅ |
| Routing dengan MikroTik | ✅ |
| Setup VPN server | ✅ |
| Deploy web app dengan Docker | ✅ |
| Backup & monitoring server | ✅ |
| Install OpenStack | ✅ |
| High availability cluster | ✅ |
| AI monitoring + alert Telegram | ✅ |
| Security monitoring (Wazuh) | ✅ |

---

## 💡 Gaya Belajar

Setiap sesi ditulis dengan gaya **santai Indonesia**:

> 🧠 **Analogi dulu** — biar paham konsepnya
> 
> 🔧 **Langsung command** — gak banyak teori ngawang
> 
> ✅ **Step-by-step** — tinggal copas & jalanin
> 
> 🎯 **Target jelas** — tiap sesi ada tujuan spesifik

---

## 🔒 Untuk Siapa?

- ✅ Staf IT **PA Amuntai**
- ✅ Admin server yang mau upgrade skill
- ✅ Siapa aja yang mau belajar **Cloud Engineering** dari nol
- ✅ Yang pengen bangun **Private Cloud** sendiri

---

## 🤝 Kontribusi

Repo ini dikembangkan oleh **Hermes AI** untuk Inko (PA Amuntai).

Mau kontribusi? Silakan:
1. Fork repo ini
2. Buat branch: `git checkout -b perbaikan-sesi-X`
3. Commit & push
4. Buka Pull Request

---

## 📜 License

**MIT** — Bebas dipakai, dimodifikasi, didistribusikan.

---

<p align="center">
  <strong>⭐ Kalau bermanfaat, kasih bintang ya! ⭐</strong>
  <br>
  <em>☁️ Dari NOL Jadi Cloud Engineer — Bareng PA Amuntai ☁️</em>
</p>
