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
