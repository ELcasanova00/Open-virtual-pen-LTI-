<div align="center">

  <h1>🖊️ Open Virtual Pen (LTI)</h1>
  <p><strong>Menggambar di Layar Secara Real-Time dengan Deteksi Warna Biru Berbasis Computer Vision</strong></p>

  <p>
    <a href="[https://github.com/ELcasanova00/Open-virtual-pen-LTI-](https://github.com/ELcasanova00/Open-virtual-pen-LTI-)">
      <img src="[https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)" alt="Python" />
    </a>
    <a href="[https://opencv.org/](https://opencv.org/)">
      <img src="[https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)" alt="OpenCV" />
    </a>
    <a href="[https://numpy.org/](https://numpy.org/)">
      <img src="[https://img.shields.io/badge/NumPy-Array%20Processing-013243?style=for-the-badge&logo=numpy&logoColor=white](https://img.shields.io/badge/NumPy-Array%20Processing-013243?style=for-the-badge&logo=numpy&logoColor=white)" alt="NumPy" />
    </a>
    <a href="[https://github.com/ELcasanova00/Open-virtual-pen-LTI-/issues](https://github.com/ELcasanova00/Open-virtual-pen-LTI-/issues)">
      <img src="[https://img.shields.io/github/issues/ELcasanova00/Open-virtual-pen-LTI-?style=for-the-badge&color=00B4D8](https://img.shields.io/github/issues/ELcasanova00/Open-virtual-pen-LTI-?style=for-the-badge&color=00B4D8)" alt="Issues" />
    </a>
  </p>

  <p>
    <a href="#-tentang-proyek">📖 Tentang</a> •
    <a href="#-alur-kerja-sistem">🔄 Alur Kerja</a> •
    <a href="#-syarat--panduan-menjalankan">⚡ Syarat & Panduan</a> •
    <a href="#-panel-kontrol--interaksi">🎮 Kontrol</a> •
    <a href="#-eksperimen--troubleshooting">🔬 Eksperimen & Fix</a> •
    <a href="#-struktur-direktori">📁 Struktur</a> •
    <a href="#-author--kontribusi">👤 Author</a>
  </p>

</div>

---

## 📖 Tentang Proyek
**Open Virtual Pen (LTI)** adalah aplikasi *computer vision* berbasis **Python** yang memungkinkan pengguna menggambar atau menulis di layar secara langsung tanpa menyentuh perangkat input fisik (seperti *mouse* atau *touchpad*). Aplikasi ini membaca *frame* dari webcam, mendeteksi objek berwarna **biru** sebagai pengganti "pena", lalu menerjemahkan pergerakan koordinatnya menjadi goresan digital di atas kanvas layar secara *real-time*.

Proyek ini dibuat sebagai implementasi praktis pengolahan citra digital dan pelacakan objek berbasis warna dalam kegiatan **LTI**.

### ✨ Fitur Utama
- **Pelacakan Warna Biru (*Real-Time*)**: Mendeteksi dan mengikuti pergerakan objek berwarna biru dari umpan kamera dengan latensi rendah.
- **Kanvas Gambar Interaktif**: Menghubungkan koordinat pergerakan objek menjadi garis/tulisan di kanvas digital.
- **Filter Peredam *Noise***: Membersihkan gangguan piksel acak agar pelacakan titik pena lebih stabil.
- **Kontrol Keyboard Praktis**: Memudahkan penghapusan coretan pada layar dan penutupan aplikasi.

---

## 🔄 Alur Kerja Sistem

```mermaid
flowchart LR
    A["📷 Webcam Frame"] --> B["🪞 Flip Horizontal"]
    B --> C["🎨 Konversi BGR → HSV"]
    C --> D["🎭 Masking Warna Biru"]
    D --> E["🧹 Noise Filtering"]
    E --> F["📍 Deteksi Kontur & Titik"]
    F --> G["✏️ Gambar Garis di Kanvas"]

```

<details>
<summary><strong>🔍 Klik untuk melihat penjelasan detail setiap tahap pipeline</strong></summary>

<br/>

