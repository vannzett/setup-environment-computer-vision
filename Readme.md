# Setup Environment Machine Learning (Computer Vision)

## Identitas

Nama: M. Irvan Maulana Putra
NIM: 231001071
Kelas: Informatika C

---

# Deskripsi

Repository ini berisi dokumentasi proses setup environment untuk kebutuhan praktik Machine Learning, khususnya pada bidang *Computer Vision*.

Setup dilakukan menggunakan *Anaconda* dengan tujuan membuat environment Python yang terpisah agar pengelolaan library menjadi lebih terstruktur.

Library utama yang digunakan pada praktik ini adalah *OpenCV*.

---

# Tools yang Digunakan

* Anaconda
* Python 3.8
* OpenCV

---

# Tahapan Setup Environment

## 1. Mengecek Ketersediaan OpenCV


conda search opencv


Perintah ini digunakan untuk melihat apakah package OpenCV tersedia pada repository Anaconda.

---

## 2. Menampilkan Informasi Conda


conda info


Digunakan untuk menampilkan informasi mengenai konfigurasi Conda dan daftar environment yang tersedia.

---

## 3. Membuat Virtual Environment


conda create --name TugasML_Irvan python=3.8


Perintah ini digunakan untuk membuat environment baru dengan Python versi 3.9.

---

## 4. Melihat Daftar Environment


conda env list


Digunakan untuk memastikan environment berhasil dibuat.

---

## 5. Melihat Daftar Package


conda list


Perintah ini menampilkan library yang terinstall pada environment aktif.

---

## 6. Mengaktifkan Environment


conda activate TugasML_Irvan


Environment perlu diaktifkan sebelum digunakan untuk menjalankan program.

---

## 7. Menguji Library OpenCV

Masuk ke Python:


python


Kemudian jalankan:


import cv2
cv2.__version__


Jika muncul versi OpenCV tanpa error, maka instalasi berhasil.

---

# Analisis Singkat

Pada praktik ini dilakukan proses pembuatan environment Python menggunakan Anaconda untuk mendukung pengembangan aplikasi Machine Learning.

Penggunaan virtual environment sangat penting karena dapat memisahkan dependency setiap project sehingga menghindari konflik library.

Melalui pengujian menggunakan import cv2 dan pengecekan versi OpenCV, dapat disimpulkan bahwa library berhasil digunakan dalam environment yang telah dibuat.

---

# Kesimpulan

Berdasarkan proses yang dilakukan, environment Machine Learning berhasil dibuat dan library OpenCV dapat digunakan tanpa kendala. Setup ini menjadi langkah awal untuk pengembangan program Computer Vision.

---