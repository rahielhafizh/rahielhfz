# Portfolio Website — Rahiel Hafizh

Website portfolio pribadi bergaya *split layout*: sidebar kiri yang menempel (*sticky*) dan konten kanan yang dapat di-scroll, dengan tema gelap. Desainnya terinspirasi dari [brittanychiang.com](https://brittanychiang.com).

- **Teknologi:** HTML, CSS, dan JavaScript murni (*vanilla*), tanpa framework, backend, database, maupun proses build.
- **Hosting:** GitHub Pages (gratis).
- **Dependency:** tidak ada. Satu-satunya sumber eksternal adalah font Inter dari Google Fonts. Jika font gagal dimuat, browser otomatis memakai font sistem.

Panduan deployment lengkap ada di **[DEPLOYMENT-GUIDE.md](DEPLOYMENT-GUIDE.md)**.

Hasil evaluasi dan roadmap pengembangan ada di folder **[docs/](docs/README.md)**. Konten di `index.html` saat ini sebagian besar masih data dummy dan positioning lama; lihat `docs/03-kebutuhan-konten.md` sebelum mengubahnya.

---

## Struktur project

```
portfolio-website/
├── index.html                 ← Halaman utama (seluruh konten ada di sini)
├── 404.html                   ← Halaman "not found" untuk GitHub Pages
├── robots.txt                 ← Izin crawling untuk mesin pencari
├── .nojekyll                  ← Mematikan pemrosesan Jekyll di GitHub Pages
├── README.md
├── DEPLOYMENT-GUIDE.md
└── assets/
    ├── css/style.css          ← Seluruh styling + design tokens (warna, font)
    ├── js/main.js             ← Spotlight, indikator section aktif, smooth scroll
    └── images/
        ├── landscape.png      ← Gambar sementara (profil, thumbnail, og:image)
        ├── favicon.png        ← Ikon tab browser 32×32 (hasil crop landscape.png)
        └── apple-touch-icon.png ← Ikon 180×180 untuk iOS (hasil crop landscape.png)
```

Semua aset dirujuk dengan **path relatif** (`assets/...`), sehingga situs berjalan di GitHub Pages maupun saat file `index.html` dibuka langsung dari komputer.

## Fitur

| Fitur | Lokasi |
|---|---|
| Split layout sticky (≥1024px) dan tampilan bertumpuk di mobile | `style.css` → bagian *Layout* & *Sidebar* |
| Navigasi section dengan indikator garis aktif | `main.js` → *Active section indicator* |
| Cursor spotlight (hanya perangkat dengan mouse) | `main.js` + `.spotlight` di `style.css` |
| Smooth scroll + update URL hash (menghormati *prefers-reduced-motion*) | `main.js` + `html { scroll-behavior }` |
| Hover card: latar terang, judul berwarna aksen, card lain diredupkan | `style.css` → *Hover effect desktop* |
| Judul section sticky dengan efek blur di mobile | `.section-heading` di `style.css` |
| SEO: title, description, canonical, Open Graph, Twitter Card, JSON-LD | `<head>` di `index.html` |
| Aksesibilitas: skip link, `aria-current`, fokus keyboard | `index.html`, `main.js` |

---

## Langkah wajib setelah mengunduh

Ganti teks **`USERNAME`** di `index.html` dengan username GitHub Anda. Teks ini muncul di 4 tempat dalam `<head>`: `canonical`, `og:url`, `og:image`, dan `twitter:image`.

Contoh untuk username `rahielhfz`:

```
https://USERNAME.github.io/  →  https://rahielhfz.github.io/
```

Jika nanti memakai domain `is-a.dev`, ganti URL-nya menjadi `https://namaanda.is-a.dev/`.

---

## Cara mengganti konten

Seluruh konten ada di `index.html` dan dikelompokkan per section dengan komentar penanda:

| Section | Cari komentar |
|---|---|
| Nama, jabatan, tagline, link sosial | `SIDEBAR` |
| About | `<!-- ABOUT -->` |
| Experience | `<!-- EXPERIENCE -->` |
| Projects + tabel All Projects | `<!-- PROJECTS -->` |
| Skills | `<!-- SKILLS -->` |
| Education (kuliah, MSIB, organisasi) | `<!-- EDUCATION -->` |
| Contact | `<!-- CONTACT -->` |

**Menambah pengalaman, pendidikan, atau proyek:** salin satu blok `<li class="card"> … </li>` (untuk proyek: `<li class="card card--project">`), tempel di posisi yang diinginkan, lalu ubah isinya.

**Menambah tag teknologi:** tambahkan `<li>Nama Tag</li>` di dalam `<ul class="tags">`.

**Menambah menu navigasi:** buat `<section id="nama-section" class="section">`, lalu tambahkan link di `<nav class="nav">` dengan `href="#nama-section"`. Script otomatis mendeteksi section baru.

**Mengubah warna dan font:** edit variabel di blok `:root` paling atas `assets/css/style.css`. Contohnya, `--accent` untuk warna aksen dan `--bg` untuk latar.

**Menambahkan nomor telepon atau file CV (opsional):** keduanya sengaja tidak dipasang karena situs ini publik. Jika ingin menambahkan CV, simpan PDF di `assets/docs/resume.pdf`, lalu tambahkan link berikut di section Contact:

```html
<a class="link-arrow" href="assets/docs/resume.pdf" target="_blank" rel="noopener">View Full Résumé <span aria-hidden="true">↗</span></a>
```

Pastikan PDF tersebut tidak memuat alamat rumah atau data pribadi lain yang tidak ingin dipublikasikan.

---

## Cara mengganti gambar

Saat ini semua kebutuhan gambar memakai satu file sementara, `assets/images/landscape.png`. Ukuran dan crop-nya diatur oleh CSS (`object-fit: cover`), jadi gambar pengganti dengan rasio berapa pun tetap tampil rapi.

Setiap pemakaian gambar ditandai komentar `<!-- IMAGE: ... -->` di HTML. Cari teks **`IMAGE:`** untuk menemukan semuanya.

| Penanda | Elemen | Ukuran tampil | Saran gambar pengganti |
|---|---|---|---|
| `IMAGE: profile` | Foto profil bulat di sidebar | 96×96 px | Foto persegi, minimal 300×300 px |
| `IMAGE: project-resurvey-alda` | Thumbnail proyek | rasio 16:10 | Screenshot aplikasi, ±800×500 px |
| `IMAGE: project-simulasi-angsuran` | Thumbnail proyek | rasio 16:10 | sama |
| `IMAGE: project-outlook-reporting` | Thumbnail proyek | rasio 16:10 | sama |
| `IMAGE: project-whatsapp-reporting` | Thumbnail proyek | rasio 16:10 | sama |
| `IMAGE: project-mobile-collection` | Thumbnail proyek | rasio 16:10 | sama |
| `IMAGE: project-mvicall` | Thumbnail proyek | rasio 16:10 | sama |
| `IMAGE: project-milov` | Thumbnail proyek | rasio 16:10 | sama |
| `IMAGE: og-image` | Gambar pratinjau saat link dibagikan (LinkedIn, WhatsApp) | 1200×630 px | Banner dengan nama dan jabatan |
| `IMAGE: favicon` | Ikon tab browser (`index.html` dan `404.html`) | 32×32 / 180×180 | Logo atau inisial, persegi |

Ada dua cara mengganti gambar:

1. **Cepat:** timpa `assets/images/landscape.png` dengan gambar baru bernama sama. Semua tempat langsung berubah.
2. **Per elemen (disarankan):** simpan gambar baru, misalnya `assets/images/profile.jpg` atau `assets/images/project-milov.png`, lalu ubah atribut `src` pada elemen bertanda `IMAGE:` yang sesuai.

Beberapa catatan:
- Untuk foto profil yang ter-crop kurang pas, atur titik fokusnya lewat `object-position` pada `.avatar` di `style.css`.
- Ganti `favicon.png` dan `apple-touch-icon.png` dengan file baru berukuran 32×32 dan 180×180 px, tetap memakai nama yang sama.
- `landscape.png` berukuran ±1,8 MB. Untuk gambar final, gunakan JPG/WebP yang sudah dikompres (di bawah 300 KB) agar situs lebih cepat dimuat.

---

## Menjalankan di komputer sendiri

Tidak perlu instalasi apa pun. Ada dua cara:

- Klik dua kali `index.html`, maka halaman terbuka di browser.
- Atau jalankan server lokal agar perilakunya sama dengan GitHub Pages:
  ```bash
  python -m http.server 8000
  # buka http://localhost:8000
  ```

## Kredit

Pola layout dan interaksi terinspirasi dari portfolio [Brittany Chiang](https://brittanychiang.com). Kredit dicantumkan di footer website.
