# ARBITER ON CAMPUS — Landing Page

Website statis untuk ARBITER KOPI. Tidak membutuhkan backend atau database.

## Menjalankan lokal

Dari folder project, jalankan:

```bash
python -m http.server 8080
```

Buka `http://localhost:8080`.

> Jangan membuka `index.html` langsung dengan `file://` saat pengujian; server lokal memastikan path aset dan perilaku browser sama seperti saat deployment.

## Isi project

- `index.html` — struktur dan konten halaman
- `style.css` — desain responsif, warna, tipografi, dan aksesibilitas dasar
- `img/logo-arbiter-kopi.png` — logo ARBITER KOPI untuk mode terang
- `img/logo-arbiter-kopi-dark.png` — logo ARBITER KOPI untuk mode gelap
- `img/kampus-1.png` — foto section keseharian
- `img/pojok-baca.jpg` — foto pojok baca section Kenapa ARBITER
- `img/pojok-literasi.png` — foto section ARBITER Space × Pojok Literasi
- `img/favicon.png` — favicon

## Update konten

- Teks: edit langsung di `index.html`.
- WhatsApp: cari `wa.me/message` di `index.html`.
- Instagram: bagian footer di `index.html`.
- Foto: ganti file di folder `img/` dengan nama yang sama atau ubah atribut `src`.
- Warna dan font: ubah variabel di bagian atas `style.css`.
- Jika domain sudah tersedia, ganti `canonical` dan `og:image` dengan URL absolut domain produksi.

## Deployment

### Netlify
Buka Netlify → **Add new site → Deploy manually**, lalu drag folder `arbiter-website` ke area upload.

### Cloudflare Pages
Buat project Pages baru, hubungkan repository atau direct upload. Karena website statis, build command kosong dan output directory `/`.

### GitHub Pages
Upload seluruh isi folder ke repository, lalu buka **Settings → Pages** dan pilih branch utama serta folder root `/`.

Setelah online, perbarui URL canonical dan `og:image` agar preview saat dibagikan tampil benar.
