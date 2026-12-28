# Kado ultah untuk Vika

Satu halaman statis: amplop tertutup, diketuk segelnya, lalu kartu ucapan dengan foto Vika di sisi kanan. Tanpa navbar, tanpa footer, tanpa dependensi.

## Sebelum kirim link

1. **Foto**: taruh 1 foto Vika di `assets/vika.jpg`.
2. **Umur**: buka `index.html`, cari `const AGE = null;` lalu isi angkanya (misal `const AGE = 24;`). Selama masih `null`, kartu menampilkan "Selamat ulang tahun, Vika" tanpa angka, jadi tidak pernah menampilkan umur palsu.
3. **Kalimat**: teks ucapan ada di dalam `<header class="card-copy">` di `index.html`.

## Upload ke Vercel

```bash
npx vercel --prod
```

Atau drag-and-drop folder `kado-vika` ke vercel.com/new. Link yang keluar otomatis tidak di-index (`noindex` di meta dan `X-Robots-Tag`), jadi aman kalau tidak mau orang lain menemukannya lewat Google.

## Cara kerja

- `data-state` di `<main>` beralih `sealed` → `opening` → `open` saat segel diketuk.
- Animasi memakai `transform` dan `opacity` saja, dan langsung mati kalau perangkat mengaktifkan `prefers-reduced-motion`.
- Kalau `assets/vika.jpg` belum ada, kartu menampilkan label placeholder supaya tidak pernah menampilkan gambar palsu.
