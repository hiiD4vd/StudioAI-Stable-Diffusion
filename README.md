# 🎨 StudioAI: Generative AI Image Creator & Editor

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97_HuggingFace-Models-FFD21E.svg)
![Stable Diffusion](https://img.shields.io/badge/Stable_Diffusion-v1.5-8A2BE2.svg)

> **StudioAI** adalah aplikasi web interaktif yang membungkus kekuatan Generative AI ke dalam antarmuka pengguna yang intuitif. Dibangun untuk menyederhanakan interaksi kompleks dengan arsitektur Diffusion Models menjadi pengalaman visual yang *seamless*.

## 🚀 Overview

Menggunakan antarmuka command-line atau menulis skrip Python untuk menjalankan model AI generatif bisa menjadi hal yang menakutkan bagi pengguna awam. **StudioAI** memecahkan masalah tersebut dengan menyediakan *Graphical User Interface* (GUI) berbasis web. 

Aplikasi ini tidak hanya dapat menghasilkan gambar berkualitas tinggi dari teks, tetapi juga dilengkapi dengan fitur pengeditan spasial (*spatial editing*) seperti **Inpainting** (memodifikasi area gambar secara spesifik menggunakan *mask*) dan **Outpainting** (memperluas latar belakang gambar) yang biasanya hanya bisa dilakukan oleh profesional menggunakan Adobe Photoshop.

---

## ✨ Fitur Utama

- **Text-to-Image Generation**
  Menghasilkan gambar beresolusi tinggi berdasarkan *prompt* deskriptif dengan dukungan kontrol kreatif tingkat lanjut (Steps, CFG Scale, Seed, Batch Size).
- **Interactive Inpainting (Draw to Edit)**
  Dilengkapi dengan *Streamlit Drawable Canvas*, pengguna dapat mencoret/mewarnai (*masking*) area spesifik pada gambar secara langsung di layar untuk mengganti atau menghapus objek tertentu.
- **Outpainting (Canvas Expansion)**
  Memperluas kanvas/latar belakang gambar asli (*Zoom Out*) dengan batas-batas (*seams*) yang disatukan secara mulus oleh AI menggunakan algoritma Gaussian Blur dan Image Padding kustom.
- **Memory Optimization (VRAM Management)**
  Dilengkapi dengan sistem *Garbage Collection* dan *Cache Clearing* manual untuk mencegah *Out-of-Memory* (OOM) saat dijalankan di GPU gratis seperti Google Colab (Tesla T4).
- **Public URL Deployment**
  Aplikasi ini berjalan dengan integrasi **Ngrok** *Tunneling* sehingga dapat diakses oleh publik di internet melalui URL yang unik meskipun proses komputasi terjadi di lokal/Colab.

---

## 🛠️ Tech Stack & Arsitektur

- **Core Engine:** Python, PyTorch
- **AI Models:** Hugging Face `diffusers` (`StableDiffusionPipeline`, `StableDiffusionInpaintPipeline`), `runwayml/stable-diffusion-v1-5`
- **Frontend / UI:** Streamlit, Streamlit Drawable Canvas
- **Image Processing:** PIL (Pillow), NumPy
- **Deployment:** Ngrok, subprocess

---

## 📸 Sneak Peek / Demo

> *Catatan: Untuk melihat demo langsung, silakan cek file `video_demo.mp4` di dalam repositori ini.*

---

## 💻 Cara Menjalankan Aplikasi (Local / Google Colab)

Aplikasi ini didesain untuk berjalan optimal di lingkungan **Google Colab** dengan bantuan Akselerator GPU (T4).

1. Clone repositori ini atau upload file `.ipynb` ke Google Colab.
2. Pastikan Runtime Type menggunakan **GPU (T4/V100/A100)**.
3. Buka file `Streamlit_submission_BFGAI_Maheza_Daud_Abu_Bakar.ipynb`.
4. Masukkan **Ngrok Auth Token** Anda di bagian *Konfigurasi Autentikasi Ngrok*.
5. Jalankan semua *cell* secara berurutan.
6. Akses aplikasi melalui **Public URL Ngrok** yang dicetak di output cell terakhir.

---

## 👨‍💻 Author

**Maheza Daud Abu Bakar**
- GitHub: [@hiiD4vd](https://github.com/hiiD4vd)

---
*Dibuat sebagai bagian dari Submission Proyek "Membangun Foundation Generative AI" oleh Dicoding Indonesia.*
