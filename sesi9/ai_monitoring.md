# SESI 9-10: OTOMASI & AI MONITORING + TELEGRAM BOT

**Penulis:** Hermes AI — untuk Inko (PA Amuntai)
**Gaya:** Santai Indonesia, langsung command, langsung praktik

---

## 🧠 Analogi: AI = Asisten Pribadi yang Jagain Server 24/7

Bayangin lo punya asisten pribadi yang:
- Ngecek **CPU, RAM, disk, network** tiap detik
- **Ngomongin lo di Telegram** kalau ada yang aneh
- **Otomatis restart service** kalau crash
- **Baca log error** terus kasih saran fix

Nah, itu AI monitoring. Lo tinggal santai, server dijagain robot.

---

## 🎯 Apa yang Bakal Lo Buat

1. Python script monitoring pake **psutil**
2. Kirim alert ke **Telegram Bot**
3. **Auto-restart service** yang mati
4. **AI Agent** sederhana buat analisa log & rekomendasi fix

---

## 📦 1. Install Dependencies

```bash
pip install psutil requests python-dotenv
```

Atau kalo lo pake **uv** (lebih cepat):

```bash
uv pip install psutil requests python-dotenv
```

**psutil** = library buat baca resource sistem (CPU, RAM, disk, network).

---

## 🤖 2. Persiapan Telegram Bot

### Langkah:
1. Buka Telegram, cari **@BotFather**
2. Kirim `/newbot`, ikutin instruksi
3. Dapet **API Token** — simpen baik-baik
4. Buat grup, masukin bot lo
5. Kirim pesan sembarang di grup
6. Hit URL ini di browser buat dapet **Chat ID**:
   ```
   https://api.telegram.org/bot<TOKEN_LO>/getUpdates
   ```
7. Catat `chat.id` dari response JSON

### Simpen di `.env`:

```bash
# .env
TELEGRAM_BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
TELEGRAM_CHAT_ID=-123456789
```

---

## 💻 3. Script Monitoring dengan psutil

Bikin file `monitor.py`:

```python
#!/usr/bin/env python3
"""
Sistem Monitoring Server — pake psutil
Kirim alert ke Telegram kalau ada yang overload
"""

import psutil
import os
import time
import requests
from dotenv import load_dotenv

load_dotenv()

BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
CHAT_ID = os.getenv("TELEGRAM_CHAT_ID")

# Threshold (batas aman)
CPU_THRESHOLD = 80      # persen
RAM_THRESHOLD = 80      # persen
DISK_THRESHOLD = 90     # persen

def kirim_telegram(pesan):
    """Kirim pesan ke Telegram"""
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    data = {
        "chat_id": CHAT_ID,
        "text": pesan,
        "parse_mode": "Markdown"
    }
    try:
        requests.post(url, data=data, timeout=10)
    except Exception as e:
        print(f"Gagal kirim Telegram: {e}")

def cek_cpu():
    """Cek penggunaan CPU"""
    cpu_percent = psutil.cpu_percent(interval=1)
    if cpu_percent > CPU_THRESHOLD:
        kirim_telegram(f"⚠️ *CPU Alert!*\nCPU: {cpu_percent}% (threshold: {CPU_THRESHOLD}%)")
    return cpu_percent

def cek_ram():
    """Cek penggunaan RAM"""
    ram = psutil.virtual_memory()
    ram_percent = ram.percent
    if ram_percent > RAM_THRESHOLD:
        kirim_telegram(f"⚠️ *RAM Alert!*\nRAM: {ram_percent}% digunakan\nTotal: {ram.total / 1e9:.2f} GB\nTerpakai: {ram.used / 1e9:.2f} GB")
    return ram_percent

def cek_disk():
    """Cek penggunaan disk"""
    disk = psutil.disk_usage('/')
    disk_percent = disk.percent
    if disk_percent > DISK_THRESHOLD:
        kirim_telegram(f"⚠️ *Disk Alert!*\nDisk: {disk_percent}% penuh\nTotal: {disk.total / 1e9:.2f} GB\nSisa: {disk.free / 1e9:.2f} GB")
    return disk_percent

def cek_network():
    """Cek network I/O — deteksi anomali bandwidth"""
    net_io = psutil.net_io_counters()
    return {
        "bytes_sent": net_io.bytes_sent,
        "bytes_recv": net_io.bytes_recv,
        "packets_sent": net_io.packets_sent,
        "packets_recv": net_io.packets_recv
    }

def cek_service_berjalan(nama_service):
    """Cek apakah service berjalan (psutil.NoSuchProcess kalau gak ada)"""
    for proc in psutil.process_iter(['name']):
        if nama_service.lower() in proc.info['name'].lower():
            return True
    return False

if __name__ == "__main__":
    print("🔍 Monitoring dimulai...")
    
    cpu = cek_cpu()
    ram = cek_ram()
    disk = cek_disk()
    net = cek_network()
    
    print(f"CPU: {cpu}% | RAM: {ram}% | Disk: {disk}%")
    print(f"Network - Sent: {net['bytes_sent']/1e6:.2f} MB | Recv: {net['bytes_recv']/1e6:.2f} MB")
```

