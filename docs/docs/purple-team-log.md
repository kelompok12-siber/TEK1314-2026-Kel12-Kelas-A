# Purple Team Loop Log — Target Node BiliCheck
**Kelompok:** 12  
**Lingkungan Uji:** Replika Target Node BiliCheck (VirtualBox Internal Network)  
**Periode Pengujian & Mitigasi:** 25–26 November 2026  

---

## 1. Topologi & IP Plan Pengujian

| Peran Node | Hostname / OS | Alamat IP | Fungsi Pengujian |
|---|---|---|---|
| **Red Team (Attacker)** | `kali` (Kali Linux) | `192.168.12.100` | Eksekusi *reconnaissance*, uji akses SSH, uji akses dashboard tanpa autentikasi, dan payload web/API. |
| **Target Node** | `kelompok-12` (Ubuntu Server 24.04) | `192.168.12.5` (Internal) / `192.168.56.10` (Host-Only) | Layanan Flask Dashboard (`port 5000`), MySQL (`127.0.0.1:3306`), UFW, dan Fail2ban. |
| **Blue Team (Monitoring)** | Security Onion | `192.168.12.200` | Deteksi jaringan IDS (Snort/Suricata) melalui antarmuka Sguil. |

---

## 2. Ringkasan Eksekusi Skenario

| Skenario | Jenis Pengujian | Hasil Awal (*Before*) | Deteksi Blue Team | Mitigasi & Status Akhir (*After*) |
|---|---|---|---|---|
| **Skenario 1** | *Reconnaissance* (`nmap` SYN scan pada `192.168.12.5`) | Port `22/tcp` tertutup/terblokir UFW; port `5000/tcp` terbuka (`open`). | Alert `PBL TEST - SYN Scan Detected` tercatat pertama kali 25 Nov 17:44 (624 event), serta alert `ET SCAN` (port 3306 dan 4333) pada 26 Nov 01:10 di Sguil. | **Selesai (Terdeteksi)** — Pembatasan UFW & monitoring IDS berjalan efektif. |
| **Skenario 2a** | Uji Akses SSH & Verifikasi Konfigurasi (`192.168.12.5:22`) | 1 percobaan login `root` & koneksi *timeout* (port 22 dibatasi UFW); Fail2ban aktif (`Total failed: 0`, `Total banned: 0`). | Koneksi internal ditahan UFW sebelum mencapai daemon SSH, dan terdeteksi Sguil sebagai `ET SCAN Potential SSH Scan` pada **01:44:44 GMT**. | **Selesai (Terblokir & Terdeteksi)** — Kontrol UFW (B3), SSH Key-Only (A3), dan Fail2ban (A4) aktif. |
| **Skenario 2b (`S2-F01`)** | Akses Dashboard Flask Tanpa Autentikasi (`http://192.168.12.5:5000/`) | **Celah Ditemukan:** Endpoint `/` merespons `HTTP/1.1 200 OK` dan menampilkan data pengukuran pasien tanpa login (`GET /login` mengembalikan `404`). | Tidak memicu alert IDS jaringan; aktivitas hanya tercatat pada log akses `journalctl -u bilicheck`. | **Dimitigasi & Terverifikasi (Kontrol A5)** — HTTP Basic Auth + *fail-closed env guard* diterapkan; akses tanpa kredensial/password salah ditolak `401 Unauthorized`. |
| **Skenario 3** | *Web/API & Logging* (Payload SQLi, XSS, Path Traversal pada `port 5000`) | Tidak ada kerentanan aplikasi; endpoint `/` tidak memproses parameter dinamis pada query SQL (`200 OK` statis). | Uji awal (`02:04 UTC`) hanya tercatat di log Flask. Blue Team menambahkan *custom rules* IDS (`sid 1000010–1000012`); uji ulang (`02:52:29–02:52:30 GMT`) memicu alert `PBL S3` di Sguil. | **Selesai (Terdeteksi & Berkorelasi)** — Aturan deteksi kustom aktif memantau pola serangan web pada port `5000`. |

---

## 3. Detail 5 Tahap Siklus Purple Team Loop (`S2-F01` — Dashboard Tanpa Autentikasi)

### Tahap 1: Reconnaissance / Persiapan
- **Aktivitas:** Identifikasi permukaan serangan pada Target Node (`192.168.12.5`) melalui pemindaian TCP dan verifikasi kontrol baseline (`A1–A4`, `B1–B8`, `C1–C5`).
- **Hasil:** Port `5000/tcp` teridentifikasi terbuka (`Werkzeug/3.1.9 Python/3.12.3`) pada segmen internal `192.168.12.0/24`, sementara port `22/tcp` dibatasi UFW ke segmen host-only.
- **Bukti:** `docs/redteam/evidence/scenario-1/S1-nmap-full-scan.txt`, `docs/blueteam/hardening_checklist.md`

