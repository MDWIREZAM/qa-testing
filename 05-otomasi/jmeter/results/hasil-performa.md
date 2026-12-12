# Hasil Pengujian Performa

Status: **BELUM BERHASIL** — percobaan 12 Desember 2026 gagal karena lingkungan eksekusi memblokir koneksi TCP proses Java/JMeter; request tidak sampai ke server target.

| Tanggal | Target uji | Alat | Skenario | Pengguna virtual | Sampel | Error | Catatan |
|---|---|---|---|---:|---:|---:|---|
| 12 Des 2026 | Swagger Petstore `GET /v2/store/inventory` | JMeter 5.6.3, Temurin JRE 21.0.13.1 | Baseline, loop 5, jeda 300 ms | 1 | 5 | 100% | Koneksi terblokir lingkungan eksekusi |
| 12 Des 2026 | Swagger Petstore `GET /v2/store/inventory` | JMeter 5.6.3, Temurin JRE 21.0.13.1 | Load test, ramp-up 10 detik, loop 5, jeda 300 ms | 10 | 50 | 100% | Koneksi terblokir lingkungan eksekusi |
| 12 Des 2026 | ayoostore.id `GET /` | JMeter 5.6.3, Temurin JRE 21.0.13.1 | Satu pengguna, loop 3, jeda 2 detik | 1 | 3 | 100% | Koneksi terblokir lingkungan eksekusi; bukan uji beban |

Rata-rata respons dan throughput tidak dicantumkan karena tidak ada sampel yang mencapai server; angka elapsed pada run gagal adalah waktu kegagalan koneksi lokal, bukan response time target.

## Kesimpulan

Belum ada kesimpulan performa yang dapat ditarik. Test plan Petstore (baseline 1 thread dan load 10 thread) serta pengukuran satu pengguna Ayoo Store sudah siap di folder `05-otomasi/jmeter/` dan perlu dijalankan ulang dari lingkungan yang mengizinkan koneksi JMeter, idealnya perangkat dan jaringan pengguna. Target SLA belum ditetapkan, sehingga hasil run berikutnya hanya dibandingkan antara baseline dan load beserta konteks lingkungannya. Petstore adalah demo publik bersama, dan pengukuran Ayoo Store satu pengguna hanya respons HTML beranda, bukan uji beban.
