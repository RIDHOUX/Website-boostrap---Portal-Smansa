# 🏫 Portal SMA Negeri 1 Metro

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://html.spec.whatwg.org/)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap_5.3.8-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)

Portal web resmi interaktif **SMA Negeri 1 Metro** yang dirancang dengan desain modern, responsif, dan premium. Web portal ini berfungsi sebagai media informasi terpadu bagi siswa, guru, alumni, wali murid, dan masyarakat luas mengenai sejarah, struktur organisasi, fasilitas, ekstrakurikuler, sebaran alumni, hingga sarana interaksi kritik & saran.

---

## 🌟 Fitur Utama (Features)

Portal SMA Negeri 1 Metro dilengkapi dengan berbagai fitur interaktif dan informatif:

### 1. 🏠 Beranda (Home Page)
* **Hero Banner Premium**: Sambutan visual dinamis yang memikat pengunjung sejak awal.
* **Sambutan Kepala Sekolah**: Pesan pembuka resmi dari Kepala Sekolah (M. Kholid, M.Pd) dilengkapi foto.
* **Sebaran Alumni Interaktif (Chart.js)**: Grafik batang (bar chart) interaktif yang menampilkan statistik sebaran alumni tahun 2025 di berbagai Perguruan Tinggi Negeri/Swasta (UNILA, ITERA, UGM, UI, dll). Grafik ini dilengkapi dengan logo kampus di bawah bar dan angka jumlah persis di atas bar.
* **Berita Utama & Prestasi**: Kartu informasi (card) dinamis dengan efek hover modern yang menampilkan prestasi terkini siswa (OSN Informatika, Story Telling, LKBB).

### 2. 📝 Profil Sekolah (Profile Page)
* **Tentang & Sejarah Sekolah**: Narasi mendalam mengenai perjalanan SMA Negeri 1 Metro sejak berdiri pada tahun 1959 (dahulu bernama SPTA).
* **Visi & Misi**: Representasi visi *Disiplin, Unggul, Dilandasi Iman dan Taqwa (Digul Imtaq)* beserta poin-poin misinya.
* **Identitas Sekolah**: Informasi penting seperti NPSN (`10807561`) dan Akreditasi (`A - Unggul`).
* **Fasilitas Sekolah**: Galeri kartu responsif menampilkan fasilitas unggulan seperti Laboratorium (Multimedia, Biologi, Kimia, Komputer, Bahasa), Perpustakaan, Gedung Sekolah, Sarana Olahraga, dan Kantin.
* **Ekstrakurikuler**: Ragam kegiatan pengembangan diri (OSIS-PK, KIR, OSN/OSS, Paskibra, PMR, Cinematography, Rohis, Basket, Futsal).
* **Kontak & Peta Interaktif**: Integrasi kartu kontak (Alamat, Telepon, Email, Jam Kerja) dan Google Maps API untuk navigasi lokasi sekolah secara real-time.

### 3. 👥 Struktur Organisasi & Direktori Guru (Organization Page)
* **Bagan Organisasi Interaktif**: Visualisasi hierarki kepengurusan sekolah mulai dari Kepala Sekolah, Komite Sekolah, Kepala Tata Usaha, hingga para Wakil Kepala Sekolah (Waka) bidang Kurikulum, Kesiswaan, Sarpras, dan Humas.
* **Direktori Guru & Staf**: Daftar lengkap guru dan staf tata usaha dengan foto profil dan subjek penugasan (Guru, GTT, PTT, Laboran).
* **Fitur Real-time Search**: Kolom pencarian responsif berbasis JavaScript. Pengunjung dapat mengetik nama guru atau statusnya, dan daftar guru akan terfilter secara instan (real-time).

### ✉️ Kritik & Saran (Feedback Page)
* **Formulir Interaktif**: Formulir pengiriman kritik dan saran yang dilengkapi dengan validasi input (Nama, Email, Kategori, Pesan).
* **Notifikasi Sukses**: Pesan konfirmasi keberhasilan pengiriman yang muncul langsung di halaman setelah formulir dikirim tanpa memuat ulang halaman (*No Reload*).

### 🔐 Sistem Login Portal (Login Page)
* **Desain Glassmorphism**: Tampilan halaman masuk yang elegan dengan latar belakang gradien modern.
* **Autentikasi Sederhana**: Sistem login interaktif menggunakan JavaScript untuk validasi username dan password.
* **Manajemen Sesi**: Akses lancar dengan konfirmasi pop-up sukses dan pesan error jika kredensial salah.

---

## 🛠️ Teknologi & Pustaka (Tech Stack)

Aplikasi portal ini dibangun menggunakan teknologi web modern:

