# Hardening Checklist — Target Node BiliCheck
**Platform:** Ubuntu Server 24.04, Flask, MySQL  
**Pembaruan status:** 26 November 2026  
**Lingkungan:** Replika Target Node BiliCheck pada jaringan VirtualBox

## 1. Ringkasan Status

Checklist ini merupakan pembaruan dari hardening baseline Minggu ke-9 (20 Oktober 2026), berdasarkan konfigurasi terbaru, bukti pemeriksaan sampai 25 November 2026, serta hasil mitigasi siklus *Purple Team Loop* pada 26 November 2026.

| Kategori | Selesai | Sebagian | Belum / Tidak diterapkan |
|---|---:|---:|---:|
| A. Access & Authentication | 5 | 0 | 0 |
| B. Service & Attack Surface | 6 | 2 | 0 |
| C. Data & Application | 3 | 1 | 1 |
| **Total** | **14** | **3** | **1** |

**Keterangan status:**
- **Selesai:** kontrol telah diterapkan dan memiliki bukti pendukung.
- **Sebagian:** pemeriksaan atau penerapan sudah dilakukan, tetapi masih ada pekerjaan yang belum tuntas.
- **Belum:** kontrol belum diterapkan.
- **Tidak diterapkan pada implementasi saat ini:** fitur atau alur yang menjadi objek kontrol belum tersedia sehingga kontrol belum dapat dinilai melalui pengujian fungsional.

Alamat layanan:
- Dashboard Flask: `192.168.12.5:5000` (jaringan internal).
- SSH administrasi: `192.168.56.10` (host-only).
- Kali Linux: `192.168.12.100`.
- Security Onion: `192.168.12.200`.

---

## 2. A. Access & Authentication

| # | Kontrol | Status | Hasil pemeriksaan | Evidence |
|---|---|---|---|---|
| A1 | Login root SSH dinonaktifkan | Selesai | `PermitRootLogin no` | `sshd-config.txt`, `00-sebelum-hardening.txt`, `01-ssh-hardening.png`, `ssh-login-gagal.txt`, `07-ssh-root-login-gagal.png`, `A3-ssh-hardening-final.txt` |
| A2 | Percobaan autentikasi SSH dibatasi | Selesai | `MaxAuthTries 3` dan `LoginGraceTime 30` | `sshd-config.txt`, `01-ssh-hardening.png`, `ssh-login-gagal.txt`, `07-ssh-root-login-gagal.png` |
| A3 | Password authentication SSH dinonaktifkan dan key-based authentication digunakan | Selesai | `passwordauthentication no`, `pubkeyauthentication yes`; pengujian login menggunakan public key berhasil | `A3-ssh-auth-status.txt`, `A3-ssh-key-success.txt`, `A3-ssh-hardening-final.txt` |
| A4 | Fail2ban / rate-limit login SSH | Selesai | Fail2ban aktif dan enabled; jail `sshd` aktif; `maxretry=5`, `findtime=600`, `bantime=600` | `A4-fail2ban-status.txt`, `A4-fail2ban-final.txt` |
| A5 | Autentikasi pada Dashboard Web Flask (`S2-F01` Mitigation) | Selesai | Ditambahkan dekorator `@requires_auth` (HTTP Basic Auth) pada route `/` menggunakan `hmac.compare_digest()` dan pengecekan *fail-closed* pada variabel environment (`BILICHECK_ADMIN_USER`, `BILICHECK_ADMIN_PASSWORD`); akses tanpa kredensial/password salah ditolak `401 Unauthorized` dan kredensial sah mengembalikan `200 OK` | `s2b_akses_dashboard_tanpa_autentikasi.txt`, `S2b-dashboard-mitigated.txt`, `S2b-mitigation-verification.txt` |

### Catatan kategori A

- **A3:** Konfigurasi SSH telah divalidasi menggunakan `sshd -t` dan layanan SSH aktif. Login menggunakan public key dari Windows berhasil.
- **A4:** Pemeriksaan terakhir menunjukkan satu jail aktif, yaitu `sshd`. Tidak ada IP yang sedang diblokir pada saat pengambilan bukti. Hal ini menunjukkan kondisi pemblokiran saat pemeriksaan, bukan bukti bahwa percobaan gagal telah disimulasikan.
- **A5:** Menutup temuan *Purple Team Loop* `S2-F01` (dashboard terbuka tanpa login). Kredensial admin disimpan di `/etc/bilicheck.env` dan dimuat melalui `systemd` `EnvironmentFile` tanpa di-*hardcode* pada `app.py`.
- File bukti sebelum dan sesudah konfigurasi tetap dipertahankan untuk menunjukkan perubahan konfigurasi.

---

## 3. B. Service & Attack Surface

