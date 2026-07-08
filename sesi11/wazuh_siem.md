# SESI 11: WAZUH SIEM (SECURITY MONITORING)

**Penulis:** Hermes AI — untuk Inko (PA Amuntai)
**Gaya:** Santai Indonesia, langsung command, langsung praktik

---

## 🧠 Analogi: SIEM = CCTV + Satpam yang Mantau Semua Aktivitas Server 24 Jam

Bayangin lo punya **gedung server**:
- **CCTV** = Wazuh Agent — merekam semua yang terjadi di setiap server
- **Ruang Monitor** = Wazuh Manager — tempat semua rekaman dikumpulkan & dianalisa
- **Satpam** = Wazuh Rules — otomatis deteksi kalau ada yang mencurigakan
- **Laporan ke Bos** = Dashboard — lo liat semua alert di Kibana

**SIEM (Security Information & Event Management)** = sistem yang ngumpulin log dari semua server, menganalisa buat deteksi ancaman, dan ngasih alert real-time.

---

## 🎯 Apa Itu Wazuh?

**Wazuh** adalah **Open Source SIEM & XDR** (Extended Detection & Response) yang gratis. Fiturnya:

| Fitur | Fungsi |
|-------|--------|
| 🔐 **Intrusion Detection** | Deteksi SQLi, brute force, malware |
| 📁 **FIM (File Integrity Monitoring)** | Pantau perubahan file penting |
| 📋 **Vulnerability Detection** | Scan software untuk CVE |
| 📊 **Security Analytics** | Dashboard + alert real-time |
| ✅ **Compliance** | PCI DSS, HIPAA, GDPR, SOC2 |
| 🐧 **Cross-platform** | Linux, Windows, macOS |

---

## 🏗️ Arsitektur Wazuh

```
┌─────────────┐     ┌──────────────┐     ┌──────────┐
│  Wazuh Agent│────▶│ Wazuh Manager│────▶│  Kibana  │
│  (Server 1)  │     │              │     │Dashboard │
├─────────────┤     │  - Analysis  │     └──────────┘
│  Wazuh Agent│     │  - Alerting  │
│  (Server 2)  │     │  - Storage   │
├─────────────┤     └──────────────┘
│  Wazuh Agent│
│  (Server 3)  │
└─────────────┘
```

- **Wazuh Manager**: Server pusat — nerima data, analisa, generate alert
- **Wazuh Agent**: Dipasang di tiap server — ngirim log, FIM, vulnerability data
- **Kibana/Indexer**: Dashboard buat liat alert & data
- **Filebeat**: Ngirim alert dari Manager ke Indexer

### Ports yang dipake:

| Port | Protocol | Fungsi |
|------|----------|--------|
| 1514 | TCP/UDP | Agent → Manager (log data) |
| 1515 | TCP | Agent enrollment |
| 55000 | TCP | Wazuh API (RESTful) |
| 443 | TCP | Dashboard web |
| 9200 | TCP | Elasticsearch/Indexer |

---

## 🧪 1. Install Wazuh Manager (Server Utama)

### Spesifikasi Minimal:

| Komponen | Minimal | Recommended |
|----------|---------|-------------|
| CPU | 4 core | 8+ core |
| RAM | 8 GB | 16+ GB |
| Disk | 50 GB | 200+ GB |
| OS | Ubuntu 20.04/22.04 | Ubuntu 22.04 |

### Cara Install — All-in-One (Manager + Indexer + Dashboard):

```bash
# Download script installer
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.9/config.yml

# Edit config.yml sesuai network lo
nano config.yml

# Jalankan installer
sudo bash wazuh-install.sh --generate-config-files

# Install all-in-one
sudo bash wazuh-install.sh --wazuh-indexer node-1
sudo bash wazuh-install.sh --start-cluster
sudo bash wazuh-install.sh --wazuh-server wazuh-1
sudo bash wazuh-install.sh --wazuh-dashboard dashboard
```

### Atau install step-by-step (lebih paham prosesnya):

#### a. Install Wazuh Indexer (Elasticsearch-based):

```bash
# Tambah repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo apt-key add -
echo "deb https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list

# Install
sudo apt update
sudo apt install wazuh-indexer -y

# Konfigurasi
sudo nano /etc/wazuh-indexer/opensearch.yml
```

Edit `/etc/wazuh-indexer/opensearch.yml`:

```yaml
cluster.name: wazuh-cluster
node.name: node-1
path.data: /var/lib/wazuh-indexer
path.logs: /var/log/wazuh-indexer
network.host: 0.0.0.0
http.port: 9200
discovery.type: single-node
```

