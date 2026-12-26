# Layout Aware Text Extraction (Computer Vision) — Bagian B

Implementasi *end-to-end* pipeline **Layout Aware Text Extraction** menggunakan **Python & Jupyter Notebook** untuk mengonversi gambar slide presentasi menjadi halaman **HTML/CSS interaktif**, di mana elemen teks dipisahkan secara bersih dari elemen *background*.

Pipeline ini berjalan **100% lokal di CPU** (`RapidOCR` ONNX Runtime + OpenCV Image Processing) sehingga dapat langsung dijalankan ulang (*reproducible*) tanpa memerlukan GPU maupun API key eksternal.

---

## Arsitektur Pipeline

1. **Multi-Scale Text Detection & Contrast/Logo Filtering**
   - Mendeteksi *bounding box* baris teks menggunakan `RapidOCR` (PP-OCRv4 via ONNX Runtime).
   - Memfilter elemen *watermark* dekoratif berkontras rendah pada latar belakang (misalnya grafik samar pada Slide 3) menggunakan analisis kontras lokal (`p90_contrast < 75`).
   - Mempertahankan elemen grafis logo *brand* (`pis`) di sudut kanan atas agar tetap menyatu utuh dengan *background layer*.

2. **Glyph-Projection Space Recovery & Precision Style Extraction**
   - Menggabungkan fragmen horizontal yang berada pada satu baris teks yang sama.
   - **Pemulihan Spasi Berbasis Proyeksi Piksel**: Menggunakan proyeksi kolom piksel huruf terhadap tinggi huruf kapital (*baseline-to-cap-top height*) untuk memulihkan spasi antar-kata apabila model CTC menggabungkan kata.
   - **2D Gradient Background Surface & Skeleton-Ridge Color**: Memodelkan permukaan *background* lokal secara 2D (akurat pada latar solid maupun gradasi lebar) dan mengambil median RGB tepat pada tulang tengah goresan huruf (*Distance-Transform Skeleton Ridge*), bebas bias *JPEG ringing overshoot* maupun *anti-aliasing*.
   - **FWHM (*Full-Width at Half-Maximum*) Stroke Width**: Mengukur ketebalan huruf pada titik potong kontras 50% antara latar dan huruf untuk mengklasifikasikan `font-weight` (**Bold**, **Medium**, **Regular**), termasuk **Inline Bold** dalam satu baris/paragraf (contoh: **`Lokasi:`** tebal diikuti teks alamat regular pada Slide 5).

3. **Layout Analysis, Paragraph Grouping, & Sibling Typography Harmonization**
   - Mengelompokkan baris-baris berdekatan yang memiliki kesamaan ukuran huruf, warna, dan perataan (`left` maupun `center`) menjadi satu blok paragraf `<div>` utuh.
   - Menyelaraskan `font-size`, `font-weight`, dan `color` pada kelompok elemen sejajar sejenis (*sibling blocks* seperti kartu/pill/heksagon) serta menjalankan kalibrasi lebar font sub-piksel otomatis saat `document.fonts.ready` di browser.

4. **Penanganan Teks Ganda — Multi-Scale Harmonic Stroke-Level Inpainting *(Nilai Tambah)***
   - Membentuk masker presisi hanya pada piksel huruf beserta halo *JPEG ringing*-nya (*stroke-level mask*), bukan menghapus seluruh kotak persegi *bounding box*, sehingga garis tepi kartu, heksagon, gradasi, dan peta dunia tetap utuh.
   - Menghapus teks asli dari *background* menggunakan kombinasi *Fast Marching Telea* + *Multi-Scale Harmonic Laplace Diffusion*.

5. **Interactive HTML/CSS Overlay & Floating Rich-Text Toolbar *(Nilai Tambah)***
   - Setiap file HTML bersifat mandiri (*self-contained* Base64) dan dapat langsung dibuka di browser.
   - Seluruh blok teks memiliki atribut `contenteditable="true"` untuk klik-dan-edit secara langsung tanpa merusak *background*.
   - Dilengkapi **Floating Formatting Toolbar** (pemilih jenis font, ukuran font `-/+`, **B** / *I* / <u>U</u>, pemilih warna teks, dan perataan teks) serta tombol verifikasi **Tampilkan Bounding Box**, **Lihat Clean Background**, **Bandingkan Gambar Asli**, dan **Reset Teks**.

---

## Struktur Direktori

```text
Text-Extraction/
├── data/
│   └── slides/                      # Gambar slide presentasi input (.jpg / .png)
├── notebooks/
│   └── layout_text_extraction.ipynb # Jupyter Notebook utama (End-to-End Pipeline & Visualisasi)
├── output/
│   ├── clean_backgrounds/           # Gambar background slide bersih tanpa teks hasil inpainting
│   └── html/
│       ├── index.html               # Galeri demo interaktif untuk menavigasi seluruh slide
│       ├── slide_01.html            # Hasil konversi HTML mandiri Slide 1
│       ├── slide_02.html            # Hasil konversi HTML mandiri Slide 2
│       ├── slide_03.html            # Hasil konversi HTML mandiri Slide 3
│       ├── slide_04.html            # Hasil konversi HTML mandiri Slide 4
│       └── slide_05.html            # Hasil konversi HTML mandiri Slide 5
├── requirements.txt                 # Daftar dependensi Python
└── README.md                        # Dokumentasi proyek
```

---

## Cara Menjalankan

### 1. Instalasi Dependensi
```bash
pip install -r requirements.txt
```

### 2. Menjalankan Jupyter Notebook
```bash
jupyter lab notebooks/layout_text_extraction.ipynb
```
Jalankan seluruh sel (*Run All Cells*) untuk melihat visualisasi setiap tahap ekstraksi dan menghasilkan ulang seluruh file pada folder `output/`.

### 3. Membuka Hasil Konversi HTML di Browser
Buka file `output/html/index.html` (untuk tampilan galeri seluruh slide) atau buka masing-masing file `output/html/slide_01.html` s/d `slide_05.html` secara langsung menggunakan browser (Chrome / Edge / Firefox). Klik teks mana pun pada slide untuk mengedit isi maupun mengubah formatnya melalui *Floating Toolbar*.
