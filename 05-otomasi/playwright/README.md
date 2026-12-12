# Pengujian Otomatis (Playwright)

Smoke test ringan yang hanya membaca halaman publik ayoostore.id dengan rate rendah. Skrip ini tidak membuat akun, tidak mengirim form, dan tidak melakukan pembayaran. Pengujian ini tidak mengklaim izin pemilik situs; uji beban, uji keamanan, atau otomasi bervolume tidak dilakukan tanpa izin tertulis pemilik.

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

Status saat ini: **SUDAH DIJALANKAN** pada 12 Desember 2026 (13:28–13:30 WIB) dengan Playwright 1.66.0 dan Chromium 160.0.8195.19, 1 worker: AT-01 lulus, AT-02 gagal (waktu muat 11.428 ms, melebihi batas 10.000 ms), AT-03 lulus, AT-04 lulus. Pengukuran dilakukan dari VM pengujian melalui jaringan keluarnya, sehingga angka waktu muat tidak mewakili jaringan pengguna. Hasil dicatat di `../../08-laporan-akhir/test-report.md`.
