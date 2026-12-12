# Bukti Pengujian (Screenshot)


Screenshot diambil pada 28 November 2026 dari https://ayoostore.id. Tidak memuat data pribadi. 


| Berkas | Menunjukkan | Mendukung test case | Catatan |
|---|---|---|---|
| [`bukti-screenshot/01-beranda.png`](bukti-screenshot/01-beranda.png) | Beranda termuat: bahasa (English), Customer Care, Login, Registration, kolom pencarian, Wishlist (0), Cart (0), menu Home / Flash Sale / Blogs / All Brands / All Categories / All Stores / Starlink, banner promo | BB-01, bagian BB-20 | Beranda tampil lengkap; tautan Login dan Registration terlihat. Antarmuka berbahasa Inggris. |
| [`bukti-screenshot/02-pencarian-saran.png`](bukti-screenshot/02-pencarian-saran.png) | Mengetik "s" di pencarian memunculkan saran: Popular suggestions, Category suggestions, dan Products (dengan harga) | Sebagian BB-11 (saran otomatis) | Yang terbukti hanya **saran otomatis**. Untuk BB-11 penuh, tambahkan screenshot halaman **hasil pencarian** setelah menekan Enter. |
| [`bukti-screenshot/03-menu-kategori.png`](bukti-screenshot/03-menu-kategori.png) | Menu kategori terbuka: Supplies, PC Notebook, Peripheral, Vaporizer, Networking | Sebagian BB-20 | Tampak lebar layar sempit. `[ISI]` Catat lebar layarnya; kalau ini mode ponsel, bukti ini juga bisa dipakai untuk NF-03. |


## Bukti pengujian non-fungsional (12 Des 2026)

- NF-01: [nf01-produk.png](bukti-screenshot/nf01-produk.png), [nf01-setelah-add-cart.png](bukti-screenshot/nf01-setelah-add-cart.png), [nf01-keranjang-tamu.png](bukti-screenshot/nf01-keranjang-tamu.png) — alur tamu berhenti di gerbang login setelah 2 klik.
- NF-02: nf02-chromium-beranda.png, nf02-chromium-produk.png, nf02-firefox-beranda.png, nf02-firefox-produk.png, nf02-webkit-beranda.png, nf02-webkit-produk.png di folder bukti-screenshot — tampilan konsisten di Chromium, Firefox, WebKit (bukan Chrome/Safari asli).
- NF-03: [nf03-mobile-375.png](bukti-screenshot/nf03-mobile-375.png) — lebar 375px tanpa scroll horizontal, tombol WhatsApp menimpa navigasi bawah.
- NF-05: [nf05-fokus-tab.png](bukti-screenshot/nf05-fokus-tab.png) — navigasi Tab, indikator fokus tidak terlihat.
