# SESI 5: DEPLOY WEB SERVER & CONTAINER (Nginx, PHP, Docker)

> **Penulis:** Hermes AI — untuk Inko, Staf PA Amuntai
> **Level:** Beginner–Intermediate
> **Gaya:** Santai, analogi, langsung praktek

---

## 📌 Daftar Isi

1. [Analogi Docker: Kontainer Pengiriman vs VM = Rumah Kontrakan](#1-analogi-docker-kontainer-pengiriman-vs-vm--rumah-kontrakan)
2. [Remote Server via SSH](#2-remote-server-via-ssh)
3. [Step-by-Step: Install LEMP Stack (Nginx + PHP + MySQL + phpMyAdmin)](#3-step-by-step-install-lemp-stack-nginx--php--mysql--phpmyadmin)
4. [Step-by-Step: Install WordPress + Virtualhost + HTTPS](#4-step-by-step-install-wordpress--virtualhost--https)
5. [Konfigurasi Cloudflare — DNS & SSL Full Strict](#5-konfigurasi-cloudflare--dns--ssl-full-strict)
6. [Docker: Install, Pull Image, Run Container](#6-docker-install-pull-image-run-container)
7. [Dockerfile Custom — Monolith: SSH + Apache2 Auto-Start](#7-dockerfile-custom--monolith-ssh--apache2-auto-start)
8. [Hardening PHP — Anti Shell & Disable Function](#8-hardening-php--anti-shell--disable-function)
9. [Firewall UFW, Portsentry, Fail2ban](#9-firewall-ufw-portsentry-fail2ban)
10. [Cheatsheet Perintah](#10-cheatsheet-perintah)

---

## 1. Analogi Docker: Kontainer Pengiriman vs VM = Rumah Kontrakan

### 🐳 Docker = Kontainer Pengiriman

Bayangkan kamu mau kirim barang ke luar negeri. Ada 2 cara:

| Cara | Analogi | Penjelasan |
|------|---------|------------|
| **Docker** | Kontainer pengiriman standar | Semua barang (app + dependensi) dimasukkan dalam satu kotak standar. Kotaknya ringan, bisa ditumpuk, dan ukurannya sama di mana-mana. Bisa jalan di kapal, truk, atau kereta. |
| **VM** | Rumah kontrakan lengkap | Kamu sewa satu rumah (OS sendiri). Ada dapur, kamar mandi, listrik sendiri. Berat, tapi lebih terisolasi. |

```
                    VM                           DOCKER
┌─────────────────────────┐    ┌─────────────────────────┐
│  ┌─────┐ ┌─────┐ ┌────┐ │    │  ┌─────┐ ┌─────┐ ┌────┐ │
│  │ App │ │ App │ │ App│ │    │  │ App │ │ App │ │ App│ │
│  ├─────┤ ├─────┤ ├────┤ │    │  ├─────┤ ├─────┤ ├────┤ │
│  │ OS 1│ │ OS 2│ │OS 3│ │    │  │ Bins│ │ Bins│ │Bins│ │
│  └──┬──┘ └──┬──┘ └──┬──┘ │    │  └──┬──┘ └──┬──┘ └──┬──┘ │
│     └───┬───┘        │    │    │     └───┬───┘        │    │
│         │            │    │    │         │            │    │
│  ┌──────┴────────────┴──┐ │    │  ┌──────┴────────────┴──┐ │
│  │   HYPERVISOR         │ │    │  │   DOCKER ENGINE      │ │
│  │   (VM manager)       │ │    │  │   (container runtime)│ │
│  └──────────┬───────────┘ │    │  └──────────┬───────────┘ │
│             │             │    │             │             │
│  ┌──────────┴───────────┐ │    │  ┌──────────┴───────────┐ │
│  │   HOST OS            │ │    │  │   HOST OS            │ │
│  └──────────────────────┘ │    │  └──────────────────────┘ │
└───────────────────────────┘    └───────────────────────────┘
  🔴 Berat (GB)                     🟢 Ringan (MB)
  🔴 Boot lama (menit)              🟢 Start cepet (detik)
  🔴 Makan RAM gede                 🟢 Hemat RAM
  🟢 Isolasi kuat                   🟡 Isolasi cukup
```

### 🔄 Analogi Lebih Sederhana

**VM** = Kamu kontrak rumah. Setiap rumah punya:
- Fondasi sendiri (OS)
- Pintu sendiri (port)
- Alamat sendiri (IP)
- Kamar mandi sendiri (resource)
- Kalau mau pindah, bawa semua furniture — berat!

**Docker** = Kamu sewa kontainer di kapal:
- Semua kontainer pakai kapal yang sama (OS host)
- Tapi isi kontainer kamu tidak tercampur dengan kontainer lain
- Kalau mau pindah, kontainer tinggal diangkat — ringan!
- Startup cuma 1-2 detik

**PENTING:** Docker BUKAN VM! Docker adalah **proses terisolasi** di OS yang sama.

---

## 2. Remote Server via SSH

### 2.1 Koneksi Pertama ke VPS

```
ssh root@IP_VPS_ANDA
```

Contoh:

```
ssh root@103.xxx.xxx.xxx
```

### 2.2 Bikin User Baru (Jangan Pakai root!)

```
adduser inko
usermod -aG sudo inko
su - inko
```

### 2.3 Setup SSH Key (Biar Gak Perlu Password)

Di **laptop kamu**:

```
ssh-keygen -t ed25519 -C "inko@pa-amuntai"
```

Copy public key ke server:

```
ssh-copy-id inko@103.xxx.xxx.xxx
```

Atau manual:

```
cat ~/.ssh/id_ed25519.pub
```

Lalu di server:

```
echo "isi_dari_public_key" >> ~/.ssh/authorized_keys
```

### 2.4 Matikan Login Password (Lebih Aman)

```
sudo nano /etc/ssh/sshd_config
```

Ubah:

```
PasswordAuthentication no
PermitRootLogin prohibit-password
```

Restart SSH:

```
sudo systemctl restart sshd
```

---

## 3. Step-by-Step: Install LEMP Stack (Nginx + PHP + MySQL + phpMyAdmin)

> **LEMP** = **L**inux + **E**nginx (Nginx) + **M**ySQL + **P**HP

### 3.1 Update System

```
sudo apt update && sudo apt upgrade -y
```

### 3.2 Install Nginx

```
sudo apt install nginx -y
```

Cek:

```
sudo systemctl status nginx
```

Buka browser: `http://IP_VPS_ANDA` — harusnya muncul halaman **Welcome to nginx**.

### 3.3 Install PHP-FPM

```
sudo apt install php-fpm php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
```

Cek versi:

```
php -v
```

Cek service:

```
sudo systemctl status php8.3-fpm
```

> **Catatan:** Versi PHP mungkin berbeda (8.1, 8.2, 8.3). Sesuaikan dengan yang terinstall.

### 3.4 Konfigurasi Nginx + PHP

Buat file konfigurasi default:

```
sudo nano /etc/nginx/sites-available/default
```

Isi:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.php index.html index.htm;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

Test config:

```
sudo nginx -t
```

Reload:

```
sudo systemctl reload nginx
```

### 3.5 Install MySQL (MariaDB)

```
sudo apt install mariadb-server -y
```

Amankan database:

```
sudo mysql_secure_installation
```

Ikuti petunjuk:
- Set root password? **Yes**
- Remove anonymous users? **Yes**
- Disallow root login remotely? **Yes**
- Remove test database? **Yes**
- Reload privilege tables? **Yes**

Buat database & user:

```
sudo mysql -u root
```

Di dalam MySQL:

```sql
CREATE DATABASE inko_db;
CREATE USER 'inko'@'localhost' IDENTIFIED BY 'password_kuat_123';
GRANT ALL PRIVILEGES ON inko_db.* TO 'inko'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 3.6 Install phpMyAdmin

```
sudo apt install phpmyadmin -y
```

Pas proses install:
- Pilih web server: **apache2** (biarkan) → nanti kita atur manual untuk Nginx
- Konfigurasi database: **Yes**
- Password untuk phpmyadmin: isi sendiri

Buat symlink untuk Nginx:

```
sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin
```

Akses di browser: `http://IP_VPS_ANDA/phpmyadmin`

Kalau error 403, tambahkan di config Nginx:

```nginx
location /phpmyadmin {
    root /usr/share/;
    index index.php index.html;
    location ~ ^/phpmyadmin/(.+\.php)$ {
        try_files $uri =404;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

---

## 4. Step-by-Step: Install WordPress + Virtualhost + HTTPS

### 4.1 Download WordPress

```
cd /var/www
sudo wget https://wordpress.org/latest.tar.gz
sudo tar -xzf latest.tar.gz
sudo mv wordpress blog.pa-amuntai.com
sudo rm latest.tar.gz
```

Kasih permission:

```
sudo chown -R www-data:www-data /var/www/blog.pa-amuntai.com
sudo find /var/www/blog.pa-amuntai.com -type d -exec chmod 755 {} \;
sudo find /var/www/blog.pa-amuntai.com -type f -exec chmod 644 {} \;
```

### 4.2 Buat Virtualhost WordPress

```
sudo nano /etc/nginx/sites-available/blog.pa-amuntai.com
```

Isi:

```nginx
server {
    listen 80;
    listen [::]:80;

    root /var/www/blog.pa-amuntai.com;
    index index.php index.html;

    server_name blog.pa-amuntai.com;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }

    location = /wp-admin/install.php {
        deny all;
    }
}
```

Aktifkan site:

```
sudo ln -s /etc/nginx/sites-available/blog.pa-amuntai.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 4.3 Setup WordPress via Browser

1. Buka `http://blog.pa-amuntai.com`
2. Pilih bahasa
3. Isi database info:
   - **Database Name:** inko_db
   - **Username:** inko
   - **Password:** password_kuat_123
   - **Database Host:** localhost
4. Klik **Run the installation**
5. Isi judul site, username admin, email

### 4.4 HTTPS dengan Let's Encrypt (SSL Gratis)

```
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d blog.pa-amuntai.com
```

Ikuti wizard:
- Masukin email
- Setujui terms
- Pilih redirect HTTP ke HTTPS (opsi 2)

Setelah selesai, coba akses: `https://blog.pa-amuntai.com`

Auto-renew cert (setiap 90 hari):

```
sudo certbot renew --dry-run
```

---

## 5. Konfigurasi Cloudflare — DNS & SSL Full Strict

### 5.1 Apa Itu Cloudflare?

**Analogi:** Cloudflare itu seperti **satpam + posko bantuan** di depan gedung kamu.
- **DNS:** Buku telepon raksasa yang tahu alamat server kamu
- **SSL:** Mengamankan percakapan antara pengunjung dan server
- **CDN:** Menyimpan salinan website di banyak tempat biar cepat diakses
- **DDoS Protection:** Satpam yang menghalau preman

```
Pengunjung                    Cloudflare                     Server Kamu
┌─────┐    HTTPS request      ┌────────┐    HTTPS request    ┌──────┐
│ User │ ────────────────────▶│  Proxy │────────────────────▶│Nginx │
│      │ ◀────────────────────│  Cache │◀────────────────────│:443  │
└─────┘    HTTPS response     └────────┘    HTTPS response   └──────┘
                                     │
                            ✅ SSL FULL STRICT
                            🔥 DDoS Protection
                            🚀 CDN Cache
```

### 5.2 Setup DNS di Cloudflare

1. **Daftar/Akun** di [cloudflare.com](https://cloudflare.com)
2. **Add Site** → masukkan domain kamu (contoh: pa-amuntai.com)
3. Cloudflare akan scan DNS records yang sudah ada
4. Tambahkan record:

| Type | Name | Content (IP Server Kamu) | Proxy |
|------|------|--------------------------|-------|
| **A** | `@` | `103.xxx.xxx.xxx` | ✅ Proxied (orange cloud) |
| **A** | `blog` | `103.xxx.xxx.xxx` | ✅ Proxied |
| **CNAME** | `www` | `pa-amuntai.com` | ✅ Proxied |

5. **Ganti Nameserver** di registrar domain (Niagahoster, DomaiNesia, dll) dengan nameserver dari Cloudflare

### 5.3 SSL/TLS Setting di Cloudflare

Di dashboard Cloudflare → **SSL/TLS**:

1. Pilih mode **Full (Strict)** — artinya:
   - Koneksi user → Cloudflare: ✅ HTTPS
   - Koneksi Cloudflare → server kamu: ✅ HTTPS
   - Server kamu HARUS punya SSL certificate valid

2. Di bagian **Edge Certificates**:
   - **Always Use HTTPS:** ON
   - **Automatic HTTPS Rewrites:** ON
   - **Minimum TLS Version:** 1.2

### 5.4 Konfigurasi Server untuk Full Strict

Karena Cloudflare Full Strict butuh HTTPS dari Cloudflare ke server, kamu perlu **Origin Certificate** atau **Universal SSL**.

**Cara 1: Gunakan Origin Certificate (rekomendasi)**

Di Cloudflare → SSL/TLS → Origin Server → **Create Certificate**:
- Private key type: RSA
- Hostname: `pa-amuntai.com` dan `*.pa-amuntai.com`
- Validity: 15 years

Copy hasilnya:

**Origin Certificate** → simpan di `/etc/ssl/certs/origin.pem`
**Private Key** → simpan di `/etc/ssl/private/origin.key`

Update konfigurasi Nginx:

```
sudo nano /etc/nginx/sites-available/blog.pa-amuntai.com
```

```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;

    ssl_certificate /etc/ssl/certs/origin.pem;
    ssl_certificate_key /etc/ssl/private/origin.key;

    root /var/www/blog.pa-amuntai.com;
    index index.php index.html;

    server_name blog.pa-amuntai.com;

    # ... sisanya sama seperti sebelumnya ...
}
```

Restart Nginx:

```
sudo nginx -t && sudo systemctl reload nginx
```

**Cara 2: Gunakan Let's Encrypt + Cloudflare Proxy**

Kalau pakai Let's Encrypt dulu, pastikan:
- DNS record di Cloudflare: **DNS Only** (grey cloud) saat membuat certificate
- Setelah certificate jadi, ubah ke **Proxied** (orange cloud)
- Atur SSL/TLS mode ke **Full (Strict)**

---

## 6. Docker: Install, Pull Image, Run Container

### 6.1 Install Docker

```
# Install dependensi
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y

# Tambah GPG key Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Tambah repository Docker
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io -y
```

Cek:

```
sudo docker --version
sudo systemctl status docker
```

### 6.2 Tambah User ke Group Docker (Biar Gak Perlu `sudo`)

```
sudo usermod -aG docker $USER
```

> **PENTING:** Logout lalu login lagi biar perubahan berlaku. Atau jalankan `newgrp docker`.

Cek:

```
docker ps
```

### 6.3 Docker Pull — Download Image

**Analogi:** Seperti kamu download installer aplikasi dari toko.

```
# Download image Nginx
docker pull nginx:latest

# Download image Ubuntu
docker pull ubuntu:22.04

# Download image MySQL
docker pull mysql:8.0

# Download image PHP
docker pull php:8.2-fpm
```

Lihat image yang sudah didownload:

```
docker images
```

### 6.4 Docker Run — Jalankan Container

**Analogi:** Seperti kamu install dan jalankan aplikasi.

```
# Jalankan Nginx di port 8080
docker run -d \
    --name web-nginx \
    -p 8080:80 \
    nginx:latest
```

Penjelasan:
- `-d` = background (detached)
- `--name web-nginx` = kasih nama containernya
- `-p 8080:80` = port host:port container
- `nginx:latest` = image yang dipakai

Cek:

```
docker ps
```

Buka browser: `http://IP_VPS_ANDA:8080`

### 6.5 Docker Run Lainnya

```
# Ubuntu interaktif
docker run -it --name ubuntu-test ubuntu:22.04 bash

# MySQL dengan password
docker run -d \
    --name db-mysql \
    -e MYSQL_ROOT_PASSWORD=rahasia123 \
    -p 3306:3306 \
    mysql:8.0
```

### 6.6 Docker Exec — Masuk ke Container

**Analogi:** Seperti kamu masuk ke dalam ruangan container.

```
# Masuk ke container Nginx
docker exec -it web-nginx bash

# Kalau bash tidak ada, coba sh
docker exec -it web-nginx sh
```

Di dalam container, coba:

```
ls /usr/share/nginx/html/
cat /etc/nginx/nginx.conf
exit
```

### 6.7 Docker Stop, Start, Remove

```
# Stop container
docker stop web-nginx

# Start container yang sudah distop
docker start web-nginx

# Hapus container (harus distop dulu)
docker rm web-nginx

# Hapus container paksa (stop + remove)
docker rm -f web-nginx

# Hapus image
docker rmi nginx:latest
```

### 6.8 Docker Logs & Stats

```
# Lihat log container
docker logs web-nginx

# Ikuti log live
docker logs -f web-nginx

# Lihat resource yang dipakai
docker stats
```

---

## 7. Dockerfile Custom — Monolith: SSH + Apache2 Auto-Start

### 7.1 Apa Itu Dockerfile?

**Analogi:** Seperti resep masakan. Kamu tulis bahan-bahannya (base image), cara memasaknya (RUN command), dan apa yang harus dilakukan saat disajikan (CMD/ENTRYPOINT).

```
Dockerfile = Resep Masakan
──────────────────────────
BASE: Ubuntu 22.04       →  dari dapur (Docker Hub)
RUN: apt install apache2 →  masak bahan
COPY: index.html         →  tambah topping
CMD: start apache2       →  sajikan
```

### 7.2 Buat Dockerfile Monolith

Buat folder project:

```
mkdir ~/monolith-container
cd ~/monolith-container
nano Dockerfile
```

Isi Dockerfile:

```dockerfile
# === BASE IMAGE ===
FROM ubuntu:22.04

# === LABEL ===
LABEL maintainer="inko@pa-amuntai.com"
LABEL description="Monolith container: SSH + Apache2"

# === SUPPRESS INTERAKTIF (biar install otomatis) ===
ENV DEBIAN_FRONTEND=noninteractive

# === INSTALL PACKAGES ===
RUN apt update && apt install -y \
    apache2 \
    openssh-server \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*

# === BUAT DIREKTORI UNTUK SSH ===
RUN mkdir /var/run/sshd

# === SET PASSWORD ROOT (untuk SSH) ===
RUN echo 'root:Admin123' | chpasswd

# === KONFIGURASI SSH ===
RUN sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
RUN sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config

# === COPY FILE WEB ===
COPY index.html /var/www/html/

# === EXPOSE PORT ===
EXPOSE 80 22

# === START BOTH SERVICES ===
CMD ["sh", "-c", "service apache2 start && /usr/sbin/sshd -D"]
```

### 7.3 Buat File HTML Sederhana

```
nano index.html
```

```html
<!DOCTYPE html>
<html>
<head>
    <title>Monolith Container</title>
    <style>
        body { font-family: Arial; text-align: center; padding: 100px; background: #1a1a2e; color: #eee; }
        h1 { color: #e94560; }
        .container { background: #16213e; padding: 50px; border-radius: 20px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 Monolith Container Berjalan!</h1>
        <p>Ini adalah container dengan Apache2 + SSH</p>
        <p>Dibuat oleh <strong>Inko — PA Amuntai</strong></p>
        <hr>
        <p>SSH: <code>ssh root@IP_VPS -p PORT_SSH</code></p>
        <p>Web: <code>http://IP_VPS:PORT_WEB</code></p>
    </div>
</body>
</html>
```

### 7.4 Build Docker Image

```
docker build -t monolith-app:v1 .
```

Penjelasan:
- `-t monolith-app:v1` = tag image (nama:versi)
- `.` = directory yang ada Dockerfile-nya

Cek hasil build:

```
docker images
```

### 7.5 Jalankan Container Monolith

```
docker run -d \
    --name monolith1 \
    -p 8080:80 \
    -p 2222:22 \
    monolith-app:v1
```

Cek:

```
docker ps
```

### 7.6 Test Container

**Test Web:**

```
curl http://localhost:8080
```

Atau buka browser: `http://IP_VPS_ANDA:8080`

**Test SSH:**

```
ssh root@IP_VPS_ANDA -p 2222
```

Password: `Admin123`

### 7.7 Docker Build & Run dalam Satu Baris

Atau biar lebih praktis, kamu bisa buat script:

```
nano run-monolith.sh
```

```bash
#!/bin/bash
docker build -t monolith-app:v1 .
docker rm -f monolith1 2>/dev/null
docker run -d \
    --name monolith1 \
    -p 8080:80 \
    -p 2222:22 \
    monolith-app:v1
echo "✅ Container monolith1 jalan di port 8080 (web) dan 2222 (SSH)"
```

Jalankan:

```
chmod +x run-monolith.sh
./run-monolith.sh
```

---

## 8. Hardening PHP — Anti Shell & Disable Function

### 8.1 Kenapa Hardening PHP?

**Analogi:** Bayangkan PHP itu seperti **dapur restoran**. Kalau dapur tidak dikunci, orang bisa masuk, ambil pisau, dan bikin onar. Hardening adalah cara mengunci dapur — hanya koki resmi yang bisa mengakses alat-alat berbahaya.

**Ancaman:**
- **Web Shell** — file PHP jahat yang memberi attacker akses ke server
- **File Upload Backdoor** — user upload file PHP berbahaya
- **Remote Code Execution** — attacker menjalankan perintah di server

### 8.2 Edit php.ini

Cari file php.ini:

```
php --ini
sudo nano /etc/php/8.3/fpm/php.ini
```

### 8.3 Disable Function Berbahaya

Cari baris `disable_functions` dan isi:

```
disable_functions = exec, system, shell_exec, passthru, popen, proc_open, pcntl_exec, eval, assert, phpinfo, show_source, highlight_file, file_get_contents_remote, curl_exec_remote
```

Penjelasan:

| Function | Kenapa Diblokir |
|----------|-----------------|
| `exec` | Menjalankan perintah sistem |
| `system` | Sama kayak exec, tapi output langsung ditampilkan |
| `shell_exec` | Menjalankan shell command |
| `passthru` | Menjalankan perintah dan output mentah |
| `popen` | Membuka pipe ke proses |
| `proc_open` | Eksekusi proses lanjutan |
| `pcntl_exec` | Eksekusi program |
| `eval` | Menjalankan string sebagai PHP code — **sangat berbahaya!** |
| `assert` | Bisa dipakai untuk mengeksekusi kode |
| `phpinfo` | Memberi terlalu banyak info tentang server |
| `show_source` | Menampilkan source code file PHP |
| `highlight_file` | Sama, menampilkan source code |

### 8.4 Batasi Upload Size & Execution Time

```
; Maksimal upload file
upload_max_filesize = 2M
post_max_size = 8M

; Biar script PHP tidak jalan terus
max_execution_time = 30
max_input_time = 30

; Batasi memory
memory_limit = 128M
```

### 8.5 Matikan PHP Info Leakage

```
; Jangan tampilkan versi PHP di header
expose_php = Off

; Jangan tampilkan error di produksi
display_errors = Off
display_startup_errors = Off

; Tapi log error tetap dicatat
log_errors = On
error_log = /var/log/php_errors.log
```

### 8.6 Proteksi Upload Directory

Bikin file `.htaccess` di folder uploads WordPress:

```
sudo nano /var/www/blog.pa-amuntai.com/wp-content/uploads/.htaccess
```

```apache
<Files *.php>
    deny from all
</Files>
```

Atau lebih ketat:

```apache
# Blokir semua eksekusi PHP di folder uploads
<FilesMatch "\.(php|php3|php4|phtml|pht)$">
    deny from all
</FilesMatch>
```

### 8.7 Tambahkan di Nginx (Proteksi Ekstra)

Di konfigurasi virtualhost:

```nginx
# Blokir akses ke file sensitif
location ~* /(wp-config\.php|readme\.html|license\.txt) {
    deny all;
}

# Blokir akses ke folder .git
location ~ /\.git {
    deny all;
}

# Blokir akses ke folder wp-content/uploads PHP
location ~* /wp-content/uploads/.*\.php$ {
    deny all;
}
```

### 8.8 Restart PHP

```
sudo systemctl restart php8.3-fpm
```

---

## 9. Firewall UFW, Portsentry, Fail2ban

### 9.1 UFW — Uncomplicated Firewall

**Analogi:** UFW itu seperti **satpam sederhana** di pintu masuk. Tinggal bilang "buka port ini, tutup port itu" — simpel.

**Install UFW:**

```
sudo apt install ufw -y
```

**Set Default: Blokir Semua, Buka yang Diperlukan**

```
# Default: blokir semua incoming, allow semua outgoing
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Allow Port yang Dipakai:**

```
# SSH
sudo ufw allow 22/tcp

# Web Server
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# phpMyAdmin (kalau perlu dari luar)
sudo ufw allow 8443/tcp

# Docker Container Ports
sudo ufw allow 8080/tcp
sudo ufw allow 2222/tcp
```

**Aktifkan UFW:**

```
sudo ufw enable
```

**Cek Status:**

```
sudo ufw status verbose
```

Hasilnya akan seperti:

```
Status: active
To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
22/tcp (v6)                ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
443/tcp (v6)               ALLOW       Anywhere (v6)
```

**Deny IP Tertentu:**

```
sudo ufw deny from 103.235.46.0/24
sudo ufw deny from 185.220.101.0/24
```

**Hapus Rule:**

```
# Cek nomor rule
sudo ufw status numbered

# Hapus rule nomor 3
sudo ufw delete 3
```

**Matikan Sementara & Nyalakan Lagi:**

```
sudo ufw disable
sudo ufw enable
```

### 9.2 Portsentry — Pendeteksi Port Scanning

**Analogi:** Portsentry itu seperti **sensor gerak**. Kalau ada maling (scanner) coba-coba buka pintu (port), sensor bunyi dan otomatis mengunci (block IP).

**Install:**

```
sudo apt install portsentry -y
```

**Konfigurasi:**

```
sudo nano /etc/portsentry/portsentry.conf
```

Ubah mode ke TCP:

```
TCP_MODE=atcp
UDP_MODE=audp
```

Aktifkan blocking otomatis:

```
# Cari dan aktifkan (hapus tanda #)
BLOCK_UDP="1"
BLOCK_TCP="1"
```

Metode blocking (pilih salah satu):

```
# Opsi 1: via firewall (iptables) — REKOMENDASI
KILL_ROUTE="/sbin/iptables -I INPUT -s $TARGET$ -j DROP"

# Opsi 2: via hosts.deny
# KILL_HOSTS_DENY="ALL: $TARGET$"
```

**Restart Portsentry:**

```
sudo systemctl restart portsentry
sudo systemctl enable portsentry
```

**Cek log:**

```
sudo tail -f /var/log/syslog | grep portsentry
```

### 9.3 Fail2ban — Proteksi SSH Brute Force

**Analogi:** Fail2ban itu seperti **satpam yang mencatat** setiap orang yang salah ketik password 3 kali, lalu mengusir mereka keluar kompleks (block IP) selama beberapa jam.

**Install:**

```
sudo apt install fail2ban -y
```

**Buat Konfigurasi Lokal (Jangan Edit file asli):**

```
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo nano /etc/fail2ban/jail.local
```

**Konfigurasi Dasar untuk SSH:**

```ini
[DEFAULT]
# Waktu banned (dalam detik). 3600 = 1 jam
bantime = 3600

# Jumlah percobaan sebelum dibanned
maxretry = 5

# Jendela waktu (dalam detik). 
findtime = 600

# Kirim email (opsional)
destemail = admin@pa-amuntai.com
action = %(action_mw)s

[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 7200
```

**Konfigurasi untuk Nginx (Proteksi Web):**

```ini
[nginx-http-auth]
enabled = true
port = http,https
filter = nginx-http-auth
logpath = /var/log/nginx/error.log
maxretry = 3
bantime = 3600

[nginx-botsearch]
enabled = true
filter = nginx-botsearch
logpath = /var/log/nginx/access.log
maxretry = 2
bantime = 86400
```

**Restart Fail2ban:**

```
sudo systemctl restart fail2ban
sudo systemctl enable fail2ban
```

**Cek Status Fail2ban:**

```
# Status semua jail
sudo fail2ban-client status

# Status jail SSH
sudo fail2ban-client status sshd

# Lihat IP yang dibanned
sudo iptables -L -n | grep f2b
```

**Unban IP (kalau ke-ban sendiri):**

```
sudo fail2ban-client set sshd unbanip 103.xxx.xxx.xxx
```

**Test Fail2ban (simulasi brute force dari laptop kamu):**

Di laptop:

```
# Coba SSH dengan password salah 4 kali
ssh admin@IP_VPS_ANDA
ssh admin@IP_VPS_ANDA
ssh admin@IP_VPS_ANDA
ssh admin@IP_VPS_ANDA
```

Di server, cek:

```
sudo fail2ban-client status sshd
```

---

## 10. Cheatsheet Perintah

### 🔹 SSH

| Perintah | Fungsi |
|----------|--------|
| `ssh user@IP` | Konek ke server |
| `ssh user@IP -p 2222` | Konek ke port non-default |
| `ssh-keygen -t ed25519` | Buat SSH key |
| `ssh-copy-id user@IP` | Copy public key ke server |
| `scp file.txt user@IP:/home/user/` | Copy file ke server |

### 🔹 Nginx

| Perintah | Fungsi |
|----------|--------|
| `sudo nginx -t` | Cek konfigurasi |
| `sudo systemctl reload nginx` | Reload konfigurasi |
| `sudo systemctl restart nginx` | Restart Nginx |
| `sudo systemctl status nginx` | Cek status |
| `sudo tail -f /var/log/nginx/access.log` | Lihat log akses live |
| `sudo tail -f /var/log/nginx/error.log` | Lihat log error |

### 🔹 PHP

| Perintah | Fungsi |
|----------|--------|
| `php -v` | Cek versi PHP |
| `php -m` | Lihat module terinstall |
| `sudo systemctl restart php8.3-fpm` | Restart PHP-FPM (sesuaikan versi) |

### 🔹 MySQL

| Perintah | Fungsi |
|----------|--------|
| `sudo mysql -u root` | Masuk MySQL sebagai root |
| `SHOW DATABASES;` | Lihat semua database |
| `CREATE DATABASE nama;` | Buat database baru |
| `SHOW TABLES;` | Lihat tabel di database |
| `EXIT;` | Keluar dari MySQL |
| `mysqldump -u root db_name > backup.sql` | Backup database |

### 🔹 Docker

| Perintah | Fungsi |
|----------|--------|
| `docker ps` | Lihat container berjalan |
| `docker ps -a` | Lihat semua container (termasuk yang mati) |
| `docker images` | Lihat semua image |
| `docker pull nginx:latest` | Download image |
| `docker run -d --name web -p 80:80 nginx` | Jalankan container |
| `docker exec -it web bash` | Masuk ke container |
| `docker logs -f web` | Ikuti log container |
| `docker stop web` | Stop container |
| `docker rm web` | Hapus container |
| `docker rm -f $(docker ps -aq)` | Hapus semua container |
| `docker rmi nginx:latest` | Hapus image |
| `docker build -t myapp:v1 .` | Build image dari Dockerfile |
| `docker system df` | Cek penggunaan disk Docker |

### 🔹 UFW

| Perintah | Fungsi |
|----------|--------|
| `sudo ufw status verbose` | Cek status & rules |
| `sudo ufw enable` | Aktifkan firewall |
| `sudo ufw disable` | Matikan firewall |
| `sudo ufw allow 80/tcp` | Buka port 80 |
| `sudo ufw deny 23/tcp` | Blokir port 23 |
| `sudo ufw deny from 1.2.3.4` | Blokir IP tertentu |
| `sudo ufw delete 3` | Hapus rule nomor 3 |
| `sudo ufw reset` | Reset semua rules |

### 🔹 Fail2ban

| Perintah | Fungsi |
|----------|--------|
| `sudo fail2ban-client status` | Lihat status semua jail |
| `sudo fail2ban-client status sshd` | Lihat status jail SSH |
| `sudo fail2ban-client set sshd unbanip 1.2.3.4` | Unban IP |
| `sudo systemctl restart fail2ban` | Restart Fail2ban |
| `sudo tail -f /var/log/fail2ban.log` | Lihat log Fail2ban |
| `sudo iptables -L -n \| grep f2b` | Lihat IP yang dibanned di iptables |

### 🔹 System

| Perintah | Fungsi |
|----------|--------|
| `htop` | Monitor resource real-time |
| `df -h` | Cek penggunaan disk |
| `free -m` | Cek RAM |
| `uptime` | Lihat uptime server |
| `who` | Siapa yang login |
| `last` | Log login terakhir |
| `journalctl -xe` | Lihat system log |

---

## 🧠 Ringkasan Sesi 5

| Konsep | Intinya |
|--------|---------|
| **Docker** | Kontainer ringan vs VM = rumah kontrakan |
| **LEMP Stack** | Linux + Nginx + MySQL + PHP untuk hosting web |
| **WordPress** | CMS paling populer, tinggal install di LEMP |
| **Cloudflare** | Satpam + CDN + SSL — proteksi dan percepat website |
| **SSL Full Strict** | Encrypt dari user → Cloudflare → Server |
| **Dockerfile** | Resep untuk membuat image Docker kustom |
| **Hardening PHP** | Kunci function berbahaya biar tidak disusupi shell |
| **UFW** | Satpam simpel untuk buka/tutup port |
| **Fail2ban** | Otomatis block IP yang mencoba brute force |
| **Portsentry** | Deteksi port scanning |

---

> **Langkah Selanjutnya:** Praktikkan semua perintah di atas di VPS kamu!
> Mulai dari yang termudah: install LEMP → deploy WordPress → hardening → Docker.

---

*Dibuat dengan ❤️ oleh Hermes AI untuk Cloud Engineer Bootcamp — PA Amuntai*
