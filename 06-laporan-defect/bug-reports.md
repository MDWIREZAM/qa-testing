# Laporan Defect
Status saat ini: belum ada defect yang tercatat dari test case BB-01–BB-21 yang sudah dijalankan. [VERIFIKASI] Cocokkan dengan hasil aktual tiap test case sebelum laporan dikumpulkan.
Jika defect ditemukan, catat: ID, judul, test case terkait, langkah reproduksi, hasil diharapkan, hasil aktual, tingkat keparahan, bukti. Jika memang tidak ada, tulis secara eksplisit bahwa tidak ada defect yang ditemukan pada cakupan pengujian ini.

## Defect dari pengujian non-fungsional (12 Des 2026)

| ID | Temuan | Bukti | Keparahan awal |
|---|---|---|---|
| DEF-NF-01 | Waktu muat beranda rata-rata 11.366 ms sampai event load (3x pengukuran); AT-02 gagal | Log Playwright dan pengukuran NF-04 | Sedang, perlu verifikasi dari jaringan pengguna |
| DEF-NF-02 | Input pencarian tanpa label/aria-label, hanya placeholder | Pemeriksaan DOM NF-05 | Sedang (aksesibilitas) |
| DEF-NF-03 | Indikator fokus keyboard tidak terlihat, outline none pada 15 elemen pertama | Pemeriksaan computed style NF-05 | Sedang (aksesibilitas) |
| DEF-NF-04 | Kontras tombol Add to cart 1,27:1 dan Buy Now 1,76:1, di bawah WCAG AA 4,5:1 | Perhitungan kontras NF-05 | Sedang (aksesibilitas) |
| DEF-NF-05 | Lebar 375px: tombol WhatsApp melayang menimpa navigasi Account; sebagian target sentuh < 44px | Screenshot NF-03 | Rendah–sedang |
| DEF-NF-06 | Error konsol CSP unsafe-eval pada halaman produk di Chromium, Firefox, dan WebKit | Log konsol NF-02 | Rendah, dampak fungsional belum terbukti |
