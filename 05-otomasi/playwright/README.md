# Pengujian Otomatis (Playwright)


Smoke test ringan yang hanya membaca halaman publik ayoostore.id. Skrip ini tidak membuat akun dan tidak mengirim form.


> Jalankan hanya setelah ada izin pemilik situs (lihat `../../00-dokumentasi/pemilihan-aplikasi.md`).


## Cara menjalankan


```bash
cd 05-otomasi/playwright
npm install
npx playwright install
npm test
```


URL target dapat diganti lewat variabel lingkungan `BASE_URL`.


## Test case


| ID | Isi |
|---|---|
| AT-01 | Beranda termuat |
| AT-02 | Waktu muat beranda wajar |
| AT-03 | Tata letak ponsel tanpa scroll horizontal |
| AT-04 | Tautan internal di beranda tidak rusak (maks. 10) |


Status saat ini: **BELUM DIJALANKAN**. `[ISI]` Setelah dijalankan, catat tanggal, lingkungan, dan hasilnya di `../../08-laporan-akhir/test-report.md`.

