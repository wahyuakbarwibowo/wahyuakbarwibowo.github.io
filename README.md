# Wahyu Akbar Wibowo

Website portofolio saya sebagai software engineer: profil, pengalaman, proyek, layanan, dan tulisan.

**[Lihat website](https://wahyuakbarwibowo.github.io)** · [CV (PDF)](https://wahyuakbarwibowo.github.io/assets/pdf/cv.pdf) · [LinkedIn](https://www.linkedin.com/in/wahyu-akbar-wibowo) · [Email](mailto:wahyuakbar.work@gmail.com)

![Wahyu Akbar Wibowo, Software Engineer](public/assets/img/og.png)

## Teknologi

- [Astro](https://astro.build) untuk halaman statis
- [Tailwind CSS v4](https://tailwindcss.com) untuk styling
- GitHub Actions dan GitHub Pages untuk deployment

## Menjalankan di lokal

Butuh Node.js 22.

```bash
npm install
npm run dev
```

Untuk memeriksa hasil build produksi:

```bash
npm run build
npm run preview
```

## Struktur

| Lokasi | Isi |
|---|---|
| `src/pages/index.astro` | Halaman utama, termasuk daftar proyek |
| `src/pages/layanan.astro` | Layanan, harga, dan cara kerja |
| `src/articles.json` | Isi semua tulisan |
| `src/styles/site.css` | Warna dan gaya bersama |
| `cv/cv.html` | Sumber CV, dicetak ke `public/assets/pdf/cv.pdf` |

## Deployment

Setiap push ke `main` otomatis di-build dan dirilis ke GitHub Pages lewat `.github/workflows/deploy.yml`.

> Kerjalah mimpimu.
