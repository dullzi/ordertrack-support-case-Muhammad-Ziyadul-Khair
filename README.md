# OrderTrack Support Case: Senin Pagi Pasca Rilis v2.4

Studi kasus penanganan 6 tiket bersamaan oleh **L1 Support (On-Site)** pada hari tutup buku mingguan distributor, beberapa jam setelah rilis OrderTrack v2.4.

> Penulis: Muhammad Ziyadul Khair  
> Peran: Application & Customer Support (L1)  
> Tanggal kasus: Senin, 14 Desember 2026, 08:30 WIB

---

## 1. Penjelasan Singkat Repository

### Konteks
- **Rilis v2.4** (Minggu 22:00 WIB) membawa dua perubahan:
  1. Mekanisme *session login* diperbarui (keamanan).
  2. Pengirim email Reset Password pindah ke domain baru `noreply@ordertrack-sys.id`.
- **Aturan Digital Compliance:** akun berhak akses tinggi (Admin / Approval) hanya boleh dibuat lewat **tiket resmi** dengan **persetujuan tertulis System Owner** *sebelum* akun dibuat.
- **Kondisi:** Senin 08:30 WIB, hari tutup buku mingguan, L1 bertugas sendirian, 6 tiket masuk hampir bersamaan.

### Isi Repository
| File | Isi |
|---|---|
| `README.md` | Penjelasan repository, definisi prioritas, dan ringkasan keputusan |
| [`02-prioritas-compliance.md`](02-prioritas-compliance.md) | Alasan prioritas tiap tiket, data yang diminta dari pelapor, dan analisis compliance |
| [`03-laporan-eskalasi.md`](03-laporan-eskalasi.md) | Laporan eskalasi ke L2 / L3 Support |
| [`04-user-guide.md`](04-user-guide.md) | Panduan untuk pengguna |
| [`05-template-balasan.md`](05-template-balasan.md) | Template balasan tiket dan pengumuman untuk L1 |

---

## 2. Definisi Prioritas dan Level Support

### Prioritas
| Level | Artinya | Cara menanganinya |
|---|---|---|
| **P1 (Tinggi)** | Proses bisnis inti terhenti atau data terancam rusak/hilang, terjadi di banyak lokasi, dan belum ada solusi sementara yang memadai. | **Langsung dieskalasi ke L2/L3**, tidak menunggu pengecekan panjang di L1. |
| **P2 (Menengah)** | Operasional belum berhenti total, tetapi ada kemungkinan kesalahan sistem (misalnya database/server) yang memengaruhi transaksi jika dibiarkan, dan cakupannya belum diketahui. | L1 mengumpulkan bukti, lalu **dieskalasi ke L2** untuk diinvestigasi hari itu juga. |
| **P3 (Rendah)** | Dampak terbatas pada satu pengguna, atau berupa permintaan layanan/prosedur, dan ada penanganan yang bisa dilakukan di L1. | **Ditangani L1** (informasi, workaround, penolakan) dan **dipantau**. Dieskalasi jika tidak berhasil atau ternyata meluas. |

### Level Support
| Level | Peran dalam kasus ini |
|---|---|
| **L1** | Menerima tiket, triase, meminta data pendukung, memberi workaround, berkomunikasi dengan pengguna, dan mengeskalasi. |
| **L2** | Analisis lebih dalam: log, data, konfigurasi, server/back end, dan integritas data. |
| **L3** | Analisis level kode: perbaikan bug, keputusan rollback v2.4, dan regression testing. |

---

## 3. Ringkasan Prioritas

**Prinsip:** semua tiket diminta **data pendukung** (screenshot, timestamp, perangkat, dll.) agar L2/L3 bisa langsung menganalisis. Rinciannya per tiket ada di [`02-prioritas-compliance.md`](02-prioritas-compliance.md).

### P1: Error 504 (langsung eskalasi ke L2/L3)
| Urutan | Tiket | Masalah | Alasan singkat |
|---|---|---|---|
| 1 | **#103** Surabaya | 504 saat Konfirmasi Pengiriman | Truk sudah antre di gudang, ada tekanan waktu keberangkatan |
| 2 | **#102** Bandung | 504 saat submit order, draft hilang | Server/back end perlu dicek (gangguan atau maintenance); ada risiko **order duplikat** atau data **tidak tersimpan di database** |
| 3 | **#106 (bagian B)** Medan | Rekan pelapor kena 504 saat submit order | Gejala sama dengan #102 dan #103, digabung ke insiden yang sama |

