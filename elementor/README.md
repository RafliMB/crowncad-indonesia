# Widget Elementor — CrownCAD Indonesia

Satu file `index.html` berisi **satu halaman penuh** (header, semua section, footer, CSS, JavaScript, dan ikon SVG). Tidak memakai Tailwind CDN, tidak memuat aset dari folder tema, dan tidak mengubah halaman statis di root repo.

## Isi folder

```
elementor/
├─ index.html            ← tempel isinya ke widget HTML Elementor
├─ README.md
└─ uploads/crowncad/     ← gambar WebP + varian srcset
   └─ images/...
```

## Cara pasang

### 1. Unggah gambar

Unggah **isi** folder `uploads/crowncad/` ke:

```
/wp-content/uploads/crowncad/
```

lewat File Manager hosting (atau FTP). Struktur akhirnya harus seperti:

```
/wp-content/uploads/crowncad/images/gallery/gallery-01-480.webp
/wp-content/uploads/crowncad/images/hero/crowncad-bg-2400.webp
...
```

Jangan mengubah nama file atau struktur folder — path di `index.html` sudah menunjuk ke lokasi tersebut.

### 2. Buat halaman

1. WordPress → **Pages → Add New**.
2. Klik **Edit with Elementor**.
3. Di panel bawah: **Page Settings → Template → Elementor Canvas**. Wajib, karena header dan footer sudah ada di dalam widget (kalau memakai template tema, header/footer akan dobel).
4. Tambahkan satu widget **HTML** ke section pertama.
5. Pada pengaturan section: **Layout → Content Width: Full Width**, dan **Padding: 0** di semua sisi.
6. Tempel seluruh isi `elementor/index.html` ke kolom HTML.
7. **Update / Publish**.

### 3. Jika tag `<script>` atau `<style>` hilang

Widget ini butuh pengguna Administrator dengan kemampuan `unfiltered_html` (default di WordPress single-site). Kalau script terpotong (multisite, role terbatas, atau sanitasi plugin keamanan), pakai salah satu alternatif:

- **WPCode**: tambah snippet tipe **HTML** (atau JavaScript), lokasi **Site Wide Header**, lalu pasang conditional logic **Page = halaman ini**. Tempel isi `index.html` di situ.
- Plugin **Insert Headers and Footers**: tempel di bagian footer, tetapi batasi agar hanya tampil di halaman ini.

Jangan menempel ke blok **Classic/Text Editor** biasa karena script biasanya dibuang.

## Catatan penting

- **Jangan memberi animasi/transform/filter pada parent widget.** Header memakai `position: fixed`; `transform`, `filter`, `perspective`, atau `contain` pada elemen induk akan membuat header ikut ter-scroll.
- **Jangan aktifkan Elementor Sticky** pada widget/section ini.
- Jangan membungkus widget dengan container ber-`overflow: hidden`; elemen fixed (navbar, tombol WhatsApp, tombol ke atas) bisa terpotong.
- Satu halaman = satu widget. Jangan menaruh widget Indonesia dan distributor di halaman yang sama.
- Semua CTA mengarah ke WhatsApp **08192244669** (`628192244669`). Nomor kantor **021-3831-7110** tetap dipakai di bagian kontak.
- Font diambil dari Google Fonts (`Plus Jakarta Sans` dan `Instrument Serif`). Ikon sudah inline SVG, jadi tidak butuh CDN ikon.
- Lenis (smooth scroll pihak ketiga) tidak dipakai; halaman memakai scroll native.

## Gambar

- Format WebP, varian lebar **480 / 960 / 1600 px** (hero memakai 1200/2400 px).
- Setiap `<img>` sudah memakai `srcset` dan `sizes`; gambar galeri memakai varian terbesar untuk lightbox.
- Total gambar ± 8 MB per halaman. Bisa dikompres ulang kalau hosting membatasi kuota.

## Kompatibilitas browser

Chrome/Edge 111+, Firefox 113+, Safari 16.4+ (memakai unit `svh`, `lh`, dan `overflow: clip`). Browser lama tetap menampilkan konten, tetapi beberapa detail spacing bisa bergeser.

## Mengubah konten

Konten berada di dalam `index.html` (satu blok kode). Setelah widget terpasang, perubahan teks/gambar dilakukan dengan mengedit file itu lalu menempel ulang ke widget HTML. Halaman statis asli di root repo tetap dipertahankan untuk pengembangan.
