# Moodle Migration and Monitoring Automation — Server A

Repository ini mengotomatisasi deployment infrastruktur Server A, migrasi Moodle, website statis, DNS, dan monitoring menggunakan Ansible.

Server A merupakan satu-satunya target deployment dalam repository ini. Server B hanya digunakan sebagai peer monitoring dan tidak dikelola oleh Ansible pada repository ini.

> **Penting:** Restore Moodle mengubah direktori aplikasi dan mengimpor SQL ke database tujuan. Jalankan hanya pada Server A yang memang disiapkan untuk migrasi. Pastikan backup rollback tersedia dan sudah diverifikasi. Restore belum menyediakan rollback otomatis jika proses gagal di tengah jalan.

---

## 0. Konfigurasi IP Server

Sebelum menjalankan Ansible, pastikan IP Server A sudah dikonfigurasi dan dapat diakses dari control node.

Konfigurasi jaringan saat ini:

| Host | IP Address | Subnet |
|---|---|---|
| Server A | `10.10.10.20` | `10.10.10.0/24` |
| Server B | `10.10.10.10` | `10.10.10.0/24` |

### 0.1. Periksa konfigurasi jaringan

Jalankan pada Server A:

```bash
ip -br addr
ip route
ls -l /etc/netplan/
sudo netplan get
```

Konfigurasi Netplan Server A pada lingkungan pengujian saat ini berada di:

```text
/etc/netplan/00-installer-config.yaml
```

Konfigurasi yang digunakan:

```yaml
network:
  ethernets:
    enp0s3:
      addresses:
        - 10.10.10.20/24
      routes:
        - to: default
          via: 10.10.10.254
      nameservers:
        addresses:
          - 10.10.10.20
          - 10.10.10.10
          - 8.8.8.8

    enp0s8:
      addresses:
        - 100.100.100.100/24

  version: 2
```

Keterangan:

| Interface | IP Address | Fungsi |
|---|---|---|
| `enp0s3` | `10.10.10.20/24` | Jaringan utama |
| `enp0s8` | `100.100.100.100/24` | Jaringan host-only |

Gateway jaringan utama adalah `10.10.10.254`. DNS resolver yang digunakan adalah `10.10.10.20`, `10.10.10.10`, dan `8.8.8.8`.

Nama interface dapat berbeda antar-VM atau perangkat. Periksa nama interface aktual sebelum menggunakan konfigurasi tersebut pada lingkungan lain.

### 0.2. Mengubah konfigurasi Netplan

Jika konfigurasi jaringan perlu diubah, edit file Netplan yang digunakan:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Sesuaikan interface, IP, prefix subnet, gateway, dan DNS dengan topologi jaringan yang digunakan.

Sebelum menerapkan perubahan:

```bash
sudo netplan generate
sudo netplan try
```

Pastikan koneksi jaringan dan SSH tetap berfungsi sebelum mengonfirmasi perubahan.

Periksa kembali:

```bash
ip -br addr
ip route
```

### 0.3. Sinkronisasi IP dengan inventory

Setelah IP Server A berhasil dikonfigurasi, sesuaikan:

`inventory/host_vars/serverA.yml`

```yaml
server_ip: "10.10.10.20"
server_network_cidr: "10.10.10.0/24"
ansible_host: "{{ server_ip }}"
```

IP Server B dicatat pada:

`inventory/host_vars/serverB.yml`

```yaml
server_ip: "10.10.10.10"
server_role: monitoring_peer_only
```

Pastikan nilai IP pada inventory sesuai dengan alamat yang benar-benar digunakan oleh masing-masing server.

**Catatan:** Mengubah `server_ip` pada inventory tidak otomatis mengubah IP interface melalui Netplan. Keduanya harus disesuaikan secara terpisah.

---

## 1. Topologi dan Batas Pengelolaan

| Host | IP konfigurasi | Peran |
|---|---|---|
| Server A | `10.10.10.20` | Target deployment Ansible |
| Server B | `10.10.10.10` | Peer monitoring saja |
| Server sumber lama | `172.20.3.211` | Sumber backup dan rollback |

IP di atas merupakan konfigurasi lingkungan pengujian saat ini. Jika alamat berubah, sesuaikan Netplan, inventory, DNS, dan konfigurasi layanan terkait.

### 1.1. Pembagian layanan

**Server A:**

- Ubuntu Server.
- BIND9 sebagai DNS server native.
- Docker Engine dan Docker Compose.
- Moodle menggunakan PHP-FPM.
- MariaDB 10.11.
- Nginx sebagai reverse proxy.
- Prometheus.
- Grafana.
- Alertmanager.
- Node Exporter.
- Blackbox Exporter.
- MariaDB Exporter.
- cAdvisor.

**Server B:**

- Menyediakan endpoint monitoring yang dapat diakses Server A.
- Tidak menjadi target deployment Ansible.
- Memiliki Moodle dan database independen dari Server A jika layanan tersebut dijalankan di sana.
- Pengelolaan service, exporter, firewall, dan database Server B dilakukan secara terpisah oleh pengelolanya.

### 1.2. Domain

| Layanan | Domain |
|---|---|
| Website statis | `lingga-ramadhan.net` |
| Website statis WWW | `www.lingga-ramadhan.net` |
| Moodle Server A | `lms.lingga-ramadhan.net` |
| Moodle Server B | `lms.hafizh.net` |
| Prometheus | `prometheus.lingga-ramadhan.net` |
| Grafana | `grafana.lingga-ramadhan.net` |
| Alertmanager | `alertmanager.lingga-ramadhan.net` |

Pastikan domain Moodle Server B benar-benar sesuai dengan konfigurasi peer yang digunakan. Jika domain berubah, perbarui `peer_moodle_url` pada group variables.

### 1.3. Batas pengelolaan

- Semua playbook deployment menggunakan target `serverA`.
- `serverB` hanya digunakan sebagai sumber target monitoring.
- Jangan menjalankan deployment menggunakan `--limit all`.
- Jangan mengubah target deployment menjadi `all`.
- Ansible tidak mengatur Netplan, interface jaringan, IP NIC, gateway, atau resolver OS Server A.
- Konfigurasi jaringan harus sudah benar sebelum playbook deployment dijalankan.
- Jangan menganggap Server B sebagai bagian dari deployment Moodle Server A.

---

## 2. Prasyarat

### 2.1. Control node

Control node membutuhkan:

- Linux atau WSL.
- Python 3.
- Ansible.
- OpenSSH client.
- Git.
- rsync.

Instalasi pada Ubuntu/Debian:

```bash
sudo apt update
sudo apt install -y python3 python3-pip ansible openssh-client git rsync
```

Pastikan collection `community.docker` tersedia pada environment Ansible yang digunakan:

```bash
ansible-galaxy collection list
```

Repository ini mengasumsikan collection tersebut sudah tersedia. Tidak perlu menjalankan instalasi Galaxy setiap kali deployment dilakukan.

### 2.2. Server A

Server A menggunakan Ubuntu Server 26.04 AMD64 pada lingkungan pengujian.

Sebelum deployment, siapkan komponen berikut.

**Komponen yang dipasang secara manual:**

| Komponen | Keterangan |
|---|---|
| Ansible | Automation engine |
| Python 3 dan dependency dasar | Kebutuhan Ansible |
| Docker Engine | Container runtime |
| Docker CLI | Mengelola container |
| Docker Compose plugin | Menjalankan Compose |
| BIND9 package | DNS server |
| Prometheus binary | Binary Prometheus yang sudah disiapkan |
| Grafana OSS | Package Grafana |

Docker Engine dipasang melalui repository resmi Docker dengan package:

- `docker-ce`
- `docker-ce-cli`
- `containerd.io`
- `docker-buildx-plugin`
- `docker-compose-plugin`

BIND9 dipasang sebagai package. Konfigurasi, zona DNS, dan service-nya dikelola Ansible.

Prometheus binary ditempatkan pada:

```text
/opt/monitoring/prometheus/bin/
```

Grafana dipasang sebagai package native. Konfigurasi, provisioning datasource, dashboard, dan service dikelola Ansible.

**Komponen yang tidak dipasang secara manual:**

