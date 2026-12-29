# DikodeWorks Website

Website satu halaman untuk [DikodeWorks](https://dikodeworks.id/), komunitas profesional praktisi IT di bidang automation, AI, infrastruktur, software, dan security.

Seluruh halaman ada di satu file, `index.html` (HTML, CSS, dan JavaScript), ditambah ikon tab `icon.svg` dan `icon.png` serta logo `titik-temu.svg`, tanpa framework dan tanpa proses build.

## Isi halaman

- **Top menu**: logo DikodeWorks, logo Titik Temu yang tertaut ke [Titik Temu](https://timu.dikodeworks.my.id/), dan About (menuju bagian About, Contact, dan Social Media di bawah halaman).
- **Judul utama**: "One community, every layer of technology stack.", dengan kata "stack" di baris sendiri, dan satu kalimat pengenalan komunitas di bawahnya.
- **Our Expertise**: Systems Administration, Developer Operation, Apps Developer, Cyber Security, Infrastructure, Automation, Agentic AI. Di layar lebar berada di kanan judul utama, di layar kecil di bawahnya. Tiap baris punya garis warna koral ke navy, dan jika diklik membuka penjelasannya; hanya satu yang terbuka. Daftar ini tampil tanpa judul.
- **About, Contact, dan Social Media**: profil singkat, email contact@dikodeworks.id, nomor WhatsApp +62 851-6777-7963, serta ajakan mengikuti Instagram, YouTube, dan TikTok untuk kabar kegiatan.

## Desain

- **Font**: Google Sans untuk semua teks, dimuat dari Google Fonts.
- **Top menu dan kotak About / Contact**: sudut membulat 16px, putih transparan dengan garis tepi tipis. Top menu tetap di atas layar saat halaman di-scroll.
- **Our Expertise**: panel putih dengan garis tepi tipis, bayangan lembut, dan garis warna koral (`#e8705a`) ke navy (`#2e4670`) di kiri.
- **Latar**: gradasi lembut koral, biru, dan persik yang bergerak pelan, hanya dengan CSS.
- **Animasi**: gradasi di latar, judul utama yang disapu warna koral ke navy, baris Our Expertise yang muncul berurutan dan disapu cahaya, titik merah yang berkedip di logo, judul utama, dan judul bagian, serta judul tab browser yang berjalan. Semuanya berhenti jika pengunjung mengaktifkan "reduce motion" di perangkatnya.
- **Mobile**: ukuran huruf dan jarak lebih kecil di layar dengan lebar maksimal 760px.

## Menjalankan di komputer sendiri

Buka `index.html` langsung di browser, atau jalankan server lokal:

```sh
python3 -m http.server 8000
```

Lalu buka <http://localhost:8000>.

## Deploy

Setiap push ke branch `main` otomatis dipublikasikan ke GitHub Pages lewat `.github/workflows/static.yml`. Semua file di repo ini ikut terunggah, jadi jangan simpan data rahasia di sini.

## Versi

Versi ditulis di pesan commit, misalnya `v1.2`.

- **v1.9** (25 Desember 2026): judul tab browser berjalan dari kanan ke kiri.
- **v1.8** (25 Desember 2026): kalimat di bawah judul utama menjadi "IT professional practitioners".
- **v1.7** (25 Desember 2026): judul utama dan judul tab browser menjadi "One community, every layer of technology stack"; teks About disesuaikan.
- **v1.5** (25 Desember 2026): About Us dan Contact Us diganti menjadi About dan Contact; judul tab browser menjadi "DikodeWorks - Professional community of IT practitioners"; logo Onno Center tertaut ke http://onnocenter.or.id.
- **v1.4** (25 Desember 2026): bagian Contributors dengan logo Onno Center International.
- **v1.3** (25 Desember 2026): kalimat pengenalan komunitas di bawah judul utama; titik merah berkedip di akhir judul utama.
- **v1.2** (25 Desember 2026): penjelasan Infrastructure kini mencakup cloud dan on-premise; riwayat versi ditambahkan di README.
- **v1.1** (25 Desember 2026): Network Infrastructure diganti menjadi Infrastructure, Software Engineering menjadi Apps Developer.
- **v1.0** (25 Desember 2026): label Our Expertise bisa diklik, dengan sorotan merah soft dan balon penjelasan.
