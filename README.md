<div align="center">
  <h1>🖊️ Open Virtual Pen (LTI)</h1>
  <p><strong>Aplikasi Menggambar Virtual Berbasis Computer Vision & Deteksi Warna Real-Time</strong></p>
</div>

---

## 📖 Tentang Proyek
**Open Virtual Pen (LTI)** adalah aplikasi *computer vision* berbasis **Python** yang memungkinkan pengguna menggambar atau menulis di layar secara langsung tanpa menyentuh perangkat input fisik (seperti *mouse* atau *touchpad*). Sistem ini memanfaatkan kamera (*webcam*) untuk mendeteksi objek berwarna **biru** yang digerakkan di udara sebagai pengganti "pena", lalu menerjemahkan pergerakan koordinatnya menjadi goresan digital pada kanvas layar secara *real-time*.

Proyek ini dikembangkan sebagai implementasi praktis pengolahan citra digital (*digital image processing*) dan pelacakan objek berbasis warna (*color-based object tracking*) dalam lingkungan kegiatan **LTI**.

---

## ⚙️ Bagaimana Cara Kerjanya?
Alur pemrosesan citra (*computer vision pipeline*) pada aplikasi ini berjalan melalui beberapa tahap utama di setiap *frame* kamera:

1. **Akuisisi Video (*Frame Capture*)**  
   Kamera menangkap *frame* video secara berkelanjutan dan membaliknya secara horizontal (*mirroring*) agar arah gerakan pena sesuai dengan perspektif pengguna.
2. **Konversi Ruang Warna (BGR ke HSV)**  
   Setiap *frame* dikonversi dari format warna **BGR** (*Blue-Green-Red*) ke **HSV** (*Hue, Saturation, Value*). Ruang warna HSV dipilih karena lebih tahan terhadap perubahan intensitas cahaya ruangan dibandingkan RGB/BGR.
3. **Segmentasi & *Color Masking***  
   Sistem menerapkan filter ambang batas (*thresholding*) untuk mengisolasi piksel yang masuk ke dalam rentang warna biru dan mengabaikan warna latar belakang lainnya.
4. **Operasi Morfologi (*Noise Reduction*)**  
   *Mask* biner dibersihkan dari bintik-bintik *noise* kecil (menggunakan operasi *erosion* dan *dilation*) agar deteksi objek tetap stabil.
5. **Deteksi Kontur & Pelacakan Titik Tengah**  
   Algoritma mencari kontur terbesar yang terdeteksi sebagai ujung pena, menghitung titik koordinat pusatnya $(x, y)$, lalu menghubungkan titik sebelumnya ke titik terbaru untuk membentuk garis pada kanvas.

---

## ✨ Fitur Utama
- **Pelacakan Objek Biru *Real-Time***: Mendeteksi dan mengikuti pergerakan ujung objek berwarna biru dengan latensi rendah.
- **Kanvas Gambar Interaktif**: Menampilkan hasil goresan langsung di atas umpan video kamera (*overlay*) maupun kanvas terpisah.
- **Filter Peredam *Noise***: Mengurangi gangguan piksel acak agar garis yang digambar terlihat lebih halus dan konsisten.
- **Kontrol Keyboard Praktis**: Memudahkan pengguna menghapus seluruh coretan pada layar atau menghentikan program kapan saja.

---

## 🛠️ Teknologi & Library yang Digunakan
- **Python 3.x** — Bahasa pemrograman utama
- **OpenCV (`opencv-python`)** — Pengolahan citra, akses kamera, konversi HSV, operasi morfologi, deteksi kontur, dan rendering garis
- **NumPy (`numpy`)** — Manipulasi matriks piksel *frame* dan penyimpanan layer kanvas

---

## 📋 Prasyarat Sistem
Sebelum menjalankan aplikasi, pastikan perangkat Anda memenuhi kebutuhan berikut:
- **Python 3.8 atau lebih baru** sudah terinstal di sistem.
- **Webcam** internal maupun eksternal yang berfungsi dengan baik.
- **Objek berwarna biru solid** (seperti tutup spidol biru, pulpen biru, atau kartu berwarna biru) sebagai alat tulis virtual.
- **Pencahayaan ruangan yang cukup merata** untuk menghindari bayangan berlebih yang dapat mengubah nilai saturasi warna.

---

## 🚀 Panduan Instalasi & Menjalankan Program

### 1. Clone Repository
Unduh kode sumber proyek ini ke komputer lokal Anda:
```bash
git clone [https://github.com/ELcasanova00/Open-virtual-pen-LTI-.git](https://github.com/ELcasanova00/Open-virtual-pen-LTI-.git)
cd Open-virtual-pen-LTI-





