# Laporan Pengujian Perangkat Lunak: Ayoo Store (ayoostore.id)

Repo ini adalah laporan tugas *Software Testing / QA* untuk situs **ayoostore.id**, dengan acuan standar ISO/IEC/IEEE (terbit 2022-2026) dan jurnal SINTA. Pengujian: **black box manual**, **otomatis**, dan **performa** (JMeter pada Swagger Petstore, serta pengukuran satu pengguna pada ayoostore.id). White box tidak dilakukan karena kode sumber situs tidak tersedia (lihat [`docs/01-pemilihan-aplikasi.md`](docs/01-pemilihan-aplikasi.md)).

> **Status:** kerangka laporan. Bagian bertanda `[ISI]` atau `[VERIFIKASI]`, dan status `BELUM DIJALANKAN`, harus dilengkapi dari pengamatan dan pengujian yang benar-benar dilakukan. Jangan mengisi hasil tanpa menjalankannya.

> **Pengungkapan:** kerangka dokumen ini disusun dengan bantuan Claude (Anthropic). Pengujian, wawancara, dan analisis hasil dilakukan oleh penulis. `[ISI]` Sesuaikan dengan aturan dosen.

## Struktur Direktori

```text
qa-testing/
├── README.md
├── docs/
│   ├── 00-timeline.md                    # Jadwal pengujian
│   ├── 01-pemilihan-aplikasi.md          # Alasan memilih aplikasi + izin pemilik
│   ├── 02-standar-acuan.md               # ISO/IEEE 2022-2026
│   ├── 03-rencana-pengujian.md           # Test plan end-to-end
│   ├── 04-wawancara-qa.md                # Wawancara QA >= 3 tahun
│   ├── 05-landasan-metode-jurnal.md      # Jurnal SINTA 1-3
│   ├── 06-laporan-hasil.md               # Hasil, defect, kesimpulan
│   ├── 07-bukti-pengujian.md             # Indeks screenshot bukti
│   ├── 08-materi-performance-testing.md  # Ringkasan materi performance testing
│   └── 09-observasi-beranda.md           # Observasi elemen beranda
├── evidence/                             # Screenshot bukti (01-15)
├── references/                           # Berkas referensi standar
└── tests/
    ├── manual/
    │   └── black-box-testcases.md
    ├── automation/
    │   ├── README.md
    │   ├── package.json
    │   └── smoke.spec.js
    └── performance/
        ├── README.md
        └── hasil-performa.md
```

## Alur Kerja

1. Buka ayoostore.id di browser, catat fitur yang ada, lengkapi `[VERIFIKASI]` di `docs/01` dan test case.
2. Kirim permintaan izin ke pemilik situs, simpan balasannya.
3. Jalankan pengujian manual dan otomatis, catat hasil di `docs/06`.
4. Lakukan wawancara (`docs/04`).
5. Verifikasi peringkat SINTA tiap jurnal di `docs/05`.
6. Push ke GitHub.

## Checklist sebelum dikumpulkan

- [ ] Semua `[ISI]` dan `[VERIFIKASI]` sudah dilengkapi atau dihapus dengan sadar.
- [ ] Test case NF-01 sampai NF-05 sudah dijalankan dan hasilnya dicatat.
- [ ] Smoke test Playwright sudah dijalankan setelah izin pemilik, hasilnya dicatat di `docs/06`.
- [ ] Hasil pengujian performa sudah dicatat di `tests/performance/hasil-performa.md`.
- [ ] Indeks bukti `docs/07` untuk screenshot 06-15 sudah dilengkapi.
- [ ] Wawancara QA di `docs/04` sudah terisi.
- [ ] Berkas PDF di `references/` sudah dipastikan boleh berada di repo publik.