### Jalanin:

```bash
python3 monitor.py
```

---

## 🔄 4. Auto-Restart Service yang Mati

Bikin file `auto_restart.py`:

```python
#!/usr/bin/env python3
"""
Auto-restart service — cek tiap menit, restart kalau mati
Kirim notif ke Telegram
"""

import psutil
import os
import time
import subprocess
import requests
from dotenv import load_dotenv

load_dotenv()

BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
CHAT_ID = os.getenv("TELEGRAM_CHAT_ID")

# Daftar service yang dimonitor
SERVICES = ["nginx", "mysql", "ssh"]

def kirim_telegram(pesan):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    requests.post(url, data={"chat_id": CHAT_ID, "text": pesan, "parse_mode": "Markdown"}, timeout=10)

def service_berjalan(nama):
    """Cek via systemctl"""
    result = subprocess.run(
        ["systemctl", "is-active", nama],
        capture_output=True, text=True
    )
    return result.stdout.strip() == "active"

def restart_service(nama):
    """Restart service via systemctl"""
    print(f"🔄 Merestart {nama}...")
    result = subprocess.run(
        ["sudo", "systemctl", "restart", nama],
        capture_output=True, text=True
    )
    if result.returncode == 0:
        kirim_telegram(f"✅ *{nama}* berhasil direstart!")
    else:
        kirim_telegram(f"❌ Gagal restart *{nama}*: {result.stderr}")
    return result.returncode == 0

if __name__ == "__main__":
    print("🔄 Auto-Restart Monitor dimulai...")
    
    for svc in SERVICES:
        if not service_berjalan(svc):
            print(f"⚠️ {svc} MATI! Mencoba restart...")
            kirim_telegram(f"⚠️ *{svc}* tidak berjalan! Auto-restart...")
            restart_service(svc)
        else:
            print(f"✅ {svc} running")
```

### Jadwalin pake cron (cek tiap 2 menit):

```bash
*/2 * * * * cd /home/hermes/belajar_cloud/sesi9 && /usr/bin/python3 auto_restart.py
```

Edit crontab:
```bash
crontab -e
```

---

## 🤖 5. AI Agent untuk Cek Log & Rekomendasi Fix

Ini bagian paling keren — **AI Agent** yang baca log error terus kasih rekomendasi fix pake LLM (via API).

Bikin file `ai_agent_log.py`:

```python
#!/usr/bin/env python3
"""
AI Log Analyzer Agent
Baca log terakhir, terus minta AI kasih rekomendasi fix
Bisa pake OpenAI API, atau API lokal (Ollama, vLLM, dll)
"""

import os
import subprocess
import json
import requests
from dotenv import load_dotenv
from datetime import datetime, timedelta

load_dotenv()

# Konfigurasi — ganti sesuai setup lo
API_URL = os.getenv("AI_API_URL", "https://api.openai.com/v1/chat/completions")
API_KEY = os.getenv("AI_API_KEY", "sk-xxx")
MODEL = os.getenv("AI_MODEL", "gpt-3.5-turbo")
BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
CHAT_ID = os.getenv("TELEGRAM_CHAT_ID")

LOG_FILES = {
    "nginx": "/var/log/nginx/error.log",
    "mysql": "/var/log/mysql/error.log",
    "syslog": "/var/log/syslog",
    "auth": "/var/log/auth.log"
}

def kirim_telegram(pesan):
    """Kirim hasil analisa ke Telegram"""
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    payload = {
        "chat_id": CHAT_ID,
        "text": pesan,
        "parse_mode": "Markdown"
    }
    try:
        requests.post(url, json=payload, timeout=15)
    except Exception as e:
        print(f"Gagal kirim Telegram: {e}")

def baca_log_terakhir(filepath, baris=20):
    """Baca N baris terakhir dari file log"""
    if not os.path.exists(filepath):
        return f"[File tidak ditemukan: {filepath}]"
    result = subprocess.run(
        ["tail", "-n", str(baris), filepath],
        capture_output=True, text=True
    )
    return result.stdout.strip() or "[Kosong]"

def analisa_pake_ai(log_content, service_name):
    """Kirim log ke AI, minta analisa & rekomendasi fix"""
    
    prompt = f"""
Kamu adalah asisten DevOps AI. Analisa log error berikut dari service **{service_name}**.

LOG:
```
{log_content}
```

Jawab dalam bahasa Indonesia dengan format:
1. **Apa yang terjadi**: (jelaskan error dalam 1-2 kalimat)
2. **Tingkat keparahan**: (Critical / High / Medium / Low)
3. **Rekomendasi fix**: (langkah detail untuk fix)
4. **Command yang bisa dijalankan**: (kalau ada)
"""
    
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json"
    }
    
    payload = {
        "model": MODEL,
        "messages": [
            {"role": "system", "content": "Kamu adalah asisten DevOps AI yang membantu menganalisa log server."},
            {"role": "user", "content": prompt}
        ],
        "temperature": 0.3,
        "max_tokens": 500
    }
    
    try:
        resp = requests.post(API_URL, headers=headers, json=payload, timeout=30)
        resp.raise_for_status()
        result = resp.json()
        return result["choices"][0]["message"]["content"]
    except Exception as e:
        return f"❌ Gagal analisa AI: {e}"

def cek_semua_log():
    """Cek semua log file, kirim ke AI kalau ada error"""
    print("🔍 AI Agent: Menganalisa log server...")
    
    for service, log_path in LOG_FILES.items():
        print(f"  → Cek log {service}...")
        log_content = baca_log_terakhir(log_path, 15)
        
        # Skip kalau kosong atau gak ada error
        if log_content in ["[Kosong]", "[File tidak ditemukan: ...]"]:
            continue
        
        # Cek apakah ada indikasi error
        keywords = ["error", "fail", "fatal", "critical", "exception", "denied", "timeout"]
        if any(kw in log_content.lower() for kw in keywords):
            print(f"  ⚠️  Ada error di {service}! Minta AI analisa...")
            analisa = analisa_pake_ai(log_content, service)
            
            pesan = f"🤖 *AI Log Analysis — {service}*\n\n{analisa}"
            kirim_telegram(pesan)
            print(f"  ✅ Hasil analisa dikirim ke Telegram")
        else:
            print(f"  ✅ {service}: aman")

if __name__ == "__main__":
    cek_semua_log()
```

