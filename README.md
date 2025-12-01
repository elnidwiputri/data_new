Oke! Aku buatkan **versi README.md sederhana tanpa gambar dan link**, aman untuk ditempatkan di root folder project, tetap lengkap untuk dokumentasi.

---

````markdown
# Sistem Data Alumni Mahasiswa Fakultas Sainstek

## 1. Nama Kelompok & Anggota
- Elni Dwi Putri (701230196)  
- Zalma Nabila Putri (701230194)  
- Hayatun Nufus (701230096)  

## 2. Deskripsi Singkat Aplikasi
Aplikasi ini digunakan untuk mengelola data alumni mahasiswa Fakultas Sains dan Teknologi.  
Admin dapat menambah, mengedit, dan menghapus data alumni, sedangkan mahasiswa dapat melihat profil mereka secara digital.

## 3. Tujuan Sistem / Permasalahan yang Diselesaikan
- Mengurangi penggunaan data manual dan dokumen fisik.  
- Memudahkan pencarian dan pengelolaan data alumni.  
- Memberikan akses profil mahasiswa secara online.

## 4. Teknologi yang Digunakan
- **Bahasa Pemrograman:** HTML, CSS, JavaScript  
- **Framework / Library:** TailwindCSS (opsional)  
- **Database / Backend:** Firebase Firestore, Firebase Authentication  
- **Hosting / Deployment:** Firebase Hosting / GitHub Pages  
- **Alat Pengembangan:** Visual Studio Code  

## 5. Cara Menjalankan Aplikasi

### 5.1 Instalasi
1. Clone repository dari GitHub:  
```bash
git clone https://github.com/username/repository.git
````

2. Masuk ke folder project:

```bash
cd data_alumni
```

### 5.2 Konfigurasi

1. Pastikan project Firebase sudah dibuat.
2. Sesuaikan file `firebase.js` dengan konfigurasi projectmu:

```javascript
const firebaseConfig = {
  apiKey: "API_KEY",
  authDomain: "PROJECT_ID.firebaseapp.com",
  projectId: "PROJECT_ID",
  storageBucket: "PROJECT_ID.appspot.com",
  messagingSenderId: "SENDER_ID",
  appId: "APP_ID"
};
firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();
```

### 5.3 Menjalankan / Run Project

* Buka file `index.html` di browser (Chrome / Firefox).
* Jika ingin live preview menggunakan Firebase Hosting:

```bash
firebase serve
```

* Atau deploy ke hosting:

```bash
firebase deploy
```

## 6. Akun Demo (Login)

| Role      | Username / NIM                            | Password  |
| --------- | ----------------------------------------- | --------- |
| Admin     | [admin@gmail.com](mailto:admin@gmail.com) | admin     |
| Mahasiswa | 701230196                                 | 701230196 |

## 7. Catatan Tambahan

* **Keterbatasan Sistem:**

  * Fitur export/import Excel belum tersedia.
  * Notifikasi email belum ada.
* **Petunjuk Penggunaan Khusus:**

  * Pastikan koneksi internet aktif karena menggunakan Firebase.
  * Gunakan browser modern.

## 8. Keterangan Tugas

Project ini dibuat untuk memenuhi **tugas Final Project Mata Kuliah Rekayasa Perangkat Lunak**.
**Dosen Pengampu:** [Dila Nurlaila,M,Kom]

```

---