```bash
# Start & enable
sudo systemctl daemon-reload
sudo systemctl enable wazuh-indexer
sudo systemctl start wazuh-indexer

# Cek kesehatan
curl -k -u admin:admin https://localhost:9200
```

#### b. Install Wazuh Manager (Analytics Server):

```bash
sudo apt install wazuh-manager -y

# Konfigurasi
sudo nano /var/ossec/etc/ossec.conf

# Start
sudo systemctl enable wazuh-manager
sudo systemctl start wazuh-manager

# Cek status
sudo systemctl status wazuh-manager
sudo /var/ossec/bin/ossec-control status
```

#### c. Install Filebeat (Ngirim data ke Indexer):

```bash
sudo apt install filebeat -y

# Konfigurasi
sudo nano /etc/filebeat/filebeat.yml

# Set output ke Wazuh Indexer
# output.elasticsearch:
#   hosts: ["localhost:9200"]
#   username: "admin"
#   password: "admin"

# Load template & pipeline
sudo filebeat setup --index-management -E output.logstash.enabled=false

# Start
sudo systemctl enable filebeat
sudo systemctl start filebeat
```

#### d. Install Wazuh Dashboard (Kibana UI):

```bash
sudo apt install wazuh-dashboard -y

# Konfigurasi
sudo nano /etc/wazuh-dashboard/opensearch_dashboards.yml

# Set server.host: "0.0.0.0"
# Set opensearch.hosts: ["https://localhost:9200"]

# Start
sudo systemctl enable wazuh-dashboard
sudo systemctl start wazuh-dashboard
```

### Akses Dashboard:

```
https://IP-SERVER:443
Username: admin
Password: (lihat password di /etc/wazuh-dashboard/certs/password.txt atau hasil install)
```

---

## 🖥️ 2. Install Wazuh Agent di Server Target

### Di server yang mau dimonitor (Ubuntu/Debian):

```bash
# Tambah repo
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo apt-key add -
echo "deb https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list

# Install
sudo apt update
sudo apt install wazuh-agent -y

# Konfigurasi — set alamat Manager
sudo nano /var/ossec/etc/ossec.conf
```

Cari bagian `<client>` dan ganti:

```xml
<client>
  <server>
    <address>IP_WAZUH_MANAGER</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

### Register Agent ke Manager:

```bash
# Di agent
sudo /var/ossec/bin/agent-auth -m IP_WAZUH_MANAGER -p 1515

# Atau di Manager (generate key, trus kirim manual):
sudo /var/ossec/bin/manage_agents

# Start agent
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

# Cek status
sudo systemctl status wazuh-agent
sudo /var/ossec/bin/agent-control -l
```

### Di Manager, cek agent terdaftar:

```bash
sudo /var/ossec/bin/agent_control -l

# Output:
# ID: 001, Name: server-web, IP: 192.168.1.10, Status: Active
# ID: 002, Name: server-db, IP: 192.168.1.11, Status: Active
```

---

## 📊 3. Dashboard & Alert

Login ke Wazuh Dashboard:
```
https://IP-MANAGER
Username: admin
Password: (cek di file password)
```

### Yang Bisa Lo Liat di Dashboard:

1. **Security Events** — semua alert keamanan
2. **Agents** — status semua agent (Active/Disconnected)
3. **Vulnerabilities** — kerentanan software yang terdeteksi
4. **FIM** — file yang berubah
5. **Policy Monitoring** — compliance status (PCI DSS, HIPAA)

### Contoh Alert di Dashboard:

```
Rule: 31151 | Level: 10
Description: Web server 400 error code
Source: /var/log/nginx/error.log
Agent: server-web (001)

Summary: Multiple HTTP 400 errors detected from IP 192.168.1.100
- Possible SQL injection attempt
- 15 requests in 5 seconds
```

---

## 🎯 4. Deteksi Serangan — Skenario Real

### a. SQL Injection Detection

Wazuh punya rule built-in buat deteksi SQLi. Contoh:

Rule **31100** — SQL Injection Attempt:
```
- Detects: ' UNION SELECT, ' OR '1'='1, DROP TABLE, etc.
- Source: Apache/Nginx access log
- Level: 10 (Critical)
```

Kalo ada yang nyoba SQL injection ke web server lo:

```python
# Contoh request yang kena deteksi
GET /products?id=1 UNION SELECT username,password FROM users
```

Wazuh bakal generate alert level 10 dan muncul di dashboard.

### b. Brute Force Detection (SSH)

Rule **5710** — SSH Brute Force:
```
- Detects: Repeated failed SSH login attempts
- Threshold: 5 failures from same IP in 60 seconds
- Level: 7-10 (escalates with more attempts)
```

Cek di Dashboard → Security Events → Filter Rule ID: 5710

```bash
# Lo juga bisa liat langsung di log manager:
sudo tail -f /var/ossec/logs/alerts/alerts.json | grep '"rule":5710'
```

### c. Malware Detection

Wazuh integrasi dengan **YARA** buat deteksi malware:

```bash
# Install YARA di manager
sudo apt install yara -y