### Pake API lokal (Ollama):

Kalo lo punya Ollama di server, tinggal ganti `.env`:

```bash
AI_API_URL=http://localhost:11434/v1/chat/completions
AI_API_KEY=ollama  # Ollama gak perlu key, tapi isi aja bebas
AI_MODEL=llama3
```

### Jadwalin tiap jam via cron:

```bash
0 * * * * cd /home/hermes/belajar_cloud/sesi9 && /usr/bin/python3 ai_agent_log.py
```

---

## 🚀 6. All-in-One: Monitoring + AI + Telegram Satu Script

Bikin `super_monitor.py` yang ngegabungin semuanya:

```python
#!/usr/bin/env python3
"""
SUPER MONITOR — All in One
- Cek CPU, RAM, Disk, Network
- Cek service jalan atau mati
- Auto-restart yang mati
- Kirim alert ke Telegram
- Analisa log pake AI
"""

import psutil
import os
import time
import subprocess
import requests
from dotenv import load_dotenv
from datetime import datetime

load_dotenv()

BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")
CHAT_ID = os.getenv("TELEGRAM_CHAT_ID")
AI_API_URL = os.getenv("AI_API_URL", "http://localhost:11434/v1/chat/completions")
AI_API_KEY = os.getenv("AI_API_KEY", "ollama")
AI_MODEL = os.getenv("AI_MODEL", "llama3")

# Threshold
CPU_THRESHOLD = 80
RAM_THRESHOLD = 80
DISK_THRESHOLD = 90

# Service yang dimonitor
SERVICES = ["nginx", "mysql", "ssh"]

def kirim_telegram(pesan):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    try:
        requests.post(url, json={"chat_id": CHAT_ID, "text": pesan, "parse_mode": "Markdown"}, timeout=10)
    except Exception as e:
        print(f"Telegram send error: {e}")

def cek_resource():
    alert = []
    msg = f"📊 *Server Report* — {datetime.now().strftime('%Y-%m-%d %H:%M')}\n\n"
    
    cpu = psutil.cpu_percent(interval=1)
    msg += f"🖥️ CPU: {cpu}%"
    if cpu > CPU_THRESHOLD: 
        alert.append(f"⚠️ CPU {cpu}%")
        msg += " 🔴"
    msg += "\n"
    
    ram = psutil.virtual_memory()
    msg += f"💾 RAM: {ram.percent}% ({ram.used/1e9:.1f}/{ram.total/1e9:.1f} GB)"
    if ram.percent > RAM_THRESHOLD:
        alert.append(f"⚠️ RAM {ram.percent}%")
        msg += " 🔴"
    msg += "\n"
    
    disk = psutil.disk_usage('/')
    msg += f"💽 Disk: {disk.percent}% ({disk.used/1e9:.1f}/{disk.total/1e9:.1f} GB)"
    if disk.percent > DISK_THRESHOLD:
        alert.append(f"⚠️ Disk {disk.percent}%")
        msg += " 🔴"
    msg += "\n\n"
    
    # Cek service
    for svc in SERVICES:
        result = subprocess.run(["systemctl", "is-active", svc], capture_output=True, text=True)
        status = result.stdout.strip()
        if status == "active":
            msg += f"✅ {svc}: running\n"
        else:
            msg += f"❌ {svc}: MATI — restarting...\n"
            subprocess.run(["sudo", "systemctl", "restart", svc], capture_output=True, text=True)
            alert.append(f"❌ {svc} di-restart")
    
    if alert:
        msg += f"\n⚠️ *Alert:* {', '.join(alert)}"
    
    kirim_telegram(msg)
    return alert

if __name__ == "__main__":
    print("🚀 Super Monitor starting...")
    cek_resource()
```

