Sistem Informasi Penjualan Toko

Repository ini berisi dokumentasi dan skrip SQL dari tugas praktikum mata kuliah Basis Data (Semester 3). Fokus utama dari proyek ini adalah perancangan basis data relasional, penerapan Primary Key (PK) dan Foreign Key (FK), pengisian data uji, serta implementasi query SELECT dan SQL JOIN (INNER JOIN, LEFT JOIN, dan RIGHT JOIN) menggunakan MySQL.

Profil Singkat
Nama: Andika Putra Susiawan
NIM: A320250004
Mata Kuliah: Basis Data (Semester 3)
Tanggal: 27 Desember 2026

Deskripsi Proyek
Basis data db_penjualan_toko dirancang untuk mensimulasikan pencatatan penjualan toko sederhana yang terdiri dari enam tabel yang saling berelasi:
1. pelanggan — menyimpan data identitas dan kontak pelanggan.
2. kategori — menyimpan pengelompokan kategori produk.
3. produk — menyimpan informasi produk, harga, stok, serta relasi ke tabel kategori.
4. karyawan — menyimpan data karyawan beserta jabatannya.
5. transaksi — menyimpan data header transaksi penjualan, merujuk ke pelanggan dan karyawan.
6. detail_transaksi — menyimpan rincian item per transaksi, merujuk ke transaksi dan produk.

Ruang Lingkup & Materi yang Diterapkan
1. Perancangan Skema & Relasi: Pembuatan enam tabel dengan storage engine InnoDB, definisi Primary Key, serta relasi Foreign Key antar-tabel.
2. Pengisian Data (DML): Penyisipan data contoh yang memenuhi batas minimum praktikum (5 pelanggan, 4 kategori, 8 produk, 4 karyawan, 6 transaksi, dan 11 detail transaksi).
3. Skenario Pengujian Relasi: Menyertakan satu data pelanggan tanpa riwayat transaksi (id_pelanggan = 5) dan satu data produk yang belum tercatat pada detail transaksi (id_produk = 8) agar perbedaan perilaku INNER JOIN, LEFT JOIN, dan RIGHT JOIN dapat diamati secara objektif.
4. Query SQL JOIN: Implementasi enam query penggabungan dua hingga tiga tabel menggunakan sintaks USING untuk menampilkan keterhubungan data maupun nilai NULL pada baris yang belum memiliki pasangan.

A. Cara Menjalankan di Lingkungan Lokal
Pastikan MySQL Server (misalnya melalui Laragon atau XAMPP) sudah berjalan.

B. Buat basis data baru melalui terminal MySQL atau phpMyAdmin:
CREATE DATABASE db_penjualan_toko;
USE db_penjualan_toko;

C. Impor file db_penjualan_toko.sql ke dalam basis data db_penjualan_toko.

D. Jalankan contoh query pengujian JOIN berikut untuk memverifikasi relasi:
Menampilkan seluruh pelanggan beserta transaksi.

SELECT
    id_pelanggan,
    nama_pelanggan,
    id_transaksi,
    tanggal_transaksi
FROM pelanggan
LEFT JOIN transaksi USING (id_pelanggan)
ORDER BY id_pelanggan, id_transaksi;

Catatan Pengelolaan & Validitas Data
1. Proyek ini dibuat sebagai sarana pembelajaran akademik dan dokumentasi portofolio dasar dalam perancangan basis data relasional menggunakan MySQL 8.4.
2. Pada file dump db_penjualan_toko.sql, nilai PRIMARY KEY disertakan secara eksplisit dalam perintah INSERT. Apabila akan digunakan untuk penambahan data baru secara otomatis, atribut AUTO_INCREMENT dapat ditambahkan pada masing-masing kolom kunci utama sesuai kebutuhan.

Penutup
Terima kasih telah mengunjungi repository ini. Masukan, saran, atau diskusi yang membangun terkait perancangan skema maupun optimasi query sangat diterima untuk menunjang proses belajar saya ke depannya.