| Komponen | Pengelolaan |
|---|---|
| Node Exporter | Ansible |
| Alertmanager | Ansible |
| Blackbox Exporter | Ansible |
| MariaDB Exporter | Docker Compose melalui Ansible |
| cAdvisor | Ansible |
| Moodle | Docker Compose melalui Ansible |
| MariaDB Moodle | Docker Compose melalui Ansible |
| PHP-FPM Moodle | Custom Docker image melalui Ansible |
| Nginx Moodle | Docker Compose melalui Ansible |

Jangan memasang exporter yang dikelola Ansible secara manual sebelum deployment. Hal tersebut dapat menyebabkan konfigurasi service atau port bertabrakan.

### 2.3. Jaringan dan akses

Server A membutuhkan:

- IP statis atau DHCP reservation.
- Koneksi SSH dari control node.
- User Ansible dengan hak sudo.
- Koneksi internet untuk instalasi package dan kebutuhan image yang belum tersedia.
- Port yang diperlukan sudah diizinkan melalui firewall.

Port yang perlu diperhatikan:

| Port | Fungsi |
|---|---|
| 22 | SSH |
| 53 TCP/UDP | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3000 | Grafana |
| 9090 | Prometheus |
| 9093 | Alertmanager |
| 9100 | Node Exporter |
| 9104 | MariaDB Exporter |
| 9115 | Blackbox Exporter |
| 9323 | Docker metrics |
| 8080 | cAdvisor |

Sesuaikan akses firewall dengan kebutuhan jaringan. Endpoint monitoring tidak perlu dibuka ke internet publik. Batasi akses berdasarkan sumber yang memang membutuhkan endpoint tersebut.

### 2.4. Konfigurasi Sudo dan SSH Key Ansible

Sebelum menjalankan Ansible, pastikan user pada Server A dapat menjalankan perintah administratif melalui sudo dan control node dapat terhubung menggunakan SSH key.

#### A. Konfigurasi sudo

Buka konfigurasi sudoers menggunakan `visudo`:

```bash
sudo visudo
```

Pastikan konfigurasi berikut tersedia:

```sudoers
@includedir /etc/sudoers.d
ling ALL=(ALL) NOPASSWD:ALL
```

Ganti `ling` dengan username yang digunakan untuk Ansible.

**Catatan:**

- Jika `@includedir /etc/sudoers.d` sudah tersedia, jangan menambahkan duplikat.
- `NOPASSWD:ALL` memberikan hak sudo tanpa meminta password. Gunakan hanya pada lingkungan lab atau server yang benar-benar dipercaya.
- Simpan perubahan dan keluar dari editor.

Uji konfigurasi:

```bash
sudo -n whoami
```

Output yang diharapkan:

```text
root
```

#### B. Membuat SSH key

Jalankan pada control node:

```bash
ssh-keygen -t ed25519
```

Ikuti instruksi yang muncul. Gunakan lokasi default jika tidak memiliki kebutuhan khusus.

#### C. Mengirim public key ke Server A

Jalankan:

```bash
ssh-copy-id ling@10.10.10.20
```

Sesuaikan `ling` dengan username yang digunakan untuk Ansible.

#### D. Menguji SSH tanpa password

```bash
ssh ling@10.10.10.20
```

Setelah berhasil masuk, keluar dengan:

```bash
exit
```

Kemudian uji SSH dan sudo sekaligus:

```bash
ssh ling@10.10.10.20 'sudo -n whoami'
```

Output yang diharapkan:

```text
root
```

Jangan memasukkan private key ke repository Git. Hanya public key yang dikirim ke Server A.

---

## 3. File dan Variabel yang Harus Disesuaikan

Semua path berikut relatif dari root repository.

### 3.1. Inventory — `inventory/hosts.ini`

Contoh:

```ini
[managed]
serverA ansible_user=ling

[monitoring_peers]
serverB

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

Penjelasan:

- `managed`: host yang dikelola oleh Ansible.
- `monitoring_peers`: host yang hanya menjadi sumber data monitoring.
- `serverA`: target deployment.
- `serverB`: peer monitoring saja.

Jangan memasukkan Server B ke grup `managed`.

Jangan mengisi `ansible_host` Server B jika Server B tidak akan diakses melalui Ansible. Variabel `server_ip` pada `inventory/host_vars/serverB.yml` sudah cukup untuk kebutuhan monitoring.

**Catatan:** Inventory sudah ditentukan melalui `ansible.cfg`. Karena itu, perintah Ansible pada dokumentasi ini tidak perlu menambahkan `-i inventory/hosts.ini`.

### 3.2. Server A — `inventory/host_vars/serverA.yml`

Contoh konfigurasi:

```yaml
---
server_ip: "10.10.10.20"
server_network_cidr: "10.10.10.0/24"

ansible_host: "{{ server_ip }}"
server_role: primary

base_domain: "lingga-ramadhan.net"
moodle_subdomain: "lms"
```

Keterangan:

| Variabel | Kegunaan |
|---|---|
| `server_ip` | IP aktual Server A |
| `server_network_cidr` | Network dan prefix subnet |
| `ansible_host` | Alamat yang digunakan Ansible untuk SSH |
| `server_role` | Penanda peran Server A |
| `base_domain` | Domain utama |
| `moodle_subdomain` | Subdomain Moodle Server A |

`server_ip` harus sama dengan IP yang benar-benar terpasang pada interface jaringan Server A.

Mengubah nilai ini tidak otomatis mengubah IP pada Netplan.

Domain Moodle dibentuk dari `moodle_subdomain` dan `base_domain`.

### 3.3. Server B — `inventory/host_vars/serverB.yml`

Contoh konfigurasi:

```yaml
---
server_ip: "10.10.10.10"
server_role: monitoring_peer_only
```

Jika IP Server B berubah, sesuaikan nilai `server_ip`.

Pastikan alamat tersebut benar-benar milik Server B dan endpoint monitoring dapat diakses dari Server A.

Repository ini tidak menginstal atau mengubah layanan pada Server B.

### 3.4. Group variables — `inventory/group_vars/managed/main.yml`

Periksa variabel berikut:

| Variabel | Kegunaan |
|---|---|
| `bind_network_cidr` | Subnet yang diizinkan mengakses DNS |
| `bind_reverse_zone` | Zona reverse DNS |
| `bind_reverse_file` | File reverse DNS |
| `bind_forwarders` | DNS forwarder |
| `peer_host` | Nama host peer monitoring |
| `peer_ip` | IP peer yang diambil dari host variables |
| `peer_moodle_url` | URL Moodle peer |
| `peer_moodle_monitor_enabled` | Mengaktifkan atau menonaktifkan probe Moodle peer |
| `peer_docker_monitor_enabled` | Mengaktifkan atau menonaktifkan monitoring Docker peer |
| `peer_mariadb_monitor_enabled` | Mengaktifkan atau menonaktifkan monitoring MariaDB peer |
| `peer_cadvisor_monitor_enabled` | Mengaktifkan atau menonaktifkan monitoring cAdvisor peer |
| `peer_node_exporter_target` | Target Node Exporter peer |
| `peer_mariadb_exporter_target` | Target MariaDB Exporter peer |
| `moodle_wwwroot` | URL Moodle Server A |
| `ssl_domains` | Domain untuk sertifikat |
| `website_server_names` | Domain website statis |
| `moodle_version_expected` | Versi Moodle yang diharapkan |
| `moodle_build_expected` | Build Moodle yang diharapkan |
| `moodle_source_sha256` | Hash source Moodle |
| `moodledata_sha256` | Hash moodledata |
| `moodle_sql_sha256` | Hash SQL backup |

Contoh relasi variabel peer:

```yaml
peer_host: serverB
peer_ip: "{{ hostvars[peer_host].server_ip }}"

peer_moodle_url: "https://lms.hafizh.net"

peer_moodle_monitor_enabled: true
peer_docker_monitor_enabled: true
peer_mariadb_monitor_enabled: true
peer_cadvisor_monitor_enabled: true

peer_node_exporter_target: "{{ peer_ip }}:{{ node_exporter_port }}"
peer_mariadb_exporter_target: "{{ peer_ip }}:{{ mysql_exporter_port }}"
```

Nilai feature flag di atas mengikuti konfigurasi monitoring peer saat ini. Server A mengambil data dari endpoint yang tersedia pada Server B.

**Perhatian:**

- Pastikan hostname pada `peer_moodle_url` benar-benar sesuai dengan domain Moodle Server B.
- Gunakan `https://` apabila peer menggunakan HTTPS.
- Jangan menggunakan domain Server A sebagai domain peer jika keduanya berbeda.
- Mengaktifkan monitoring Moodle, Docker, MariaDB, atau cAdvisor tidak otomatis menginstal exporter pada Server B.
- Pastikan endpoint yang diaktifkan memang tersedia dan dapat diakses dari Server A.
- Jika layanan peer belum tersedia, sesuaikan feature flag terkait menjadi `false`.

