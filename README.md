# 🔐 CryptoForge — Aplikasi Kriptografi Klasik & Modern

**CryptoForge** adalah aplikasi berbasis Command Line Interface (CLI) yang dirancang sebagai alat peraga edukatif untuk membandingkan cara kerja, performa komputasi, dan kerentanan algoritma kriptografi klasik (**Caesar Cipher & ROT13**) dengan kriptografi berbasis bit (**XOR Cipher**).

Proyek ini dikembangkan menggunakan studi kasus tim *junior security engineer* di startup IoT **NusantaraSecure** untuk mengamankan pengiriman data sensor pertanian pintar (*smart agriculture*) dari 100 lahan ke server pusat, sekaligus menjadi modul praktikum kriptografi bagi mahasiswa baru.

---

## 🔗 Tautan Proyek

* **Repositori GitHub:** [olipnurhiza-cmd/CryptoForge](https://github.com/olipnurhiza-cmd/CryptoForge)
* **Google Colab Notebook:** [Buka Notebook (18 Cell)](https://colab.research.google.com/drive/1D_-xlZYZd4GE-6CZIVWEwoHV3gLwUD7P?usp=sharing#scrollTo=kbv2P70kMciQ)
* **Google Drive:** [Arsip & Berkas Tugas](https://drive.google.com/drive/folders/16c1Q2_g4VM5hNYFX57xqsMjujjEjPIVD?usp=sharing)
* **Video Demonstrasi:** [Tonton Video Demo](https://drive.google.com/drive/folders/1FmNVl2LY427HU7vUkxhb6AuuP_ndV3gh?usp=drive_link)

---

## ✨ Fitur Utama

Seluruh algoritma dibangun dari nol (*from scratch*) menggunakan Python murni tanpa pustaka kriptografi siap pakai (`cryptography`, `pycryptodome`, dll.):

* **Enkripsi & Dekripsi Caesar Cipher (+ ROT13)**
  * Bekerja pada level karakter menggunakan aritmetika modulo: $C = (p + k) \bmod 26$ dan $P = (C - k) \bmod 26$.
  * Memproses huruf kapital (`A-Z`) dan huruf kecil (`a-z`), serta mempertahankan karakter non-alfabet (angka, spasi, tanda baca) tetap utuh.
  * Dilengkapi varian **ROT13** ($k = 13$) yang bersifat simetris.
* **Enkripsi & Dekripsi XOR Cipher (Bit-Level)**
  * Bekerja langsung pada level *byte* (8-bit) menggunakan operasi bitwise `^` dengan *repeating key*.
  * Memanfaatkan sifat involusi $(P \oplus K) \oplus K = P$ sehingga satu fungsi berlaku untuk enkripsi sekaligus dekripsi.
  * Hasil ditampilkan dalam format **Biner 8-bit** dan di-encode ke **Base64** agar aman disimpan ke file teks.
* **Operasi File I/O (`.txt`)**
  * Mendukung pembacaan input dari file `.txt` (data pendek, sedang `1 KB`, dan panjang `1 MB`) serta penyimpanan hasil output ke file eksternal.
* **Modul Kriptanalisis**
  * **Frequency Analysis (Caesar):** Menebak kunci secara otomatis dengan memetakan huruf dominan ciphertext ke huruf umum Bahasa Indonesia (`A`, `E`, `I`, `N`).
  * **Known-Plaintext Attack (XOR):** Mengekstrak kunci rahasia secara langsung melalui rumus $K = P \oplus C$ dari sepasang plaintext dan ciphertext yang diketahui.
* **Benchmarking & Visualisasi Grafik**
  * Mengukur waktu eksekusi dan *throughput* enkripsi data **1 MB** ($1.000.000$ karakter) menggunakan `time.perf_counter()` serta menampilkannya dalam grafik `matplotlib`.

---

## 📊 Hasil Pengujian & Benchmark

Pengujian performa dijalankan di Google Colab menggunakan data uji **1 MB** (`"A" * 1_000_000`) dengan kunci Caesar `3` dan kunci XOR `"NUSANTARASECURE"`:

| Algoritma | Mode Operasi | Ukuran Data | Waktu Eksekusi (detik) | Throughput (MB/s) | Perbandingan |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Caesar Cipher** | Karakter (`mod 26`) | 1 MB | `0,1916` | `5,22` | Baseline |
| **XOR Cipher** | Bitwise (`^`) | 1 MB | `0,1170` | `8,55` | **1,64× lebih cepat (-38,94%)** |

### Analisis Konteks IoT (*Resource-Constrained Devices*)

* **Efisiensi Komputasi:** XOR Cipher jauh lebih cepat karena memproses data *byte-by-byte* dalam satu siklus clock ALU tanpa percabangan kondisi (*branching*) dan operasi modulo seperti Caesar.
* **Manajemen Memori:** Pada mikrokontroler seperti **Raspberry Pi Pico (264 KB RAM, 133 MHz)**, data 1 MB tidak dapat dimuat sekaligus di RAM sehingga wajib dienkripsi secara bertahap (*streaming* per blok kecil).
* **Catatan Keamanan:** Kecepatan tinggi pada XOR *repeating-key* tidak menjamin keamanan karena rentan terhadap *Known-Plaintext Attack*. Untuk sistem IoT produksi di lapangan, wajib menggunakan algoritma terstandar seperti **AES-128-GCM** atau **ChaCha20**.

---

## 🏗️ Struktur Notebook (18 Cell)

Kode program di dalam Google Colab disusun secara modular ke dalam 18 cell:

| Cell | Deskripsi Fungsi |
| :---: | :--- |
| **1 – 2** | Identitas kelompok dan deskripsi proyek |
| **3** | Import library standar Python (`time`, `collections`, `matplotlib`, `base64`, `os`) |
| **4 – 7** | Fungsi Caesar Cipher (`encrypt_caesar`, `decrypt_caesar`, `frequency_analysis`) |
| **8 – 11** | Fungsi XOR Cipher (`encrypt_xor`, `decrypt_xor`, `bytes_to_bits`, `encode_base64`, `known_plaintext_attack`) |
| **12** | Fungsi *benchmarking* performa 1 MB dan visualisasi grafik Matplotlib |
| **13** | Antarmuka Menu CLI interaktif (`main_menu()`) |
| **14 – 17** | Skenario pengujian otomatis (*assert tests*) dan demonstrasi fitur |
| **18** | Kesimpulan dan refleksi pembelajaran |

---

## 🚀 Cara Menjalankan Aplikasi

1. Buka [**Google Colab Notebook CryptoForge**](https://colab.research.google.com/drive/1D_-xlZYZd4GE-6CZIVWEwoHV3gLwUD7P?usp=sharing#scrollTo=kbv2P70kMciQ).
2. Klik menu **Runtime > Run all** (`Ctrl + F9`) untuk menjalankan seluruh cell dan melihat hasil pengujian otomatis serta grafik benchmark (Cell 14–17).
3. Untuk mencoba mode **Menu CLI Interaktif**, pergi ke **Cell 13**, hapus tanda komentar (`#`) pada pemanggilan fungsi `main_menu()`, lalu jalankan cell tersebut.

---

## 👥 Tim Pengembang & Peran

Disusun untuk memenuhi tugas mata kuliah **Keamanan Komputer dan Jaringan** (Dosen Pengampu: **Dr. Kurniabudi, S.Kom, M.Kom**) — Program Studi Sistem Komputer, Fakultas Ilmu Komputer, **Universitas Dinamika Bangsa (UNAMA) Jambi** (2026).

| No | NIM | Nama Anggota | Peran | Kontribusi Utama |
| :---: | :---: | :--- | :--- | :--- |
| 1 | `8030240008` | **Olipia Nurhiza** | Ketua | Koordinasi tim, manajemen repositori (GitHub, Drive, Colab), penyuntingan akhir video demo, dan kelengkapan berkas. |
| 2 | `8030240006` | **Rezky Cahya Gandana** | Coder Utama | Implementasi seluruh algoritma di Google Colab (18 cell), pembuatan antarmuka bantu *peer testing*, dan demo fitur inti. |
| 3 | `8030240009` | **Imas Susilawati** | Dokumentator | Penyusunan laporan lengkap (Bab 1–6 & Lampiran), dokumentasi log AI, dan analisis benchmark pada video demo. |
| 4 | `8030240004` | **Dhika Pranoza Adzani** | QA Tester | Penyusunan dataset uji (`.txt`), verifikasi *assert test* & hitungan manual, pelaksanaan *peer testing*, dan demo kriptanalisis. |
