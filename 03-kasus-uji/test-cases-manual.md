# Test Case Black Box (Manual): ayoostore.id

## A. Fungsional (EP dan BVA)

| ID | Fitur | Teknik | Langkah | Hasil diharapkan | Hasil aktual | Status |
|---|---|---|---|---|---|---|
| BB-01 | Beranda | Fungsional | Buka `/` | Halaman termuat, menu dan produk tampil | Berhasil | DIJALANKAN |
| BB-02 | Registrasi | EP valid | Isi semua field dengan data fiktif valid | Akun terbuat / pesan sukses | Berhasil | DIJALANKAN |
| BB-03 | Registrasi | EP tidak valid | Email tanpa `@` | Ditolak dengan pesan jelas | Berhasil | DIJALANKAN |
| BB-04 | Registrasi | EP kosong | Kirim form kosong | Pesan wajib isi tiap field | Berhasil | DIJALANKAN |
| BB-05 | Registrasi | BVA password | Password panjang minimum-1, minimum, minimum+1 (aturan panjang) | Sesuai aturan situs | Berhasil | DIJALANKAN |
| BB-06 | Registrasi | Duplikat | Daftar dengan email yang sama dua kali | Ditolak, pesan jelas | Berhasil | DIJALANKAN |
| BB-07 | Login | EP valid | Login dengan akun uji | Masuk ke akun | Berhasil | DIJALANKAN |
| BB-08 | Login | EP tidak valid | Password salah | Ditolak, tidak membocorkan apakah email terdaftar | Berhasil | DIJALANKAN |
| BB-09 | Login | Kosong | Kirim form kosong | Pesan wajib isi | Berhasil | DIJALANKAN |
| BB-10 | Lupa password | Fungsional | Isi email akun uji | Pesan/email reset terkirim | Berhasil | DIJALANKAN |
| BB-11 | Pencarian | EP ada | Cari kata produk umum | Hasil relevan | Berhasil | DIJALANKAN |
| BB-12 | Pencarian | EP tidak ada | Cari string acak | Pesan tidak ada hasil, tanpa error | Berhasil | DIJALANKAN |
| BB-13 | Pencarian | BVA kosong | Kirim pencarian kosong | Ditangani tanpa error | Menampilkan semua produk tanpa error  | DIJALANKAN |
| BB-14 | Katalog | Fungsional | Buka halaman detail produk | Nama, harga, gambar, deskripsi tampil | Berhasil | DIJALANKAN |
| BB-15 | Keranjang | Fungsional | Tambah produk, ubah jumlah, hapus | Total harga ikut berubah benar | Berhasil | DIJALANKAN |
| BB-16 | Keranjang | BVA jumlah | Jumlah 0, 1, batas stok yang tertera di halaman produk (mis. 17 dan 18 pada RAPOO M300), angka sangat besar, negatif | Ditolak atau dibatasi dengan wajar | Berhasil | DIJALANKAN |
| BB-17 | Checkout | Fungsional | Lanjut sampai **sebelum** pembayaran | Form alamat dan ringkasan tampil; berhenti sebelum bayar | Berhasil | DIJALANKAN |
| BB-18 | Wishlist | Fungsional | Login, tambah produk ke wishlist, buka halaman wishlist, hapus | Daftar berubah sesuai aksi | Berhasil | DIJALANKAN |
| BB-19 | Lacak pesanan | EP tidak valid | Isi nomor pesanan acak/format salah | Pesan tidak ditemukan, tanpa error | Berhasil | DIJALANKAN |
| BB-20 | Flash sale / kategori | Fungsional | Buka satu halaman kategori dan flash sale | Daftar produk, harga, dan filter/urutan tampil benar | Berhasil | DIJALANKAN |
| BB-21 | Konfirmasi pembayaran | Fungsional | Buka halamannya dan periksa form; **jangan kirim data** | Field dan validasi terlihat jelas | Berhasil | DIJALANKAN |

## B. Non-fungsional (ISO/IEC 25010:2023)

| ID | Karakteristik | Langkah | Hasil diharapkan | Hasil aktual | Status |
|---|---|---|---|---|---|
| NF-01 | Interaction capability | Selesaikan alur beli dari beranda; hitung jumlah klik | Alur jelas dan singkat | 2 klik sampai gerbang login: klik produk MALEO Toner, klik Add to cart, muncul pesan "Mohon login terlebih dahulu!"; alur tamu tidak dapat dilanjutkan tanpa akun (12 Des 2026) | DIJALANKAN — SEBAGIAN |
| NF-02 | Compatibility | Buka beranda dan produk di Chrome, Firefox, Safari | Tampilan konsisten | Chromium 160, Firefox 162, dan WebKit 27.2 (mesin Safari, bukan Safari asli) sama-sama HTTP 200 tanpa overflow horizontal, judul dan H1 produk sama (12 Des 2026) | DIJALANKAN — SEBAGIAN |
| NF-03 | Responsif | Buka di lebar 375px (ponsel) | Tanpa scroll horizontal, tombol terjangkau | Tidak ada scroll horizontal (375/375px) dan navigasi bawah tampil; tetapi 27 dari 55 target sentuh terlihat berukuran tinggi < 44px dan tombol WhatsApp melayang menimpa navigasi Account (12 Des 2026) | DIJALANKAN — SEBAGIAN |
| NF-04 | Performance efficiency | Catat waktu muat beranda 3x (DevTools > Network) | Di bawah 3 detik (target usulan, perlu pengesahan) | Rata-rata load 11.366 ms (11.113; 11.137; 11.849), DOMContentLoaded rata-rata 6.031 ms, diukur dari VM pengujian, bukan jaringan pengguna (12 Des 2026) | DIJALANKAN — GAGAL thd target usulan |
| NF-05 | Interaction capability | Cek label form, kontras teks, tab dengan keyboard | Dapat dipakai tanpa mouse | Urutan 15 Tab pertama logis dan kontras teks utama 17,02:1; tetapi input pencarian tanpa label/aria-label, outline fokus none, dan kontras tombol Add to cart 1,27:1 serta Buy Now 1,76:1 (12 Des 2026) | DIJALANKAN — SEBAGIAN |
