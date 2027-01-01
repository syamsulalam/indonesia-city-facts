# Fakta kabupaten dan kota di Indonesia

Data terbuka untuk 514 kabupaten/kota dalam 489 baris (kabupaten dan kota yang bernama sama di satu provinsi digabung).
Disusun dari sumber publik, per 31 Desember 2026.

## Cara mengambil satu daerah

```
https://syamsulalam.github.io/indonesia-city-facts/<provinsi>/<nama>.json
```

Contoh: <https://syamsulalam.github.io/indonesia-city-facts/jawa-timur/bangkalan.json>

- [`index.json`](https://syamsulalam.github.io/indonesia-city-facts/index.json): daftar semua daerah dan alamat berkasnya
- [`cities.csv`](https://syamsulalam.github.io/indonesia-city-facts/cities.csv): seluruh tabel
- [`sources.csv`](https://syamsulalam.github.io/indonesia-city-facts/sources.csv): tahun dan sumber setiap nilai

Setiap berkas daerah memuat nilai-nilainya, lalu `sumber` berisi tahun, tautan, dan catatan untuk tiap nilai.
Nilai yang tidak ditemukan ditulis `null`. Pada baris gabungan, nilai yang berbeda ditulis `Kota: x; Kabupaten: y`.

## Sumber

- Badan Pusat Statistik (BPS), pusat dan provinsi
- DJPK Kementerian Keuangan, SIKD (APBD dan PAD), lewat [salinan di Kaggle](https://www.kaggle.com/datasets/fahmihanafi/indonesia-regional-apbd-dataset)
- [Wikipedia bahasa Indonesia](https://id.wikipedia.org), berlisensi CC BY-SA 4.0
- [NASA POWER](https://power.larc.nasa.gov) (iklim)
- wilayah.id (kode wilayah), Omniflow (rekap UMK), dan sumber lain yang tercantum per nilai

## Yang perlu diketahui sebelum memakai

- Iklim adalah perkiraan model dengan petak sekitar 50 km; daerah pegunungan bisa meleset.
- Makanan khas, produk, industri, dan tempat wisata diambil dari artikel Wikipedia dengan bantuan AI dan belum diperiksa satu per satu.
- Sebagian UMK berasal dari rekap pihak ketiga; lihat `sumber` pada berkas daerah.
- Data ini bukan pengganti publikasi resmi.
