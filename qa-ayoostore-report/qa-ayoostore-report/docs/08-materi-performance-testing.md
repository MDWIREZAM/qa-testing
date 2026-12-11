Pengujian Performa (Performance Testing)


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

## 7. Alat (tools) 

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

## 10. Langkah penerapan 
a. Tentukan tujuan. b. Susun rencana (lingkup, metode, kriteria berhasil; contoh: respons < 2 detik untuk 90% transaksi). c. Pilih alat. d. Siapkan lingkungan yang mirip produksi. e. Eksekusi, iteratif. f. Analisis hasil (respons, throughput, sumber daya). g. Tindak lanjut perbaikan (kode, tuning database, kapasitas server).

Listener yang dipakai: View Results Tree, Summary Report, Aggregate Report. Panduan lengkap dan template hasil ada di `tests/performance/`.

## 13. Soal evaluasi di modul
`[ISI]` Jawaban Anda bila diminta dosen:
1. Menentukan jenis pengujian performa untuk e-commerce yang akan meluncurkan diskon besar.
2. Dampak tidak melakukan endurance testing pada aplikasi perbankan.
3. Langkah spike testing pada aplikasi transportasi online saat acara besar.
4. Penyebab performa turun di jam sibuk padahal load testing sudah dilakukan.
5. Rencana pengujian performa untuk aplikasi streaming video.
