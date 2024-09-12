# Dokumen Utama Proyek

## 1. Deskripsi Proyek

WebDevCollaborationProject adalah proyek kolaborasi yang menggunakan Git, GitLab, dan GitHub untuk version control dan manajemen proyek.

## 2. Cara Menjalankan Proyek

### a. Persiapan Lingkungan

1. **Clone Repository:**
   ```bash
   git clone https://github.com/analativach24/WebDevCollaborationProject.git
2. **Masuk ke direktori proyek:**
   ```bash
   cd WebDevCollaborationProject
3. **Install dependencies:** Pastikan Node.js telah terinstal di komputer Anda. Jalankan perintah berikut untuk menginstal dependencies proyek:
   ```bash
   npm install
4. **Jalankan proyek:**
   ```bash
   npm start
Setelah itu, Anda bisa mengakses proyek di browser dengan membuka http://localhost:3000.

## 3. Dependensi Project
Proyek ini menggunakan beberapa dependensi utama untuk pengembangan:
1. Node.js: Digunakan untuk menjalankan JavaScript di server.
2. Express.js: Framework web minimalis untuk Node.js.
3. React.js: Library untuk membangun antarmuka pengguna.
4. Mongoose: Digunakan untuk berinteraksi dengan MongoDB sebagai database.
5. Axios: Untuk melakukan request HTTP dari front-end ke back-end.

## 4. Instruksi Penggunaan
Berikut adalah beberapa instruksi dasar untuk menggunakan dan mengembangkan proyek ini:
1. **Menambah Fitur Baru**: Buat branch baru dari cabang main:
```bash
git checkout -b fitur-baru
Setelah fitur dikembangkan, lakukan commit dan push perubahan ke remote repository, lalu buat pull request.
2. **Mengelola Issue**: Buka halaman Issues pada GitHub untuk melaporkan bug atau fitur yang diinginkan. Setiap issue dapat diberikan label untuk mengidentifikasi prioritasnya.

3. **Continuous Integration (CI)**: Proyek ini menggunakan GitHub Actions untuk menjalankan tes otomatis pada setiap commit atau pull request.

