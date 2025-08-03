# Panduan Pengguna TalentVision

Selamat datang di TalentVision, aplikasi perekrutan cerdas yang didukung oleh AI untuk membantu Anda menganalisis, melacak, dan merekomendasikan kandidat terbaik.

## Daftar Isi
1. [Prasyarat](#prasyarat)
2. [Instalasi](#instalasi)
3. [Menjalankan Aplikasi](#menjalankan-aplikasi)
4. [Struktur Proyek](#struktur-proyek)
5. [Fitur Utama](#fitur-utama)
   - [Dashboard](#dashboard)
   - [Analyze Candidate](#analyze-candidate)
   - [Candidate Management](#candidate-management)
   - [Settings](#settings)
6. [Penggunaan API](#penggunaan-api)
7. [Deployment dengan Docker](#deployment-dengan-docker)

---

### Prasyarat

Pastikan Anda telah menginstal perangkat lunak berikut di sistem Anda:
- **Node.js**: Versi 18.x atau yang lebih baru.
- **npm**: Biasanya terinstal bersama Node.js.
- **Docker**: (Opsional) Jika Anda ingin menjalankan aplikasi menggunakan container.

---

### Instalasi

1.  **Clone Repositori (jika berlaku)**
    Jika Anda memiliki repositori git, clone terlebih dahulu.

2.  **Instal Dependensi**
    Buka terminal di direktori root proyek dan jalankan perintah berikut untuk menginstal semua paket yang diperlukan:
    ```bash
    npm install
    ```

---

### Menjalankan Aplikasi

Setelah instalasi selesai, Anda dapat menjalankan server pengembangan lokal dengan perintah:
```bash
npm run dev
```
Aplikasi akan berjalan dan dapat diakses di `http://localhost:9002`.

---

### Struktur Proyek

Berikut adalah gambaran singkat tentang file dan direktori penting:
- **/src/app/**: Berisi semua halaman utama dan rute API aplikasi.
- **/src/components/**: Berisi semua komponen React yang dapat digunakan kembali.
- **/src/ai/**: Berisi logika AI (Genkit flows) untuk analisis kandidat.
- **/src/data/**: Berisi file JSON yang berfungsi sebagai database sederhana (`candidates.json`, `holidays.json`).
- **/public/**: Berisi aset statis seperti gambar.
- **Dockerfile**: File konfigurasi untuk membuat image Docker.
- **guide.md**: File panduan yang sedang Anda baca.

---

### Fitur Utama

#### Dashboard
- **Lokasi**: `/`
- **Deskripsi**: Halaman utama yang memberikan gambaran umum metrik penting seperti jumlah total kandidat, lowongan aktif, dan wawancara hari ini. Anda juga dapat melihat daftar kandidat terbaru dan grafik alur kandidat.

#### Analyze Candidate
- **Lokasi**: `/analyze`
- **Deskripsi**: Fitur inti dari aplikasi ini. Di sini Anda dapat:
    1.  Memasukkan nama, email, dan jabatan kandidat.
    2.  Menuliskan persyaratan pekerjaan.
    3.  Mengunggah CV kandidat (format .pdf atau .docx).
- **Proses**: Setelah Anda mengirimkan formulir, AI akan menganalisis CV berdasarkan persyaratan pekerjaan, memberikan peringkat (1-10), alasan, ringkasan, dan daftar keahlian yang relevan. Kandidat juga akan secara otomatis disimpan ke dalam database.

#### Candidate Management
- **Lokasi**: `/candidates`
- **Deskripsi**: Menampilkan daftar semua kandidat yang ada di database. Anda dapat melihat informasi dasar seperti nama, jabatan, tanggal melamar, dan status. Klik pada salah satu kandidat untuk melihat profil lengkap mereka.

#### Candidate Profile
- **Lokasi**: `/candidates/[id]`
- **Deskripsi**: Menampilkan detail lengkap seorang kandidat, termasuk:
    - Informasi kontak dan detail lamaran.
    - **AI Recommendation**: Peringkat, alasan, dan analisis mendalam dari AI.
    - **Interview Scheduler**: Tombol untuk menjadwalkan wawancara.

#### Settings
- **Lokasi**: `/settings`
- **Deskripsi**: Halaman ini memungkinkan Anda untuk mengkonfigurasi hari libur perusahaan.
- **Cara Penggunaan**: Klik pada tanggal di kalender untuk menandainya sebagai hari libur. Tanggal yang ditandai sebagai hari libur tidak akan dapat dipilih saat menjadwalkan wawancara.

---

### Penggunaan API

Aplikasi ini menggunakan beberapa API route internal:
- `GET /api/candidates`: Mengambil semua data kandidat dari `candidates.json`.
- `POST /api/candidates`: Menambahkan kandidat baru ke `candidates.json`.
- `GET /api/holidays`: Mengambil semua data hari libur dari `holidays.json`.
- `POST /api/holidays`: Memperbarui daftar hari libur di `holidays.json`.

---

### Deployment dengan Docker

Aplikasi ini dilengkapi dengan `Dockerfile` untuk memudahkan proses deployment.

1.  **Build Docker Image**
    Pastikan Docker sedang berjalan, lalu jalankan perintah berikut dari direktori root proyek:
    ```bash
    docker build -t talentvision .
    ```

2.  **Run Docker Container**
    Setelah image berhasil dibuat, jalankan container dengan perintah:
    ```bash
    docker run -p 9002:9002 talentvision
    ```
    Aplikasi sekarang akan berjalan di dalam container Docker dan dapat diakses di `http://localhost:9002`.
