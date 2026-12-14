# Dashboard Persebaran Bank Sampah Kota Banjarmasin (WebGIS)

Aplikasi **WebGIS interaktif** untuk memetakan ketersediaan, persebaran lokasi, serta perbandingan jumlah unit bank sampah di lima kecamatan **Kota Banjarmasin, Kalimantan Selatan** berdasarkan data aktif tahun 2025.

Proyek ini disusun untuk memenuhi tugas **Ujian Akhir Semester (UAS) Mata Kuliah Geoinformatika**, Program Studi Teknologi Informasi, Fakultas Teknik, Universitas Lambung Mangkurat (2026).

## Anggota Kelompok 8

| Nama | NIM |
| :--- | :--- |
| Nabilah Nur Azizah | 2510817120015 |
| Siti Nafisah | 2510817120009 |

---

## Fitur Utama WebGIS

- **Halaman Pembuka & Navigasi Terpadu:** Memuat identitas sistem, deskripsi singkat cakupan data tahun 2025, tombol pintasan **Lihat Peta**, serta menu **Filter Statistik** per kecamatan.
- **Kartu Ringkasan Statistik (KPI Card):** Menampilkan ringkasan kuantitatif secara dinamis (**112 Unit** bank sampah, **2.606 Orang** nasabah terdaftar, dan rata-rata **23 Orang** nasabah per unit) yang menyesuaikan kecamatan yang dipilih.
- **Tampilan Peta Ganda Interaktif (*Dual Webmap*):** Menyajikan **Peta Persebaran Lokasi Bank Sampah** dan **Peta Jumlah Bank Sampah per Kecamatan** secara berdampingan di atas peta dasar *ESRI Standard*, lengkap dengan legenda dan tombol **Layar Penuh**.
- **Mode Layar Penuh & Panel Informasi:**
  - *Peta Persebaran Bank Sampah:* Dilengkapi **Control Layer**, **Legenda**, serta panel samping **Informasi Bank Sampah** (nama, jumlah nasabah, *contact person*, jadwal operasional, alamat, dan foto lokasi).
  - *Peta Jumlah Bank Sampah per Kecamatan:* Visualisasi tematik (*choropleth*) gradasi warna biru beserta panel samping **Informasi Wilayah** (nama kecamatan, jumlah unit, dan kategori sebaran).
- **Cari Lokasi Terdekat & Rute Google Maps:** Mendeteksi **5 bank sampah terdekat** dari posisi pengguna (**Lokasi Saya**) maupun titik pilihan pada peta (**Pilih Titik**) beserta estimasi jarak jalur jalan dan tombol **Buka Rute di Google Maps**.
- **Visualisasi Grafik & Tabel Direktori:** Menampilkan grafik batang horizontal **Top 5 Bank Sampah**, grafik donat **Proporsi Bank Sampah per Kecamatan (%)**, serta **Tabel Direktori Lengkap Bank Sampah Kota Banjarmasin** dengan fitur pencarian kata kunci, pengurutan kolom, dan navigasi halaman.

---

## Repositori Terkait

- **Live WebGIS (GitHub Pages):** https://nabnna.github.io/WebGIS/
- **Repositori Source Code & Hosting WebGIS:** https://github.com/nabnna/UAS_Geoinformatika_Kelompok8

---

## Struktur Repositori

- `index.html` — Halaman utama **Dashboard Persebaran Bank Sampah Kota Banjarmasin** yang memuat halaman pembuka, kartu statistik, tampilan peta ganda, grafik statistik, dan tabel direktori lengkap.
- `Map Persebaran Bank Sampah/` — Berkas peta interaktif hasil ekspor `qgis2web` (HTML, CSS, JavaScript/GeoJSON berbasis Leaflet) untuk mode layar penuh sebaran 112 titik lokasi bank sampah beserta fitur pencarian lokasi terdekat.
- `Map Jumlah Bank Sampah per Kecamatan/` — Berkas peta tematik hasil ekspor `qgis2web` untuk mode layar penuh perbandingan jumlah unit bank sampah di lima kecamatan.

---

## Teknologi yang Digunakan

- **Frontend & Visualisasi Web:** HTML5, CSS3, JavaScript
- **Peta Interaktif:** Leaflet.js & Plugin `qgis2web` (hasil pengolahan dari QGIS)
- **Peta Dasar & Navigasi Rute:** *Basemap* ESRI Standard & Integrasi Tautan Google Maps
- **Web Hosting:** GitHub Pages

---

## Cara Menjalankan Proyek

### 1. Akses Langsung secara Online
Buka aplikasi secara langsung melalui peramban web tanpa perlu instalasi:
- https://nabnna.github.io/WebGIS/

### 2. Menjalankan secara Lokal
1. *Clone* repositori ini ke komputer Anda:
   ```bash
   git clone [https://github.com/nabnna/WebGIS.git](https://github.com/nabnna/WebGIS.git)
   cd WebGIS