### Jadwalin pake systemd timer (lebih proper):

Bikin file `/etc/systemd/system/super-monitor.service`:

```ini
[Unit]
Description=Super Monitor — AI Server Monitoring
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/bin/python3 /home/hermes/belajar_cloud/sesi9/super_monitor.py
WorkingDirectory=/home/hermes/belajar_cloud/sesi9
User=root
```

Bikin timer `/etc/systemd/system/super-monitor.timer`:

```ini
[Unit]
Description=Jalanin Super Monitor tiap 5 menit

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
```

Enable & start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable super-monitor.timer
sudo systemctl start super-monitor.timer
```

---

## 🧪 7. Uji Coba — Simulasi Serangan Buat Test

### a. Bikin CPU tinggi (stress test)

```bash
# Install stress tool
sudo apt install stress -y

# Bikin CPU 100% selama 30 detik
stress --cpu 4 --timeout 30

# Monitor Telegram — lo bakal dapet alert ⚠️
```

### b. Matiin service buat test auto-restart

```bash
sudo systemctl stop nginx
# Tunggu 2 menit... auto-restart bakal jalan, lo dapet notif ✅
```

### c. Bikin error di log

```bash
# Akses URL yang gak ada di Nginx
curl http://localhost/ga-da-ini

# Terus jalanin AI agent
python3 ai_agent_log.py
```

---

## 📊 8. Baca Output Monitoring

Kalau mau liat langsung di terminal (tanpa Telegram):

```python
# quick_check.py — liat status server langsung
import psutil

cpu = psutil.cpu_percent(interval=1)
ram = psutil.virtual_memory()
disk = psutil.disk_usage('/')
net = psutil.net_io_counters()

print(f"{'='*40}")
print(f"📊 STATUS SERVER")
print(f"{'='*40}")
print(f"CPU   : {cpu}%")
print(f"RAM   : {ram.percent}% ({ram.used/1e9:.1f}/{ram.total/1e9:.1f} GB)")
print(f"Disk  : {disk.percent}% ({disk.used/1e9:.1f}/{disk.total/1e9:.1f} GB)")
print(f"Net   : ↑{net.bytes_sent/1e6:.1f}MB ↓{net.bytes_recv/1e6:.1f}MB")
print(f"{'='*40}")
```

Jalanin:

```bash
python3 quick_check.py
```

---

## 🧠 Ringkasan — Yang Lo Kuasai Setelah Ini

| Skill | Udah Bisa? |
|-------|-----------|
| ✅ Baca resource server pake psutil | CPU / RAM / Disk / Network |
| ✅ Kirim alert ke Telegram Bot | Python + Requests |
| ✅ Auto-restart service mati | systemctl + cron |
| ✅ AI Log Analyzer Agent | LLM API buat analisa error & rekomendasi fix |
| ✅ Systemd timer buat scheduling | production-grade |
| ✅ Simulasi & test monitoring | stress test + service stop |

---

## 🐳 BONUS: Monitoring pake Docker

Kalo lo jalanin service pake Docker:

```python
import subprocess
import json

def cek_docker_container(nama):
    """Cek status container Docker"""
    result = subprocess.run(
        ["docker", "ps", "--filter", f"name={nama}", "--format", "{{.Status}}"],
        capture_output=True, text=True
    )
    return result.stdout.strip()

def restart_docker_container(nama):
    """Restart container Docker"""
    subprocess.run(["docker", "restart", nama])
```

---

## 📚 Referensi

- [psutil documentation](https://psutil.readthedocs.io/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Ollama — Local LLM](https://ollama.com/)
- [systemd timer tutorial](https://www.freedesktop.org/software/systemd/man/systemd.timer.html)

---

> **Next: Sesi 11 — Wazuh SIEM (Security Monitoring)**
> Dari monitoring resource, kita naik ke level security. SIEM kayak CCTV + satpam buat server lo. 🔐