# Download rules
sudo git clone https://github.com/Yara-Rules/rules /var/ossec/rules/yara

# Konfigurasi di ossec.conf:
```

Tambahin di `/var/ossec/etc/ossec.conf`:

```xml
<wodle name="yara">
  <enabled>yes</enabled>
  <interval>1h</interval>
  <scan_on_start>yes</scan_on_start>
  <default_rule>/var/ossec/rules/yara/malware.yar</default_rule>
  <target>/</target>
</wodle>
```

Restart Wazuh:

```bash
sudo systemctl restart wazuh-manager
```

---

## 📁 5. File Integrity Monitoring (FIM)

FIM mantau perubahan file penting. Berguna buat deteksi:
- File konfigurasi yang diubah hacker
- Backdoor yang ditanam
- Privilege escalation

### Konfigurasi FIM di Agent (`/var/ossec/etc/ossec.conf`):

```xml
<syscheck>
  <enabled>yes</enabled>
  
  <!-- Directories yang dimonitor -->
  <directories>/etc,/usr/bin,/usr/sbin,/bin</directories>
  <directories>/var/www</directories>
  <directories>/home</directories>
  
  <!-- File spesifik -->
  <directories check_all="yes">/etc/passwd</directories>
  <directories check_all="yes">/etc/shadow</directories>
  <directories check_all="yes">/etc/ssh/sshd_config</directories>
  
  <!-- Interval scan -->
  <frequency>3600</frequency>
  
  <!-- Notify real-time -->
  <alert_new_files>yes</alert_new_files>
  
  <!-- Skip direktori yang gak penting -->
  <ignore>/proc</ignore>
  <ignore>/sys</ignore>
</syscheck>
```

Restart agent:

```bash
sudo systemctl restart wazuh-agent
```

### Test FIM — Ganti file terus liat alertnya:

```bash
# Di server target
echo "# TEST FIM" >> /etc/passwd

# Langsung muncul alert di Dashboard Wazuh:
# Rule 550 - File '/etc/passwd' modified
# What: Changed
# Size: +12 bytes
# MD5: [new_hash]
```

Untuk revert perubahan:

```bash
# Hapus baris terakhir
sudo head -n -1 /etc/passwd > /tmp/passwd && sudo mv /tmp/passwd /etc/passwd
```

---

## ✅ 6. Compliance Monitoring

Wazuh support beberapa framework compliance:

| Framework | Fungsi |
|-----------|--------|
| **PCI DSS** | Payment Card Industry — buat yang urusan kartu kredit |
| **HIPAA** | Health Insurance — buat data kesehatan |
| **GDPR** | General Data Protection — privacy data Eropa |
| **SOC2** | Service Organization Control — audit keamanan |
| **NIST** | National Institute of Standards — standar US |
| **CIS** | Center for Internet Security — benchmark |

### Aktifin PCI DSS Monitoring:

Edit `/var/ossec/etc/ossec.conf` di Manager:

```xml
<sca>
  <enabled>yes</enabled>
  <scan_on_start>yes</scan_on_start>
  <interval>12h</interval>
  <skip_nfs>yes</skip_nfs>
  
  <policies>
    <policy>cis_debian_linux.yml</policy>
    <policy>cis_ubuntu_linux.yml</policy>
    <policy>pci_dss_v3.2.1.yml</policy>
  </policies>
</sca>
```

Restart:

```bash
sudo systemctl restart wazuh-manager
```

### Liat Compliance Score di Dashboard:

Dashboard → **Policy Monitoring** → Pilih framework

Lo bakal liat:
- ✅ Passed: konfigurasi udah sesuai standar
- ❌ Failed: perlu diperbaiki
- 📊 Overall score: compliance percentage

---

## 🛠️ 7. Command Penting Wazuh

### Di Wazuh Manager:

```bash
# Status semua komponen
sudo /var/ossec/bin/ossec-control status

# Restart semua
sudo /var/ossec/bin/ossec-control restart

# Liat agent terdaftar
sudo /var/ossec/bin/agent_control -l

# Detail agent tertentu
sudo /var/ossec/bin/agent_control -i 001