1. **HTML5**: Kerangka struktural web dengan struktur semantik SEO-friendly.
2. **CSS3 & Custom Styles**: Desain visual, tipografi elegan (Font Google Poppins), efek hover transisi halus, dan tata letak responsif.
3. **Bootstrap v5.3.8**: Kerangka kerja CSS premium untuk grid layout responsif, navigasi menu, dan komponen UI modern.
4. **JavaScript (ES6+)**: Logika interaktif halaman, manajemen event form, visualisasi chart, dan pencarian real-time.
5. **Chart.js (v4.x)**: Pustaka grafik berbasis kanvas untuk visualisasi data alumni yang interaktif dan dinamis, lengkap dengan integrasi plugin kustom gambar logo universitas.
6. **Google Maps Embed API**: Peta interaktif penunjuk lokasi fisik sekolah.

---

## 📁 Struktur Direktori (Folder Structure)

Berikut adalah struktur file dan folder pada proyek ini:

```text
portal-smansa/
│
├── bootstrap-5.3.8-dist/
│   ├── bootstrap-5.3.8-dist/
│   │   ├── assets/            # Aset gambar lokal (Foto Kepala Sekolah, dll)
│   │   ├── css/               # File CSS pustaka Bootstrap (bootstrap.min.css)
│   │   ├── js/                # File JS pustaka Bootstrap (bootstrap.bundle.min.js)
│   │   │
│   │   ├── index.html         # Halaman Beranda (Home)
│   │   ├── profil.html        # Halaman Profil & Fasilitas (Profile)
│   │   ├── struktur.html      # Halaman Struktur & Direktori Guru (Organization)
│   │   ├── kritik.html        # Halaman Form Kritik & Saran (Feedback)
│   │   ├── login.html         # Halaman Login Portal (Login)
│   │   │
│   │   ├── script.js          # File Javascript Kustom
│   │   └── style.css          # File CSS Kustom
│   │
│   └── .git/                  # Repositori Git Lokal
│
└── README.md                  # Dokumentasi Proyek (File ini)
```

---

## 🚀 Cara Instalasi & Menjalankan (Installation & Setup)

Karena proyek ini merupakan **Web Statis (Client-side)**, Anda tidak memerlukan proses kompilasi atau instalasi server backend yang rumit. 

### Langkah 1: Unduh Proyek (Download Project)
Anda dapat mengunduh kode sumber proyek ini dalam format `.zip` lalu mengekstraknya di komputer Anda, atau menggunakan perintah Git berikut di terminal/command prompt:
```bash
git clone <repository-url-jika-ada>
```

### Langkah 2: Jalankan Proyek (Run Project)
Ada beberapa cara mudah untuk menjalankan portal web ini secara lokal:

#### Opsi A: Langsung via Browser (Paling Mudah)
1. Buka folder `bootstrap-5.3.8-dist/bootstrap-5.3.8-dist/`.
2. Klik ganda pada file `index.html` untuk membukanya di browser favorit Anda (Google Chrome, Firefox, Edge, Safari).
3. Anda dapat menavigasi ke halaman lain menggunakan menu bar di bagian atas.

#### Opsi B: Menggunakan VS Code Live Server (Direkomendasikan untuk Development)
1. Buka editor **Visual Studio Code** dan buka folder proyek (`portal-smansa` atau folder `bootstrap-5.3.8-dist`).
2. Instal ekstensi **Live Server** oleh Ritwick Dey melalui menu Extensions di VS Code.
3. Setelah terinstal, klik kanan pada file `index.html` dan pilih **Open with Live Server**, atau klik tombol **Go Live** di bilah status kanan bawah VS Code.
4. Portal akan berjalan secara otomatis di server lokal dengan alamat default `http://127.0.0.1:5500/`.

#### Opsi C: Menggunakan Server Lokal Python (Alternatif Ringan)
Jika Anda memiliki Python terinstal di komputer, jalankan perintah ini di Command Prompt / Terminal di dalam folder `bootstrap-5.3.8-dist/bootstrap-5.3.8-dist/`:
```bash
python -m http.server 8000
```
Lalu buka browser Anda dan kunjungi alamat `http://localhost:8000`.

---

## 🔐 Kredensial Login Simulasi
Untuk mencoba fitur masuk pada halaman `login.html`, Anda dapat menggunakan akun berikut:
* **Username**: `admin`
* **Password**: `123`

---

## ⚖️ Lisensi (License)
Proyek ini dibuat untuk tujuan akademik/portofolio instansi pendidikan SMAN 1 Metro. Semua hak cipta konten dan logo merupakan milik masing-masing pemegang merek dan sekolah terkait.
