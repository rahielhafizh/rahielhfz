# 01 — Evaluasi Project

Tanggal evaluasi: 28 November 2026
Cakupan: seluruh file di repository pada kondisi saat ini.

Label prioritas yang dipakai:

- **[Wajib]**: salah, menyesatkan, merusak kredibilitas, atau melanggar standar dasar. Harus diperbaiki sebelum situs dibagikan.
- **[Direkomendasikan]**: berdampak nyata pada kualitas atau kemudahan pemeliharaan.
- **[Opsional]**: nilai tambah, bisa ditunda.

---

## 1. Gambaran umum

| Aspek | Kondisi saat ini |
|---|---|
| Stack | HTML, CSS, JavaScript murni. Tanpa build, framework, backend, atau package manager. |
| Ukuran kode | `index.html` 372 baris, `style.css` 245 baris, `main.js` 79 baris. |
| Halaman | Satu halaman (`index.html`) + `404.html`. |
| Data | Semua konten ditulis langsung (*hardcoded*) di `index.html`. |
| Aset | Satu gambar `landscape.png` (1400×938, ±1,8 MB) dipakai untuk foto profil, 7 thumbnail, dan `og:image`. Plus `favicon.png` dan `apple-touch-icon.png`. |
| Hosting | Direncanakan GitHub Pages (deploy dari branch). |
| Version control | **Folder belum berupa repository Git.** |
| Layout | Split layout gelap: sidebar *sticky* di kiri (≥1024px), konten di kanan. Terinspirasi dari brittanychiang.com, kredit dicantumkan di footer. |

### Yang sudah baik (dipertahankan)

- Struktur HTML semantik: `header`, `main`, `nav`, `section`, `footer`, `ol`/`ul` untuk daftar kartu, tabel dengan `scope="col"`.
- Skip link (`index.html:52`), `aria-current` pada nav aktif (`main.js:32`), fokus dipindahkan ke section setelah klik anchor (`main.js:71-72`).
- Dukungan `prefers-reduced-motion` di CSS (`style.css:22-25`) dan JS (`main.js:60`).
- Spotlight hanya aktif untuk perangkat ber-mouse (`main.js:7`) dan di-*throttle* dengan `requestAnimationFrame`.
- Design tokens terpusat di `:root` (`style.css:5-18`).
- Path aset relatif, situs bisa dibuka langsung dari file.
- Tanpa dependency JS pihak ketiga, sehingga permukaan serangan dan beban pemeliharaan kecil.
- README dan panduan deployment sudah rinci.

Karakter utama yang perlu dipertahankan: **tema gelap, split layout dengan sidebar sticky, navigasi berindikator garis, kesederhanaan, dan kecepatan.**

---

## 2. Konten dan representasi profesional

Ini area dengan dampak terbesar. Situs saat ini menggambarkan identitas profesional yang sudah tidak berlaku.

### 2.1 Positioning yang sudah tidak relevan — [Wajib]

Fokus "multifinance dan leasing" tersebar di banyak tempat, sehingga mengganti satu paragraf saja tidak cukup:

| Lokasi | Isi bermasalah |
|---|---|
| `index.html:9` `<title>` | "IT Specialist & Software Engineer" (perlu dicek apakah masih sesuai target peran) |
| `index.html:10` meta description | "focused on the multifinance and leasing sectors… Collections and Sales & Marketing" |
| `index.html:12` meta keywords | "Multifinance, Leasing" |
| `index.html:21`, `:27` OG/Twitter description | "for the multifinance and leasing sectors" |
| `index.html:44` JSON-LD `jobTitle` | jabatan lama |
| `index.html:64-65` role dan tagline | "automation for multifinance and leasing operations" |
| `index.html:100-102` About paragraf 1–3 | seluruh narasi berpusat pada domain leasing dan pekerjaan di Suzuki Finance |
| `index.html:261-262` Skill group "Finance & Business Domain" | menjadi identitas utama, padahal sekarang pengalaman masa lalu |
| `index.html:354` Contact | "IT solutions for the finance sector" |

Arah perbaikan: pengalaman di sektor pembiayaan tetap dicantumkan sebagai **riwayat**, bukan identitas. Headline, Summary, dan SEO harus diturunkan dari **target peran dan kondisi karier saat ini**, yang datanya belum ada di project (lihat `03-kebutuhan-konten.md`).

