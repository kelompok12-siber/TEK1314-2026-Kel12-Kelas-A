# PBL Keamanan Siber — Target Node BiliCheck (Kelompok 12)

Repository ini berisi seluruh artefak pengujian keamanan (*Red Team*), pertahanan & pemantauan (*Blue Team*), log siklus *Purple Team Loop*, serta dokumentasi pelaporan insiden final pada replika **Target Node BiliCheck** di lingkungan VirtualBox.

> **Catatan Lingkungan:** Seluruh pengujian dilakukan pada lingkungan lab terisolasi di VirtualBox menggunakan data sintetis dan tidak menyentuh sistem produksi mitra.

---

## 1. Topologi & IP Plan Lab

| Peran | Hostname / Platform | Alamat IP | Keterangan |
|---|---|---|---|
| **Red Team (Attacker)** | `kali` (Kali Linux) | `192.168.12.100` | Simulasi serangan jaringan, uji kontrol akses, dan pengujian web/API. |
| **Target Node** | `kelompok-12` (Ubuntu Server 24.04) | `192.168.12.5` (Internal) / `192.168.56.10` (Host-Only) | Layanan Flask Dashboard (`port 5000`), MySQL (`127.0.0.1:3306`), UFW, dan Fail2ban. |
| **Blue Team (IDS/Monitoring)** | Security Onion | `192.168.12.200` | Pemantauan trafik jaringan dan deteksi intrusi (Sguil / Snort-Suricata). |
| **Admin Host** | Windows Host | `192.168.56.1` | Akses administrasi SSH berbasis *public key* melalui adapter Host-Only. |

Detail diagram dan dokumentasi IP plan lengkap tersedia di [`docs/design/`](docs/design/).

---

## 2. Ringkasan Hasil Purple Team Loop

| Skenario | Fokus Pengujian | Hasil Awal (*Before*) | Deteksi & Mitigasi | Status Akhir |
|---|---|---|---|---|
| **Skenario 1** | *Reconnaissance* (`nmap` SYN scan) | Port `22` terblokir UFW; port `5000` terbuka. | Alert `PBL TEST - SYN Scan Detected` tertangkap di Sguil. | **Selesai (Terdeteksi)** |
| **Skenario 2a** | SSH Brute Force & Hardening | SSH diblokir pada jaringan internal; login `root` & password dinonaktifkan. | UFW, SSH Key-Only (`A3`), dan Fail2ban (`A4`) aktif. | **Selesai (Terblokir)** |
| **Skenario 2b (`S2-F01`)** | Akses Dashboard Flask Tanpa Autentikasi (`port 5000`) | Dashboard merespons `200 OK` dan menampilkan data tanpa login. | HTTP Basic Auth (`@requires_auth`) + *fail-closed env guard* di `/etc/bilicheck.env` (`A5`). | **Dimitigasi & Terverifikasi (`401` / `200`)** |
| **Skenario 3** | Web/API Payloads (SQLi, XSS, Path Traversal) | Payload terkirim ke port `5000`; aplikasi hanya menjalankan query `SELECT` statis. | Custom IDS rules (`sid 1000010–1000012`) aktif di Sguil dan berkorelasi dengan `journalctl`. | **Selesai (Terdeteksi)** |

---

## 3. Struktur Artefak Repository

```text
.
├── README.md                                     # Ringkasan proyek & indeks artefak
├── docs/
│   ├── purple-team-log.md                        # Log siklus lengkap Purple Team Loop
│   ├── design/
│   │   ├── topology.png                          # Diagram topologi jaringan lab
│   │   └── ip_plan.md                             # Dokumentasi IP plan & rule custom IDS
│   ├── blueteam/
│   │   ├── hardening_checklist.md                # Checklist hardening terbaru (A1–C5)
│   │   └── evidence/                             # Bukti konfigurasi & verifikasi Blue Team
│   ├── redteam/
│   │   ├── attack_plan.md                        # Rencana skenario serangan Fase 2
│   │   └── evidence/
│   │       ├── scenario-1/                       # Bukti reconnaissance & alert SYN scan
│   │       ├── scenario-2/                       # Bukti SSH, dashboard before, mitigasi & verifikasi
│   │       └── scenario-3/                       # Bukti payload web/API & custom IDS rules
│   ├── presentation-minggu9/
│   │   └── tech_stack_declaration.md             # Deklarasi tech stack & arsitektur (Minggu 9)
│   ├── final/
│   │   ├── incident_report.pdf                   # Laporan insiden final (NIST SP 800-61r2)
│   │   └── video_demo.mp4                        # Rekaman demonstrasi siklus Purple Team Loop (5–8 menit)
│   │                                              # (atau tautan Drive/YouTube unlisted jika berkas besar)
│   └── presentation-final/
│       └── slides.pdf                            # Dek slide presentasi final
```

---

## 4. Dokumen Kunci

* **Log Integrasi Purple Team:** [`docs/purple-team-log.md`](docs/purple-team-log.md)
* **Checklist Hardening Sistem:** [`docs/blueteam/hardening_checklist.md`](docs/blueteam/hardening_checklist.md)
* **Rencana Serangan (Fase 2):** [`docs/redteam/attack_plan.md`](docs/redteam/attack_plan.md)
* **Laporan Insiden Final (NIST SP 800-61r2):** [`docs/final/incident_report.pdf`](docs/final/incident_report.pdf)
* **Slide Presentasi Final:** [`docs/presentation-final/slides.pdf`](docs/presentation-final/slides.pdf)
* **Video Demo:** [`docs/final/video_demo.mp4`](docs/final/video_demo.mp4) 

---

## 5. Bukti Pengujian & Mitigasi

* [`docs/redteam/evidence/scenario-1/`](docs/redteam/evidence/scenario-1/) — Output `nmap` & tangkapan layar Sguil SYN Scan.
* [`docs/redteam/evidence/scenario-2/`](docs/redteam/evidence/scenario-2/) — Konfigurasi SSH/Fail2ban, bukti akses sebelum mitigasi (`200 OK`), bukti verifikasi HTTP Basic Auth, serta log `systemd`/`journalctl` pasca-mitigasi.
* [`docs/redteam/evidence/scenario-3/`](docs/redteam/evidence/scenario-3/) — Uji *payload* HTTP, log `journalctl`, konfigurasi *custom rules* IDS, dan tangkapan layar Sguil.

---

## 6. Kontributor (Kelompok 12)

* Tim Red Team, Blue Team, dan System Hardening — Kelompok 12.