### P2: Perlu investigasi L2
| Urutan | Tiket | Masalah | Alasan singkat |
|---|---|---|---|
| 4 | **#105** Bekasi | Harga SKU-992 beda dengan katalog | Detailnya belum diketahui; bisa jadi ada masalah di database/server atau data tidak sinkron/cache setelah v2.4, dan bisa memengaruhi nilai order. Update aplikasi saja belum menyelesaikannya |

### P3: Ditangani L1 dan dipantau
| Urutan | Tiket | Masalah | Alasan singkat | Tindakan |
|---|---|---|---|---|
| 5 | **#101** ASM | Minta akun Admin via WhatsApp tanpa persetujuan | Permintaan layanan (bukan gangguan sistem) yang melanggar SOP/Digital Compliance; tetap P3 namun dibalas lebih awal di urutan 5 agar ASM segera mengajukan tiket resmi dan mengurus persetujuan System Owner sebelum meeting jam 10:00 | **Ditolak**, arahkan ke pengajuan resmi |
| 6 | **#106 (bagian A)** Medan | Invalid Session / Token Expired | Kemungkinan efek perubahan *session* v2.4; masih ada *workaround* yang bisa ditangani L1 | Clear cache (hard refresh jika lewat browser), login ulang, pantau |
| 7 | **#104** Semarang | Email reset tidak masuk | Kemungkinan karena pergantian domain pengirim email reset di v2.4 (masuk Spam atau terblokir sistem email) | Informasikan domain pengirim baru, pantau; eskalasi ke L2 jika belum berhasil |

---

## 4. Ringkasan Singkat Template Balasan (`05-template-balasan.md`)

File [`05-template-balasan.md`](05-template-balasan.md) berisi kumpulan template balasan standar bagi L1 Support untuk merespons seluruh tiket masuk (`#101`–`#106`) serta pengumuman massal (*broadcast*) gangguan 504 pasca rilis v2.4.

### Struktur Isi Setiap Template
- **Konfirmasi penanganan:** memberi tahu pelapor bahwa laporan diterima dan sedang ditangani (termasuk eskalasi prioritas ke L2/L3 untuk insiden 504).
- **Instruksi sementara (*workaround* / penahanan):** mengarahkan langkah aman seperti *clear cache*, pengecekan folder Spam, koordinasi SOP pengiriman, atau penahanan transaksi/akun sesuai aturan Digital Compliance.
- **Pencegahan risiko:** melarang aksi berulang (seperti *resubmit* order atau klik reset password berulang) agar tidak memicu *duplicate order* atau kendala lanjutan.
- **Permintaan data pendukung:** meminta bukti spesifik (screenshot, timestamp, versi aplikasi, perangkat/browser, hingga persetujuan System Owner) untuk mempercepat analisis L2/L3.
- **Format bilingual dalam 1 *block*:** paragraf pertama berbahasa Indonesia dan paragraf kedua terjemahan bahasa Inggris dalam satu gelembung pesan (`>`) agar siap disalin dan dikirim.

### Daftar Template yang Tersedia
| Template | Fokus Balasan |
|---|---|
| **#103** | Penanganan prioritas 504 saat Konfirmasi Pengiriman, koordinasi SOP, dan permintaan data DO/timestamp |
| **#102** | Penanganan prioritas 504 saat Submit Order, larangan *resubmit*, dan permintaan detail order |
| **#106** | Panduan catat draft & *clear cache* untuk *Invalid Session*, serta pengumpulan data error 504 |
| **#105** | Instruksi *clear cache*, cek ulang harga SKU-992, penahanan transaksi sementara, dan data pembanding katalog |
| **#104** | Informasi domain pengirim baru (`noreply@ordertrack-sys.id`), cek Spam, dan larangan klik reset berulang |
| **#101** | Penahanan permintaan akun Admin via WhatsApp dan arahan pengajuan tiket resmi + persetujuan System Owner |
| **Broadcast** | Pengumuman massal gangguan 504 sejak ±08.05 WIB, larangan *resubmit* berulang, dan imbauan catat data transaksi |
