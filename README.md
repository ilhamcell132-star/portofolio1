# Portfolio Ilham Khoerul Azmi

Website portofolio pribadi yang dibuat sebagai project **EKSIS 2026**.
Website ini memperkenalkan profil, keahlian, project, serta menyediakan
formulir kontak dan daftar pesan pengunjung.

## Fitur

-   **Navigasi halaman:** menu Tentang, Keahlian, Project, dan Kontak.
-   **Hero section:** menampilkan peran Junior Fullstack Developer dan
    tautan menuju project serta kontak.
-   **Tentang Saya:** berisi profil singkat, program studi, fokus studi,
    dan program yang diikuti.
-   **Keahlian & Perkakas:** menampilkan kemampuan frontend, cloud
    backend/database, serta workflow dan CI/CD.
-   **Project pilihan:** menampilkan portofolio pribadi, konsep sistem
    inventaris lab komputer, dan kalkulator perencanaan studi.
-   **Dark mode:** tombol untuk mengganti tema tampilan.
-   **Navigasi mobile:** tombol menu untuk perangkat dengan layar kecil.
-   **Formulir kontak:** menerima nama, alamat email, dan pesan.
-   **Penghitung karakter:** membatasi isi pesan hingga 1.000 karakter.
-   **Daftar pesan terbaru:** menampilkan pesan pengunjung; pada halaman
    dijelaskan bahwa alamat email disamarkan demi privasi.

## Teknologi

-   HTML5
-   CSS3
-   JavaScript
-   [Supabase](https://supabase.com/) --- layanan backend/database cloud
    yang digunakan oleh integrasi formulir dan daftar pesan.
-   Font Awesome 6.5.1 --- ikon.
-   Google Fonts --- keluarga font DM Sans dan Manrope (sesuai
    stylesheet yang digunakan).
-   Vercel --- disebut sebagai platform deployment project.

## Struktur Folder

Pastikan struktur file dan folder project sesuai dengan path yang
dipanggil oleh `index.html`:

``` text
portfolio/
├── index.html
└── assets/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── main.js
    └── img/
        └── fotoProfil_ilham.jpeg
```

Jika nama atau lokasi file di project berbeda, sesuaikan path pada
`index.html`.

## Menjalankan Project Secara Lokal

1.  Clone atau unduh repository.
2.  Buka folder project di Visual Studio Code.
3.  Pastikan file CSS, JavaScript, dan foto profil tersedia pada lokasi
    yang sesuai dengan struktur di atas.
4.  Jalankan `index.html` menggunakan ekstensi Live Server atau buka
    file tersebut melalui browser.

## Konfigurasi Supabase

Halaman memuat Supabase JavaScript Client versi 2 dan menyediakan
formulir kontak serta daftar pesan pengunjung.

Agar fitur yang terhubung ke Supabase dapat berjalan, pastikan
konfigurasi koneksi dan kode integrasinya tersedia di
`assets/js/main.js`, serta struktur tabel dan kebijakan akses database
sudah disiapkan di project Supabase.

**Keamanan:** jangan menyimpan `service_role key`, password database,
atau secret key di kode frontend maupun repository publik. Gunakan hanya
konfigurasi/kunci publik yang memang dirancang untuk digunakan di
browser, dan atur Row Level Security (RLS) serta kebijakan akses dengan
benar.

## Deployment

Project ini mencantumkan Vercel sebagai platform deployment. Untuk
menerbitkannya, hubungkan repository GitHub ke Vercel dan pastikan
konfigurasi build sesuai dengan struktur project. Untuk website HTML
statis tanpa proses build, direktori root project biasanya menjadi
direktori publik.

## Pengembang

**Ilham Khoerul Azmi**\
Junior Fullstack Developer\
Program Studi Sistem Informasi\
Project EKSIS 2026

## Catatan

README ini disusun berdasarkan struktur dan informasi yang terlihat pada
`index.html`. Detail skema tabel, konfigurasi Supabase, dan proses
JavaScript tidak dijelaskan di file HTML tersebut; periksa
`assets/js/main.js` dan konfigurasi database untuk memastikan detail
implementasinya.
