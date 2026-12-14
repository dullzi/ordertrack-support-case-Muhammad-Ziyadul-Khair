# 2. Prioritas, Alasan & Compliance

Definisi P1, P2, P3 dan peran L1/L2/L3 ada di [README](README.md#2-definisi-prioritas-dan-level-support). Dokumen ini menjelaskan **mengapa** tiap tiket mendapat prioritas tersebut, serta **data apa yang diminta dari pelapor**.

## 2.1 Hubungan Antar Tiket

| Gejala | Tiket | Kesimpulan awal |
|---|---|---|
| `504 Gateway Timeout` saat submit order / konfirmasi pengiriman | #102 (Bandung), #103 (Surabaya), #106-B (Medan) | Kemungkinan **satu insiden yang sama**: 3 kota berbeda, mulai sekitar 08:05. Mengarah ke masalah di sisi server/back end. |
| `Invalid Session / Token Expired` | #106-A | Kemungkinan efek perubahan session v2.4. |
| Selisih harga | #105 | Bisa terkait database/server, sinkronisasi, atau cache setelah v2.4. |
| Email reset tidak masuk | #104 | Kemungkinan terkait pergantian domain pengirim v2.4. |
| Permintaan akun Admin | #101 | Permintaan layanan yang melanggar prosedur. |

> Kaitan dengan v2.4 masih **hipotesis** yang harus dikonfirmasi L2/L3.

## 2.2 Data Standar yang Diminta dari Setiap Pelapor

Agar L2/L3 tidak perlu bertanya ulang, L1 meminta data berikut di semua tiket (kecuali #101, lihat 2.4):

- **Screenshot** pesan error (terlihat lengkap, termasuk jam di layar jika ada)
- **Timestamp:** tanggal dan jam kejadian (WIB), serta jam percobaan pertama dan terakhir
- **Identitas:** nama, lokasi/distributor, dan kontak
- **Lingkungan:** versi aplikasi, perangkat/OS, dan browser (jika lewat web)
- **Langkah yang sudah dicoba** dan hasilnya
- **Cakupan:** apakah pengguna lain di lokasi yang sama mengalami hal serupa

---

## 2.3 Prioritas Per Tiket (Sesuai Urutan Penanganan)

### Urutan 1: #103 Surabaya, **P1**
- **Alasan:** gejalanya 504, sehingga server/back end perlu dicek (ada kendala atau maintenance). Tiket ini didahulukan dari #102 karena ada **truk yang sudah antre** dan tekanan waktu keberangkatan, di hari tutup buku.
- **Tindakan L1:** konfirmasi gejala, hubungkan ke insiden 504, arahkan koordinasi dengan supervisor untuk proses pengiriman sementara sesuai SOP.
- **Data tambahan:** nomor pengiriman/DO yang tertahan, jumlah truk/pengiriman terdampak, jam saat klik "Konfirmasi Pengiriman".
- **Eskalasi:** langsung ke L2/L3.

### Urutan 2: #102 Bandung, **P1**
- **Alasan:** 504 juga, dan **draft order hilang**. Pengguna sudah mencoba 3 kali, jadi bisa ada **order duplikat**, atau justru ada masalah yang membuat **data tidak tersimpan ke database** meski stok terlihat belum berkurang.
- **Tindakan L1:** minta pengguna berhenti retry dan mencatat data order.
- **Data tambahan:** jam tiap 3 percobaan, isi order (customer, SKU, qty), nomor order/draft jika ada, dan apakah di daftar order muncul order yang tidak dikenal.
- **Eskalasi:** langsung ke L2/L3, dengan permintaan cek duplikat dan data.

### Urutan 3: #106 bagian B (504 pada rekan), **P1**
- **Alasan:** gejalanya sama dengan #102 dan #103, jadi digabung ke insiden 504. Ini juga menunjukkan lokasi ketiga yang terdampak.
- **Data tambahan:** nama rekan yang terdampak, jam kejadian, screenshot 504, dan aksi yang sedang dilakukan.
- **Eskalasi:** langsung ke L2/L3 sebagai bagian dari laporan insiden.

### Urutan 4: #105 Bekasi, **P2**
- **Alasan:** detail masalahnya belum diketahui, dan penyebabnya bisa serius: masalah di database/server atau data tidak sinkron/cache setelah v2.4. Jika benar, order bisa tercatat dengan harga salah. Pelapor menyebut aplikasi sudah diperbarui ke versi terbaru, tetapi harganya masih berbeda. Jadi update saja belum menyelesaikannya. Penyebab ringan seperti cache sisa versi sebelumnya (data harga lama yang masih tersimpan di perangkat) masih mungkin. Karena risikonya belum bisa dikesampingkan, **ditetapkan P2** sampai L2 memastikan penyebab dan cakupannya.
- **Tindakan L1:** minta pengguna menahan transaksi SKU tersebut dan cek apakah pengguna lain melihat harga yang sama. Minta pengguna membersihkan cache, buka ulang aplikasi, lalu cek lagi harganya. L1 tidak mengubah harga.
- **Data tambahan:** kode SKU, harga di aplikasi vs harga di katalog, edisi katalog (bulan), screenshot aplikasi dan halaman katalog, jam harga dilihat, wilayah/grup harga, versi aplikasi, dan apakah sudah ada order dengan SKU ini.
- **Eskalasi:** L2; L3 bila ditemukan bug dan perlu regression testing.
- **Turun ke P3 jika:** L2 memastikan penyebabnya sederhana dan terbatas, misalnya cache sisa versi sebelumnya, salah baca edisi katalog, atau satuan, serta tidak ada pengguna lain yang mengalami dan belum ada order dengan harga salah.
- **Naik ke P1 jika:** harga salah ditemukan di banyak lokasi dan mengganggu transaksi.

### Urutan 5: #101 Area Sales Manager, **P3**
- **Alasan:** ini permintaan layanan, bukan gangguan sistem, dan tidak sesuai SOP (analisis di 2.4).
- **Tindakan L1:** balas bahwa permintaan **ditahan/ditolak** dan harus diajukan secara resmi.
- **Alasan urutan:** tetap P3, tetapi dibalas lebih awal agar ASM sempat mengurus persetujuan sebelum meeting jam 10:00. Akun tidak dijanjikan jadi sebelum dokumen lengkap.

### Urutan 6: #106 bagian A (login), **P3**
- **Alasan:** pengguna terkena masalah sesi, kemungkinan efek perubahan session v2.4. Ada workaround, jadi cukup ditangani di L1 dan dipantau.
- **Tindakan L1:** catat draft order yang belum terkirim, bersihkan cache aplikasi (*Clear Cache/Clear Data*), atau jika lewat browser lakukan hard refresh dan hapus cache/cookie, lalu logout dan login ulang. Hasilnya dipantau.
- **Data tambahan:** screenshot "Invalid Session / Token Expired", jam, perangkat, browser (jika lewat web), dan hasil setelah clear cache.
- **Naik prioritas jika:** clear cache tidak berhasil, atau pengguna lain ikut melaporkan hal yang sama. Hasil pengecekan juga dicantumkan dalam laporan eskalasi P1 sebagai informasi tambahan untuk L2.

### Urutan 7: #104 Semarang, **P3**
- **Alasan:** penyebab paling mungkin sudah jelas, yaitu **pengirim email reset berubah** ke `noreply@ordertrack-sys.id`. Email bisa masuk Spam, atau belum diizinkan oleh sistem email perusahaan.
- **Tindakan L1:** informasikan pengirim baru, minta cek Spam/Junk, lalu **dipantau**.
- **Data tambahan:** email terdaftar, jam permintaan reset, jenis email (domain perusahaan atau publik), screenshot pesan di aplikasi setelah klik "Lupa Password", dan hasil cek folder Spam.
- **Eskalasi ke L2** jika email tetap tidak masuk, atau jika pengguna lain ikut melaporkan hal yang sama.

---

## 2.4 Analisis Compliance: Tiket #101

| Pemeriksaan | Temuan | Status |
|---|---|---|
| Jalur pengajuan | WhatsApp pribadi, bukan portal tiket resmi | Tidak sesuai |
| Jenis akses | Admin Regional + hak *approve* diskon (akses tinggi) | Wajib persetujuan System Owner |
| Persetujuan tertulis | "Menyusul sore", belum ada | Tidak terpenuhi |
| Urgensi | Meeting jam 10:00 | Bukan alasan pengecualian |

**Keputusan: akun tidak dibuat (ditahan/ditolak sampai prosedur resmi dipenuhi).**

Alasan:
1. Aturan mewajibkan persetujuan **sebelum** akun dibuat. Persetujuan susulan tetap melanggar.
2. Hak *approve* diskon berdampak finansial dan sulit dibatalkan jika disalahgunakan.
3. Permintaan lewat chat pribadi dengan tekanan waktu adalah pola umum *social engineering*, jadi identitas perlu diverifikasi lewat jalur resmi.
4. L1 tidak berwenang memberi pengecualian.

**Data yang diminta lewat tiket resmi:** nama lengkap Rina, jabatan, email resmi, role/hak yang diminta, alasan bisnis, dan persetujuan tertulis System Owner.

**Tindak lanjut internal:** catat pengajuan di luar jalur resmi oleh ASM di tiket dan beri tahu atasan L1 sebagai informasi.

---

## 2.5 Rencana Aksi Awal (L1 Sendirian)

1. Eskalasi P1 ke L2/L3 untuk #103, #102, dan #106-B. Hubungi langsung, jangan hanya lewat tiket.
2. Balas semua pelapor sekaligus: konfirmasi diterima dan minta data pendukung (2.2).
3. Kirim pengumuman ke distributor: ada gangguan 504, jangan retry berulang, catat data order.
4. Eskalasi #105 ke L2 setelah bukti awal terkumpul.
5. Tangani P3 di L1: #101 (tahan/tolak, balas lebih dulu), #106-A (clear cache), #104 (info domain).
6. Pantau semua tiket P3 dan beri update berkala ke pelapor.
