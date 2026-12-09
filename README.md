🔐 CryptoForge — Aplikasi Kriptografi Klasik & Modern
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()
CryptoForge adalah aplikasi berbasis Command Line Interface (CLI) yang dirancang sebagai alat peraga edukatif untuk membandingkan kinerja, cara kerja, dan kerentanan algoritma kriptografi klasik (Caesar Cipher & ROT13) dengan kriptografi berbasis bit (XOR Cipher).
Proyek ini dikembangkan dalam konteks studi kasus tim junior security engineer di startup IoT NusantaraSecure untuk mengamankan pengiriman data sensor pertanian pintar (smart agriculture) dari 100 lahan ke server pusat, sekaligus menjadi modul praktikum kriptografi bagi mahasiswa baru.
---
🔗 Tautan Penting Proyek
Repositori GitHub: olipnurhiza-cmd/CryptoForge
Google Colab Notebook (18 Cell): Buka di Google Colab
Google Drive (Arsip & Berkas): Folder Google Drive
Video Demonstrasi: Tonton Video Demo
---
✨ Fitur Utama
Seluruh algoritma dibangun dari nol (from scratch) menggunakan Python murni tanpa pustaka kriptografi siap pakai (`cryptography`, `pycryptodome`, dll.):
Enkripsi & Dekripsi Caesar Cipher (+ ROT13)
Bekerja pada level karakter menggunakan aritmetika modulo: $C = (p + k) \bmod 26$ dan $P = (C - k) \bmod 26$.
Mendukung huruf kapital (`A-Z`) dan huruf kecil (`a-z`), serta mempertahankan angka, spasi, dan tanda baca tetap utuh.
Dilengkapi varian ROT13 ($k = 13$) dengan sifat simetris/involusi.
Enkripsi & Dekripsi XOR Cipher (Bit-Level)
Bekerja langsung pada level byte (8-bit) menggunakan operasi bitwise `^` dan repeating key.
Memanfaatkan sifat involusi $(P \oplus K) \oplus K = P$ sehingga satu fungsi berlaku untuk enkripsi dan dekripsi.
Output ditampilkan dalam format Biner 8-bit dan di-encode ke Base64 agar aman dibaca serta disimpan ke file teks.
Operasi File I/O (`.txt`)
Mendukung pembacaan input dari file `.txt` (uji pendek, sedang `1 KB`, dan panjang `1 MB`) serta penyimpanan hasil output ke file eksternal.
Modul Kriptanalisis (Pembuktian Kelemahan)
Frequency Analysis (Caesar Cipher): Menebak kunci secara otomatis dengan memetakan huruf paling dominan di ciphertext ke huruf umum Bahasa Indonesia (`A`, `E`, `I`, `N`).
Known-Plaintext Attack (XOR Cipher): Mengekstrak kunci rahasia secara langsung menggunakan rumus $K = P \oplus C$ dari sepasang plaintext dan ciphertext yang diketahui.
Benchmarking & Visualisasi Grafik
Mengukur waktu eksekusi dan throughput enkripsi data sebesar 1 MB ($1.000.000$ karakter) menggunakan `time.perf_counter()` dan memvisualisasikannya dengan `matplotlib`.
---
📊 Ringkasan Hasil Pengujian & Benchmark
Pengujian performa dilakukan di lingkungan Google Colab menggunakan data uji 1 MB (`"A" * 1_000_000`) dengan kunci Caesar `3` dan kunci XOR `"NUSANTARASECURE"`:
Algoritma	Mode Operasi	Ukuran Data	Waktu Eksekusi (detik)	Throughput (MB/s)	Perbandingan
Caesar Cipher	Karakter (`mod 26`)	1 MB	`0,1916`	`5,22`	Baseline
XOR Cipher	Bitwise (`^`)	1 MB	`0,1170`	`8,55`	1,64× lebih cepat (-38,94%)
Analisis Konteks IoT (Resource-Constrained Devices)
Efisiensi Komputasi: XOR Cipher jauh lebih ringan karena memproses data byte-by-byte dalam satu siklus clock ALU tanpa percabangan kondisi (branching) dan operasi modulo seperti Caesar.
Manajemen Memori: Pada mikrokontroler seperti Raspberry Pi Pico (264 KB RAM, 133 MHz), data 1 MB tidak dapat dimuat sekaligus di RAM sehingga wajib dienkripsi secara bertahap (streaming per blok kecil).
Catatan Keamanan: Kecepatan tinggi pada XOR repeating-key tidak menjamin keamanan karena rentan terhadap Known-Plaintext Attack. Untuk sistem IoT produksi di lapangan, disarankan menggunakan standar modern seperti AES-128-GCM atau ChaCha20.
---
🏗️ Arsitektur Notebook (18 Cell)
Struktur kode di dalam Google Colab disusun secara modular menjadi 18 cell:
Cell 1 – 2: Identitas kelompok & deskripsi proyek.
Cell 3: Import pustaka standar Python (`time`, `collections`, `matplotlib`, `base64`, `os`).
Cell 4 – 7: Implementasi fungsi Caesar Cipher (`encrypt_caesar`, `decrypt_caesar`, `frequency_analysis`).
Cell 8 – 11: Implementasi fungsi XOR Cipher (`encrypt_xor`, `decrypt_xor`, `bytes_to_bits`, `encode_base64`, `known_plaintext_attack`).
Cell 12: Fungsi benchmarking performa 1 MB & grafik Matplotlib.
Cell 13: Antarmuka Menu CLI interaktif (`main_menu()`).
Cell 14 – 17: Skenario pengujian otomatis (assert tests) & demonstrasi fitur.
Cell 18: Kesimpulan & refleksi pembelajaran.
---
🚀 Cara Menjalankan Aplikasi
Buka tautan Google Colab Notebook CryptoForge.
Klik menu Runtime > Run all (`Ctrl + F9`) untuk menjalankan seluruh cell dan melihat hasil pengujian otomatis beserta grafik benchmark (Cell 14–17).
Untuk mencoba mode Menu CLI Interaktif, pergi ke Cell 13, hapus tanda komentar (`#`) pada pemanggilan fungsi `main_menu()`, lalu jalankan cell tersebut.
---
👥 Tim Pengembang & Peran
Proyek ini disusun untuk memenuhi tugas mata kuliah Keamanan Komputer dan Jaringan (Dosen Pengampu: Dr. Kurniabudi, S.Kom, M.Kom) — Program Studi Sistem Komputer, Fakultas Ilmu Komputer, Universitas Dinamika Bangsa (UNAMA) Jambi (2026).
No	NIM	Nama Anggota	Peran	Kontribusi Utama
1	`8030240008`	Olipia Nurhiza	Ketua	Koordinasi tim, manajemen repositori (GitHub, Drive, Colab), penyuntingan akhir video demo, dan kelengkapan berkas.
2	`8030240006`	Rezky Cahya Gandana	Coder Utama	Implementasi seluruh algoritma di Google Colab (18 cell), pembuatan antarmuka bantu peer testing, dan demo fitur inti.
3	`8030240009`	Imas Susilawati	Dokumentator	Penyusunan laporan lengkap (Bab 1–6 & Lampiran), dokumentasi log AI, dan analisis benchmark pada video demo.
4	`8030240004`	Dhika Pranoza Adzani	QA Tester	Penyusunan dataset uji (`.txt`), verifikasi assert test & hitungan manual, pelaksanaan peer testing, dan demo kriptanalisis.
