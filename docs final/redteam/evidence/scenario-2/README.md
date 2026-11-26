# Bukti Teknis Skenario 2 — Uji Akses SSH (S2a) & Akses Dashboard Web Tanpa Autentikasi (S2b)

Dokumen ini merangkum seluruh artefak pengujian, deteksi, mitigasi, dan verifikasi ulang untuk **Skenario 2** pada Target Node BiliCheck.

---

## 1. Ringkasan Eksekusi

| Sub-Skenario | Fokus Pengujian | Hasil Awal (Before) | Deteksi & Mitigasi | Hasil Verifikasi (After) |
|---|---|---|---|---|
| **S2a** | Uji Akses SSH & Verifikasi Konfigurasi | 1 percobaan login `root` & koneksi *timeout* (port 22 dibatasi UFW). Fail2ban aktif (`Total failed: 0`, `Total banned: 0`). | Terdeteksi IDS Sguil: `ET SCAN Potential SSH Scan` pada **01:44:44 GMT** (port 22 dari Kali). | Akses SSH dari jaringan luar tetap tertutup oleh UFW; konfigurasi Fail2ban terverifikasi aktif. |
| **S2b (S2-F01)** | Akses Dashboard Web Tanpa Autentikasi | Dashboard dapat diakses langsung tanpa autentikasi (`HTTP 200`). Tidak ditemukan *route* `/login` (`GET /login` mengembalikan `404`). | Mitigasi **A5** diterapkan pada **04:03:50** (HTTP Basic Auth dengan kredensial di `/etc/bilicheck.env`). | Verifikasi pada **04:05:43**: akses tanpa kredensial ditolak (`HTTP 401`), akses dengan kredensial valid berhasil (`HTTP 200`). |

---

## 2. Daftar Berkas Bukti (Evidence)

* **`S2-flask-auth-review.txt`** *(Versi sebelum mitigasi A5)* — Tinjauan kode sumber aplikasi Flask sebelum penerapan autentikasi. Mengonfirmasi bahwa sebelumnya tidak terdapat mekanisme *login*, *session*, maupun *route* `/login`.
* **`s2b_akses_dashboard_tanpa_autentikasi.txt`** — Bukti akses HTTP ke dashboard tanpa kredensial sebelum mitigasi (status `200 OK`).
* **`S2b-dashboard-noauth.png`** — Tangkapan layar dashboard yang terbuka langsung tanpa autentikasi sebelum mitigasi.
* **`S2b-mitigation-verification.txt`** — Log verifikasi pasca-mitigasi A5 (**04:05:43**), membuktikan permintaan tanpa kredensial mendapat `HTTP 401 Unauthorized`.
* **`S2b-dashboard-mitigated.txt`** — Bukti respons server setelah autentikasi diterapkan pada endpoint dashboard.

---

## 3. Analisis & Catatan Teknis

### 3.1 Skenario 2a — Uji Akses SSH & Verifikasi Konfigurasi
Pengujian pada S2a berupa uji akses SSH dan verifikasi konfigurasi pertahanan (bukan *brute force* penuh dengan Hydra). Meskipun status Fail2ban mencatat `Total failed: 0` dan `Total banned: 0` karena trafik sudah ditahan lebih awal oleh aturan firewall UFW, aktivitas percobaan akses ke port 22 dari mesin Kali tetap tercatat oleh IDS Sguil sebagai alert **`ET SCAN Potential SSH Scan`** pada **01:44:44 GMT**. Hal ini menunjukkan lapisan pertahanan jaringan (UFW) dan deteksi (IDS) bekerja secara bersamaan.

### 3.2 Skenario 2b (S2-F01) — Mitigasi Autentikasi Dashboard (A5)
* **Akar Masalah:** Aplikasi web Flask awalnya tidak memiliki lapisan autentikasi maupun manajemen sesi.
* **Tindakan Mitigasi (04:03:50):** Penerapan HTTP Basic Authentication pada level aplikasi dengan penyimpanan kredensial terpisah di `/etc/bilicheck.env`.
* **Verifikasi (04:05:43):** Pengujian ulang memastikan akses anonim ditolak (`HTTP 401`).
* **Catatan Pengembangan Lanjutan:**
  * Fungsi `hmac.compare_digest` pada string non-ASCII berpotensi memunculkan *error* (`HTTP 500` alih-alih `401`). Meskipun akses tetap tertutup, input sebaiknya di-*encode* ke `bytes` terlebih dahulu.
  * Akun `admin_demo` dan `user_demo` di basis data tidak pernah digunakan untuk *login* dashboard (karena *route* `/login` tidak ada). Mengingat kueri dashboard melakukan `JOIN` ke tabel `users` untuk menampilkan kolom **pengukur**, rekomendasi perbaikan adalah **mengganti kata sandi atau menonaktifkan akun tersebut setelah memeriksa relasi data pengukuran**, bukan langsung menghapus baris datanya.