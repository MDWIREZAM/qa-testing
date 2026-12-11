# 08. Materi: Pengujian Performa (Performance Testing)

Sumber: modul *Pertemuan 13, Pengujian Performa (Performance Testing)*, mata kuliah Testing dan QA Perangkat Lunak, Teknik Informatika. `[ISI]` nama dosen, tahun modul.

Ringkasan ini ditulis ulang dari modul tersebut. File PDF modul tidak disertakan di repo.

## 1. Definisi
Pengujian performa adalah pengujian **non-fungsional** untuk mengukur bagaimana aplikasi berperilaku di bawah beban tertentu: kecepatan respons, stabilitas, kapasitas, dan penggunaan sumber daya. Fokusnya mengukur dan mengoptimalkan, bukan sekadar mencari kesalahan fungsi.

## 2. Karakteristik (metrik yang diukur)

| Karakteristik | Arti |
|---|---|
| Response time | Selang waktu dari permintaan dikirim sampai respons diterima |
| Throughput | Jumlah permintaan/transaksi yang diproses per satuan waktu |
| Scalability | Kemampuan menangani kenaikan beban dengan menambah sumber daya |
| Stability | Kinerja tetap konsisten dalam waktu lama atau saat beban berubah |
| Resource utilization | Pemakaian CPU, memori, bandwidth, dan disk |

## 3. Tujuan
1. Memastikan kinerja optimal pada berbagai beban.
2. Menemukan bottleneck.
3. Memastikan stabilitas jangka panjang.
4. Menguji skalabilitas.
5. Memverifikasi kepatuhan terhadap SLA.
6. Menjaga pengalaman pengguna.

## 4. Jenis pengujian performa

| Jenis | Tujuan | Contoh di modul | Kelebihan | Kekurangan |
|---|---|---|---|---|
| Load testing | Mengukur kinerja pada beban yang diharapkan | E-commerce 5.000 pengguna bersamaan saat diskon | Menemukan kapasitas optimal | Tidak menemukan titik gagal ekstrem |
| Stress testing | Memberi beban melebihi kapasitas normal | Perbankan di akhir bulan | Menemukan batas maksimum | Dapat merusak data |
| Spike testing | Lonjakan beban mendadak | Streaming saat episode baru rilis | Melihat reaksi dan pemulihan sistem | Tidak mengukur jangka panjang |
| Endurance (soak) testing | Beban tertentu dalam waktu panjang | SaaS 72 jam | Menemukan memory leak dan degradasi | Butuh waktu lama |
| Volume testing | Data dalam jumlah sangat besar | 1 juta catatan pelanggan | Menguji database dan penyimpanan | Setup data kompleks |

## 5. Strategi
1. **Simulasi lingkungan nyata**: hasil lebih realistis, tapi butuh banyak sumber daya.
2. **Pendekatan berulang (iteratif)**: uji ulang tiap iterasi untuk menangkap regresi performa lebih dini.
3. **Alat otomasi**: konsisten dan hemat waktu, tapi butuh keterampilan teknis.

## 6. Manfaat dan kekurangan
- Manfaat: kepuasan pengguna, mengetahui batas kapasitas, mengurangi risiko downtime, optimasi sumber daya, kepatuhan SLA, reputasi.
- Kekurangan: biaya dan waktu tinggi, lingkungan uji sulit menyerupai produksi, bergantung pada alat, analisis hasil rumit, tidak semua masalah terdeteksi.

## 7. Alat (tools) yang disebut modul

| Alat | Catatan dari modul |
|---|---|
| Apache JMeter | Gratis, open source, GUI, mendukung web/REST/database; memori besar untuk beban tinggi |
| Gatling | Berbasis Scala, berbasis kode, performa tinggi; tanpa GUI |
| LoadRunner | Komersial, protokol luas; lisensi mahal |
| NeoLoad | Cocok untuk aplikasi modern/microservices; lisensi relatif mahal |
| IBM Rational Performance Tester | Rekam dan putar ulang skenario; lisensi mahal |
| BlazeMeter | Berbasis cloud, kompatibel dengan JMeter; bergantung internet dan biaya cloud |

## 8. Tantangan
Lingkungan uji yang realistis, variasi beban pengguna, analisis hasil, ketergantungan pada alat, keterbatasan waktu dan biaya, serta sistem terdistribusi.

## 9. Kapan dilakukan
- Selama pengembangan (shift-left).
- Sebelum rilis ke produksi.
- Setelah perubahan besar (fitur baru, migrasi infrastruktur).

## 10. Langkah penerapan (menurut modul)
a. Tentukan tujuan. b. Susun rencana (lingkup, metode, kriteria berhasil; contoh: respons < 2 detik untuk 90% transaksi). c. Pilih alat. d. Siapkan lingkungan yang mirip produksi. e. Eksekusi, iteratif. f. Analisis hasil (respons, throughput, sumber daya). g. Tindak lanjut perbaikan (kode, tuning database, kapasitas server).

## 11. Praktik JMeter pada Swagger Petstore
Modul memakai API demo https://petstore.swagger.io. Parameter Thread Group:

| Parameter | Arti |
|---|---|
| Number of Threads | Jumlah pengguna virtual |
| Ramp-up period (detik) | Waktu untuk menaikkan **seluruh** thread sampai aktif. Contoh: 50 thread, ramp-up 10 detik = 5 thread baru per detik |
| Loop count | Berapa kali tiap thread mengulang skenario (atau Infinite) |
| Scheduler / Duration | Batas durasi pengujian (mis. 3600 detik untuk 1 jam) |
| Action after sampler error | Continue, Stop Thread, Stop Test, dan seterusnya |

Catatan: di satu bagian modul ramp-up ditulis sebagai "durasi seluruh skenario", yang berbeda dari definisi di bagian lain dan dari dokumentasi JMeter (waktu menaikkan semua thread). Pakai definisi di tabel di atas, dan tanyakan ke dosen bila ada perbedaan.

Listener yang dipakai: View Results Tree, Summary Report, Aggregate Report. Panduan lengkap dan template hasil ada di `tests/performance/`.

## 12. Catatan keterbatasan sumber
- Modul memuat banyak kutipan dalam teks (mis. "Patel et al., 2020", "Gupta et al., 2021") yang **tidak ada di daftar referensi modul**, sehingga tidak bisa ditelusuri. Jangan dipakai sebagai dukungan akademik di laporan ini, apalagi sebagai jurnal SINTA.
- Daftar referensi modul: Sommerville (2016); Pressman & Maxim (2019); Ghanbari & Daneva (2018); Tanenbaum & Wetherall (2016); dokumentasi Apache JMeter (2022); PerfTest Academy (2021); Alur dkk. (2015); Tripathy & Naik (2017); Smith & Williams (2020); Lewis & Fowler (2019). `[VERIFIKASI]` Cek tiap entri sebelum dikutip. Untuk syarat SINTA 1-3, tetap cari artikel jurnal sendiri (lihat `05`).
- Cara aman mengutip: sebut modul dosen sebagai sumber materi kuliah, dan jurnal SINTA terverifikasi sebagai landasan metode.

## 13. Soal evaluasi di modul
`[ISI]` Jawaban Anda bila diminta dosen:
1. Menentukan jenis pengujian performa untuk e-commerce yang akan meluncurkan diskon besar.
2. Dampak tidak melakukan endurance testing pada aplikasi perbankan.
3. Langkah spike testing pada aplikasi transportasi online saat acara besar.
4. Penyebab performa turun di jam sibuk padahal load testing sudah dilakukan.
5. Rencana pengujian performa untuk aplikasi streaming video.
