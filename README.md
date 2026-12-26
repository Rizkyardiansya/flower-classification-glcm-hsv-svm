# Klasifikasi Citra Bunga Menggunakan Ekstraksi Fitur GLCM dan HSV dengan Algoritma SVM

Proyek UAS mata kuliah **Pengolahan Citra Digital (PCD)** Program Studi Informatika, Fakultas Ilmu Komputer, Universitas Pembangunan Nasional "Veteran" Jawa Timur. Sistem mengklasifikasikan citra bunga ke dalam 4 kelas (`daisy`, `rose`, `sunflower`, `tulip`) dengan menggabungkan fitur tekstur GLCM dan fitur warna HSV, lalu mengklasifikasikannya menggunakan SVM berkernel RBF.

## Anggota Kelompok

* Yazid Fadhlurrohman (NPM 23081010274)
* Muhammad Rizky Ardiansyah (NPM 23081010118)

## Fitur

* Preprocessing: resize citra ke 256×256 (bilinear), kuantisasi grayscale 256 → 32 tingkat untuk GLCM.
* Ekstraksi fitur GLCM (152 fitur): contrast, correlation, energy, homogeneity, dissimilarity, entropy; jarak 1, 2, 4, 8; sudut 0°, 45°, 90°, 135°; termasuk kanal S dan V serta wilayah tengah citra.
* Ekstraksi fitur HSV (115 fitur): histogram H/S/V berbobot, rerata hue melingkar, proporsi piksel putih/gelap/tak berwarna, histogram wilayah tengah, dan histogram gabungan H×S.
* Klasifikasi SVM RBF dengan `GridSearchCV` (5-fold StratifiedKFold, scoring `f1_macro`) dan `StandardScaler` di dalam pipeline.
* Evaluasi: akurasi, macro-F1, classification report, confusion matrix, dan studi ablasi (GLCM saja, HSV saja, GLCM + HSV).
* Artefak fitur, model terlatih, dan hasil evaluasi tersedia di `features/`, `models/`, dan `results/`; dapat dibuat ulang dengan `RUN_MODE = "full"`.

## Struktur Folder

```text
flower-classification-glcm-hsv-svm/
├── 01_Laporan/                 # Laporan UAS (.docx, .pdf) dan Lampiran_Gambar/
├── 02_Draft_Paper/             # Draft paper (.docx, .pdf), Referensi_Jurnal/, Template/
├── 03_Program/
│   ├── dataset/                # Salinan dataset: daisy, rose, sunflower, tulip
│   ├── features/               # Artefak ekstraksi: features.npz, features_params.json, split_manifest.json
│   ├── models/                 # Artefak model: svm_final.joblib, svm_final_metadata.json
│   ├── notebook/
│   │   ├── PCD_Bunga_111226(main).ipynb   # Notebook utama (pipeline lengkap + demo)
│   │   ├── PCD_Bunga_121226.ipynb         # Versi revisi
│   │   └── PCD_Bunga_old.ipynb            # Versi lama
│   └── results/                # Artefak evaluasi: ablation.csv, audit_log.csv, classification_report.txt, confusion_matrix.png, dataset_counts.csv, metrics.json, prediction_samples.png, samples_per_class.png
├── 04_Data/                    # Dataset mentah: daisy, rose, sunflower, tulip
├── Link gdrive + Daftar Anggota.docx
├── Link gdrive + Daftar Anggota.pdf
└── README.md
```

Artefak `features/`, `models/`, dan `results/` sudah tersedia di repo (hasil run 12 Desember 2026) dan akan ditimpa ulang jika notebook dijalankan dengan `RUN_MODE = "full"`.

## Prasyarat

* **Python:** 3.13.18 (dari artefak notebook)
* **Library (dari artefak):**
  * `numpy` 2.4.6
  * `pandas` 2.2.3
  * `scikit-learn` 1.6.1
  * `scikit-image` 0.25.2
  * `Pillow` 13.0.0
  * `matplotlib`, `joblib`
* **Opsional:** `ipywidgets` untuk demo interaktif
* **Catatan:** Notebook dikonfigurasi untuk Google Colab; jalankan lokal memerlukan penyesuaian `ROOT_OVERRIDE` (belum diuji secara lokal).

## Instalasi

Repo ini bukan repositori git.

```bash
pip install numpy pandas matplotlib Pillow scikit-image scikit-learn joblib jupyter
```

## Cara Menjalankan

1. Jalankan Jupyter atau buka notebook di Google Colab:
   ```bash
   jupyter notebook "03_Program/notebook/PCD_Bunga_111226(main).ipynb"
   ```
2. Pada sel konfigurasi (Section 1), atur `RUN_MODE`:
   * `"demo"`: memuat model yang sudah tersedia di `models/` (`svm_final.joblib`) dan fitur di `features/` (`features.npz`) tanpa training ulang. Gunakan ini untuk menjalankan demo interaktif langsung.
   * `"full"`: menjalankan ulang pipeline lengkap — audit dataset, ekstraksi fitur, tuning SVM, evaluasi, dan menimpa artefak di `models/` serta `results/`.
3. Jalankan seluruh sel secara berurutan (Run All).

## Metodologi

1. **Dataset dan audit:** Notebook melakukan audit otomatis (cek file valid, duplikat MD5, dan duplikat lintas kelas). Dari 3.035 file, 10 dilewati sehingga tersisa 3.025 citra valid.
2. **Preprocessing:** Resize 256×256 (bilinear), grayscale 32 level untuk GLCM, konversi ke HSV untuk fitur warna.
3. **Ekstraksi fitur:** GLCM (152 fitur) + HSV (115 fitur) = 267 fitur per citra.
4. **Klasifikasi:** Split stratified 80:20 (seed 42). `GridSearchCV` pada data train dengan grid `C`, `gamma`, dan `class_weight`. Model final dilatih ulang dengan `probability=True`. Label prediksi = kelas dengan probabilitas tertinggi.

Parameter terbaik: `C=3`, `gamma=0.003`, `class_weight=balanced`.

## Dataset

Sumber dan lisensi dataset: TODO.

| Kelas | Jumlah di `04_Data` | Jumlah valid (setelah audit) |
|---|---|---|
| daisy | 701 | 701 |
| rose | 747 | 743 |
| sunflower | 672 | 670 |
| tulip | 915 | 911 |

## Hasil dan Evaluasi

Test set: 605 citra (stratified 20%).

| Metrik | Nilai |
|---|---|
| Akurasi | 0,8182 |
| Macro-F1 | 0,8208 |

Skor per kelas (F1): daisy 0,849; rose 0,736; sunflower 0,889; tulip 0,809.

Studi ablasi (setiap varian di-tuning ulang):

| Varian | CV F1-macro | Akurasi test | Macro-F1 test |
|---|---|---|---|
| GLCM saja (152 fitur) | 0,7301 | 0,7702 | 0,7717 |
| HSV saja (115 fitur) | 0,7109 | 0,7587 | 0,7637 |
| GLCM + HSV (267 fitur) | 0,7928 | 0,8182 | 0,8208 |

Catatan: angka di atas didukung oleh artefak yang tersedia di `03_Program/results/` (`metrics.json`, `classification_report.txt`, `ablation.csv`, `confusion_matrix.png`).

## Kontribusi

Proyek akademis tugas UAS. Kontribusi kode atau dokumen: TODO.

## Lisensi

TODO