Konfigurasi saat ini menggunakan satu variabel `peer_host`. Penambahan banyak peer membutuhkan penyesuaian struktur variabel, template Prometheus, dan alert rules, bukan hanya menambahkan host ke inventory.

### 3.5. Ansible Vault

Buat file Vault dari contoh:

```bash
cp inventory/group_vars/managed/vault.yml.example \
  inventory/group_vars/managed/vault.yml
```

Buat password acak yang berbeda untuk setiap layanan:

```bash
openssl rand -hex 32
```

Edit file:

```bash
nano inventory/group_vars/managed/vault.yml
```

Variabel yang harus diisi:

```yaml
vault_grafana_admin_password: "PASSWORD_RANDOM"
vault_moodle_db_root_password: "PASSWORD_RANDOM"
vault_moodle_db_password: "PASSWORD_RANDOM"
vault_mysql_exporter_password: "PASSWORD_RANDOM"
vault_smtp_username: "EMAIL_SMTP"
vault_smtp_password: "PASSWORD_SMTP"
vault_alert_email_to: "EMAIL_PENERIMA_ALERT"
```

Enkripsi:

```bash
ansible-vault encrypt inventory/group_vars/managed/vault.yml
```

Untuk mengedit kembali:

```bash
ansible-vault edit inventory/group_vars/managed/vault.yml
```

Jangan commit file Vault asli, password, atau secret ke Git.

Playbook yang membutuhkan Vault dijalankan menggunakan:

```bash
--ask-vault-pass
```

Untuk SMTP Gmail, gunakan App Password jika akun dan kebijakan keamanan mendukungnya, bukan password login akun biasa.

Jangan menempelkan password, app password SMTP, atau secret lain ke terminal output yang akan dibagikan maupun ke repository publik.

---

## 4. Backup Moodle

Restore membutuhkan tiga file backup di Server A:

```text
/opt/moodle/backup/
├── moodle.sql.gz
├── moodle-source.tar.gz
└── moodledata.tar.gz
```

### 4.1. SHA-256 backup

Hash backup yang digunakan pada proses migrasi project:

```yaml
moodle_source_sha256: "5fc407337058c89721f3ed96a8badd59ab3a8e234e3eb2db4690e5389716073a"

moodledata_sha256: "4292cc42c7d86bd6ce732c23cad0f4f267e915ead45649afb29b3c15c325fa17"

moodle_sql_sha256: "878de0beec19a42dac9e6b343d6561ccebef3e888eef4f403feae2a88432188c"
```

Verifikasi backup di Server A:

```bash
sudo sha256sum \
  /opt/moodle/backup/moodle-source.tar.gz \
  /opt/moodle/backup/moodledata.tar.gz \
  /opt/moodle/backup/moodle.sql.gz
```

Jika menggunakan backup yang berbeda:

1. Hitung ulang SHA-256.
2. Perbarui variabel hash di group variables.
3. Periksa versi dan build Moodle.
4. Pastikan struktur arsip sesuai.
5. Jangan menonaktifkan validasi hash hanya agar restore dapat dilanjutkan.

Struktur source yang diharapkan:

```text
moodle/
└── public/
    └── version.php
```

Struktur moodledata yang diharapkan:

```text
moodledata/
└── filedir/
```

Simpan backup rollback secara terpisah. Jangan memasukkan backup ke Git.

### 4.2. Website statis

Repository ini tidak menyertakan konten asli website dari `/opt/moodle/web` pada Server sumber lama.

Sebelum menjalankan deployment website, salin konten asli ke:

```text
/opt/moodle/web
```

Jika folder kosong, role website dapat membuat halaman placeholder.

Jangan menganggap migrasi website statis berhasil hanya karena placeholder dapat dibuka.

Website statis `lingga-ramadhan.net` merupakan layanan terpisah dari Moodle `lms.lingga-ramadhan.net`. Jangan mengganti document root website statis dengan direktori Moodle.

---

## 5. Instalasi dan Validasi Ansible

Jalankan seluruh perintah dari root repository agar konfigurasi `ansible.cfg` terbaca.

Inventory sudah ditentukan di `ansible.cfg`, sehingga tidak perlu menambahkan opsi `-i` pada perintah Ansible.

Pastikan collection `community.docker` tersedia pada environment Ansible yang digunakan sebelum menjalankan playbook.

### 5.1. Periksa inventory

```bash
ansible-inventory --graph
```

```bash
ansible-inventory --list
```

Pastikan:

- `serverA` berada dalam grup `managed`.
- `serverB` berada dalam grup `monitoring_peers`.
- Server B tidak menjadi target deployment.

### 5.2. Tes koneksi

```bash
ansible serverA -m ping
```

### 5.3. Syntax check seluruh playbook

```bash
for p in playbooks/*.yml; do
  echo "===== $p ====="
  ansible-playbook "$p" --syntax-check
done
```

Jika playbook membutuhkan Vault, tambahkan `--ask-vault-pass`.

### 5.4. Periksa target playbook

```bash
for p in playbooks/*.yml; do
  echo "===== $p ====="
  ansible-playbook "$p" --list-hosts
done
```

Untuk playbook deployment dan reset Server A, target harus hanya Server A.

Jangan melanjutkan jika ada playbook yang menargetkan Server B secara tidak sengaja.

---

## 6. Urutan Deployment dan Restore Moodle

Semua perintah dijalankan dari root repository di control node.

### Tahap 1 — Deploy infrastruktur Server A

```bash
ansible-playbook playbooks/site.yml \
  --limit serverA --tags infrastructure \
  --ask-vault-pass --ask-become-pass
```

Tahap ini menjalankan role infrastruktur yang memiliki tag `infrastructure`, yaitu:

- Common.
- Bind9.
- Docker Engine.
- SSL.
- Website.
- Monitoring.

Role Moodle tidak dijalankan pada tahap ini.

### Tahap 2 — Restore source, moodledata, dan SQL

**Perhatian: tahap ini mengubah data dan database.**

Sebelum melanjutkan, pastikan:

- Tiga file backup tersedia.
- Hash backup cocok.
- Password Vault sudah benar.
- Database tujuan belum berisi tabel.
- Direktori tujuan sesuai.
- Backup rollback tersedia.

Jalankan:

```bash
ansible-playbook playbooks/restore-moodle.yml \
  --limit serverA \
  --ask-vault-pass --ask-become-pass \
  -e confirm_moodle_restore=true \
  -e restore_confirmation_text=RESTORE_MOODLE_TO_10.10.10.20
```

Sesuaikan alamat IP pada teks konfirmasi dengan `server_ip` aktual.

Restore akan mempersiapkan direktori dan konfigurasi Compose, menyalakan MariaDB, menunggu database siap, kemudian memulihkan source Moodle, moodledata, dan SQL.

Proses restore melakukan pemeriksaan kesiapan proses MariaDB dan autentikasi root sebelum memeriksa tabel database tujuan.

Restore menolak direktori tujuan yang tidak kosong dan database yang sudah berisi tabel.

**Jika restore gagal di tengah proses:**

Jangan langsung menjalankan ulang playbook.

Periksa:

- Isi direktori source Moodle.
- Isi direktori moodledata.
- Status dan log MariaDB.
- Kondisi database tujuan.
- Log Ansible pada tahap terakhir.

Lakukan pemulihan manual dari backup rollback atau bersihkan target hanya setelah dipastikan aman.

Restore belum menyediakan rollback otomatis.

### Tahap 3 — Deploy Moodle, PHP-FPM, Nginx, dan config.php

Hanya setelah restore berhasil:

```bash
ansible-playbook playbooks/site.yml \
  --limit serverA --tags moodle \
  --ask-vault-pass --ask-become-pass
```

Role Moodle akan menjalankan konfigurasi aplikasi, membangun image PHP `moodle-php:8.3`, membuat konfigurasi Moodle, dan menjalankan layanan terkait.

Arsitektur layanan Moodle menggunakan Docker Compose:

- `moodle-db`: MariaDB.
- `moodle`: PHP-FPM.
- `moodle-nginx`: Nginx reverse proxy.

