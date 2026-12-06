<div align="center">

![Landing Page](Screenshoot/landing.png)

# SISPASI UMC 2023

**Sistem Pakar Diagnosis Tingkat Depresi pada Mahasiswa Tingkat Akhir menggunakan Metode *Certainty Factor***

[![PHP](https://img.shields.io/badge/PHP-7.4%2B%20%7C%208.0%2B-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net/)
[![CodeIgniter 4](https://img.shields.io/badge/CodeIgniter-4.x-EF4223?style=flat-square&logo=codeigniter&logoColor=white)](https://codeigniter.com/)
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## Daftar Isi

- [Tentang SISPASI UMC](#tentang-sispasi-umc)
- [Tech Stack & Library](#tech-stack--library)
- [Fitur Utama](#fitur-utama)
- [Dokumentasi Tampilan](#dokumentasi-tampilan)
- [Instalasi & Menjalankan Project](#instalasi--menjalankan-project)
- [Konfigurasi Tambahan (Google OAuth & Email SMTP)](#konfigurasi-tambahan-google-oauth--email-smtp)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

---

## Tentang SISPASI UMC

**SISPASI UMC** adalah aplikasi web sistem pakar untuk membantu mendiagnosis tingkat depresi pada mahasiswa tingkat akhir menggunakan metode **Certainty Factor (CF)**. Aplikasi ini menyediakan alur diagnosa mandiri berbasis gejala & pertanyaan personal, lengkap dengan rincian perhitungan CF, solusi penanganan, serta laporan PDF/Excel untuk admin maupun pengguna.

---

## Tech Stack & Library

- **Backend:** [CodeIgniter 4](https://codeigniter.com/) (PHP 7.4+ / 8.0+)
- **Frontend:** [Bootstrap 5](https://getbootstrap.com/), [SB-Admin 2](https://startbootstrap.com/theme/sb-admin-2), [Arsha Landing Template](https://bootstrapmade.com/arsha-free-bootstrap-html-template-corporate/)
- **Autentikasi & Email:** `google/apiclient` (Google OAuth2), `phpmailer/phpmailer`
- **Ekspor Dokumen:** `dompdf/dompdf` (PDF), `phpoffice/phpspreadsheet` (Excel)

---

## Fitur Utama

### Halaman Utama
- Landing Page informatif
- Halaman Tentang, Informasi, FAQ, dan Kontak
- Halaman Kritik dan Saran (notifikasi otomatis terkirim melalui Email)

### Halaman Cek Diagnosa
- Homepage Cek Diagnosa & Panduan Pemakaian
- Form Biodata
- Form Pertanyaan Internal (Pribadi)
- Form Pemilihan Gejala

### Halaman Hasil Diagnosa
- Ringkasan jumlah gejala terpilih dan tidak terpilih
- Nilai *Certainty Factor* (CF) akhir terbesar dan persentase tingkat depresi
- Perbandingan persentase dengan kategori lainnya
- Rincian langkah perhitungan CF secara transparan
- Deskripsi tingkat depresi, jawaban pertanyaan personal, dan solusi penanganan
- Unduh hasil diagnosa dalam format **PDF**

### Autentikasi (User & Admin)
- **User:** Login dengan Email & Password (terenkripsi), Register dengan **Email OTP**, Lupa Password dengan **Email Token**, serta **Login with Google (OAuth2)**
- **Admin:** Login menggunakan Username dan Password

### Dashboard Admin
- CRUD Data Gejala, Penyakit/Tingkat Depresi, dan FAQ
- **Data Aturan / Rule Pakar:** Pengaturan nilai **MB** (*Measure of Belief*) dan **MD** (*Measure of Disbelief*) dengan kalkulasi nilai CF pakar otomatis
- **Laporan Diagnosa:**
  - Lihat data individu & unduh PDF individu
  - Ekspor laporan ke **PDF** & **Excel**
  - Cetak langsung & fitur *Truncate Data*
- Manajemen Data Admin, User, OTP, dan Token Reset Password

---

## Dokumentasi Tampilan

### Halaman Diagnosa
| Form Login | Login Success |
| :---: | :---: |
| ![Form Login](Screenshoot/login-user.png) | ![Login Success](Screenshoot/log-user-success.png) |
| **Form Biodata** | **Form Pertanyaan** |
| ![Form Biodata](Screenshoot/biodata.png) | ![Form Pertanyaan](Screenshoot/pertanyaan.png) |
| **Form Pilih Gejala** | **Hasil Diagnosa (1)** |
| ![Form Pilih Gejala](Screenshoot/pilih-gejala.png) | ![Hasil Diagnosa 1](Screenshoot/hasil-1.png) |
| **Hasil Diagnosa (2)** | **Hasil Diagnosa (3)** |
| ![Hasil Diagnosa 2](Screenshoot/hasil-2.png) | ![Hasil Diagnosa 3](Screenshoot/hasil-3.png) |

### Halaman Dashboard Admin
| Dashboard | Data Aturan / Rule |
| :---: | :---: |
| ![Dashboard](Screenshoot/dashboard-1.png) | ![Data Aturan](Screenshoot/aturan.png) |
| **Laporan Diagnosa (Semua)** | **Laporan Diagnosa (Individu)** |
| ![Laporan All](Screenshoot/dashboard-2.png) | ![Laporan Individu](Screenshoot/dashboard-3.png) |

---

## Instalasi & Menjalankan Project

### Persyaratan
- [Composer](https://getcomposer.org/)
- PHP 7.4+ atau 8.0+ (misalnya via [XAMPP](https://www.apachefriends.org/download.html))
- Pastikan ekstensi `intl` aktif di `php.ini` (hapus tanda `;` pada `;extension=intl`)

### Langkah Instalasi

1. **Clone atau unduh** repository ini ke direktori web server Anda (misalnya `htdocs`):
   ```bash
   git clone https://github.com/mosyahi/Sistem-Pakar-Tingkat-Depresi.git
   cd Sistem-Pakar-Tingkat-Depresi
   ```

2. **Install dependencies** menggunakan Composer:
   ```bash
   composer install
   ```

3. **Salin file environment** dari `.env.example` menjadi `.env`, lalu sesuaikan nama database, username, dan password:
   ```bash
   cp .env.example .env
   ```

4. **Atur Base URL** pada `app/Config/App.php` di bagian:
   ```php
   public string $baseURL = 'http://localhost:8080/';
   ```

5. **Buat database baru** di phpMyAdmin / MySQL sesuai nama database pada `.env`, lalu jalankan migrasi & seeder:
   ```bash
   php spark migrate --all
   php spark db:seed --all
   ```
   > Data login admin default dapat dilihat pada `app/Database/Seeds/AdminSeeder.php`.

6. **Jalankan server lokal** CodeIgniter:
   ```bash
   php spark serve
   ```

---

## Konfigurasi Tambahan (Google OAuth & Email SMTP)

<details>
<summary><strong>1. Mengaktifkan Login with Google (OAuth2)</strong></summary>

1. Buat `Client ID` dan `Client Secret` di [Google Cloud Console](https://console.cloud.google.com/).
2. Tambahkan **Authorized Redirect URI** dengan akhiran `login-google/callback` (contoh: `http://localhost:8080/login-google/callback`).
3. Buka `app/Controllers/Auth.php` (atau lokasi controller autentikasi terkait) dan isi kredensial Anda pada fungsi `initializeGoogleClient()`:
   ```php
   private function initializeGoogleClient()
   {
       $client = new Google_Client();
       $client->setClientId('MASUKKAN_CLIENT_ID_ANDA');
       $client->setClientSecret('MASUKKAN_CLIENT_SECRET_ANDA');
       $client->setRedirectUri(base_url('login-google/callback'));
       $client->addScope('email');
       $client->addScope('profile');
       return $client;
   }
   ```

</details>

<details>
<summary><strong>2. Mengaktifkan Kirim Email (OTP, Kritik & Saran, Reset Password)</strong></summary>

1. Aktifkan **2-Step Verification** pada akun Gmail pengirim, lalu buat **App Password**.
2. Buka controller terkait (`RegisterController`, `KritikController`, dan `ResetPasswordController`) dan sesuaikan konfigurasi PHPMailer:
   ```php
   $mail = new PHPMailer();
   $mail->isSMTP();
   $mail->Host       = 'smtp.gmail.com';
   $mail->SMTPAuth   = true;
   $mail->Username   = 'EMAIL_ANDA@gmail.com';
   $mail->Password   = 'APP_PASSWORD_GMAIL_ANDA';
   $mail->SMTPSecure = 'tls';
   $mail->Port       = 587;

   $mail->setFrom('EMAIL_ANDA@gmail.com', 'Sispasi UMC');
   $mail->addAddress($email);
   ```

</details>

---

## Kontribusi

Kontribusi, laporan bug, dan saran pengembangan sangat diterima! Jika project ini bermanfaat untuk referensi atau tugas akhir kamu, jangan lupa beri **Star** pada repository ini.

---

## Lisensi

Copyright © 2023 [Mosyahi](https://github.com/mosyahi). Dirilis di bawah lisensi [MIT](LICENSE).
