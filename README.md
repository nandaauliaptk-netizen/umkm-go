# BisnisNet — Platform Edukasi Bisnis & Keuangan

Website statis edukasi bisnis dan keuangan untuk wirausahawan Indonesia.

## Live Demo

🌐 [Buka di GitHub Pages](https://username.github.io/nama-repo)

> Ganti `username` dan `nama-repo` sesuai akun GitHub Anda.

## Halaman

| File | Deskripsi |
|------|-----------|
| `index.html` | Beranda — hero, 4 fitur utama, stats |
| `artikel.html` | Jurnal Artikel — filter kategori, sidebar, newsletter |
| `testimoni.html` | Testimoni — masonry grid, form submit, star rating |
| `panduan.html` | Panduan Bisnis — accordion step, checklist, progress bar |

## Struktur Folder

```
/
├── index.html
├── artikel.html
├── testimoni.html
├── panduan.html
├── css/
│   └── style.css
├── js/
│   └── main.js
└── README.md
```

## Deploy ke GitHub Pages

### Cara 1 — Upload Manual (paling mudah)
1. Buat repository baru di GitHub (centang **Public**)
2. Klik **Add file → Upload files**
3. Drag & drop semua file dan folder (`index.html`, `artikel.html`, dll + folder `css/` dan `js/`)
4. Klik **Commit changes**
5. Buka **Settings → Pages → Source → Deploy from branch → main → / (root)**
6. Klik **Save** — situs live dalam ~1 menit

### Cara 2 — Via Git CLI
```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/username/nama-repo.git
git push -u origin main
```
Lalu aktifkan GitHub Pages di Settings repo.

## Teknologi

- HTML5 semantik
- CSS3 (variabel, grid, flexbox, animasi)
- JavaScript vanilla (tanpa framework)
- Google Fonts (Playfair Display + DM Sans)
