# Deteksi dan Pengenalan Pelat Nomor Kendaraan

Proyek kelompok **Pengolahan Citra Digital 2026** · kelas `ti23pa` · topik **T1**

[![Cek proyek](https://github.com/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t1/actions/workflows/cek-proyek.yml/badge.svg)](https://github.com/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t1/actions/workflows/cek-proyek.yml)

**Lingkup kelompok kami:** Dapat mendeteksi objek plat nomor di dalam suatu citra!

Menemukan letak pelat nomor pada foto kendaraan di lingkungan nyata, lalu membaca karakternya. Anggota dan perannya ada di [ANGGOTA.yml](ANGGOTA.yml); cara kerja kelompok ada di [PANDUAN.md](PANDUAN.md).

## Notebook

| Notebook                         | Tahap | Isi                                                                   | Buka                                                                                                                                                                                                             |
| -------------------------------- | ----- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `01_dataset_preprocessing.ipynb` | 1     | Statistik dataset, cek anotasi, preprocessing, gambar sebelum–sesudah | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t1/blob/main/notebooks/01_dataset_preprocessing.ipynb) |
| `02_metode_klasik.ipynb`         | 2     | 3 metode klasik dan metriknya                                         | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t1/blob/main/notebooks/02_metode_klasik.ipynb)         |
| `03_metode_modern.ipynb`         | 2     | Inferensi model pralatih dan metriknya                                | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t1/blob/main/notebooks/03_metode_modern.ipynb)         |
| `04_evaluasi.ipynb`              | 2     | Tabel perbandingan, uji ablasi, kasus gagal                           | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prodi-TI-IBIKesatuan/pcd2026-ti23pa-t1/blob/main/notebooks/04_evaluasi.ipynb)              |

## Dataset (Tahap 1)

- Jumlah citra: 581
- Foto sendiri: Alvio 15, Jonathan 15, Tiurma 15, Astria 15, Josh 16
- Sumber data tambahan dan lisensinya: Kaggle & Zenodo (Creative Commons Attribution 4.0 International / CC BY 4.0 — Copyright: "Original dataset by Roboflow user 'anpr'. Curated and republished for citation purposes.")
- Langkah preprocessing: Resize Gambar (Maks 1024px): Mengubah ukuran gambar dengan batas maksimal 1024 piksel untuk menyelaraskan dimensi citra dan mempercepat proses komputasi.
  Konversi ke Grayscale: Mengubah citra berwarna (BGR) menjadi skala abu-abu guna mengurangi kompleksitas saluran warna.
  Peningkatan Kontras (CLAHE): Menggunakan Contrast Limited Adaptive Histogram Equalization (dengan parameter clipLimit=5.0 dan tileGridSize=(9, 9)) untuk memperjelas batas karakter pelat di bawah kondisi pencahayaan yang tidak rata.
  Reduksi Noise (Gaussian Blur): Menerapkan filter Gaussian blur dengan kernel 5x5 untuk menyaring gangguan (noise) halus pada gambar.
  Deteksi Tepi (Canny): Mengaplikasikan algoritma Canny (threshold 50 dan 150) untuk mendeteksi serta mengisolasi tepi karakter pelat nomor kendaraan.

Rincian dataset, format anotasi, dan tautan Drive: [data/README.md](data/README.md). Contoh sebelum–sesudah ada di [outputs/figures/](outputs/figures/).

## Hasil (Tahap 2)

| Metode                      | Jenis  | IoU   | CER   |
| --------------------------- | ------ | ----- | ----- |
| Morphological Closing + Multi-Contour Geometric Filtering | klasik | 0.03145038786660226 |  1.0 |
| Histogram of Oriented Gradients + Support Vector Machine | klasik | 0.3466291871550711 | 1.0 |
| Segmentasi Karakter + Template Matching | klasik | 0.42149982626215005 | 0.814843728656121   |
| [isi: nama model]           | modern | [isi] | [isi] |

- **Uji ablasi:** [isi: parameter atau langkah yang diubah, dan pengaruhnya pada metrik]
- **Kasus gagal:** [isi: minimal 3 contoh dan penyebabnya, gambar di outputs/figures/]
- **Kesimpulan:** [isi: metode mana yang terbaik untuk lingkup kami dan mengapa]

## Demo

Aplikasi: [isi: tautan https://huggingface.co/spaces/...]

Unggah foto kendaraan, tampilkan kotak pelat dan teks yang terbaca. Kode aplikasi ada di [app/](app/).

## Sumber dan atribusi

Tuliskan setiap kode, model, dataset, atau bantuan AI yang dipakai beserta sumbernya. Pemakaian tanpa sumber dihitung plagiarisme.

| Yang dipakai | Sumber | Dipakai untuk |
| ------------ | ------ | ------------- |
| Dataset ANPR (*Original dataset by Roboflow user 'anpr'*) | Kaggle & Zenodo (Lisensi CC BY 4.0) | Data citra pelat nomor tambahan pada `01_dataset_preprocessing.ipynb` dan evaluasi |
| Foto pelat nomor milik kelompok (Alvio, Jonathan, Tiurma, Astria, Josh) | Foto dan dokumentasi mandiri oleh anggota kelompok | Data citra asli Indonesia yang digabung dengan dataset ANPR (total 581 citra) |
| OpenCV (`cv2.createCLAHE`, `cv2.GaussianBlur`, `cv2.Canny`) | [OpenCV](https://github.com/opencv/opencv) (Lisensi Apache-2.0) | Preprocessing citra pada `01_dataset_preprocessing.ipynb` (peningkatan kontras, reduksi noise, dan deteksi tepi) |
| Morfologi + Kontur (`cv2.morphologyEx`, `cv2.findContours`) | [OpenCV - Morphological Transformations](https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html), [OpenCV - Contours](https://docs.opencv.org/4.x/d4/d73/tutorial_py_contours_begin.html) | Lokalisasi kandidat pelat berdasarkan rasio aspek dan luas pada metode klasik 1 (`02_metode_klasik.ipynb`) |
| HOG + Linear SVM (`cv2.HOGDescriptor`, `cv2.ml.SVM_create`) | Dalal & Triggs (CVPR 2005), [OpenCV - Support Vector Machines](https://docs.opencv.org/4.x/d1/d73/tutorial_introduction_to_svm.html) | Ekstraksi fitur gradien dan klasifikasi *sliding window* pada metode klasik 2 (`02_metode_klasik.ipynb`) |
| Segmentasi Karakter + Template Matching (`cv2.MORPH_BLACKHAT`, `cv2.Sobel`, `cv2.connectedComponentsWithStats`, `cv2.matchTemplate`) | [OpenCV - Image Thresholding](https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html), [OpenCV - Template Matching](https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html) | Segmentasi karakter pelat dan pengenalan karakter berbasis *Normalized Cross-Correlation* (`TM_CCOEFF_NORMED`) pada metode klasik 3 (`02_metode_klasik.ipynb`) |
| SciPy (`connected_components`), Pillow (`ImageFont`), Matplotlib (`DejaVuSans-Bold.ttf`) | [SciPy](https://github.com/scipy/scipy) (Lisensi BSD-3-Clause), [Pillow](https://github.com/python-pillow/Pillow) (Lisensi HPND), [Matplotlib](https://github.com/matplotlib/matplotlib) | Pengelompokan komponen karakter dan pembuatan template huruf/angka pada metode klasik 3 (`02_metode_klasik.ipynb`) |
| Google Gemini (Gemini Flash 3.5) | [Google Gemini](https://gemini.google.com) | Bantuan pembuatan dan perapihan kode metode klasik pada `02_metode_klasik.ipynb` |