Nginx melayani website statis dan Moodle melalui konfigurasi virtual host yang terpisah.

### Tahap 4 — Validasi otomatis

```bash
ansible-playbook playbooks/validate.yml \
  --limit serverA --ask-vault-pass --ask-become-pass
```

Validasi mencakup pemeriksaan konfigurasi BIND9, DNS lokal, konfigurasi Compose, status container, dan endpoint HTTPS Moodle lokal dengan Host dan TLS SNI yang sesuai.

Validasi otomatis bukan pengganti pengujian manual.

### 6.1. Menjalankan role tertentu

**Monitoring saja:**

```bash
ansible-playbook playbooks/site.yml \
  --tags monitoring --limit serverA \
  --ask-vault-pass --ask-become-pass
```

**DNS saja:**

```bash
ansible-playbook playbooks/site.yml \
  --tags dns --limit serverA \
  --ask-vault-pass --ask-become-pass
```

**Seluruh infrastruktur tanpa Moodle:**

```bash
ansible-playbook playbooks/site.yml \
  --tags infrastructure --limit serverA \
  --ask-vault-pass --ask-become-pass
```

**Moodle saja:**

```bash
ansible-playbook playbooks/site.yml \
  --tags moodle --limit serverA \
  --ask-vault-pass --ask-become-pass
```

Perhatikan bahwa `--tags` menjalankan task dan handler yang memiliki tag terkait. Jangan menganggap semua task dalam role otomatis dijalankan ketika hanya satu tag dipilih.

### 6.2. Pengujian manual sebelum cutover

Sebelum mematikan Server sumber lama:

- Buka `https://lms.lingga-ramadhan.net`.
- Pastikan halaman Moodle tampil.
- Uji login menggunakan akun yang sudah ada.
- Periksa beberapa kursus.
- Periksa user dan enrolment.
- Periksa aktivitas dan file yang diunggah.
- Periksa log PHP, Nginx, dan MariaDB.
- Periksa cron Moodle.
- Pastikan website statis menggunakan konten asli.
- Uji akses dari client LAN.
- Uji akses dari jaringan luar jika memang diperlukan.
- Pastikan layanan tidak bergantung lagi pada Server sumber lama.

Jangan menghapus atau mematikan Server sumber lama sebelum pengujian selesai dan pemilik project menyetujui cutover.

---

## 7. Mengubah IP Server A atau Subnet

Konfigurasi jaringan dan konfigurasi Ansible merupakan dua hal yang berbeda.

- Netplan mengatur IP interface, gateway, dan DNS pada sistem operasi.
- Ansible menggunakan variabel `server_ip` dan `server_network_cidr` untuk konfigurasi layanan.

Mengubah variabel Ansible tidak otomatis mengubah IP NIC.

### 7.1. Identifikasi interface jaringan

Jalankan pada Server A:

```bash
ip -br addr
```

Periksa routing:

```bash
ip route
```

Periksa file Netplan:

```bash
ls -l /etc/netplan/
```

Periksa konfigurasi aktif:

```bash
sudo netplan get
```

Jangan mengasumsikan nama interface selalu sama karena nama NIC dapat berbeda antar-VM atau perangkat.

### 7.2. Konfigurasi jaringan saat ini

Konfigurasi IP Server A yang digunakan saat ini:

| Parameter | Nilai |
|---|---|
| IP Server A | `10.10.10.20` |
| Subnet | `10.10.10.0/24` |
| Interface utama | `enp0s3` |
| Gateway | `10.10.10.254` |
| Interface host-only | `enp0s8` |
| IP host-only | `100.100.100.100/24` |
| IP Server B | `10.10.10.10` |

DNS resolver Server A saat ini:

- `10.10.10.20`
- `10.10.10.10`
- `8.8.8.8`

Nama interface, gateway, dan DNS resolver harus diperiksa langsung pada server sebelum menerapkan konfigurasi di lingkungan lain.

### 7.3. Backup konfigurasi Netplan

Sebelum mengubah konfigurasi:

```bash
sudo cp -a /etc/netplan /etc/netplan.backup
```

Periksa file YAML yang tersedia:

```bash
ls -l /etc/netplan/
```

Edit file yang memang digunakan:

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

Jangan membuat konfigurasi duplikat tanpa memeriksa konfigurasi yang sudah ada.

### 7.4. Mengganti IP

Misalnya Server A berpindah dari IP lama ke IP baru.

Urutan perubahan:

1. Pastikan IP baru tersedia dan tidak digunakan perangkat lain.
2. Pastikan gateway dan subnet benar.
3. Backup konfigurasi Netplan.
4. Ubah IP pada interface utama.
5. Terapkan konfigurasi dengan `netplan try`.
6. Pastikan koneksi jaringan dan SSH berhasil.
7. Perbarui `server_ip` di `inventory/host_vars/serverA.yml`.
8. Periksa `server_network_cidr`.
9. Periksa konfigurasi DNS dan reverse DNS.
10. Deploy ulang infrastruktur.
11. Validasi semua layanan.

Contoh:

```yaml
---
server_ip: "IP_BARU"
server_network_cidr: "SUBNET_BARU"

ansible_host: "{{ server_ip }}"
server_role: primary

base_domain: "lingga-ramadhan.net"
moodle_subdomain: "lms"
```

Jangan mengganti IP pada seluruh file secara manual jika variabel yang tersedia sudah mengambil nilai dari `server_ip`.

### 7.5. Validasi dan terapkan Netplan

Periksa sintaks konfigurasi:

```bash
sudo netplan generate
```

Jika tidak ada error, gunakan:

```bash
sudo netplan try
```

`netplan try` lebih aman untuk perubahan jaringan melalui SSH karena konfigurasi dapat dibatalkan jika tidak dikonfirmasi.

Pastikan koneksi tetap berjalan sebelum mengonfirmasi perubahan.

Setelah berhasil, periksa:

```bash
ip -br addr
ip route
```

Uji gateway:

```bash
ping -c 3 IP_GATEWAY
```

Uji resolusi DNS:

```bash
getent hosts google.com
```

Jika SSH terputus, gunakan console VM atau akses lokal untuk memperbaiki konfigurasi.

### 7.6. Periksa konfigurasi layanan yang menggunakan IP

Setelah `server_ip` berubah, periksa komponen berikut:

| Komponen | Hal yang perlu diperiksa |
|---|---|
| Inventory | `server_ip`, `ansible_host` |
| BIND9 | Forward record, reverse zone, subnet |
| SSL | SAN sertifikat yang memuat IP jika digunakan |
| Prometheus | Listen address dan target lokal |
| Alertmanager | Listen address dan advertised address |
| Blackbox Exporter | Listen address |
| Node Exporter | Listen address |
| Grafana | HTTP address, URL, dan datasource |
| Nginx | Reverse proxy dan virtual host |
| Docker metrics | Binding endpoint |
| cAdvisor | Published address |
| Firewall | Aturan yang mengizinkan IP/subnet lama |

Jangan mengubah konfigurasi peer Server B jika alamat peer tidak berubah.

### 7.7. Mengubah subnet

Jika subnet berubah, perbarui:

```yaml
server_network_cidr: "SUBNET_BARU"
```

Periksa pula:

```yaml
bind_network_cidr: "{{ server_network_cidr }}"
```

Pastikan subnet baru sesuai dengan jaringan yang benar-benar digunakan.

Perubahan subnet dapat memengaruhi:

- Default gateway.
- Routing.
- Firewall.
- BIND9 allow-query dan recursion.
- Reverse DNS.
- Akses client ke layanan.
- Target monitoring peer.

Reverse DNS tidak otomatis berubah hanya karena prefix subnet berubah.

Jika hanya memiliki delegasi reverse DNS tertentu, pastikan konfigurasi zona sesuai dengan delegasi tersebut. Untuk subnet yang tidak memiliki delegasi octet penuh, mekanisme classless reverse DNS seperti RFC 2317 mungkin diperlukan.

### 7.8. Deploy ulang infrastruktur

Setelah Netplan dan inventory benar:

```bash
ansible-playbook playbooks/site.yml \
  --limit serverA --tags infrastructure \
  --ask-vault-pass --ask-become-pass
```

Kemudian validasi:

```bash
ansible-playbook playbooks/validate.yml \
  --limit serverA --ask-vault-pass --ask-become-pass
```

**Jangan menjalankan reset Moodle hanya untuk mengganti IP atau subnet.**

---