### 2.2 Pengalaman kerja — [Wajib]

- `index.html:113` — PT Suzuki Finance Indonesia tertulis **"Dec 2024 — Present"**. Ini keliru karena pemilik sudah tidak bekerja di sana. Tanggal selesai belum diketahui.
- `index.html:115` — jabatan tertulis **"IT Asset Management"**, sementara headline di sidebar adalah "IT Specialist & Software Engineer". Pembaca tidak tahu mana jabatan resmi. Perlu jabatan resmi sesuai dokumen kerja.
- Tidak ada informasi status karier saat ini (bekerja di tempat lain, freelance, mencari pekerjaan, studi). Untuk perekrut ini informasi pertama yang dicari.
- Bullet pengalaman (`index.html:118-123`, `:137-140`) memuat klaim kuantitatif seperti "1,300+ field agents" dan "200+ partners". Karena konten disebut masih dummy, setiap angka harus diverifikasi dan dipastikan **boleh dipublikasikan**.
- Pengalaman di PT Indonesia Satu Tujuh (Jan–Mar 2024, 3 bulan) perlu dikonfirmasi jenisnya (magang, kontrak, penuh waktu). Durasi singkat tanpa label bisa menimbulkan pertanyaan.

### 2.3 Project — [Wajib]

| Masalah | Lokasi | Dampak |
|---|---|---|
| Semua 7 project unggulan adalah sistem internal perusahaan (5 dari Suzuki Finance, 2 dari Indonesia Satu Tujuh). | `index.html:154-230` | Pembaca tidak bisa melihat, mencoba, atau memverifikasi apa pun. |
| Tidak ada satu pun tautan (aplikasi, demo, repository, store, studi kasus). | seluruh section Projects | Kartu tampak interaktif saat di-hover (`style.css:186-196`) tetapi tidak bisa diklik. |
| Deskripsi project adalah salinan bullet pengalaman. | bandingkan `:118-122` dengan `:159-203`, dan `:137-140` dengan `:214-225` | Redundan; menambah panjang halaman tanpa informasi baru. |
| Project yang kemungkinan punya artefak publik (BantuLokal, SimpleBiz, Pak Adin's Grocery Store, ProductivityPilot) hanya muncul sebagai baris tabel tanpa deskripsi dan tautan. | `index.html:247-250` | Justru project inilah yang paling mudah dibuktikan dengan repository atau demo. |
| Semua thumbnail memakai foto stok masjid yang tidak terkait. | `index.html:163-229` | Merusak kredibilitas; terlihat seperti template. |
| Status project tidak dijelaskan (produksi, purwarupa, diarsipkan) dan peran pribadi tidak dibedakan dari pekerjaan tim. | semua kartu | Kata "Architected" untuk banyak sistem sekaligus perlu dibuktikan perannya. |
| Nama sistem internal, nama integrasi (Rapindo), jumlah agen, dan jumlah mitra dealer dipublikasikan. | `:119-121`, `:170`, `:192` | **Risiko kerahasiaan.** Perlu dipastikan tidak melanggar NDA atau kebijakan perusahaan lama. |
| Tabel "All Projects" tidak memiliki kolom teknologi atau tautan. | `index.html:235-252` | Kurang berguna dibanding pola arsip yang umum. |

### 2.4 Skills — [Direkomendasikan]

- Jumlah tag sangat banyak: 10 bahasa pemrograman (`:266`, termasuk Haskell, C, VB.NET, Visual Basic), 12 tag Mobile & Web (`:270`), 16 tag Cloud/DevOps (`:278`), 21 soft skill (`:286`).
- Banyak tag generik yang tidak membedakan kandidat: "Software Development", "Web Development", "Microsoft Office", "Artificial Intelligence", "Cloud Applications".
- Tidak ada indikasi tingkat penguasaan atau bukti. Daftar panjang tanpa bukti cenderung menurunkan kepercayaan.
- "Martial Arts Black Belt" dimasukkan sebagai soft skill (`:286`), padahal itu prestasi.
- Grup "Finance & Business Domain" ditempatkan paling atas (lihat 2.1).

### 2.5 Education — [Direkomendasikan]

- Section Education mencampur tiga jenis entri: gelar S1 (`:295-302`), program MSIB Dicoding dan Bangkit (`:303-333`), dan jabatan organisasi karate (`:334-346`).
- Bullet MSIB ditulis seperti pencapaian kerja profesional ("Decomposed monolithic structures into modular microservices", "secured institutional funding"). Dalam konteks program pelatihan, cakupannya perlu dikonfirmasi dan ditulis apa adanya (misalnya "Capstone project: …").
- Sertifikat program (Dicoding, Bangkit) tidak ditautkan, padahal bisa menjadi bukti yang mudah diverifikasi.

### 2.6 Duplikasi lain — [Direkomendasikan]

Informasi karate muncul tiga kali: About (`:103`), Education (`:334-346`), dan Skills (`:286`).

### 2.7 Kelengkapan profil — [Wajib untuk GitHub, Direkomendasikan untuk sisanya]

- **Tidak ada tautan GitHub** di sidebar, Contact, maupun JSON-LD (`:47`), padahal situs ini untuk software engineer dan akan di-hosting di GitHub Pages.
- Tidak ada CV yang bisa diunduh (README sudah menyiapkan caranya, `README.md:85-91`).
- Tidak ada informasi ketersediaan (open to work, remote/onsite, lokasi preferensi).
- Bahasa situs hanya Inggris. Perlu diputuskan apakah audiens utama perekrut lokal, internasional, atau keduanya.

---

## 3. Foto dan visual — [Wajib]

| Temuan | Lokasi |
|---|---|
| Foto profil adalah foto stok masjid, bukan foto pemilik. Teks alt menyebut "Profile photo of Rahiel Hafizh", sehingga juga menyesatkan bagi pengguna screen reader. | `index.html:62` |
| Lisensi `landscape.png` tidak diketahui. Foto stok tanpa lisensi berisiko secara hak cipta. | `assets/images/landscape.png` |
| `og:image` memakai foto yang sama dengan rasio 1400×938, bukan 1200×630. Pratinjau di LinkedIn/WhatsApp akan terpotong dan tidak menampilkan identitas. | `index.html:24`, `:28` |
| Favicon dan apple-touch-icon adalah crop dari foto yang sama, bukan logo atau monogram. | `assets/images/favicon.png`, `apple-touch-icon.png` |
| File 1,8 MB dimuat untuk avatar berukuran 96×96 px. | `index.html:62` |

---

## 4. UI/UX dan identitas visual

| # | Temuan | Lokasi | Label |
|---|---|---|---|
| U1 | Kartu menyala saat di-hover dan kartu lain meredup, tetapi kartu tidak bisa diklik. Affordance palsu. | `style.css:186-196` | Wajib (perbaiki bersamaan dengan penambahan tautan) |
| U2 | Tidak ada navigasi sama sekali di layar < 1024px. Nav disembunyikan (`display: none`) dan tidak ada pengganti. Pengguna HP harus scroll panjang tanpa cara melompat ke section. | `style.css:88-89` | Wajib |
| U3 | Sidebar tidak punya CTA utama (CV, GitHub, status ketersediaan). Satu-satunya CTA ada di paling bawah (Contact). | `index.html:59-91` | Direkomendasikan |
| U4 | Identitas visual hampir identik dengan situs rujukan: palet slate + cyan, tipografi Inter, pola kartu dan nav yang sama. Kredit sudah ada, tetapi situs belum memiliki ciri sendiri. | `style.css:5-18` | Direkomendasikan |
| U5 | Tidak ada halaman detail/studi kasus. Satu paragraf per project tidak cukup untuk menjelaskan masalah, peran, keputusan teknis, dan hasil. | — | Direkomendasikan |
| U6 | Halaman sangat panjang di mobile karena dinding tag Skills (±75 tag) dan bullet Education. | `index.html:257-348` | Direkomendasikan |
| U7 | Hanya tema gelap. | `style.css:5-18` | Opsional |
| U8 | Animasi terbatas pada spotlight dan hover. Tidak ada transisi masuk konten. Ini sudah proporsional; penambahan harus tetap halus. | `main.js`, `style.css` | Opsional |
| U9 | Halaman 404 tidak menautkan kembali ke section penting atau kontak; cukup, tapi bisa diselaraskan dengan identitas baru. | `404.html:33-38` | Opsional |

---

## 5. Aksesibilitas

| # | Temuan | Lokasi | Label |
|---|---|---|---|
| A1 | **Kontras `--text-muted` (#64748b) di atas `--bg` (#0f172a) ≈ 3,75:1**, di bawah syarat WCAG AA 4,5:1 untuk teks normal. Dipakai pada tanggal kartu (12px), subjudul kartu (14px), label nav (12px), footer (14px), dan kolom tahun tabel. | `style.css:10`, dipakai di `:96-97`, `:151-153`, `:160`, `:217`, `:240` | Wajib |
| A2 | Alt foto profil tidak sesuai isi gambar (lihat bagian 3). | `index.html:62` | Wajib |
| A3 | Jabatan memakai `<h2 class="role">`, padahal bukan judul section. Struktur heading menjadi: h1 nama → h2 jabatan → h2 About/Experience/… sehingga outline untuk screen reader rancu. | `index.html:64` | Direkomendasikan |
| A4 | Setiap `section` memakai `aria-label` yang berbeda teks dari heading-nya ("About me" vs "About"). Lebih tepat `aria-labelledby` yang menunjuk ke `h2`. | `index.html:97`, `:108`, dst. | Direkomendasikan |
| A5 | Saat satu kartu di-hover, kartu lain diberi `opacity: 0.5`, sehingga kontras teksnya turun lebih jauh. | `style.css:187` | Direkomendasikan |
| A6 | Tautan LinkedIn di Contact membuka tab baru tanpa pemberitahuan untuk screen reader (berbeda dengan ikon sidebar yang sudah memakai `aria-label`). | `index.html:358` | Direkomendasikan |
| A7 | Perlu verifikasi manual: urutan fokus keyboard, zoom 200%, dan screen reader (NVDA/VoiceOver). Belum dilakukan. | — | Direkomendasikan |

---

## 6. Performa

| # | Temuan | Lokasi | Label |
|---|---|---|---|
| P1 | Gambar 1,8 MB PNG dimuat di atas layar untuk avatar 96px. Ini hampir pasti menjadi elemen LCP terberat di mobile. | `index.html:62` | Wajib |
| P2 | Tidak ada format modern (WebP/AVIF) atau `srcset`/`sizes`. | semua `<img>` | Direkomendasikan |
| P3 | Google Fonts dimuat sebagai CSS eksternal yang memblokir render, dan menambah dua koneksi pihak ketiga. `display=swap` sudah dipakai. | `index.html:34-36` | Direkomendasikan (self-host) |
| P4 | Bobot font di `404.html` (400;500;700) berbeda dengan `index.html` (400;500;600;700), padahal CSS memakai 600 (`style.css:153`, `:209`, `:213`, `:224`). Di 404 tidak berdampak besar, tetapi menandakan konfigurasi tidak terpusat. | `404.html:21` | Opsional |
| P5 | CSS dan JS kecil dan tidak perlu diminifikasi pada skala ini. | — | Tidak perlu tindakan |

---

## 7. SEO dan metadata

| # | Temuan | Lokasi | Label |
|---|---|---|---|
| S1 | `canonical`, `og:url`, `og:image`, `twitter:image` masih memakai placeholder `USERNAME`. Canonical yang menunjuk ke domain tidak valid bisa membuat halaman tidak terindeks dengan benar. | `index.html:15`, `:22`, `:24`, `:28` | Wajib |
| S2 | Title, description, OG, dan JSON-LD memuat positioning lama (lihat 2.1). | `index.html:9-28`, `:39-49` | Wajib |
| S3 | Tidak ada `sitemap.xml`, dan `robots.txt` tidak mencantumkan sitemap. | `robots.txt` | Direkomendasikan |
| S4 | JSON-LD `Person` minim: tidak ada `url`, `image`, `email`/`contactPoint`, `knowsAbout`, dan `sameAs` hanya LinkedIn. | `index.html:39-49` | Direkomendasikan |
| S5 | `meta keywords` diabaikan mesin pencari utama. Tidak berbahaya, tapi menambah tempat yang harus diperbarui. | `index.html:12` | Opsional (hapus) |
| S6 | Situs satu halaman membatasi jumlah halaman yang bisa diindeks. Halaman studi kasus akan menambah konten yang dapat ditemukan. | — | Direkomendasikan (lewat Fase 3) |
| S7 | Tidak ada `og:locale`, `og:image:alt`, dan dimensi `og:image:width/height`. | `index.html:17-28` | Opsional |

---

## 8. Keamanan dan privasi

Situs statis tanpa form, backend, atau skrip pihak ketiga, sehingga risiko teknisnya rendah. Risiko terbesar justru dari konten.

| # | Temuan | Label |
|---|---|---|
| K1 | **Kerahasiaan informasi perusahaan lama**: nama sistem internal, integrasi pihak ketiga, jumlah agen lapangan, jumlah mitra dealer. Pastikan diizinkan dipublikasikan, atau samarkan (misalnya "ribuan agen lapangan" atau tanpa angka). Screenshot aplikasi internal tidak boleh dipakai tanpa izin dan tanpa menyamarkan data nasabah. | Wajib |
| K2 | Gambar dengan lisensi tidak jelas (lihat bagian 3). | Wajib |
| K3 | Email ditampilkan dalam `mailto:` terbuka (`index.html:86`, `:357`) sehingga mudah dipanen bot spam. Risiko rendah untuk email publik; bisa diterima, atau diganti form kontak di Fase 5. | Opsional |
| K4 | GitHub Pages tidak mendukung header HTTP kustom. Content-Security-Policy bisa ditambahkan via `<meta http-equiv>` setelah font di-self-host, agar kebijakan bisa ketat (`default-src 'self'`). | Opsional |
| K5 | Google Fonts mengirim IP pengunjung ke pihak ketiga. Self-host font menyelesaikan isu privasi ini sekaligus P3. | Direkomendasikan |
| K6 | Jika nanti memakai build tool dan dependency npm, aktifkan Dependabot dan kunci versi (`package-lock.json`). | Direkomendasikan (Fase 2) |

---

## 9. Struktur project, pengelolaan data, dan pemeliharaan

| # | Temuan | Label |
|---|---|---|
| M1 | **Belum ada Git.** Tidak ada riwayat perubahan, tidak bisa rollback, dan deploy ke GitHub Pages memerlukan repository. | Wajib |
| M2 | Konten terkunci di dalam markup HTML. Menambah project berarti menyalin blok HTML secara manual (`README.md:77`). | Direkomendasikan |
| M3 | Setiap pengalaman ditulis di tiga tempat: kartu Experience, kartu Project, dan tabel All Projects. Mengubah satu fakta (misalnya tahun) mudah menyebabkan inkonsistensi. | Direkomendasikan |
| M4 | Metadata identitas (nama, jabatan, deskripsi, URL) diulang di `<title>`, meta, OG, Twitter, JSON-LD, sidebar, dan footer, tanpa sumber tunggal. | Direkomendasikan |
| M5 | Tidak ada pemeriksaan otomatis (validasi HTML, tautan rusak, Lighthouse, aksesibilitas). | Direkomendasikan |
| M6 | Panduan deployment mengasumsikan unggah ZIP manual. Setelah ada Git dan build, alurnya perlu diperbarui. | Direkomendasikan |
| M7 | Tahun footer di-hardcode `2026` lalu diperbarui JS (`index.html:364`, `main.js:77-78`). Sudah aman sebagai fallback. | Tidak perlu tindakan |

---

## 10. Ringkasan temuan berdasarkan prioritas

**Wajib (sebelum situs dibagikan):**
positioning lama di semua lokasi (2.1, S2) · tanggal "Present" dan jabatan tidak konsisten (2.2) · project tanpa tautan, duplikatif, dan berisiko NDA (2.3, K1) · foto stok sebagai foto profil dan thumbnail (3, A2, K2, P1) · tautan GitHub (2.7) · placeholder `USERNAME` (S1) · kontras teks sekunder (A1) · navigasi mobile (U2) · kartu ber-hover yang tidak bisa diklik (U1) · Git (M1).

**Direkomendasikan:**
kurasi Skills dan Education (2.4–2.6) · CTA dan status di sidebar (U3) · identitas visual sendiri (U4) · studi kasus (U5, S6) · heading dan landmark (A3, A4, A6) · optimasi gambar dan self-host font (P2, P3, K5) · sitemap dan JSON-LD (S3, S4) · konten sebagai data terstruktur dan sumber tunggal (M2–M4) · otomatisasi kualitas (M5).

**Opsional:**
tema terang (U7) · animasi masuk yang halus (U8) · form kontak (K3) · CSP (K4) · dwibahasa · blog/catatan teknis · analytics.

Rencana penanganan setiap temuan ada di [02-roadmap-pengembangan.md](02-roadmap-pengembangan.md).
