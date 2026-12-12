# QA Testing — Website ayoostore.id

Repo ini adalah laporan tugas *Software Testing / QA* untuk situs **ayoostore.id**, dengan acuan standar ISO/IEC/IEEE (terbit 2022–2026) dan jurnal SINTA. Pengujian: **black box manual**, **otomatis** (Playwright), dan **performa** (JMeter pada Swagger Petstore, serta pengukuran satu pengguna pada ayoostore.id). White box tidak dilakukan karena kode sumber situs tidak tersedia (lihat [`00-dokumentasi/pemilihan-aplikasi.md`](00-dokumentasi/pemilihan-aplikasi.md)).

> **Status:** kerangka laporan. Bagian bertanda `[ISI]` atau `[VERIFIKASI]`, dan status `BELUM DIJALANKAN`, harus dilengkapi dari pengamatan dan pengujian yang benar-benar dilakukan. Jangan mengisi hasil tanpa bukti.

> **Pengungkapan:** kerangka dokumen ini disusun dengan bantuan Claude (Anthropic). Pengujian, wawancara, dan analisis harus dilakukan dan diverifikasi sendiri oleh penulis. `[ISI]` Sesuaikan dengan aturan dosen.

## Struktur Direktori

```
qa-testing/
├── README.md
├── 00-dokumentasi/        # Timeline, pemilihan aplikasi, observasi beranda
├── 01-referensi/          # Standar ISO/IEC/IEEE dan jurnal SINTA
├── 02-rencana-pengujian/  # Rencana pengujian
├── 03-kasus-uji/          # Test case manual BB-01–BB-21 dan NF-01–NF-05
├── 04-pengujian-manual/   # Black box, grey box, white box, log eksekusi, bukti screenshot
├── 05-otomasi/            # Playwright dan JMeter
├── 06-laporan-defect/     # Laporan defect
├── 07-wawancara/          # Panduan dan hasil wawancara QA
└── 08-laporan-akhir/      # Laporan akhir pengujian
```

## Alur Kerja

1. Buka ayoostore.id di browser, catat fitur yang ada, lengkapi `[VERIFIKASI]` di `00-dokumentasi/` dan test case.
2. Kirim permintaan izin ke pemilik situs, simpan balasannya.
3. Jalankan pengujian manual dan otomatis, catat hasil di `08-laporan-akhir/test-report.md`.
4. Lakukan wawancara (`07-wawancara/`).
5. Verifikasi peringkat SINTA tiap jurnal di `01-referensi/standards-journals.md`.
6. Push ke GitHub.

## Checklist sebelum dikumpulkan

- [ ] Semua `[ISI]` dan `[VERIFIKASI]` sudah dilengkapi atau dihapus dengan sadar.
- [ ] Test case NF-01 sampai NF-05 sudah dijalankan dan hasilnya dicatat.
- [ ] Smoke test Playwright sudah dijalankan setelah izin pemilik, hasilnya dicatat di `08-laporan-akhir/test-report.md`.
- [ ] Hasil pengujian performa sudah dicatat di `05-otomasi/jmeter/results/hasil-performa.md`.
- [ ] Indeks bukti `04-pengujian-manual/bukti-pengujian.md` untuk screenshot 06–15 sudah dilengkapi.
- [ ] Wawancara QA di `07-wawancara/` sudah terisi.
- [ ] Berkas PDF di `01-referensi/` sudah dipastikan boleh berada di repo publik.
