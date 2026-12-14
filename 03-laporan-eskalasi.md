# 3. Laporan Eskalasi

**Dari:** L1 Support (On-Site)
**Kepada:** L2 Support (tembusan L3 Support)
**Tanggal/Jam:** Senin, 14 Desember 2026, ±08:35 WIB
**Rilis terkait:** OrderTrack v2.4 (Minggu 22:00 WIB)

Definisi prioritas dan level support: lihat [README](README.md#2-definisi-prioritas-dan-level-support).

---

## ESKALASI 1: P1 – Error 504 (#103, #102, #106-B)

### Ringkasan
- **Situasi:** Submit order dan konfirmasi pengiriman gagal dengan `504 Gateway Timeout` di minimal 3 lokasi (Surabaya, Bandung, Medan) sejak ±08:05 WIB.
- **Latar belakang:** hari tutup buku mingguan; rilis v2.4 dilakukan ±10 jam sebelumnya.
- **Penilaian L1:** pola multi-lokasi di waktu yang sama mengarah ke masalah di sisi server/back end. Penyebab belum diketahui.
- **Permintaan:** investigasi segera dan estimasi pemulihan yang bisa disampaikan ke distributor.

### Tiket Terkait (urutan prioritas)
| Urutan | Tiket | Lokasi | Gejala | Dampak |
|---|---|---|---|---|
| 1 | #103 | Surabaya | Loading lalu 504 saat "Konfirmasi Pengiriman" | **Truk antre di gudang**, pengiriman tertahan |
| 2 | #102 | Bandung | 504 saat submit order (3x coba), stok tidak berkurang, **draft order hilang** | Order tidak bisa dibuat; risiko **duplikat** atau **data tidak tersimpan di database** |
| 3 | #106-B | Medan | Rekan pelapor kena 504 saat submit order | Menambah satu lokasi terdampak |

### Timeline
| Waktu (WIB) | Kejadian |
|---|---|
| Minggu 22:00 | Rilis v2.4 |
| Senin 08:05 | Gejala 504 pertama (Bandung) |
| 08:20–08:28 | Laporan #102, #103, #106 masuk |
| ±08:35 | Eskalasi P1 ke L2/L3 |

### Dampak
- **Operasional:** order dan pengiriman terhenti di hari tutup buku; truk menunggu di Surabaya.
- **Data:** draft hilang dan percobaan submit berulang, sehingga ada risiko order ganda atau transaksi tidak tersimpan.

### Yang Diminta
**Dari L2:**
1. Cek status server/back end sejak 08:00: gangguan atau ada maintenance.
2. Cek log request gagal untuk akun Surabaya, Bandung, dan Medan.
3. Cek **integritas data**: order duplikat, draft yang hilang, kecocokan stok dengan transaksi, dan order yang mungkin tidak tersimpan di database.

**Dari L3 (jika L2 menemukan indikasi terkait v2.4):**
1. Analisis apakah perubahan di v2.4 menyebabkan timeout.
2. Putuskan mitigasi, termasuk opsi **rollback v2.4**.

### Hipotesis (BELUM TERKONFIRMASI)
1. Perubahan di v2.4 (termasuk session) membuat proses di server lambat atau gagal.
2. Beban hari tutup buku memperparah kondisi setelah rilis.
3. Gangguan server/database atau maintenance yang kebetulan bersamaan dengan rilis.

### Informasi Tambahan: Gagal Login di Medan (#106-A)
Pengguna Medan juga gagal login dengan pesan `Invalid Session / Token Expired`. Tiket ini ditangani L1 sebagai P3 (clear cache + login ulang), tetapi dicantumkan di sini karena mungkin berkaitan dengan perubahan session v2.4. **Hasil login ulang akan kami laporkan ke L2.**

### Tindakan L1 yang Sudah Dilakukan
- Mengelompokkan tiket menjadi satu insiden dan menetapkan P1.
- Meminta pengguna **berhenti retry** dan mencatat data order.
- Meminta data pendukung dari semua pelapor.
- Menyiapkan pengumuman ke distributor.

### Data dari Pelapor (diminta; akan diteruskan begitu masuk)
| Tiket | Data yang diminta |
|---|---|
| #103 | Screenshot 504, jam klik "Konfirmasi Pengiriman", nomor pengiriman/DO, jumlah truk/pengiriman tertahan, versi aplikasi, perangkat, browser (jika lewat web) |
| #102 | Screenshot 504, jam tiap 3 percobaan, isi order (customer, SKU, qty), nomor order/draft jika ada, apakah ada order yang tidak dikenal di daftar |
| #106-B | Nama rekan terdampak, screenshot 504, jam kejadian, aksi yang sedang dilakukan, perangkat, browser (jika lewat web) |

---

## ESKALASI 2: P2 – Selisih Harga SKU-992 (#105)

- **Tiket:** #105 (Bekasi). Harga SKU-992 di aplikasi berbeda dengan katalog bulan ini, padahal aplikasi sudah versi terbaru.
- **Status draf:** dikirim setelah bukti awal dari pelapor terkumpul.
- **Tujuan:** L2 Support (L3 Support bila ditemukan bug).
- **Alasan P2:** detail masalah belum diketahui. Pelapor sudah memperbarui aplikasi ke versi terbaru, tetapi harga masih berbeda. Bisa jadi ada cache sisa versi sebelumnya, masalah di database/server atau data tidak sinkron/cache setelah v2.4. Jika benar, order bisa tercatat dengan harga salah.
- **Permintaan:**
  1. Cek harga SKU-992 di sistem (nilai, tanggal efektif, grup harga/wilayah Bekasi) dan bandingkan dengan katalog.
  2. Cek apakah data harga tersinkron dengan benar atau tertahan di cache.
  3. Cek apakah SKU lain juga berbeda dan apakah pengguna lain melihat harga yang sama.
  4. Cek apakah sudah ada order yang tercatat dengan harga salah.
  5. Jika terbukti bug: **regression testing** oleh L3 pada fitur terkait.
- **Tindakan L1:** meminta pengguna menahan transaksi SKU ini sampai harga dikonfirmasi, serta membersihkan cache lalu mengecek ulang harganya. L1 tidak mengubah harga.
- **Data dari pelapor (diminta):** kode SKU, harga di aplikasi vs katalog, edisi katalog, screenshot aplikasi dan halaman katalog, jam dilihat, wilayah/grup harga, versi aplikasi, dan apakah sudah ada order dengan SKU ini.
- **Turun ke P3 jika** L2 memastikan penyebabnya sederhana dan terbatas.
- **Naik ke P1 jika** harga salah ditemukan di banyak lokasi dan mengganggu transaksi.

---

## CATATAN: Tiket P3 (Ditangani L1 dan Dipantau)

### #101: Permintaan akun Admin via WhatsApp
- **Status:** **ditahan/ditolak** karena tidak lewat tiket resmi dan tanpa persetujuan tertulis System Owner.
- **Tindakan:** pengirim diarahkan membuat tiket resmi (nama lengkap Rina, jabatan, email resmi, role yang diminta, alasan bisnis) dengan persetujuan tertulis System Owner. Pengajuan di luar jalur resmi oleh ASM dicatat di tiket, dan atasan L1 diberi tahu sebagai informasi.

### #106-A: Gagal login (Invalid Session / Token Expired)
- **Tindakan:** catat draft order yang belum terkirim, bersihkan cache aplikasi (*Clear Cache/Clear Data*), atau jika lewat browser lakukan hard refresh dan hapus cache/cookie, lalu logout dan login ulang.
- **Data diminta:** screenshot error, jam, perangkat, browser (jika lewat web), hasil setelah clear cache.
- **Eskalasi ke L2 jika:** clear cache tidak berhasil, atau pengguna lain melaporkan hal yang sama.

### #104: Email reset tidak masuk
- **Tindakan:** pengguna diberi tahu bahwa pengirim email reset sekarang `noreply@ordertrack-sys.id` dan diminta cek Spam/Junk.
- **Data diminta:** email terdaftar, jam permintaan reset, jenis email (domain perusahaan/publik), screenshot pesan setelah klik "Lupa Password", hasil cek Spam.
- **Eskalasi ke L2 jika:** email tetap tidak masuk, atau pengguna lain melaporkan hal yang sama.

---

## Ringkasan Status

| Tiket | Prioritas | Tujuan | Status |
|---|---|---|---|
| #103, #102, #106-B | P1 | L2 (tembusan L3) | Dieskalasi |
| #105 | P2 | L2 (L3 bila bug) | Menunggu bukti awal, lalu dieskalasi |
| #101 | P3 | L1 | Ditahan/ditolak, menunggu pengajuan resmi |
| #106-A | P3 | L1 | Clear cache, dipantau |
| #104 | P3 | L1 | Info domain baru, dipantau |
