# Laporan Hasil Pengujian

## Ringkasan eksekusi

| Jenis | Total | Lulus | Gagal/Sebagian | Status |
|---|---:|---:|---:|---|
| Black box fungsional (BB) | 21 | 21 | 0 | Selesai, berdasarkan status di `../03-kasus-uji/test-cases-manual.md` |
| Black box non-fungsional (NF) | 5 | 0 | 5 | Dijalankan 12 Des 2026: 4 sebagian, 1 gagal terhadap target usulan |
| Otomatis (Playwright) | 4 | 3 | 1 | AT-02 gagal: waktu muat 11.428 ms > batas 10.000 ms |
| Performa (JMeter) | 3 skenario | 0 | 3 belum berhasil | Plan siap; percobaan 12 Des 2026 gagal 100% karena koneksi TCP JMeter terblokir lingkungan eksekusi, perlu run ulang |

Pengujian performa JMeter belum menghasilkan angka yang valid: plan baseline dan load test Swagger Petstore serta pengukuran satu pengguna ayoostore.id sudah disiapkan di `../05-otomasi/jmeter/`, tetapi percobaan eksekusi 12 Desember 2026 gagal seluruhnya karena lingkungan eksekusi memblokir koneksi TCP proses Java. Hasil performa baru dapat disimpulkan setelah run ulang dari lingkungan yang mengizinkan koneksi JMeter.

## Defect yang ditemukan

| ID | Temuan | Bukti | Keparahan awal |
|---|---|---|---|
| DEF-NF-01 | Waktu muat beranda rata-rata 11.366 ms sampai event load (3x pengukuran); AT-02 gagal | Log Playwright dan pengukuran NF-04 | Sedang, perlu verifikasi dari jaringan pengguna |
| DEF-NF-02 | Input pencarian tanpa label/aria-label, hanya placeholder | Pemeriksaan DOM NF-05 | Sedang (aksesibilitas) |
| DEF-NF-03 | Indikator fokus keyboard tidak terlihat, outline none pada 15 elemen pertama | Pemeriksaan computed style NF-05 | Sedang (aksesibilitas) |
| DEF-NF-04 | Kontras tombol Add to cart 1,27:1 dan Buy Now 1,76:1, di bawah WCAG AA 4,5:1 | Perhitungan kontras NF-05 | Sedang (aksesibilitas) |
| DEF-NF-05 | Lebar 375px: tombol WhatsApp melayang menimpa navigasi Account; sebagian target sentuh < 44px | Screenshot NF-03 | Rendah–sedang |
| DEF-NF-06 | Error konsol CSP unsafe-eval pada halaman produk di Chromium, Firefox, dan WebKit | Log konsol NF-02 | Rendah, dampak fungsional belum terbukti |

## Kesimpulan dan rekomendasi

Pengujian non-fungsional dan otomatis menunjukkan tampilan ayoostore.id konsisten di Chromium, Firefox, dan WebKit serta responsif tanpa scroll horizontal di lebar 375px. Alur beli sebagai tamu singkat (2 klik) tetapi berhenti di gerbang login dengan pesan yang jelas. Kelemahan utama adalah waktu muat beranda yang panjang pada lingkungan pengujian, aksesibilitas (label pencarian, indikator fokus, kontras tombol aksi), dan elemen melayang yang menimpa navigasi mobile. Rekomendasi: optimalkan aset gambar dan skrip pihak ketiga di beranda, tambahkan label pada input pencarian, tampilkan indikator fokus keyboard, naikkan kontras tombol aksi, dan sesuaikan posisi tombol WhatsApp pada layar kecil. Pengukuran performa dan kompatibilitas perlu diulang dari perangkat serta jaringan pengguna, termasuk Chrome dan Safari asli, sebelum dijadikan kesimpulan akhir.
