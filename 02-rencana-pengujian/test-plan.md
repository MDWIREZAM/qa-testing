# Rencana Pengujian

Mengikuti konsep ISO/IEC/IEEE 29119-1:2022 dan karakteristik ISO/IEC 25010:2023.

## 1. Ruang lingkup
- Objek: ayoostore.id (situs publik). Pengujian dilakukan sebagai black box dari sisi pengguna biasa terhadap halaman publik, dengan rate rendah.
- Di dalam lingkup: fungsionalitas dan antarmuka dari sisi pengguna.
- Di luar lingkup: white box, uji keamanan, uji beban, pembuatan akun massal, pengiriman form yang tidak diperlukan, dan pembayaran sungguhan.
- Catatan etika: izin pemilik situs tidak diklaim sudah diperoleh. Karena itu pengujian dibatasi pada akses yang setara pengguna biasa; uji beban, uji keamanan, dan otomasi bervolume tidak dilakukan tanpa izin tertulis pemilik.

## 2. Tahapan (awal sampai akhir)
1. Perencanaan: ruang lingkup, risiko, kriteria lulus, dan batasan etika pengujian halaman publik.
2. Analisis dan desain: turunkan test case dari fitur yang teramati.
3. Implementasi: siapkan data uji fiktif, skrip otomatis.
4. Eksekusi: manual dan otomatis.
5. Pelaporan: hasil, defect, bukti (screenshot) di `06`.
6. Penutupan: evaluasi terhadap kriteria dan rekomendasi.

## 3. Jenis pengujian

| Jenis | Teknik | Berkas |
|---|---|---|

## 4. Risiko
- Pembatasan pemilik (rate limit atau pemblokiran) dan perubahan situs live; hasil hanya berlaku pada tanggal uji.
