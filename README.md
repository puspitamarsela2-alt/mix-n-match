# Fashion Mix & Match

Mini game berbasis HTML, CSS, dan JavaScript. Jalankan dengan mengunggah seluruh isi folder ini ke Vercel (atau hosting statis lain).

## Isi
- `index.html` — aplikasi game.
- `assets.json` — daftar desain; menambahkan desain baru cukup menambahkan entri baru di sini dan file PNG ke folder kategori terkait.
- `assets/` — gambar PNG transparan dari PDF sumber 49 halaman.

## Cara menjalankan
1. Ekstrak ZIP.
2. Pastikan `index.html`, `assets.json`, dan folder `assets` berada dalam satu folder utama.
3. Unggah folder project ke GitHub lalu import repository ke Vercel, atau deploy folder ini melalui layanan hosting statis.
4. Buka URL hasil deploy.

## Kategori aset
`TOPS`, `PANTS`, `SKIRTS`, `DRESSES`, `SLEEVE_DECORATIONS`, `SHOES`, `HAIR_ACCESSORIES`, `HATS` (topi), `GLASSES`, `NECKLACES`, dan `ACCESSORIES_REVIEW` (item yang perlu dicek kategorinya). `BASE_POSE` berisi model utama.

## Sistem game
- Spin memilih satu tema secara acak dari Casual & Chic, Feminine & Trendy, atau Elegant & Glamour.
- Tantangan berdurasi 60 detik. Tombol Selesaikan Style memberi 3 poin untuk tema yang belum pernah mendapat poin pada sesi tersebut.
- Free Play terbuka setelah satu tantangan diselesaikan; semua item dapat dipilih tanpa tema dan timer.
- Ulang Kembali mereset skor dan progres sesi, lalu pemain harus Spin lagi.
- Save menyimpan outfit terakhir di `localStorage` browser, bukan mengunduh gambar. Data tersimpan pada browser/perangkat yang sama.

## Menambah desain baru
1. Gambar di kanvas yang sama dengan base pose (A4), lalu ekspor PNG transparan ukuran 1075x1521 px. Jangan di-crop, supaya posisinya otomatis pas.
2. Simpan ke folder kategorinya, lalu tambahkan entri di `assets.json` (`id` unik, `name`, `category`, `src`, `page`; `thumb` boleh dikosongkan).

Kategori `HATS` masih kosong. Halaman 48 sama dengan 47, jadi tidak dipakai.
