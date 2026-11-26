# Skenario 1 — Network Reconnaissance

## Tujuan
Mengamati keterlihatan aktivitas *reconnaissance* terhadap Target Node **BiliCheck** melalui Security Onion.

## Lingkungan Pengujian

| Komponen | Alamat / Keterangan |
| :--- | :--- |
| **Attacker** | Kali Linux — `192.168.12.100` |
| **Target** | Ubuntu — `192.168.12.5` |
| **Monitoring** | Security Onion — `192.168.12.200` |

## Metode
Pengujian dilakukan menggunakan **Nmap TCP SYN Scan** dan *service detection* terhadap seluruh port TCP target.

## Hasil
* Target berhasil dijangkau.
* Port TCP `5000` teridentifikasi terbuka (*open*).
* Service teridentifikasi sebagai **HTTP Werkzeug 3.1.9 (Python 3.12.3)**.
* Sebanyak `65.534` port lainnya berstatus *filtered*.
* Security Onion menghasilkan alert lokal `PBL TEST - SYN Scan Detected` dan sejumlah alert `ET SCAN`.

## Analisis
Hasil menunjukkan bahwa aktivitas *reconnaissance* dari Kali Linux dapat diamati oleh Security Onion. Port `5000` merupakan layanan yang teridentifikasi terbuka pada Target Node, sedangkan port lainnya tidak memberikan respons yang memungkinkan identifikasi status terbuka.

Alert IDS menjadi bukti bahwa sistem monitoring mendeteksi sebagian aktivitas jaringan selama pengujian.

## Bukti
* `S1-nmap-full-scan.txt`
* `S1-sguil-scan-alerts.png`

## Kesimpulan
Skenario *Network Reconnaissance* berhasil didokumentasikan. Security Onion menghasilkan alert yang berkaitan dengan aktivitas pemindaian dari Kali Linux menuju Target Node BiliCheck.