| # | Kontrol | Status | Hasil pemeriksaan | Evidence |
|---|---|---|---|---|
| B1 | Firewall UFW aktif dengan default deny incoming | Selesai | Kebijakan incoming menggunakan `deny` | `ufw-status.txt`, `06-bukti-akhir-2-ss-ip-ufw.png` |
| B2 | Dashboard 5000/tcp dibatasi ke jaringan internal | Selesai | Akses dashboard dibatasi ke `192.168.12.0/24` melalui interface internal `enp0s8` | `ufw-before-after.txt`, `ufw-status.txt`, `kali-verifikasi.txt`, `02-ufw-sebelum-sesudah-hapus-rule.png`, `nmap-before-after.txt`, `08-nmap-sebelum.png`, `09-nmap-sesudah.png` |
| B3 | SSH dibatasi ke adapter host-only | Selesai | Rule SSH dibatasi ke `192.168.56.0/24` melalui `enp0s9` | `ufw-before-after.txt`, `ufw-status.txt`, `kali-verifikasi.txt`, `nmap-before-after.txt` |
| B4 | MySQL tidak diekspos ke jaringan | Selesai | MySQL hanya listen pada `127.0.0.1:3306` dan `127.0.0.1:33060` | `listening-ports.txt`, `06-bukti-akhir-2-ss-ip-ufw.png` |
| B5 | Flask hanya listen pada adapter internal | Selesai | Flask menggunakan alamat `192.168.12.5:5000`, bukan `0.0.0.0:5000` | `flask-bind.txt`, `listening-ports.txt`, `03-flask-bind-192.168.12.5.png` |
| B6 | Service berjalan non-root dan menggunakan systemd sandbox | Selesai | `User=kel-12`, `NoNewPrivileges=yes`, `ProtectSystem=full`, `PrivateTmp=yes`, dan pembatasan systemd lainnya | `service-status.txt`, `systemd-unit-file.txt`, `04-service-sandbox.png` |
| B7 | Update dan patch OS/paket | Sebagian | `apt update` berhasil dan proses upgrade dilakukan. Bukti pemeriksaan setelah upgrade masih menunjukkan paket `libsqlite3-0` tertunda karena phased update | `B7-before-upgrade.txt`, `B7-apt-before-after.txt`, `B7-after-upgrade.txt` |
| B8 | Audit akun/kredensial default | Sebagian | Audit menemukan akun `admin_demo` dan `user_demo` pada tabel `users`. Akun tersebut tidak dihapus saat mitigasi cepat, namun tidak lagi relevan untuk akses login karena autentikasi dashboard memakai kredensial terpisah di `/etc/bilicheck.env` | `B8-user-audit.txt`, `C4-B8-code-review.txt`, `S2b-mitigation-verification.txt` |

### Catatan kategori B

**B2 dan B3:** Pembatasan akses dilakukan melalui UFW. Hasil pengujian sebelumnya menunjukkan dashboard dapat diakses dari Kali pada jaringan internal, sedangkan SSH dari jaringan internal tidak dapat dijangkau.

**B7:** Pembaruan paket telah dilakukan, tetapi `libsqlite3-0` masih tercatat sebagai paket yang dapat diperbarui pada pemeriksaan terakhir. Status tidak dinyatakan selesai sepenuhnya. Jangan memaksakan pembaruan paket yang tertunda tanpa memeriksa kebijakan phased updates dan dampaknya terhadap sistem.

**B8:** Keberadaan akun demo (`admin_demo`, `user_demo`) pada basis data dicatat sebagai hasil audit. Akun demo tersebut tidak dihapus pada fase mitigasi cepat ini, tetapi tidak lagi relevan maupun dapat dipakai untuk autentikasi karena jalur login dashboard baru terpisah dari tabel `users` (menggunakan environment variable). Pembersihan akun demo dari tabel `users` direkomendasikan dilakukan pasca-PBL.

---

## 4. C. Data & Application

