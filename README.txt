AKBAR TOWER V10 — LUXURY HOTEL WEBSITE + PWA
=============================================

ISI PAKET
- index.html: website demo responsif
- manifest.webmanifest: identitas aplikasi PWA
- sw.js: service worker untuk cache/offline dasar
- icons/: ikon aplikasi 192 dan 512 px

FITUR DEMO
- Beranda, kamar, pengalaman, fasilitas, kontak
- Formulir reservasi simulasi dan estimasi biaya
- Kode booking demo dan daftar reservasi lokal
- Panel reservasi demo
- PWA: manifest, ikon, service worker, tombol instalasi

CARA MENJALANKAN
1. Ekstrak ZIP.
2. Untuk pratinjau cepat, buka index.html. Sebagian fitur PWA tidak aktif pada file://.
3. Untuk PWA, unggah seluruh isi folder ke hosting HTTPS (misalnya Cloudflare Pages).
4. Buka URL HTTPS melalui Chrome Android. Pilih tombol "Pasang Aplikasi" jika muncul, atau menu browser > Tambahkan ke layar utama.

CATATAN PENTING
- Ini prototipe portofolio, bukan sistem hotel operasional.
- Reservasi disimpan di localStorage perangkat/browser, tidak terkirim ke server/admin.
- Tidak ada pembayaran sungguhan, ketersediaan kamar real-time, autentikasi, database, atau sinkronisasi lintas perangkat.
- Foto menggunakan URL Unsplash dan membutuhkan koneksi internet.
- Nama, harga, kontak, alamat, fasilitas, dan detail properti adalah contoh.
- Untuk proyek klien, ganti seluruh konten dengan data resmi dan bangun backend, keamanan, database, serta integrasi pembayaran terverifikasi.