# Liat log manager
sudo tail -f /var/ossec/logs/ossec.log

# Liat alert real-time
sudo tail -f /var/ossec/logs/alerts/alerts.json | jq .

# Hapus agent
sudo /var/ossec/bin/manage_agents -r 001
```

### Di Wazuh Agent:

```bash
# Status agent
sudo /var/ossec/bin/agent_control -i

# Restart agent
sudo systemctl restart wazuh-agent

# Cek koneksi ke manager
sudo /var/ossec/bin/agent_control -s

# Liat log agent
sudo tail -f /var/ossec/logs/ossec.log
```

---

## 🧪 8. Simulasi Serangan Lengkap Buat Test

### a. SQL Injection Test:

```bash
# Dari komputer lain, coba SQLi ke web server yang dimonitor
curl "http://SERVER-TARGET/products?id=1'%20UNION%20SELECT%20*%20FROM%20users--"

# Cek Dashboard Wazuh → Rule 31100 akan muncul
```

### b. Brute Force SSH:

```bash
# Install hydra (di komputer attacker)
sudo apt install hydra -y

# Simulasi brute force (JANGAN pake password real!)
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://SERVER-TARGET -t 4

# Di Dashboard → Rule 5710 akan muncul (SSH brute force)
```

### c. Simulasi Malware:

```bash
# Download EICAR test file (aman — bukan malware beneran)
wget https://secure.eicar.org/eicar.com.txt /tmp/

# Wazuh + YARA akan detect ini sebagai malware test
# Cek Dashboard → Vulnerability atau Security Events
```

---

## 🔧 9. Custom Rules

Bikin rule sendiri kalo ada kebutuhan spesifik.

### Contoh: Deteksi `sudo` dipake di luar jam kerja

Bikin file `/var/ossec/rules/custom_rules.xml`:

```xml
<group name="sudo_anomaly">
  <rule id="100001" level="7">
    <decoded_as>syscheck</decoded_as>
    <field name="log">sudo</field>
    <description>SUDO command detected</description>
    <options>no_log</options>
  </rule>
  
  <!-- Deteksi sudo di luar jam kerja (jam 22:00 - 06:00) -->
  <rule id="100002" level="10">
    <if_sid>100001</if_sid>
    <field name="hour">22-23|00-06</field>
    <description>⚠️ SUDO di luar jam kerja!</description>
  </rule>
</group>
```

Restart manager:

```bash
sudo systemctl restart wazuh-manager
```

---

## 📊 10. Report & Export

### Export PDF dari Dashboard:

Dashboard Wazuh → **Reporting** → Pilih visualisasi → Export PDF

### API untuk Report:

```bash
# Pake Wazuh API
curl -k -u admin:admin https://localhost:55000/agents?pretty=true

# Export agent list ke JSON
curl -k -u admin:admin https://localhost:55000/agents?pretty=true > agents.json

# Get total alerts
curl -k -u admin:admin "https://localhost:55000/alerts?pretty=true"
```

---

## 🧠 Ringkasan — Yang Lo Kuasai Setelah Ini

| Skill | Udah Bisa? |
|-------|-----------|
| ✅ Paham konsep SIEM | Log collection + analysis + alerting |
| ✅ Install Wazuh Manager | All-in-one atau step-by-step |
| ✅ Install Wazuh Agent | Di server Linux target |
| ✅ Deteksi serangan | SQLi, brute force, malware (YARA) |
| ✅ File Integrity Monitoring | Deteksi perubahan file penting |
| ✅ Compliance | PCI DSS, HIPAA, CIS benchmark |
| ✅ Custom rules | Bikin deteksi sendiri |
| ✅ Export report | PDF & API |

---

## 🚀 Next Steps

1. **Integrasi dengan Sesi 9-10**: Webhook dari Wazuh ke Telegram Bot
2. **Multi-server**: Install agent di 10+ server
3. **Active Response**: Auto-block IP yang nyerang (firewall drop)
4. **Threat Intelligence**: Connect Wazuh ke MISP atau VirusTotal

---

## 📚 Referensi

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Wazuh GitHub](https://github.com/wazuh/wazuh)
- [Wazuh Ruleset](https://github.com/wazuh/wazuh-ruleset)
- [YARA Rules](https://github.com/Yara-Rules/rules)
- [PCI DSS v3.2.1](https://www.pcisecuritystandards.org/)

---

> **Sebelumnya: Sesi 9-10 — AI Monitoring & Telegram Bot**
> Dari monitoring resource & AI agent, sekarang lo naik level ke security enterprise-grade. SIEM + Wazuh = lo punya sistem keamanan server kelas perusahaan. 🔐
