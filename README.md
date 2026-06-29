# Peace Blur

Efek blur kamera otomatis saat gesture peace terdeteksi. Project ini lagi cocok buat yang lagi cari inspirasi **peace blur viral**, konten kamera unik, atau demo computer vision sederhana dengan Python.

Dibuat dengan Python, OpenCV, dan MediaPipe Tasks API.

## Kenapa Project Ini Menarik

* Relevan dengan tren konten peace blur yang lagi ramai.
* Bisa dipakai untuk eksperimen webcam, AI vision, dan efek kamera real-time.
* Ringan, gampang dijalankan, dan cocok untuk pemula.

## Fitur

* Deteksi webcam secara real-time
* Deteksi gesture peace sign
* Efek blur otomatis saat peace sign terdeteksi
* Model hand landmark diunduh otomatis saat pertama kali dijalankan
* Cocok untuk demo konten viral, eksperimen AI, dan project portfolio

## Kebutuhan Sistem

* Python 3.13
* Webcam aktif
* Internet untuk run pertama supaya model MediaPipe bisa diunduh otomatis

## Instalasi

Clone repository ini:

```bash
git clone https://github.com/patihrz/peace-blur.git
cd finger-peace
```

Buat virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependency:

```bash
pip install -r requirements.txt
```

## Cara Menjalankan

```bash
python blur.py
```

Tekan `ESC` untuk menutup aplikasi.

## Cara Kerja

* Aplikasi membuka webcam dan membaca frame secara langsung.
* MediaPipe Hand Landmarker mendeteksi titik-titik tangan pada setiap frame.
* Jika jari telunjuk dan jari tengah terangkat, sementara jari manis dan kelingking turun, frame akan diblur.
* Pada run pertama, file model hand landmark akan otomatis disimpan ke folder `assets/`.

## Tech Stack

* Python
* OpenCV
* MediaPipe Tasks API

## Kata Kunci

* peace blur
* blur kamera otomatis
* deteksi peace sign
* MediaPipe hand landmark
* OpenCV webcam Python
* efek blur viral

## Catatan

* Jika kamera tidak terbuka, pastikan tidak ada aplikasi lain yang sedang memakai webcam.
* Jika model gagal diunduh, cek koneksi internet lalu jalankan ulang aplikasi.

Kalau project ini membantu, jangan lupa kasih star di repository dan follow untuk project menarik lainnya.
