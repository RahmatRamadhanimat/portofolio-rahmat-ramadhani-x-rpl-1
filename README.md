# Web Portofolio — Rahmat Ramadhani

Website portofolio pribadi **Rahmat Ramadhani**, siswa kelas **X RPL 1** jurusan **Rekayasa Perangkat Lunak (RPL)** di **SMK Krian 1 Sidoarjo**. Dibangun menggunakan **HTML5 semantik**, **CSS3** (Custom Properties, Grid, Flexbox, tema ganda Dark & Light Mode), dan **Vanilla JavaScript (ES6+)** tanpa *framework* maupun *backend*, untuk menyajikan profil, daftar keahlian, koleksi proyek, riwayat pendidikan, sertifikasi terverifikasi, serta CV siap cetak secara profesional dan responsif (`360 px`–`1440 px`).

---

## Tautan Utama

| Komponen | Tautan |
| :--- | :--- |
| **Website Publik** | [https://rahmatramadhani.my.id](https://rahmatramadhani.my.id) |
| **Repositori GitHub** | [https://github.com/RahmatRamadhanimat/portofolio-rahmat-ramadhani-x-rpl-1](https://github.com/RahmatRamadhanimat/portofolio-rahmat-ramadhani-x-rpl-1) |
| **Profil LinkedIn** | [https://linkedin.com/in/rahmat-ramadhani01](https://linkedin.com/in/rahmat-ramadhani01) |
| **Profil GitHub** | [https://github.com/RahmatRamadhanimat](https://github.com/RahmatRamadhanimat) |
| **Halaman CV Web (A4 Siap Cetak)** | [cv_template.html](cv_template.html) ([Pratinjau Online](https://rahmatramadhani.my.id/cv_template.html)) |
| **Berkas CV PDF** | [assets/CV_Rahmat_Ramadhani.pdf](assets/CV_Rahmat_Ramadhani.pdf) |
| **Demo Proyek Live** | [Math Maze (`math-maze.my.id`)](https://math-maze.my.id/) · [AI Ekspresi Wajah (Vercel)](https://ai-ekspresi.vercel.app/) |

---

## Daftar Halaman & Seksi

Situs utama ([`index.html`](index.html)) menyajikan 7 seksi terstruktur yang saling terhubung melalui navigasi atas, *footer*, dan *Command Palette*, dilengkapi halaman pendamping [`cv_template.html`](cv_template.html):

| No | Halaman / Seksi | Anchor / Berkas | Ringkasan Isi |
| :---: | :--- | :--- | :--- |
| 1 | **Beranda** | `index.html#home` | Perkenalan utama, *role rotator*, fokus minat, tombol unduh CV PDF / buka CV Web, tautan GitHub, LinkedIn, Instagram, Email, serta foto profil. |
| 2 | **Tentang Saya** | `index.html#about` | Ringkasan latar belakang siswa X RPL 1 SMK Krian 1 Sidoarjo, prinsip kerja (*Problem-Solving*, *Clean Code*, *Continuous Learning*), dan statistik ringkas. |
| 3 | **Keahlian** | `index.html#skills` | Pengelompokan keahlian (*Frontend Development*, *Programming & Logic*, serta *Office Tools*) dengan indikator progres teranimasi. |
| 4 | **Proyek** | `index.html#projects` | Galeri 9 proyek dengan filter 8 kategori, pencarian *real-time*, penghitung hasil, serta modal detail & tautan demo/prototipe. |
| 5 | **Pendidikan** | `index.html#education` | Linimasa pendidikan (SMK Krian 1 Sidoarjo & SMPN 2 Krian) beserta aktivitas pembelajaran dan pengembangannya. |
| 6 | **Sertifikat & Pencapaian** | `index.html#certificates` | 8 sertifikat resmi dengan filter penerbit (`Semua`, `Sololearn`, `Dicoding Academy`), tanggal terbit lengkap, ID kredensial, tautan **Verifikasi ↗**, modal detail, dan *lightbox*. |
| 7 | **Kontak** | `index.html#contact` | Informasi kontak aman (tanpa data pribadi sensitif), tombol salin email cepat, tautan profil sosial, dan formulir pesan tervalidasi sisi klien. |
| 8 | **CV Web Siap Cetak** | [`cv_template.html`](cv_template.html) | Versi ringkas CV berformat cetak A4 (*Print / Save as PDF*) yang sinkron dengan data proyek dan sertifikat utama. |

---

## Tangkapan Layar (Screenshot)

| Desktop Dark Mode — Beranda (`1280×800`) | Desktop Light Mode — Proyek & Filter (`1280×800`) |
| :---: | :---: |
| ![Tampilan Beranda Desktop Dark Mode](assets/screenshots/desktop-hero-dark.png) | ![Tampilan Proyek Desktop Light Mode](assets/screenshots/desktop-projects-light.png) |

| Desktop Dark Mode — Sertifikat & Verifikasi (`1280×800`) | Mobile Responsif Dark Mode (`360×800`) |
| :---: | :---: |
| ![Tampilan Sertifikat Desktop Dark Mode](assets/screenshots/desktop-certificates-dark.png) | ![Tampilan Mobile Responsif 360px](assets/screenshots/mobile-hero-360px.png) |

---

## Fitur Utama

- **Tema Ganda (Dark & Light Mode)**: Pengalih tema di header dengan penyimpanan preferensi ke `localStorage` dan skrip inisialisasi di `<head>` untuk mencegah kedipan (*no-FOUC*) saat halaman dimuat.
- **Command Palette (`Ctrl + K` / `/`)**: Pencarian cepat untuk melompat ke seksi halaman, membuka detail proyek atau sertifikat, mengganti tema, menyalin email, dan membuka CV.
- **Filter & Pencarian Proyek Instan**: Penyaringan berdasarkan kategori (`Semua`, `UI/UX`, `Farm`, `Python`, `IoT`, `Web`, `AI`, `Game`), kotak pencarian kata kunci *real-time*, penghitung jumlah hasil, dan tombol reset.
- **Filter Sertifikat per Penerbit & Verifikasi Langsung**: Penyaringan berdasarkan penerbit (`Semua`, `Sololearn`, `Dicoding Academy`), menampilkan nama, penyelenggara, tanggal terbit lengkap, ID kredensial, dan tautan **Verifikasi ↗** langsung di tiap kartu maupun modal.
- **Modal Detail Interaktif + Navigasi Prev/Next & Lightbox**: Popup detail proyek dan sertifikat dengan tombol **Sebelumnya (`←`)** / **Berikutnya (`→`)**, tombol salin ID kredensial ke *clipboard*, dan pratinjau gambar layar penuh (*lightbox*).
- **Aksesibilitas Papan Ketik & Kontras WCAG**: Navigasi penuh lewat keyboard dengan indikator `:focus-visible`, landmark semantik (`header`, `nav`, `main`, `section`, `footer`), dukungan `prefers-reduced-motion`, dan rasio kontras warna $\ge 4{,}5 : 1$ pada Dark Mode maupun Light Mode.
- **Formulir Kontak Tervalidasi Multi-Opsi**: Validasi input sisi klien dengan tiga jalur pengiriman tanpa backend: aplikasi email (`mailto:`), draf **Gmail Web**, atau **Salin Draf** ke *clipboard*.
- **CV Web Siap Cetak (`cv_template.html`)**: Halaman pratinjau CV interaktif berformat A4 siap cetak ke PDF, melengkapi berkas [`assets/CV_Rahmat_Ramadhani.pdf`](assets/CV_Rahmat_Ramadhani.pdf).

---

## Teknologi yang Digunakan

- **HTML5** — Struktur semantik halaman, meta deskripsi, ikon `favicon.svg`, tag Open Graph (`og:*` & Twitter Card), dan atribut ARIA dialog/tablist.
- **CSS3** — CSS Custom Properties (`--bg-*`, `--text-*`, `--accent*`), *glassmorphism* (`backdrop-filter`), Grid & Flexbox responsif, `:focus-visible`, dan `@media (prefers-reduced-motion: reduce)`.
- **Vanilla JavaScript (ES6+)** — Pengelolaan tema, Command Palette, filter & pencarian, modal + lightbox, validasi formulir, `IntersectionObserver`, *scroll progress ring*, dan Clipboard API.
- **Google Fonts** — `Plus Jakarta Sans` dan `JetBrains Mono`.

---

## Daftar Proyek (9 Proyek)

1. **Mobile App Design** (`UI/UX`) — Prototipe aplikasi mobile "Resik" di Figma untuk lomba Web Design 17 Agustus ([Lihat Prototipe Figma](https://embed.figma.com/proto/Skd7WYRCNgcux2502m3PG9/RAHMAT-RAMADHANI-X-RPL-1?node-id=1-57&starting-point-node-id=1%3A3&embed-host=share)).
2. **Menanam Kangkung: Tugas Ketahanan Pangan Mapel PPLG** (`Farm`) — Proyek budidaya tanaman kangkung untuk mendukung ketahanan pangan.
3. **Menanam 10 Jenis TOGA: Projek Kesehatan Mandiri dan Lingkungan** (`Farm`) — Budidaya 10 jenis Tanaman Obat Keluarga (TOGA) dan pendataan manfaatnya.
4. **Extrakurikuler : AI Study Club** (`Python`) — Eksplorasi sintaksis Python, pengolahan data, dan dasar Machine Learning menggunakan Jupyter Notebook / Google Colab.
5. **Extrakurikuler : Skarisa Robotic** (`IoT`) — Pemrograman mikrokontroler Arduino dan ESP32, simulasi rangkaian di Wokwi, integrasi sensor, dan komunikasi IoT.
6. **Blogger : TJK Rahmat Ramadhani** (`Web`) — Blog edukatif berisi artikel, tutorial, dan dokumentasi praktikum Teknik Jaringan Komputer.
7. **AI Model Rock Paper Scissors : With TeachableMachine** (`AI`) — Game Batu Gunting Kertas berbasis deteksi gestur tangan *real-time* di browser menggunakan Teachable Machine dan TensorFlow.js.
8. **AI Ekspresi Wajah : Real-Time Facial Emotion Detection** (`AI`) — Aplikasi web Computer Vision untuk mendeteksi ekspresi wajah (*senang*, *sedih*, *netral*) secara *real-time* menggunakan Teachable Machine dan TensorFlow.js ([Live Demo Vercel](https://ai-ekspresi.vercel.app/)).
9. **Math Maze: Quest for the Keys** (`Game`) — Game edukasi dungeon & labirin matematika 2D Pixel Art multiplayer *real-time* hingga 45 pemain per kelas yang dibuat menggunakan Google AI Studio, React, TypeScript, Express, dan Socket.IO ([Mainkan di `math-maze.my.id`](https://math-maze.my.id/) · [Repositori GitHub](https://github.com/RahmatRamadhanimat/MATH-DUNGEON)).

---

## Sertifikasi Resmi (8 Sertifikat)

| Judul Sertifikat | Penerbit | Tanggal Terbit | ID Kredensial | Verifikasi |
| :--- | :--- | :--- | :--- | :--- |
| **Introduction to Python** | Sololearn | 08 November 2026 | `CC-RQLCTKWP` | [Verifikasi ↗](https://www.sololearn.com/certificates/CC-RQLCTKWP) |
| **Introduction to HTML** | Sololearn | 26 November 2026 | `CC-7IATYSQ3` | [Verifikasi ↗](https://www.sololearn.com/certificates/CC-7IATYSQ3) |
| **Python Intermediate** | Sololearn | 02 Desember 2026 | `CC-QW4GUP3A` | [Verifikasi ↗](https://www.sololearn.com/certificates/CC-QW4GUP3A) |
| **Belajar Dasar AI** | Dicoding Academy | 16 Agustus 2026 | `NVP7WY21RZR0` | [Verifikasi ↗](https://www.dicoding.com/certificates/NVP7WY21RZR0) |
| **Memulai Pemrograman Dengan Python** | Dicoding Academy | 31 Agustus 2026 | `07Z6QR412ZQR` | [Verifikasi ↗](https://www.dicoding.com/certificates/07Z6QR412ZQR) |
| **Introduction To Financial Literacy** | DBS Foundation × Dicoding | 16 Agustus 2026 | `ERZR79RWMZYV` | [Verifikasi ↗](https://www.dicoding.com/certificates/ERZR79RWMZYV) |
| **Belajar Strategi Pengembangan Diri** | Dicoding Academy | 04 September 2026 | `JLX1KL1KJP72` | [Verifikasi ↗](https://www.dicoding.com/certificates/JLX1KL1KJP72) |
| **Spec-Driven Development dengan Kiro** | Dicoding Academy | 18 Oktober 2026 | `KEXLM1KEYZG2` | [Verifikasi ↗](https://www.dicoding.com/certificates/KEXLM1KEYZG2) |

---

## Catatan Keputusan Desain (Ringkasan 1 Halaman)

1. **Tujuan & Profil Audiens**  
   Portofolio ini dirancang untuk **guru penguji SAS PPLG**, **pembimbing industri/PKL**, dan **rekan kolaborator** guna menilai kesiapan teknis siswa kelas X RPL 1 SMK Krian 1 Sidoarjo. Fokus konten diletakkan pada bukti proyek nyata (Web, AI, IoT, Game) dan sertifikasi daring yang dapat diverifikasi langsung dalam satu klik, sekaligus menjaga privasi dengan meniadakan nomor telepon pribadi, NIK, NISN, dan alamat rumah lengkap.

2. **Arsitektur Informasi & Alur Navigasi**  
   Halaman utama disusun dalam struktur *single-page sectioned layout* (`#home`, `#about`, `#skills`, `#projects`, `#education`, `#certificates`, `#contact`) dengan bilah navigasi *sticky* dan indikator garis progres gulir agar penilai tidak kehilangan konteks antarbagian. Untuk kebutuhan pelamaran formal, tersedia halaman [`cv_template.html`](cv_template.html) siap cetak A4 dan berkas PDF resmi yang tertaut langsung dari Hero dan Footer, ditambah fitur **Command Palette (`Ctrl + K`)** bagi pengguna *desktop* untuk melompat cepat ke bagian atau proyek tertentu.

3. **Sistem Warna, Tema Ganda & Aksesibilitas (WCAG $\ge 4{,}5 : 1$)**  
   Tema utama mengusung **Dark Mode** bernuansa teknis (`--bg-canvas: #07090f`, `--bg-surface: #0e121c`, teks utama `#f8fafc`, aksen biru `#60a5fa`) yang dipasangkan dengan **Light Mode** (`#f8fafc` / `#ffffff`, teks `#0f172a`, aksen `#2563eb`) tersimpan di `localStorage` dengan skrip anti-FOUC sebelum CSS dimuat. Pada tahap penyempurnaan aksesibilitas, warna teks sekunder/redup disesuaikan (`--text-muted: #8b9bb4` pada Dark Mode dan `#556377` pada Light Mode), sedangkan tombol dan tab aktif berlatar solid menggunakan `--accent-solid: #2563eb` sehingga seluruh teks penting melampaui rasio kontras minimum **4,5 : 1**. Seluruh elemen interaktif termasuk kartu `[tabindex="0"]` juga diberi cincin fokus `:focus-visible`, dan animasi menghormati `@media (prefers-reduced-motion: reduce)`.

4. **Tipografi & Hierarki Visual**  
   Font sans-serif geometris **`Plus Jakarta Sans`** dipilih untuk judul (`font-weight: 700–800`) dan paragraf agar bersih serta modern, dipadukan dengan **`JetBrains Mono`** untuk meta-informasi teknis, status *role rotator*, ID kredensial sertifikat, dan petunjuk pintasan papan ketik. Kombinasi ini membedakan informasi naratif dari label teknis secara konsisten di kartu proyek, sertifikat, hingga template CV.

5. **Responsivitas & Perbaikan Tata Letak Lintas Layar (`360 px`–`1440 px`)**  
   Tata letak memakai **CSS Grid** (`auto-fill` / `minmax`) pada galeri proyek dan sertifikat serta **Flexbox** pada bilah navigasi, Hero, dan baris kontak. Hasil uji perangkat menunjukkan beberapa penyesuaian penting: menambah jarak atas `.hero-sec` agar badge status tidak terpotong di bawah *header* pada layar ponsel `360 px`–`390 px`, memberi jarak aman pada `.footer-bottom` terhadap tombol `#back-to-top`, serta mengubah `.channel-body` menjadi `flex: 1 1 245px` dengan `clamp()` pada ukuran huruf alamat email agar `ramadhanirahmat47@gmail.com` tidak terpotong di tengah domain pada lebar `1024 px` maupun `360 px`.

6. **Arsitektur Sisi Klien Tanpa Backend**  
   Seluruh interaksi—filter kategori proyek & sertifikat, pencarian *real-time*, modal detail dengan navigasi `←`/`→`, *lightbox* gambar, salin ID/email, serta validasi formulir kontak dengan opsi `mailto:`, Gmail Web, dan salin draf—berjalan 100% di sisi klien menggunakan HTML/CSS/JS statis agar mudah dipelihara, cepat dimuat, dan aman di-*deploy* pada layanan hosting statis modern.

---

## Daftar Sumber & Lisensi Aset

Sesuai ketentuan pengumpulan proyek (A1 & A7), seluruh aset gambar, logo, ikon, dan font yang digunakan dicatat sumber serta status lisensinya pada tabel berikut:

| Kategori | Nama / Berkas Aset | Sumber / Pembuat | Lisensi / Keterangan Penggunaan |
| :--- | :--- | :--- | :--- |
| **Foto Pribadi** | `assets/profile.jpg` | Dokumentasi pribadi Rahmat Ramadhani | Hak cipta pemilik portofolio; digunakan pada Hero (`og:image`) dan halaman CV. |
| **Foto Karya Siswa** | `assets/projects/project-2.jpg`, `assets/projects/project-3.jpg` | Dokumentasi pribadi Rahmat Ramadhani | Foto asli proyek budidaya Kangkung dan 10 jenis TOGA mapel PPLG; hak cipta siswa. |
| **Tangkapan Layar Desain & Aplikasi** | `assets/projects/project-1.jpg`, `project-7.jpg`, `project-8.png`, `project-9.jpg`, `assets/screenshots/*.png` | Karya & tangkapan layar aplikasi/Figma oleh Rahmat Ramadhani | Tampilan desain/UI aplikasi merupakan karya siswa. Lencana/logo pihak ketiga di dalam thumbnail (HTML5, CSS3, JS, TensorFlow.js, Teachable Machine, Google AI Studio, React, TypeScript, Socket.IO, GitHub) digunakan secara referensial untuk menjelaskan *tech stack* proyek. |
| **Logo Proyek: Google Colab** | `assets/projects/project-4.jpg` | Google Colaboratory (`colab.research.google.com`) — © Google LLC | Penggunaan merek/logo nominatif & referensial non-komersial sebagai penanda platform Notebook Python pada proyek *AI Study Club*. |
| **Logo Proyek: Wokwi** | `assets/projects/project-5.jpg` | Wokwi Simulator (`wokwi.com`) — © Wokwi | Penggunaan merek/logo referensial & edukatif non-komersial sebagai penanda simulator IoT Arduino/ESP32 pada proyek *Skarisa Robotic*. |
| **Logo Proyek: Blogger** | `assets/projects/project-6.jpg` | Blogger (`blogger.com`) — © Google LLC | Penggunaan merek/logo referensial non-komersial sebagai penanda platform blog edukatif *TJK Rahmat Ramadhani*. |
| **Bukti Sertifikat Resmi** | `assets/certificates/cert-1.jfif` s/d `cert-5.png`, `cert-9.png`, `cert-10.jpg`, `cert-11.jpg` | Dicoding Academy & Sololearn (diterbitkan atas nama Rahmat Ramadhani) | Dokumen kredensial kelulusan resmi masing-masing penyelenggara; disertai tautan verifikasi daring. |
| **Ikon Antarmuka (UI SVG)** | Ikon panah, pencarian, tema (matahari/bulan), amplop, unduh, tutup, dan zoom inline `<svg>` pada [`index.html`](index.html) & [`script.js`](script.js) | Set ikon garis 24×24 bergaya **Feather Icons** (inline SVG) | **MIT License** — bebas digunakan, dimodifikasi, dan didistribusikan untuk proyek statis. |
| **Ikon Media Sosial & Favicon** | Ikon SVG GitHub, LinkedIn, Instagram di [`index.html`](index.html); Favicon [`assets/favicon.svg`](assets/favicon.svg); Emoji Unicode (`🎓`, `📍`, `⏱️`) | Ikon merek sosial referensial platform terkait; Favicon buatan sendiri (`assets/favicon.svg`); Emoji bawaan sistem operasi | Ikon merek sosial dipakai sebagai tautan profil resmi pemilik; `assets/favicon.svg` adalah karya asli repositori ini; emoji dirender oleh font sistem perangkat. |
| **Font (Tipografi)** | **Plus Jakarta Sans** & **JetBrains Mono** | Google Fonts (`fonts.googleapis.com` — Tokotype / JetBrains) | **SIL Open Font License 1.1 (OFL-1.1)** — bebas digunakan secara terbuka di situs web dan CV cetak. |

---

## Struktur Direktori

```text
.
├── index.html                              # Halaman utama portofolio (7 seksi semantik + modal + Command Palette)
├── style.css                               # Stylesheet utama (Dark & Light theme, responsif, aksesibilitas WCAG)
├── script.js                               # Logika interaktif, Command Palette, filter, modal, lightbox, & validasi form
├── cv_template.html                        # Halaman CV Web interaktif siap cetak (A4)
├── README.md                               # Dokumentasi proyek (sesuai Format A2 & A4)
└── assets/
    ├── CV_Rahmat_Ramadhani.pdf             # Berkas CV PDF resmi
    ├── favicon.svg                         # Ikon situs (Favicon SVG)
    ├── profile.jpg                         # Foto profil utama
    ├── certificates/                       # Bukti sertifikat (cert-1.jfif s/d cert-5.png, cert-9.png, cert-10.jpg, cert-11.jpg)
    ├── projects/                           # Gambar & logo proyek (project-1.jpg s/d project-7.jpg, project-8.png, project-9.jpg)
    └── screenshots/                        # Tangkapan layar pengujian tampilan desktop & mobile (PNG)
```

---

## Cara Menjalankan Secara Lokal

Proyek ini adalah situs web statis (*static site*) tanpa proses *build* atau database tambahan:

1. **Membuka Langsung**: Buka `index.html` di peramban web (*browser*).
2. **Menggunakan Live Server (VS Code)**: Klik kanan `index.html` lalu pilih **Open with Live Server**.
3. **Menggunakan Server HTTP Lokal**:
   ```bash
   python -m http.server 8000
   ```
   Lalu akses `http://localhost:8000` di peramban web.

---

## Kontak

- **Nama**: Rahmat Ramadhani
- **Kelas / Jurusan**: X RPL 1 — Rekayasa Perangkat Lunak (RPL)
- **Sekolah**: SMK Krian 1 Sidoarjo
- **Lokasi**: Sidoarjo, Jawa Timur, Indonesia
- **Website Publik**: [https://rahmatramadhani.my.id](https://rahmatramadhani.my.id)
- **Email**: `ramadhanirahmat47@gmail.com`
- **LinkedIn**: [linkedin.com/in/rahmat-ramadhani01](https://linkedin.com/in/rahmat-ramadhani01)
- **GitHub**: [github.com/RahmatRamadhanimat](https://github.com/RahmatRamadhanimat)
- **Instagram**: [instagram.com/matrahmat_t](https://instagram.com/matrahmat_t/)
