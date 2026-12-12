# Pengujian Performa

Materi dasar ada di [`materi-performance-testing.md`](materi-performance-testing.md).

Rencana di laporan ini: pengujian performa dengan JMeter pada Swagger Petstore, serta pengukuran satu pengguna pada ayoostore.id. Jangan menjalankan uji beban terhadap ayoostore.id tanpa izin tertulis pemilik situs.

## Test plan

| File | Skenario | Thread | Ramp-up | Loop | Total request |
|---|---|---:|---:|---:|---:|
| [`petstore-load-test.jmx`](petstore-load-test.jmx) | Baseline GET `https://petstore.swagger.io/v2/store/inventory` | 1 | 1 detik | 5 | 5 |
| [`petstore-load-test.jmx`](petstore-load-test.jmx) | Load test GET `https://petstore.swagger.io/v2/store/inventory` | 10 | 10 detik | 5 | 50 |
| [`ayoostore-single-user.jmx`](ayoostore-single-user.jmx) | Satu pengguna GET `https://ayoostore.id/` | 1 | 1 detik | 3 | 3 |

Kedua plan memakai assertion status 200, Constant Timer (300 ms untuk Petstore, 2.000 ms untuk Ayoo Store), serta listener Summary Report dan Aggregate Report. View Results Tree hanya untuk memeriksa satu-dua sampel saat menyusun plan, bukan saat load test, karena membebani memori.

## Cara menjalankan

Butuh JRE/JDK 17 atau 21 dan Apache JMeter 5.6.3. Jalankan non-GUI dari folder ini:

```bash
jmeter -n -t petstore-load-test.jmx -l results/petstore-results.jtl
jmeter -n -t ayoostore-single-user.jmx -l results/ayoo-results.jtl
```

Hasil agregat (samples, rata-rata, median, p90/p95, min, max, throughput, error %) dibaca dari Aggregate Report atau dihitung dari file `.jtl`, lalu dicatat di [`results/hasil-performa.md`](results/hasil-performa.md).

## Status

Status saat ini: **plan siap, eksekusi belum berhasil**. Percobaan 12 Desember 2026 dengan JMeter 5.6.3 dan Temurin JRE 21.0.13.1 gagal 100% (55/55 sampel Petstore dan 3/3 sampel Ayoo Store) karena lingkungan eksekusi memblokir koneksi TCP proses Java, sehingga request tidak sampai ke server target. Angka elapsed run gagal itu bukan response time dan tidak dilaporkan sebagai hasil performa. Eksekusi perlu diulang dari lingkungan yang mengizinkan koneksi JMeter, idealnya perangkat dan jaringan pengguna.
