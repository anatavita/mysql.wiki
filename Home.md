Materi MySQL
1. Pengertian MySQL
MySQL adalah sistem manajemen basis data relasional (RDBMS) yang bersifat open-source dan menggunakan SQL (Structured Query Language) untuk mengelola data. MySQL sering digunakan untuk aplikasi berbasis web karena kecepatan, keandalan, dan fleksibilitasnya.

2. Instalasi MySQL
a. Instalasi di Windows:
1. Unduh MySQL dari situs resmi [https://dev.mysql.com/downloads/](https://dev.mysql.com/downloads/).
2. Pilih MySQL Installer dan jalankan setup.
3. Pilih tipe instalasi (Developer Default atau Server Only).
4. Konfigurasikan server (port default: 3306, authentication method, root password).
5. Selesaikan instalasi dan jalankan MySQL.

b. Instalasi di Linux (Ubuntu/Debian):
bash:
sudo apt update
sudo apt install mysql-server
sudo systemctl start mysql
sudo systemctl enable mysql

3. Dasar-Dasar Perintah SQL di MySQL
a. Membuat Database
CREATE DATABASE nama_database;

b. Menggunakan Database
USE nama_database;

c. Membuat Tabel
CREATE TABLE pelanggan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    usia INT
);

d. Menampilkan Tabel
SHOW TABLES;

e. Menampilkan Struktur Tabel
DESCRIBE pelanggan;

f. Menambahkan Data
INSERT INTO pelanggan (nama, email, usia) VALUES ('Andi', 'andi@example.com', 25);

g. Menampilkan Data
SELECT * FROM pelanggan;

h. Memperbarui Data
UPDATE pelanggan SET usia = 26 WHERE id = 1;

i. Menghapus Data
DELETE FROM pelanggan WHERE id = 1;

j. Menghapus Tabel
DROP TABLE pelanggan;

k. Menghapus Database
DROP DATABASE nama_database;

4. Relasi Antar Tabel
MySQL mendukung hubungan antar tabel dengan 'Foreign Key'
Contoh:
CREATE TABLE pesanan (
    id INT AUTO_INCREMENT PRIMARY KEY,
    pelanggan_id INT,
    tanggal DATE,
    FOREIGN KEY (pelanggan_id) REFERENCES pelanggan(id)
);

5. Query Lanjutan
a. JOIN (Menggabungkan Tabel)
SELECT pelanggan.nama, pesanan.tanggal
FROM pelanggan
JOIN pesanan ON pelanggan.id = pesanan.pelanggan_id;

b. GROUP BY dan HAVING
SELECT pelanggan_id, COUNT(*) AS jumlah_pesanan
FROM pesanan
GROUP BY pelanggan_id
HAVING jumlah_pesanan > 1;

c. ORDER BY (Mengurutkan Data)
SELECT * FROM pelanggan ORDER BY nama ASC;

d. LIMIT (Membatasi Data yang Ditampilkan)
SELECT * FROM pelanggan LIMIT 5;


Kesimpulan
MySQL adalah sistem basis data yang kuat dan fleksibel, banyak digunakan dalam aplikasi web dan enterprise. Dengan memahami dasar-dasar SQL seperti pembuatan tabel, manipulasi data, serta relasi antar tabel, kita dapat mengelola database dengan lebih efektif.


