# 🎬 Movie Watchlist App

Movie Watchlist App adalah aplikasi mobile dan web yang dibuat menggunakan **Flutter** untuk membantu pengguna mengelola daftar film yang ingin ditonton dan film favorit. Aplikasi ini terintegrasi dengan **REST API (Mock API)** untuk menampilkan data film dan **Firebase** untuk autentikasi serta penyimpanan data pengguna.

---

## 🎯 Fitur Utama

### 📺 Discover Movies
- Menampilkan daftar film dari REST API
- Informasi film berupa poster, judul, genre, dan rating
- Fitur pencarian film berdasarkan judul atau genre

### 🎞️ Detail Film
- Tampilan detail film (poster, sinopsis, rating)
- Tombol:
  - Tambah ke Watchlist
  - Tambah ke Favorite
- Animasi transisi poster menggunakan **Hero Animation**

### 📌 Watchlist
- Menyimpan daftar film yang ingin ditonton
- Data tersimpan di **Firebase Firestore**
- Fitur swipe untuk menghapus film dari watchlist

### ❤️ Favorite
- Menyimpan film favorit pengguna
- Data tersinkronisasi secara real-time menggunakan Firebase

### 👤 Autentikasi Pengguna
- Login menggunakan email & password
- Registrasi akun baru
- Autentikasi menggunakan **Firebase Authentication**

### 🧑 Profile
- Menampilkan informasi akun pengguna
- Fitur logout

### 🚀 Splash Screen
- Tampilan awal aplikasi dengan animasi sebelum masuk ke halaman login

---

## ✨ Fitur Tambahan
- Dark Mode
- Animasi UI sederhana
- Multi-platform (Android, iOS, Web / PWA)

---

## 🛠️ Teknologi

Aplikasi ini dibangun menggunakan:

- **Frontend**: Flutter (Dart)
- **REST API**: MockAPI.io
- **Database**: Firebase Firestore
- **Authentication**: Firebase Authentication
- **UI & Animasi**: Material Design, Dismissible
