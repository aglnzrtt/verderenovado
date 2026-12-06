# VerdeRenovado

> *Reciclar para un mundo mejor.* — "Mendaur ulang untuk dunia yang lebih baik."

VerdeRenovado adalah situs web statis berbahasa Indonesia yang memperkenalkan **alat-alat pengolahan sampah** beserta kegunaan, kelebihan, dan kekurangannya. Situs ini dibuat sebagai media edukasi untuk mengajak pengunjung memilah sampah, mendaur ulang, dan mengurangi penggunaan plastik.

Dibuat dengan HTML, CSS, dan JavaScript murni, tanpa framework dan tanpa proses build. Cukup buka `index.html` di browser.

## Isi Situs

### Halaman utama (`index.html`)

| Bagian | Isi |
|---|---|
| **Home** | Hero dengan tagline dan ajakan mengelola sampah dengan bijak |
| **Informasi Alat Pengolahan Sampah** | Galeri gambar dan penjelasan singkat tentang pengertian sampah (organik dan anorganik) |
| **About: Alat Pengolahan Sampah** | Penjelasan umum fungsi alat pengolahan sampah dan perannya dalam ekonomi sirkular, dengan tombol *Read More* |
| **Kartu alat** | 8 kartu yang bisa di-*flip* dan di-scroll horizontal. Tiap kartu berisi ringkasan alat dan tombol menuju halaman detail |

### Halaman detail (`page.html`)

Slider video tutorial (Swiper) dan penjelasan lengkap untuk 8 alat. Tiap alat punya definisi dan tabel **Kelebihan / Kekurangan**:

1. Komposter
2. Mesin Pencacah Sampah
3. Incinerator (Pembakar Sampah)
4. Mesin Pirolisis
5. Alat Pemanen Gas Metana
6. Mesin Pemilah Sampah Otomatis
7. Mesin Penyaring Air Limbah (IPAL)
8. Mesin Press Sampah

## Fitur

- Mode gelap/terang (ikon bulan/matahari di header)
- Navbar sticky, dengan menu hamburger di layar kecil
- Highlight menu aktif sesuai posisi scroll
- Animasi muncul saat scroll (ScrollReveal)
- Slider video dengan navigasi dan pagination (Swiper)
- Kartu *flip* untuk setiap alat
- Desain responsif (breakpoint 1024px sampai 450px)

## Teknologi

- HTML5, CSS3 (custom properties untuk tema), JavaScript (vanilla)
- Library lewat CDN:
  - [Swiper 9](https://swiperjs.com/): slider video
  - [Boxicons 2.1.4](https://boxicons.com/): ikon
  - [ScrollReveal](https://scrollrevealjs.org/): animasi scroll
- Font: [Poppins](https://fonts.google.com/specimen/Poppins) (Google Fonts)

Karena library dimuat lewat CDN, koneksi internet dibutuhkan agar tampilan dan animasi berjalan penuh.

## Struktur Proyek

```
verderenovado/
├── index.html      # halaman utama
├── page.html       # halaman detail alat + video
├── css/
│   └── style.css   # seluruh styling, termasuk tema gelap dan responsif
├── js/
│   └── script.js   # menu, dark mode, scroll spy, Swiper, ScrollReveal
├── images/         # gambar alat dan galeri
└── video/          # video tutorial (lihat catatan di bawah)
```

## Menjalankan Secara Lokal

```bash
git clone https://github.com/USERNAME/NAMA_REPO.git
cd NAMA_REPO

# buka langsung
open index.html

# atau lewat server lokal
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Catatan: Folder `video/`

`page.html` memanggil 8 file video dari folder `video/`, tetapi folder ini **tidak ikut disimpan di repositori**. Tanpa file tersebut, slider video di `page.html` tidak akan menampilkan video. Letakkan file `.mp4` dengan nama yang sama seperti di `page.html` ke dalam `video/`.

GitHub menolak file di atas 100 MB. Untuk video besar, kompres dulu atau gunakan Git LFS atau hosting video terpisah.

## Deploy ke GitHub Pages

1. Push proyek ke GitHub.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Situs aktif di `https://USERNAME.github.io/NAMA_REPO/`. Jika nama repo adalah `USERNAME.github.io`, situs aktif di `https://USERNAME.github.io/`.

Semua path aset bersifat relatif, jadi situs tetap berjalan di URL root maupun subpath.