| # | Kontrol | Status | Hasil pemeriksaan | Evidence |
|---|---|---|---|---|
| C1 | Kredensial aplikasi dan database tidak ditulis langsung di source code | Selesai | Aplikasi membaca `BILICHECK_DB_PASSWORD`, `BILICHECK_ADMIN_USER`, dan `BILICHECK_ADMIN_PASSWORD` melalui environment variable dan systemd menggunakan `EnvironmentFile` | `app-env-grep.txt`, `10-grep-hardcode.png`, `systemd-unit-file.txt`, `05-bukti-akhir-1-env-grants-unit.png`, `S2b-mitigation-verification.txt` |
| C2 | Izin file environment dibatasi | Selesai | `/etc/bilicheck.env` menggunakan mode `600` dan pemilik `root:root` | `service-status.txt`, `05-bukti-akhir-1-env-grants-unit.png` |
| C3 | Database menggunakan prinsip least privilege | Selesai | `biliapp@localhost` memiliki hak `SELECT` pada tabel `pasien_bayi`, `pengukuran`, dan `users` | `mysql-grants.txt`, `05-bukti-akhir-1-env-grants-unit.png` |
| C4 | Validasi input pada endpoint API | Tidak diterapkan pada implementasi saat ini | Route `/` yang diperiksa tidak menunjukkan alur input pengguna atau parameter dinamis pada query. Belum ada endpoint input yang dapat diuji untuk validasi | `C4-B8-code-review.txt` |
| C5 | Logging aktivitas aplikasi | Sebagian | Log akses Flask terlihat melalui `journalctl`, termasuk alamat sumber, metode HTTP, path, dan status respons (`200`, `401`, `404`). Konfigurasi logging keamanan khusus belum ditemukan | `C5-application-logging.txt`, `S2b-mitigation-verification.txt` |

### Catatan kategori C

**C1:** Pemeriksaan source code menemukan penggunaan `os.environ["BILICHECK_DB_PASSWORD"]` dan `os.environ.get("BILICHECK_ADMIN_...")`, bukan kredensial yang ditulis langsung di dalam `app.py`.

**C2:** File environment dibatasi agar hanya dapat dibaca oleh pemilik root.

**C3:** Hak akses database dibatasi sesuai kebutuhan pembacaan data yang diperiksa. Pengujian fitur yang membutuhkan operasi tulis perlu mempertimbangkan hak akses `SELECT`-only tersebut.

**C4:** Hasil code review terbatas pada `app.py` baris 1–180. Tidak ditemukannya alur input pada route yang diperiksa bukan bukti bahwa seluruh komponen aplikasi bebas dari masalah validasi input. Jika endpoint input ditambahkan, validasi server-side perlu diterapkan dan diuji.

**C5:** Log akses Flask tersedia pada journal systemd dan telah merekam respons `401` maupun `200` pasca-penerapan HTTP Basic Auth. Namun, log tersebut belum dapat dianggap sebagai sistem audit keamanan lengkap karena belum memuat pencatatan detail identitas percobaan gagal maupun klasifikasi aktivitas mencurigakan.

---

## 5. Kontrol Tambahan

Kontrol berikut tidak dihitung sebagai kontrol minimum tersendiri:

- `Restart=on-failure` dan `RestartSec=5` pada unit systemd untuk membantu pemulihan layanan setelah kegagalan.
- Penggunaan environment file untuk memisahkan konfigurasi rahasia dari source code.
- Pembatasan service melalui systemd sandbox.
- Pemeriksaan kredensial HTTP Basic Auth menggunakan `hmac.compare_digest()` dan pola *fail-closed* apabila variabel environment kosong.

Bukti: `service-status.txt`, `systemd-unit-file.txt`, `app-env-grep.txt`, dan `S2b-mitigation-verification.txt`.

---

## 6. Riwayat Perubahan

| Tanggal | Perubahan |
|---|---|
| 20 Oktober 2026 | Hardening baseline Minggu ke-9; kontrol A1–A2, B1–B6, dan C1–C3 telah didokumentasikan |
| 25 November 2026 | SSH key-based authentication diverifikasi; password authentication dinonaktifkan; Fail2ban dipasang dan jail SSH diaktifkan |
| 25 November 2026 | Audit pembaruan paket, akun database/aplikasi, code review, dan logging dilakukan |
| 26 November 2026 | Mitigasi temuan `S2-F01` (kontrol A5: HTTP Basic Auth + environment guard *fail-closed*) diterapkan, diverifikasi, dan checklist diperbarui |

---

## 7. Daftar Evidence

Seluruh bukti pendukung tetap disimpan di:

- `docs/blueteam/evidence/` (bukti hardening baseline dan pembaruan konfigurasi)
- `docs/redteam/evidence/scenario-2/` (bukti pengujian dan verifikasi mitigasi `s2b_akses_dashboard_tanpa_autentikasi.txt`, `S2b-dashboard-mitigated.txt`, serta `S2b-mitigation-verification.txt`)

Bukti kondisi awal dan bukti setelah hardening tidak dihapus. File dengan nama `*-final.txt` atau `*-mitigated.txt` digunakan untuk menunjukkan hasil pemeriksaan terbaru, sedangkan file bukti sebelumnya tetap dipertahankan sebagai riwayat.

**Catatan:** Status checklist hanya menggambarkan konfigurasi dan pemeriksaan pada replika Target Node BiliCheck di lingkungan praktikum. Status ini bukan sertifikasi keamanan sistem produksi atau sistem IoT milik mitra.