## 8. Mengganti atau Memperbarui Sertifikat SSL

Sertifikat SSL dikelola oleh role `ssl`.

Konfigurasi saat ini menggunakan self-signed certificate.

Variabel terkait berada di:

```text
inventory/group_vars/managed/main.yml
```

Contoh:

```yaml
ssl_mode: self_signed
ssl_validity_days: 365
ssl_force_regenerate: false
```

Domain sertifikat berasal dari `ssl_domains`:

```yaml
ssl_domains:
  - "{{ base_domain }}"
  - "www.{{ base_domain }}"
  - "{{ moodle_subdomain }}.{{ base_domain }}"
  - "{{ prometheus_domain }}"
  - "{{ grafana_domain }}"
  - "{{ alertmanager_domain }}"
```

### 8.1. Jika hanya ingin memperbarui sertifikat

Jalankan:

```bash
ansible-playbook playbooks/ssl-renew.yml \
  --limit serverA \
  --ask-vault-pass --ask-become-pass \
  -e ssl_force_regenerate=true
```

Variabel `ssl_force_regenerate=true` memaksa pembuatan ulang sertifikat.

Jangan membiarkan variabel tersebut aktif secara permanen jika tidak diperlukan.

### 8.2. Jika domain berubah

Sebelum regenerasi sertifikat:

1. Perbarui `base_domain` jika domain utama berubah.
2. Perbarui `moodle_subdomain` jika subdomain Moodle berubah.
3. Periksa `website_server_names`.
4. Periksa `ssl_domains`.
5. Periksa konfigurasi DNS BIND9.
6. Periksa konfigurasi virtual host Nginx.
7. Periksa `moodle_wwwroot`.
8. Periksa `prometheus_domain`, `grafana_domain`, dan `alertmanager_domain`.
9. Regenerasi sertifikat.
10. Validasi HTTPS semua layanan.

Pastikan semua nama DNS yang digunakan layanan tercantum dalam SAN sertifikat.

### 8.3. Jika IP berubah

Jika IP digunakan sebagai SAN sertifikat, perbarui daftar SAN agar sesuai dengan identitas baru.

Perubahan IP tidak selalu mengharuskan perubahan domain, tetapi tetap perlu memeriksa:

- DNS A record.
- Reverse DNS.
- Sertifikat.
- Nginx.
- Endpoint monitoring.
- Firewall.

### 8.4. Verifikasi sertifikat

Periksa SAN dan masa berlaku:

```bash
openssl x509 \
  -in /opt/moodle/ssl/lingga-ramadhan.net.crt \
  -noout -subject -issuer -dates -ext subjectAltName
```

Periksa HTTPS:

```bash
curl -kI https://lms.lingga-ramadhan.net
```

Opsi `-k` hanya menonaktifkan verifikasi sertifikat pada pengujian tersebut. Jangan menggunakannya sebagai solusi permanen untuk kepercayaan sertifikat.

Untuk client yang menggunakan self-signed certificate, CA harus dipercaya secara terpisah pada perangkat client.

### 8.5. Jika menggunakan CA resmi di kemudian hari

Jika implementasi SSL berubah menjadi CA resmi:

- Sesuaikan role SSL agar menggunakan metode penerbitan dan renewal yang benar.
- Pastikan private key tidak masuk Git.
- Pastikan sertifikat dan chain terpasang pada Nginx.
- Periksa mekanisme renewal otomatis.
- Periksa apakah PHP container masih perlu CA khusus.

Jangan hanya mengganti nilai `ssl_mode` tanpa implementasi task yang mendukung mode tersebut.

---

## 9. Mengubah Konfigurasi BIND9

BIND9 dikelola oleh role:

```text
roles/bind9/
```

Variabel utama berada di:

```text
inventory/group_vars/managed/main.yml
```

Variabel yang perlu diperhatikan:

| Variabel | Fungsi |
|---|---|
| `bind_service` | Nama service BIND9 |
| `bind_config_dir` | Direktori konfigurasi |
| `bind_zone_name` | Nama forward zone |
| `bind_test_record` | Nama record Moodle |
| `bind_network_cidr` | Subnet yang digunakan untuk kebijakan DNS |
| `bind_reverse_zone` | Nama reverse zone |
| `bind_zone_file` | File forward zone |
| `bind_reverse_file` | File reverse zone |
| `bind_forwarders` | DNS forwarder |
| `bind_zone_serial` | Serial zona |

### 9.1. Menambah atau mengubah A record

Template forward zone:

```text
roles/bind9/templates/db.domain.j2
```

Misalnya ingin menambahkan record:

```dns
grafana IN A 10.10.10.20
```

Tambahkan record tersebut pada template forward zone dengan format yang sesuai.

Untuk Moodle, gunakan variabel `bind_test_record` jika record mengikuti nama subdomain Moodle.

Jangan menambahkan record dengan IP lama setelah Server A berpindah alamat.

### 9.2. Mengubah PTR record

Template reverse zone:

```text
roles/bind9/templates/db.reverse.j2
```

Pastikan PTR mengarah ke hostname yang benar.

Jika IP berubah, periksa kembali oktet reverse DNS dan nama zona.

### 9.3. Mengubah deklarasi zona

Template:

```text
roles/bind9/templates/named.conf.local.j2
```

Perubahan nama zona atau file zona harus konsisten dengan variabel:

```yaml
bind_zone_name:
bind_reverse_zone:
bind_zone_file:
bind_reverse_file:
```

Jangan mengubah nama file di template tanpa menyesuaikan variabel yang digunakan task BIND9.

### 9.4. Mengubah DNS forwarder

Variabel:

```yaml
bind_forwarders:
  - "1.1.1.1"
  - "8.8.8.8"
```

Forwarder digunakan untuk query yang tidak dijawab secara otoritatif oleh zona lokal.

Pastikan resolver yang dipilih dapat dijangkau oleh Server A.

### 9.5. Validasi dan deploy BIND9

Jalankan:

```bash
ansible-playbook playbooks/site.yml \
  --limit serverA --tags dns \
  --ask-vault-pass --ask-become-pass
```

Periksa konfigurasi:

```bash
sudo named-checkconf
```

Periksa forward zone:

```bash
sudo named-checkzone lingga-ramadhan.net \
  /etc/bind/db.lingga-ramadhan.net
```

Periksa query:

```bash
dig @10.10.10.20 lingga-ramadhan.net
dig @10.10.10.20 lms.lingga-ramadhan.net
dig @10.10.10.20 grafana.lingga-ramadhan.net
```

Sesuaikan alamat server DNS dan nama zona dengan konfigurasi aktual.

### 9.6. Mengubah subnet DNS

Jika subnet berubah, periksa:

- `server_network_cidr`.
- `bind_network_cidr`.
- `bind_reverse_zone`.
- `bind_reverse_file`.
- Forward zone.
- Reverse zone.
- Firewall.

Jangan mengubah reverse zone hanya berdasarkan tebakan. Pastikan nama zona sesuai dengan subnet dan delegasi reverse DNS yang tersedia.

---

## 10. Monitoring Server B

Prometheus pada Server A mengambil data monitoring dari endpoint yang disediakan Server B.

Target peer diambil dari:

```yaml
peer_host: serverB
peer_ip: "{{ hostvars[peer_host].server_ip }}"
```

Endpoint yang dapat dipantau bergantung pada feature flag dan layanan yang tersedia di Server B.

| Service | Port default | Keterangan |
|---|---:|---|
| Node Exporter | 9100 | CPU, memory, disk, dan network |
| MariaDB Exporter | 9104 | Metrik MariaDB jika diaktifkan |
| Docker metrics | 9323 | Jika endpoint Docker metrics tersedia |
| cAdvisor | 8080 | Metrik container jika tersedia |
| Moodle HTTP probe | URL Moodle peer | Melalui Blackbox Exporter di Server A |

### 10.1. Ketentuan monitoring peer

- Server A hanya membaca endpoint monitoring Server B.
- Server B tidak menjadi target deployment Ansible.
- Pengelola Server B harus mengaktifkan exporter yang diperlukan.
- Firewall Server B harus mengizinkan koneksi dari IP Server A.
- Jangan membuka port database `3306` ke internet.
- Jika Server B mati, target monitoring peer akan berstatus down. Kondisi tersebut tidak berarti Moodle Server A ikut mati.
- Feature flag yang bernilai `false` tidak akan mengaktifkan monitoring endpoint tersebut.

