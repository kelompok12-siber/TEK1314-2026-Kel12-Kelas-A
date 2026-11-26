# Bukti Teknis Skenario 3 — Pengujian Input Web & API (SQLi / XSS / Path Traversal)

Dokumen ini merangkum hasil pengujian validasi input pada endpoint web dan API Target Node BiliCheck, termasuk siklus *before → custom rule → after* pada deteksi IDS Security Onion (Sguil).

---

## 1. Ringkasan Eksekusi (Before → After)

| Tahap | Waktu (GMT) | Aktivitas | Hasil Aplikasi | Hasil Deteksi IDS (Sguil) |
|---|---|---|---|---|
| **Uji Awal (Before)** | **02:04** | Pengiriman payload uji input (SQLi, XSS, Path Traversal) ke endpoint web dan API. | Tidak ada kerentanan aplikasi; parameter uji tidak diproses oleh aplikasi. | Belum ada alert spesifik yang muncul pada Sguil. |
| **Mitigasi (Deteksi)** | **02:05 – 02:51** | Pembuatan dan penerapan *custom rules* IDS Security Onion (**SID 1000010 – 1000012**). | Tidak diperlukan perubahan kode aplikasi karena tidak ditemukan celah eksploitasi. | Aturan deteksi kustom aktif pada sensor Security Onion. |
| **Uji Ulang (After)** | **02:52:29 – 02:52:30** | Pengulangan pengiriman payload uji input yang sama dari mesin Kali. | Aplikasi tetap aman dan tidak memproses parameter berbahaya. | **Alert PBL S3 terdeteksi** di konsol Sguil sesuai SID 1000010–1000012. |

---

## 2. Daftar Berkas Bukti (Evidence)

* **`s3_uji_input_web_dan_api.txt`** — Catatan perintah dan respons HTTP dari pengujian payload input pada endpoint web dan API.
* **`s3_log_aplikasi_flask.txt`** — Log layanan aplikasi Flask (`journalctl`) selama pengujian input berlangsung.
* **`s3_log_aplikasi_flask_sinkron_sguil.txt`** — Log aplikasi Flask yang disinkronkan dengan waktu pengujian ulang (**02:52 GMT**) untuk korelasi dengan alert Sguil.
* **`s3_custom_rules_security_onion.txt`** — Definisi *custom rules* IDS (**SID 1000010, 1000011, 1000012**) yang diterapkan pada Security Onion untuk mendeteksi pola payload Skenario 3.
* **`S3-sguil-observation.png`** — Tangkapan layar konsol Sguil yang membuktikan munculnya alert PBL S3 pada **02:52:29–30 GMT**.

---

## 3. Analisis & Kesimpulan

* **Status Kerentanan Aplikasi:** **Tidak ditemukan kerentanan eksploitabel.** Payload yang dikirim melalui parameter query tidak diproses oleh logika aplikasi maupun kueri basis data.
* **Akar Masalah (Deteksi):** Pada pengujian awal (02:04 GMT), aturan standar IDS belum menangkap pola payload spesifik pada endpoint aplikasi target.
* **Mitigasi:** Berupa penguatan visibilitas deteksi (*detection engineering*) melalui penambahan *custom rules* Security Onion (**SID 1000010–1000012**), yang terbukti berhasil memicu alert secara akurat pada pengujian ulang pukul **02:52:29–30 GMT**.