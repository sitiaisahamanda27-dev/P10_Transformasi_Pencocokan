# Praktikum 10: Transformasi Geometri dan Pencocokan Citra

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mempelajari transformasi geometri (geser, putar, affine, perspektif) dan pencocokan dua citra memakai titik kunci, uji rasio Lowe, dan RANSAC. Penerapannya adalah menjajarkan foto berkala agar perubahan nyata dapat dilihat.


## Berkas

- `P10_Transformasi_Pencocokan_2330521007.ipynb`: notebook utama
- `Kode_P10_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- `README_P10.md`: dokumen ini

## Kebutuhan

- Python 3 di Google Colab atau Jupyter (dijalankan di Colab dengan OpenCV 5.1.0)
- `opencv-python`, `numpy`, `pandas`, `matplotlib`, `scikit-image`

```bash
pip install opencv-python numpy pandas matplotlib scikit-image
```

## Cara Menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Periksa variabel `NAMA` pada sel identitas.
3. Pilih **Runtime > Restart session and run all** (di Jupyter: **Restart Kernel and Run All Cells**).
4. Simpan notebook beserta keluarannya, lalu ambil berkas ZIP.

## Daftar Tugas

| Tugas | Topik | Temuan utama |
|---|---|---|
| 1 | Matematika transformasi | Iterasi RANSAC naik tajam saat proporsi inlier turun (homografi: 17 iterasi pada w=0,7; 567 pada w=0,3). |
| 2 | Transformasi dan perspektif | Urutan titik yang tertukar merusak hasil. Interpolasi CUBIC paling halus tetapi paling lambat. |
| 3 | ORB, uji rasio, RANSAC | 1.043 inlier, galat H 1,10 px. Kuadrat terkecil gagal bila ada pasangan salah. |
| 4 | Foto berkala dan panorama | Rerata selisih turun dari 40,7 menjadi 2,5 setelah dijajarkan. |
| 5 | Kegagalan penjajaran | Empat kasus sulit ditolak, pasangan yang baik diterima. |
| 6 | Keputusan normalisasi | Usulan normalisasi geometri untuk proyek. |

## Aturan Penerimaan Penjajaran

Hasil penjajaran diterima bila ketiga syarat terpenuhi:

1. Inlier minimal 15.
2. Rasio inlier minimal 0,3.
3. Matriks H wajar (poligon cembung dengan luas 0,2–5 kali).

Angka 15 dan 0,3 adalah usulan awal yang perlu dikalibrasi pada data proyek.

## Data

Semua pasangan foto dibuat dari citra contoh `scikit-image` (`astronaut`, `coffee`) dan citra buatan, dengan transformasi yang diketahui agar galat dapat diukur. Data ini bukan foto proyek asli.

## Keluaran (`kerja_p10/`)

| Berkas | Isi |
|---|---|
| `transformasi_dasar.png` | Hasil geser, putar, dan pelurusan dokumen |
| `pencocokan_orb.png` | Visualisasi 50 pasangan titik |
| `penjajaran_berkala.png` | Selisih citra sebelum dan sesudah penjajaran |
| `parameter_penjajaran.json` | Matriks H, ambang, jumlah inlier, dan SEED |
| `panorama.png` | Hasil penggabungan tiga foto (bila berhasil) |
| `uji_kelayakan_penjajaran.csv` | Hasil uji lima kasus |

## Keterbatasan

- Homografi hanya tepat untuk objek datar atau kamera yang berputar.
- Hasil pada citra contoh belum tentu berlaku untuk foto lapangan, misalnya tanaman yang tumbuh atau bergerak tertiup angin.
- Waktu komputasi bergantung pada mesin.

## Etika

Panorama ruang publik dapat merekam orang tanpa izin. Samarkan atau jangan publikasikan, dan jangan memakai citra gabungan sebagai bukti kejadian.