### 10.2. Dashboard

Dashboard Server A dan Server B menampilkan metrik yang disesuaikan dengan target masing-masing.

Dashboard Server B mencakup antara lain:

- Status Node Exporter peer.
- Status HTTP Moodle peer jika probe diaktifkan.
- Status MariaDB peer jika exporter diaktifkan.
- Active Alerts peer.
- CPU.
- Memory.
- Root disk.
- Network RX/TX.
- Response time Moodle.
- Active connections MariaDB jika metrik tersedia.

Label alert yang digunakan:

- Alert Server A menggunakan label `host: serverA`.
- Alert peer menggunakan label `peer: "{{ peer_host }}"`.

Query Active Alerts pada dashboard harus mengikuti label tersebut agar jumlah alert yang ditampilkan sesuai dengan host yang dipantau.

---

## 11. Menambah Target Monitoring Baru

Penambahan target monitoring dilakukan dengan mengubah konfigurasi Prometheus dan, jika diperlukan, konfigurasi Blackbox Exporter serta alert rules.

File utama:

```text
roles/monitoring/templates/prometheus.yml.j2
roles/monitoring/templates/blackbox.yml.j2
roles/monitoring/templates/alert-rules.yml.j2
```

### 11.1. Menambah target Node Exporter

Pastikan host baru:

- Menjalankan Node Exporter.
- Mendengarkan pada port yang benar.
- Dapat diakses dari Server A.
- Firewall mengizinkan koneksi dari Server A.

Contoh target Node Exporter:

```yaml
- job_name: "serverC"
  static_configs:
    - targets:
        - "10.10.10.30:9100"
      labels:
        host: "serverC"
```

Tambahkan konfigurasi tersebut pada bagian `scrape_configs` template Prometheus.

Sesuaikan nama job, alamat IP, dan label dengan identitas host.

Jangan mengubah target Server A yang sudah ada.

### 11.2. Menambah target HTTP dengan Blackbox Exporter

Untuk memantau endpoint HTTP atau HTTPS, gunakan Blackbox Exporter.

Prometheus perlu melakukan probe melalui endpoint Blackbox Exporter, bukan melakukan scrape langsung ke website sebagai Node Exporter.

Contoh konsep konfigurasi:

```yaml
- job_name: "example-http"
  metrics_path: /probe
  params:
    module: [http_2xx]
  static_configs:
    - targets:
        - "https://example.internal"
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: "10.10.10.20:9115"
```

Pastikan alamat replacement sesuai dengan alamat Blackbox Exporter Server A.

Jika menggunakan modul khusus, definisikan modul tersebut pada `blackbox.yml.j2`.

Jangan menggunakan modul yang tidak didefinisikan.

### 11.3. Menambah target MariaDB Exporter

Untuk monitoring MariaDB:

1. Pastikan MariaDB Exporter berjalan.
2. Pastikan exporter dapat login menggunakan akun khusus monitoring.
3. Pastikan port exporter dapat diakses Prometheus.
4. Tambahkan target ke job scrape MariaDB.
5. Pastikan konfigurasi TLS dan autentikasi sesuai jika digunakan.

Jangan membuka port MariaDB `3306` ke jaringan publik hanya untuk monitoring.

### 11.4. Deploy ulang monitoring

Setelah mengubah template:

```bash
ansible-playbook playbooks/site.yml \
  --limit serverA --tags monitoring \
  --ask-vault-pass --ask-become-pass
```

Periksa target di Prometheus:

```text
https://prometheus.lingga-ramadhan.net/targets
```

Pastikan target berstatus `UP`.

Jika target `DOWN`, periksa:

- IP dan port target.
- Status exporter.
- Firewall.
- Routing.
- Konfigurasi scrape.
- Log Prometheus.

### 11.5. Menambah peer baru

Konfigurasi repository saat ini menggunakan satu `peer_host`.

Menambah Server C sebagai peer monitoring tidak cukup hanya menambahkan:

```ini
serverC
```

ke inventory.

Perlu penyesuaian struktur konfigurasi peer, termasuk:

- Variabel peer.
- Target Node Exporter.
- Target HTTP probe.
- Target MariaDB Exporter.
- Template Prometheus.
- Alert rules.
- Dashboard Grafana.

Jangan memasukkan Server C ke grup `managed` jika Server C hanya ingin dimonitor.

---

## 12. Menambah Alert Prometheus

Alert rules dikelola melalui template:

```text
roles/monitoring/templates/alert-rules.yml.j2
```

Prometheus menggunakan ekspresi PromQL untuk menentukan kondisi alert.

### 12.1. Struktur alert

Contoh:

```yaml
- alert: ExampleServiceDown
  expr: up{job="example-service"} == 0
  for: 2m
  labels:
    severity: warning
    host: serverA
  annotations:
    summary: "Example service is unavailable"
    description: "Prometheus cannot scrape the example service."
```

Keterangan:

| Field | Fungsi |
|---|---|
| `alert` | Nama alert yang unik |
| `expr` | Ekspresi PromQL |
| `for` | Durasi kondisi harus terpenuhi sebelum alert aktif |
| `labels` | Severity, host, peer, atau kategori |
| `annotations` | Ringkasan dan deskripsi alert |

### 12.2. Menambahkan alert baru

Langkah:

1. Tentukan layanan atau metrik yang ingin dipantau.
2. Pastikan metrik tersedia di Prometheus.
3. Uji ekspresi PromQL di halaman Prometheus.
4. Tambahkan alert pada `alert-rules.yml.j2`.
5. Pastikan nama alert tidak duplikat.
6. Gunakan label yang konsisten.
7. Tambahkan summary dan description yang jelas.
8. Deploy ulang monitoring.
9. Periksa status alert pada Prometheus.
10. Periksa notifikasi Alertmanager jika kondisi alert terpenuhi.

### 12.3. Contoh alert CPU tinggi

```yaml
- alert: ExampleHighCPU
  expr: |
    100 * (1 - avg by (instance) (
      rate(node_cpu_seconds_total{mode="idle"}[5m])
    )) > 85
  for: 5m
  labels:
    severity: warning
    host: serverA
  annotations:
    summary: "CPU usage is high"
    description: "CPU usage has exceeded 85 percent for 5 minutes."
```

Sesuaikan threshold dengan kebutuhan sistem.

### 12.4. Contoh alert target down

```yaml
- alert: ExampleTargetDown
  expr: up{job="example-service"} == 0
  for: 2m
  labels:
    severity: critical
    host: serverA
  annotations:
    summary: "Monitoring target is down"
    description: "The example service cannot be scraped by Prometheus."
```

Pastikan nilai `job` sesuai dengan nama job pada konfigurasi scrape.

### 12.5. Label alert

Gunakan label yang konsisten dengan dashboard dan konfigurasi monitoring.

Contoh:

```yaml
labels:
  severity: warning
  host: serverA
```

Untuk peer:

```yaml
labels:
  severity: warning
  peer: serverB
```

Jangan mengganti nama label tanpa memeriksa query Grafana yang menggunakannya.

### 12.6. Validasi alert

Role monitoring menjalankan pemeriksaan konfigurasi menggunakan `promtool` setelah template dirender.

Setelah deployment, periksa:

```text
https://prometheus.lingga-ramadhan.net/alerts
```

Periksa juga:

```text
https://alertmanager.lingga-ramadhan.net
```

Pastikan alert muncul dan notifikasi dapat diteruskan sesuai konfigurasi Alertmanager.

---

## 13. Menambah Query dan Panel Grafana

Dashboard Grafana dikelola melalui template JSON:

```text
roles/monitoring/templates/serverA-dashboard.json.j2
roles/monitoring/templates/serverB-dashboard.json.j2
```

Datasource diprovisioning oleh:

```text
roles/monitoring/templates/grafana-datasource.yml.j2
```

UID datasource saat ini:

```text
prometheus-peer
```

Jangan mengganti UID datasource tanpa memperbarui referensi pada dashboard.

### 13.1. Contoh query PromQL

**Status target:**

```promql
up
```

**CPU usage:**

```promql
100 * (1 - avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
))
```

**Memory usage:**

```promql
100 * (
  1 - node_memory_MemAvailable_bytes
  / node_memory_MemTotal_bytes
)
```

**Disk usage:**

