# Flutter Animation & Transition

**Fahrij Arrohman - 24552011210**  
**Materi: Animation and Transition**

Repository ini merupakan hasil implementasi praktikum Flutter Pertemuan 9 dengan materi **Animation and Transition**. Project ini dibuat untuk mempelajari penerapan animasi pada widget serta transisi perpindahan halaman menggunakan Flutter.

## 📱 Dokumentasi Tampilan Aplikasi

### 1. Home Page

Halaman utama menyediakan empat pilihan fitur, yaitu Implicit Animation, Explicit Animation, Page Transition, dan Interactive Animation.

**Dokumentasi tampilan Home Page:**

<img width="381" height="884" alt="home" src="https://github.com/user-attachments/assets/738682d6-fbf1-439b-afc0-fc9c8c9cef9b" />

### 2. Implicit Animation

- Kondisi awal: kotak berwarna orange dengan ukuran 100 × 100 dan sudut membulat.
- Setelah tombol Animate ditekan: kotak berubah menjadi ungu dengan ukuran 200 × 200 dan sudut persegi.

**Kondisi awal:**

<img width="383" height="884" alt="implicit - 1 phase" src="https://github.com/user-attachments/assets/5338c742-73cc-414c-8e2b-6f400c5f8f16" />

**Setelah animasi:**

<img width="385" height="884" alt="implicit - 2 phase" src="https://github.com/user-attachments/assets/fbeafe3b-ca5a-4d27-b6bc-fd5ea5afd94b" />

### 3. Explicit Animation

Fitur yang tersedia:
- **Forward:** menjalankan animasi dari ukuran kecil menuju ukuran besar sekaligus mengubah warna biru menjadi merah.
- **Reverse:** menjalankan animasi kembali menuju ukuran kecil dan warna biru.
- **Repeat:** menjalankan animasi secara berulang.
- **Stop:** menghentikan animasi.

**Forward:**

<img width="382" height="885" alt="explicit - forward" src="https://github.com/user-attachments/assets/00dca3a4-2602-4746-ad57-e6eb9e77fbf2" />

**Reverse:**

<img width="383" height="882" alt="explicit - reverse" src="https://github.com/user-attachments/assets/f6184811-c9ff-498f-8903-aba18282c8ac" />

### 4. Interactive Animation

Ketika tombol ditekan dan ditahan, ukuran tombol akan membesar. Ketika tekanan dilepaskan, ukuran tombol kembali seperti semula.

**Kondisi awal:**

<img width="381" height="882" alt="interactive 1" src="https://github.com/user-attachments/assets/dad12778-3103-402d-8083-865ea0ffcea0" />

**Ketika tombol ditahan:**

<img width="385" height="886" alt="interactive 2- hold button " src="https://github.com/user-attachments/assets/128e3f82-0da8-4b8e-9fa5-9afa4d0f8f96" />

### 5. Page Transition

Halaman Page Transition menyediakan tombol untuk menuju halaman Interactive Animation melalui transisi slide.

**Dokumentasi Page Transition:**

<img width="383" height="885" alt="transisi" src="https://github.com/user-attachments/assets/27e65e0e-a2de-4a61-acf0-78c8df0de91e" />

## 📂 Struktur Project

```text
pertemuan9/
├── lib/
│   ├── main.dart
│   └── pages/
│       ├── explicit_animation_page.dart
│       ├── implicit_animation_page.dart
│       ├── interactive_animation_page.dart
│       └── transition_example_page.dart
├── pubspec.yaml
└── README.md
```

## 🛠️ Teknologi yang Digunakan

- Flutter
- Dart
- Visual Studio Code
- Android Emulator

**Terima Kasih :)**