1. **Akuisisi & Mirroring Frame**: Menangkap *frame* video dari kamera dan membaliknya secara horizontal agar arah gerakan pena sesuai perspektif pengguna.
2. **Konversi Ruang Warna (BGR → HSV)**: Mengonversi warna dari BGR ke HSV agar deteksi warna biru lebih tahan terhadap perubahan intensitas cahaya ruangan.
3. **Color Masking (Thresholding)**: Menyaring piksel yang berada dalam rentang nilai warna biru yang ditentukan dan mengabaikan warna latar belakang lainnya.
4. **Operasi Morfologi**: Membersihkan bintik *noise* kecil dan menutup celah pada *mask* biru menggunakan operasi morfologi agar objek terdeteksi lebih konsisten.
5. **Pelacakan Koordinat & Rendering**: Menentukan titik pusat objek biru pada *frame* saat ini lalu menghubungkannya dengan titik sebelumnya membentuk goresan pada kanvas.

</details>

---

## ⚡ Syarat & Panduan Menjalankan

Pastikan perangkat kamu memenuhi syarat berikut: **OS Windows/Linux/macOS**, **Python 3.8+**, **webcam aktif**, **objek berwarna biru solid** (tutup spidol, pulpen, atau kartu biru), serta **pencahayaan ruangan yang cukup**. Lalu jalankan seluruh langkah ini dalam satu alur:

```bash
# 1. Clone repository & masuk ke folder proyek
git clone https://github.com/ELcasanova00/Open-virtual-pen-LTI-.git
cd Open-virtual-pen-LTI-

# 2. (Opsional) Buat & aktifkan virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

# 3. Install dependensi lalu jalankan skrip utama (sesuaikan nama file .py)
pip install opencv-python numpy
python main.py
```

---

## 🎮 Panel Kontrol & Interaksi

| Aksi / Input | Efek di Aplikasi | Tips Supaya Maksimal |
| :--- | :--- | :--- |
| **Gerakkan Objek Biru** | Menggambar garis mengikuti jalur pergerakan objek | Gunakan warna biru yang cukup kontras dengan latar belakang |
| **Tombol `c` / `Space`** *(sesuaikan kode)* | Menghapus seluruh coretan di kanvas | Tekan saat ingin memulai gambar baru dari awal |
| **Tombol `q` / `Esc`** *(sesuaikan kode)* | Menutup jendela kamera & keluar dari program | Pastikan jendela tampilan OpenCV sedang aktif (*focused*) |

---

## 🔬 Eksperimen & Troubleshooting

<details>
<summary><strong>🎨 Pena biru tidak terdeteksi karena pencahayaan ruangan</strong></summary>

<br/>

Perubahan cahaya lampu atau sinar matahari dapat memengaruhi nilai *Saturation* dan *Value* pada ruang warna **HSV**. Sesuaikan batas bawah (`lower_blue`) dan batas atas (`upper_blue`) di dalam skrip hingga objek biru terlihat jelas pada *mask*.

</details>

<details>
<summary><strong>📹 Kamera tidak muncul atau salah kamera yang terbuka</strong></summary>

<br/>

- Pastikan kamera tidak sedang dipakai aplikasi lain.
- Jika memakai kamera eksternal atau beberapa perangkat video, ubah indeks pada `cv2.VideoCapture(0)` menjadi `1` atau `2`.

</details>

<details>
<summary><strong>✏️ Garis terputus-putus atau muncul titik liar</strong></summary>

<br/>

- Gerakkan objek biru dengan kecepatan yang lebih stabil dan hindari bayangan gelap.
- Pastikan tidak ada benda berwarna biru lain di latar belakang.

</details>

---

## 📁 Struktur Direktori
```text
Open-virtual-pen-LTI-/
├── main.py              # Skrip utama deteksi warna & kanvas virtual
└── README.md            # Dokumentasi proyek
```

---

## 👤 Author & Kontribusi
Dikembangkan oleh **Abdullah Syamil Rasyid** ([**@ELcasanova00**](https://github.com/ELcasanova00)) — Mahasiswa Sistem Informasi, Telkom University.

Jika ada saran fitur atau perbaikan, silakan buka **Issue** atau ajukan **Pull Request** di repository ini.