```promql
100 * (
  1 - node_filesystem_avail_bytes{
    mountpoint="/",
    fstype!~"tmpfs|overlay"
  }
  / node_filesystem_size_bytes{
    mountpoint="/",
    fstype!~"tmpfs|overlay"
  }
)
```

**HTTP probe status:**

```promql
probe_success
```

**HTTP response time:**

```promql
probe_duration_seconds
```

**MariaDB active connections:**

```promql
mysql_global_status_threads_connected
```

**MariaDB query count:**

```promql
mysql_global_status_queries
```

Pastikan metric benar-benar tersedia pada target yang dipilih. Nama metric dan label dapat berbeda tergantung exporter serta versinya.

### 13.2. Membuat panel melalui Grafana

Untuk percobaan query:

1. Buka Grafana.
2. Buka dashboard yang sesuai.
3. Pilih Add visualization atau Add panel.
4. Pilih datasource Prometheus.
5. Masukkan query PromQL.
6. Pilih visualisasi.
7. Atur unit dan legend.
8. Periksa hasil query.
9. Simpan jika diperlukan.

UI Grafana dapat digunakan untuk menguji query sebelum perubahan dimasukkan ke template repository.

### 13.3. Membuat panel permanen melalui template

Untuk perubahan permanen:

1. Buka `serverA-dashboard.json.j2` atau `serverB-dashboard.json.j2`.
2. Tentukan dashboard yang sesuai dengan host yang ingin ditampilkan.
3. Tambahkan objek panel JSON baru.
4. Berikan ID panel yang unik dalam dashboard tersebut.
5. Gunakan datasource UID `prometheus-peer`.
6. Masukkan query PromQL.
7. Atur title, type, unit, legend, dan layout.
8. Validasi struktur JSON setelah template dirender.
9. Deploy ulang monitoring.
10. Periksa hasil dashboard.

**Penting:** dashboard yang dikelola provisioning Ansible sebaiknya menjadikan template JSON sebagai sumber konfigurasi permanen.

Perubahan manual di UI Grafana dapat tertimpa atau tidak tersimpan sebagai konfigurasi sumber. Jangan hanya mengandalkan perubahan UI jika dashboard harus dapat direproduksi melalui Ansible.

### 13.4. Memilih dashboard

| Jenis metrik | Template |
|---|---|
| CPU, memory, disk Server A | `serverA-dashboard.json.j2` |
| Moodle Server A | `serverA-dashboard.json.j2` |
| MariaDB Server A | `serverA-dashboard.json.j2` |
| CPU, memory, disk peer | `serverB-dashboard.json.j2` |
| Moodle peer | `serverB-dashboard.json.j2` |
| MariaDB peer | `serverB-dashboard.json.j2` |

Jangan memasukkan metrik peer ke dashboard Server A tanpa label atau filter yang benar.

### 13.5. Deploy ulang dashboard

Setelah mengubah template dashboard:

```bash
ansible-playbook playbooks/site.yml \
  --limit serverA --tags monitoring \
  --ask-vault-pass --ask-become-pass
```

Periksa dashboard melalui Grafana dan pastikan semua panel menggunakan datasource yang benar.

---

## 14. Reset Monitoring

Reset monitoring hanya menyentuh komponen monitoring Server A.

Periksa isi:

```text
playbooks/reset-monitoring.yml
```

### 14.1. Reset konfigurasi monitoring

```bash
ansible-playbook playbooks/reset-monitoring.yml \
  --limit serverA --ask-vault-pass --ask-become-pass
```

Reset mode default mempertahankan data historis Prometheus/Alertmanager dan database Grafana sesuai implementasi playbook.

Setelah reset, deploy kembali monitoring:

```bash
ansible-playbook playbooks/site.yml \
  --tags monitoring --limit serverA \
  --ask-vault-pass --ask-become-pass
```

### 14.2. Reset penuh monitoring

Reset penuh dapat menghapus data historis Prometheus/Alertmanager dan state Grafana.

Jalankan hanya jika memang ingin menghapus data tersebut:

```bash
ansible-playbook playbooks/reset-monitoring.yml \
  --limit serverA \
  --ask-vault-pass --ask-become-pass \
  -e reset_mode=full \
  -e confirm_full_reset=true
```

Jangan menjalankan reset penuh jika data historis masih diperlukan.

### 14.3. MySQL Exporter setelah reset penuh

Reset monitoring penuh menghapus container `moodle-mysql-exporter`.

Exporter tersebut dikelola oleh Moodle Docker Compose stack, bukan oleh monitoring role.

Moodle, MariaDB, dan volume Moodle dipertahankan sesuai implementasi reset.

Untuk membuat ulang exporter, jalankan deployment Moodle:

```bash
ansible-playbook playbooks/site.yml \
  --limit serverA --tags moodle \
  --ask-vault-pass --ask-become-pass
```

Catatan: ini berlaku untuk `reset_mode=full`, karena mode `config` tidak menghapus container exporter.

---

## 15. Reset Deployment Moodle Server A

Playbook:

```text
playbooks/reset-serverA.yml
```

Digunakan untuk menghapus deployment Moodle Server A agar proses restore dan deployment dapat diulang dari kondisi awal.

Reset ini **bukan** reset seluruh infrastruktur Server A.

### 15.1. Komponen yang dihapus

Reset deployment Moodle mencakup komponen berikut sesuai implementasi playbook:

- Container Moodle melalui Docker Compose.
- Docker volumes yang digunakan deployment Moodle, termasuk volume database.
- Direktori source Moodle aktif.
- Direktori `moodledata` aktif.
- File runtime `.env`.
- File runtime `docker-compose.yml`.
- Image PHP legacy `moodle-servera-php:8.3` jika masih tersedia.

**Perhatian:** Database Moodle aktif beserta data pada volume terkait akan dihapus.

Image PHP legacy dihapus untuk membersihkan sisa deployment versi sebelumnya. Image tersebut bukan image yang digunakan oleh konfigurasi terbaru.

Pastikan backup tersedia dan sudah diverifikasi.

### 15.2. Komponen yang dipertahankan

Reset dirancang untuk mempertahankan komponen di luar deployment Moodle, antara lain:

- Backup Moodle:
  - `moodle.sql.gz`
  - `moodle-source.tar.gz`
  - `moodledata.tar.gz`
- Repository Ansible.
- Docker Engine.
- BIND9 dan konfigurasi DNS.
- Grafana.
- Prometheus.
- Alertmanager.
- Konfigurasi monitoring.
- Website statis `lingga-ramadhan.net`.
- Konfigurasi Nginx dan SSL di luar file runtime Compose yang dihapus.

Periksa implementasi playbook sebelum mengasumsikan file atau direktori tertentu dipertahankan. Reset ini tidak dimaksudkan untuk menghapus seluruh Docker image, Docker Engine, atau data monitoring.

### 15.3. Pemeriksaan sebelum reset

Periksa sintaks:

```bash
ansible-playbook playbooks/reset-serverA.yml \
  --syntax-check
```

Pastikan:

- Target hanya `serverA`.
- `server_role` adalah `primary`.
- Backup tersedia.
- SHA-256 backup cocok.
- Tidak ada data Moodle aktif yang masih diperlukan.
- IP Server A sesuai dengan teks konfirmasi.

### 15.4. Menjalankan reset

Contoh:

```bash
ansible-playbook playbooks/reset-serverA.yml \
  --limit serverA \
  --ask-vault-pass --ask-become-pass \
  -e confirm_serverA_reset=true \
  -e reset_confirmation_text=RESET_SERVERA_MOODLE_TO_10.10.10.20
```

Ganti IP pada teks konfirmasi dengan nilai `server_ip` aktual.

Teks konfirmasi harus sama persis dengan format yang diperiksa oleh playbook:

```text
RESET_SERVERA_MOODLE_TO_<IP_SERVER_A>
```

Playbook memiliki pemeriksaan keamanan untuk mencegah reset dijalankan pada target yang salah.

### 15.5. Setelah reset

Setelah reset berhasil, ulangi proses:

1. Restore source, moodledata, dan SQL.
2. Deploy role Moodle.
3. Jalankan validasi otomatis.
4. Lakukan pengujian manual.

**Jangan menjalankan reset ini hanya untuk mengganti IP, subnet, SSL, atau konfigurasi monitoring.** Reset menghapus data deployment Moodle aktif.

---

## 16. Git dan File Rahasia

### 16.1. File yang boleh masuk Git

- Playbook.
- Role.
- Template `.j2`.
- Inventory non-rahasia.
- `vault.yml.example`.
- README.
- Dokumentasi.