### Tahap 2: Exploitation / Eksekusi Serangan (*Red Team — Before*)
- **Perintah:** `curl -i http://192.168.12.5:5000/` dari Kali Linux (`192.168.12.100`).
- **Hasil:** Server merespons `HTTP/1.1 200 OK` dan menampilkan tabel HTML berisi `kode_pasien`, `nama_bayi`, `tanggal_lahir`, `pengukur`, dan `nilai_bilirubin` tanpa meminta autentikasi apa pun (tidak ditemukan *route* `/login`; `GET /login` mengembalikan `404`).
- **Bukti:** `docs/redteam/evidence/scenario-2/S2-flask-auth-review.txt` (versi sebelum A5), `docs/redteam/evidence/scenario-2/s2b_akses_dashboard_tanpa_autentikasi.txt`, dan `docs/redteam/evidence/scenario-2/S2b-dashboard-noauth.png`

### Tahap 3: Detection & Analysis (*Blue Team*)
- **Observasi Sguil (`192.168.12.200`):** Lalu lintas HTTP normal ke port `5000` tidak memicu alert IDS bawaan karena menggunakan koneksi TCP sah tanpa *signature* eksploitasi khas.
- **Observasi Host (`192.168.12.5`):** Log aplikasi melalui `sudo journalctl -u bilicheck` mencatat permintaan `GET / HTTP/1.1 200` dari IP sumber `192.168.12.100`, mengonfirmasi bahwa celah kontrol akses memang terekspose secara fungsional.
- **Analisis Akar Masalah:** Route `@app.route("/")` pada `~/bilicheck-backend/app.py` belum memiliki dekorator autentikasi maupun manajemen sesi.

### Tahap 4: Mitigation / Containment (*Blue Team*)
- **Langkah Perbaikan (26 November 2026, 04:03:50 UTC):**
  1. Menambahkan variabel kredensial `BILICHECK_ADMIN_USER` dan `BILICHECK_ADMIN_PASSWORD` ke `/etc/bilicheck.env` (izin file `600`, pemilik `root:root`) sehingga tidak ada kredensial yang ditulis langsung di kode sumber.
  2. Memperbarui `~/bilicheck-backend/app.py` dengan dekorator `@requires_auth` (HTTP Basic Auth) menggunakan `hmac.compare_digest()` untuk mencegah *timing attack* serta pemeriksaan *fail-closed* (`if not expected_user or not expected_pass: return False`) agar autentikasi tidak pernah lolos saat variabel lingkungan kosong.
  3. Memuat ulang layanan melalui `sudo systemctl restart bilicheck` (aktif berjalan dengan `Main PID: 24793`).
- **Catatan Audit Akun Demo (Kontrol B8):** Akun `admin_demo` dan `user_demo` pada tabel `users` MySQL sejak awal tidak pernah digunakan untuk *login* dashboard (karena tidak pernah ada *route* `/login` maupun mekanisme sesi; `GET /login` menghasilkan `404`). Selain itu, kueri dashboard melakukan `JOIN` ke tabel `users` untuk menampilkan kolom `pengukur`, sehingga pemeliharaan pasca-PBL disarankan berupa penggantian sandi atau penonaktifan akun setelah memeriksa relasi data pengukuran, bukan penghapusan baris secara langsung.
- **Bukti:** `docs/redteam/evidence/scenario-2/S2b-mitigation-verification.txt` dan `docs/blueteam/evidence/A5-dashboard-auth-final.txt`

### Tahap 5: Verification (*Red Team & Blue Team — After*)
- **Pengujian Ulang dari Kali Linux (`192.168.12.100`, 26 November 2026, 04:05:43 UTC):**
  1. **Akses tanpa kredensial (`curl -i http://192.168.12.5:5000/`):** Ditolak dengan `HTTP/1.1 401 UNAUTHORIZED` dan header `WWW-Authenticate: Basic realm="BiliCheck Login Required"`.
  2. **Akses dengan password salah (`curl -i -u admin:passwordsalah http://192.168.12.5:5000/`):** Ditolak dengan `HTTP/1.1 401 UNAUTHORIZED`.
  3. **Akses dengan kredensial sah (`curl -i -u 'admin:<REDACTED>' http://192.168.12.5:5000/`):** Berhasil diakses dengan `HTTP/1.1 200 OK`.
- **Korelasi Log Pasca-Mitigasi:** `journalctl -u bilicheck` mencatat dua respons `401` diikuti satu respons `200` dari `192.168.12.100` pada `04:05:43 UTC`, membuktikan kontrol akses aktif dan tercatat.
- **Bukti:** `docs/redteam/evidence/scenario-2/S2b-dashboard-mitigated.txt`

---

Siklus ini juga didemonstrasikan dalam `docs/final/video_demo.mp4`.