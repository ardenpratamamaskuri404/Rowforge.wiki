# Referensi Perintah — Bahasa Indonesia (`--lang id`)

## Intent Utama & Sinonim

| Intent | Kata Kunci / Sinonim | Contoh |
|--------|----------------------|--------|
| **Sumber** | `dari`, `buka`, `baca`, `muat` | `dari "pegawai.xlsx"` |
| **Filter** | `filter`, `saring`, `ambil yang`, `pilih yang` | `saring status = "tidak aktif"` |
| **Tanggal / Tahun** | `tahun`, `dari ... sampai ...`, `antara ... dan ...` | `tahun tgl_masuk 2018 sampai 2024` |
| **Pisah** | `pisah ... per ...`, `jadi folder ...` | `pisah "penjualan.csv" per kota jadi folder hasil_kota/` |
| **Hapus Duplikat** | `hapus duplikat berdasarkan`, `unik` | `hapus duplikat berdasarkan nik` |
| **Rapikan** | `rapikan trim`, `rapikan tanggal`, `rapikan angka` | `rapikan tanggal tgl_masuk` |
| **Urutkan** | `urutkan ... naik`, `turun` | `urutkan nama naik, gaji turun` |
| **Kolom** | `ambil kolom`, `buang kolom`, `ganti nama` | `ambil kolom nama, nik, kota` |
| **Gabung Folder** | `gabung folder ... jadi satu` | `gabung folder "cabang/" jadi satu` |
| **Join 2 Tabel** | `left join ... dengan ... berdasarkan ...` | `left join "pesanan.csv" dengan "pelanggan.csv" berdasarkan id_pelanggan` |
| **Ringkas** | `ringkas total/rata-rata/hitung/min/maks ... per ...` | `ringkas total penjualan, hitung id per kota` |
| **Simpan** | `simpan ke`, `ekspor ke`, `tulis ke` | `simpan ke "hasil.xlsx"` |

## Operator Kondisi
- Perbandingan: `=`, `!=`, `>`, `<`, `>=`, `<=`
- Teks: `mengandung`, `diawali`, `diakhiri`
- Kosong & rentang: `kosong`, `tidak kosong`, `dalam [...]`, `antara x dan y`
- Logika: `dan`, `atau`, `bukan`, `(...)`