### 16.2. File yang jangan di-commit

- `inventory/group_vars/managed/vault.yml` asli.
- Password dan secret.
- `.env`.
- `config.php`.
- `.my.cnf`.
- Private key dan certificate yang bersifat rahasia.
- SQL dump.
- Source archive.
- `moodledata`.
- Backup rollback.

### 16.3. Pemeriksaan sebelum commit

```bash
git status --short
git diff --check
git diff --cached --stat
```

Periksa isi staged changes:

```bash
git diff --cached
```

Pastikan tidak ada secret atau file backup yang ikut masuk Git.

### 16.4. Contoh commit dan push

Periksa branch:

```bash
git branch --show-current
```

Stage hanya file yang memang akan di-commit:

```bash
git add README.md
```

Untuk perubahan lainnya, tambahkan file yang sudah diperiksa secara eksplisit.

Periksa staged changes:

```bash
git diff --cached --check
git diff --cached --stat
git diff --cached
```

Jika sudah benar:

```bash
git commit -m "docs: update deployment and operations guide"
git push origin main
```

Sesuaikan nama branch jika tidak menggunakan `main`.

Jangan melakukan commit atau push sebelum seluruh perubahan kode dan dokumentasi selesai diperiksa.

---

## 17. Troubleshooting dan Batasan

### 17.1. SSH gagal

Periksa:

- IP Server A.
- Gateway dan routing.
- Firewall.
- Username.
- SSH key.
- Hak sudo.

Pastikan SSH berfungsi sebelum menjalankan Ansible.

### 17.2. Backup ditolak

Periksa:

- Nama file.
- SHA-256.
- Versi dan build Moodle.
- Struktur arsip source.
- Struktur arsip moodledata.

Jangan menonaktifkan pemeriksaan hash untuk melewati validasi.

### 17.3. Restore gagal karena direktori tidak kosong

Jangan langsung menghapus direktori.

Periksa isi direktori dan pastikan data boleh diganti sebelum melanjutkan.

### 17.4. Database tidak bisa login setelah Vault berubah

Password pada MariaDB volume yang sudah pernah diinisialisasi tidak otomatis berubah hanya karena nilai Vault diperbarui.

Jangan menghapus volume sebagai jalan pintas. Periksa akun database, volume, dan prosedur rotasi password.

### 17.5. Moodle tidak tampil

Periksa:

- Status container.
- Log PHP-FPM.
- Log Nginx.
- Log MariaDB.
- Konfigurasi `config.php`.
- Kesesuaian `wwwroot`.
- DNS.
- Sertifikat SSL.
- Hak akses `moodledata`.

Perintah pemeriksaan:

```bash
docker ps
```

```bash
docker logs moodle
docker logs moodle-db
docker logs moodle-nginx
```

### 17.6. Prometheus target DOWN

Periksa:

- Status exporter.
- IP dan port target.
- Firewall.
- Routing.
- Konfigurasi scrape.
- Log Prometheus.

Periksa target melalui:

```text
https://prometheus.lingga-ramadhan.net/targets
```

Jika target peer DOWN, pastikan Server B memang aktif dan endpoint exporter tersedia.

### 17.7. Alert tidak muncul

Periksa:

- Apakah metric tersedia.
- Apakah ekspresi PromQL menghasilkan data.
- Apakah label selector sesuai.
- Apakah kondisi `for` sudah terpenuhi.
- Apakah konfigurasi alert berhasil dimuat.
- Apakah Alertmanager menerima alert.

Periksa:

```text
https://prometheus.lingga-ramadhan.net/alerts
```

### 17.8. Grafana menampilkan No Data

Periksa:

- Datasource Prometheus.
- UID datasource.
- Query PromQL.
- Nama metric.
- Label selector.
- Rentang waktu dashboard.
- Status Prometheus.

Jika dashboard diprovisioning melalui Ansible, pastikan perubahan permanen dilakukan pada template JSON, bukan hanya melalui UI.

### 17.9. DNS tidak resolve

Periksa:

```bash
sudo named-checkconf
```

```bash
sudo systemctl status bind9
```

```bash
dig @10.10.10.20 lingga-ramadhan.net
```

Periksa pula:

- Forward zone.
- Reverse zone.
- Serial zona.
- Record A dan PTR.
- Gateway.
- Resolver OS.
- Firewall TCP/UDP 53.

### 17.10. Sertifikat tidak dipercaya browser

Sertifikat yang digunakan adalah self-signed. Browser tidak otomatis mempercayainya.

Periksa:

- Masa berlaku.
- SAN.
- Domain yang diakses.
- Sertifikat yang dipasang pada Nginx.
- Apakah CA sudah dipercaya oleh client.

Jangan menganggap `curl -k` sebagai penyelesaian masalah trust sertifikat.

### 17.11. Batasan sistem

- Server B hanya peer monitoring, bukan target deployment.
- Konfigurasi peer saat ini menggunakan satu `peer_host`.
- Mengaktifkan monitoring peer tidak otomatis memasang exporter pada peer.
- Restore Moodle belum menyediakan rollback otomatis.
- Website statis asli tidak disediakan oleh repository dan perlu disiapkan terpisah.
- Self-signed certificate memerlukan pengaturan trust pada client.
- Perubahan manual dashboard Grafana tidak menggantikan template provisioning Ansible.
- Perubahan IP harus dilakukan pada sistem operasi dan inventory secara terpisah.
- Reset Moodle dan reset monitoring merupakan prosedur berbeda dan tidak boleh digunakan sebagai jalan pintas untuk perubahan konfigurasi.

---

## 18. Referensi Struktur Repository

Struktur utama repository:

```text
.
├── AUDIT-STATUS.md
├── README.md
├── ansible.cfg
├── requirements.yml
├── docs/
├── inventory/
│   ├── hosts.ini
│   ├── host_vars/
│   │   ├── serverA.yml
│   │   └── serverB.yml
│   └── group_vars/
│       └── managed/
│           ├── main.yml
│           └── vault.yml.example
├── playbooks/
│   ├── site.yml
│   ├── restore-moodle.yml
│   ├── validate.yml
│   ├── ssl-renew.yml
│   ├── reset-monitoring.yml
│   └── reset-serverA.yml
└── roles/
    ├── common/
    ├── bind9/
    ├── docker_engine/
    ├── ssl/
    ├── website/
    ├── moodle/
    └── monitoring/
```

Beberapa role memiliki subdirektori `tasks`, `handlers`, dan `templates`.

Untuk melihat seluruh file:

```bash
find roles playbooks inventory -type f | sort
```

---

## 19. Checklist Operasional

### Sebelum deployment

- [ ] Inventory Server A benar.
- [ ] Server B tidak masuk grup managed.
- [ ] IP dan subnet sesuai Netplan.
- [ ] SSH berhasil.
- [ ] `ansible.cfg` terbaca dari root repository.
- [ ] Collection `community.docker` tersedia.
- [ ] Vault sudah dibuat dan dienkripsi.
- [ ] Backup tersedia dan SHA-256 cocok.
- [ ] Website statis asli sudah disiapkan.

### Setelah deployment

- [ ] BIND9 berjalan.
- [ ] DNS forward dan reverse sesuai.
- [ ] Docker Engine berjalan.
- [ ] Prometheus berjalan.
- [ ] Grafana berjalan.
- [ ] Alertmanager berjalan.
- [ ] Node Exporter berjalan.
- [ ] Blackbox Exporter berjalan.
- [ ] cAdvisor berjalan.
- [ ] Moodle PHP-FPM berjalan.
- [ ] MariaDB sehat.
- [ ] Nginx berjalan.
- [ ] HTTPS Moodle dapat diakses.
- [ ] Website statis dapat diakses.
- [ ] Dashboard Grafana menampilkan data.
- [ ] Alert Prometheus dapat dievaluasi.
- [ ] Peer monitoring sesuai kondisi Server B.

### Sebelum perubahan konfigurasi

- [ ] Periksa variabel yang akan diubah.
- [ ] Periksa template yang menggunakan variabel tersebut.
- [ ] Periksa handler terkait.
- [ ] Periksa tag task.
- [ ] Jalankan syntax check.
- [ ] Jalankan `git diff --check`.
- [ ] Simpan backup konfigurasi penting.
- [ ] Validasi hasil setelah deployment.

---

**Akhir dokumentasi.**
