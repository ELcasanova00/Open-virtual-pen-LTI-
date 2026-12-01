<div align="center">

  <h1>🖊️ Open Virtual Pen (LTI)</h1>
  <p><strong>Menggambar di Layar Secara Real-Time dengan Deteksi Warna Biru Berbasis Computer Vision</strong></p>

  <p>
    <a href="https://github.com/ELcasanova00/Open-virtual-pen-LTI-">
      <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    </a>
    <a href="https://opencv.org/">
      <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
    </a>
    <a href="https://numpy.org/">
      <img src="https://img.shields.io/badge/NumPy-Array%20Processing-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
    </a>
    <a href="https://github.com/ELcasanova00/Open-virtual-pen-LTI-/issues">
      <img src="https://img.shields.io/github/issues/ELcasanova00/Open-virtual-pen-LTI-?style=for-the-badge&color=00B4D8" alt="Issues" />
    </a>
  </p>

  <p>
    <a href="#-alur-kerja-sistem">🧭 Alur Kerja</a> •
    <a href="#-panduan-cepat-menjalankan">⚡ Quick Start</a> •
    <a href="#-panel-kontrol--interaksi">🎮 Kontrol</a> •
    <a href="#-eksperimen--troubleshooting">🔬 Eksperimen & Fix</a>
  </p>

</div>

---

## 🎯 Ringkasan Interaktif
Bayangkan **kamera + objek biru** kamu sebagai *stylus* tanpa kabel. Aplikasi ini membaca *frame* dari webcam, mencari objek berwarna **biru** sebagai titik pena, lalu menarik garis di atas kanvas digital secara langsung—cocok untuk sketsa cepat, presentasi visual, maupun eksperimen *computer vision* dasar.

---

## 🔄 Alur Kerja Sistem
Klik bagian di bawah untuk melihat rincian tiap tahap pemrosesan citra:

```mermaid
flowchart LR
    A["📷 Webcam Frame"] --> B["🪞 Flip Horizontal"]
    B --> C["🎨 Konversi BGR → HSV"]
    C --> D["🎭 Masking Warna Biru"]
    D --> E["🧹 Noise Filtering"]
    E --> F["📍 Deteksi Kontur & Titik"]
    F --> G["✏️ Gambar Garis di Kanvas"]




