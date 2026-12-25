# SCOOBY LEADS

Aplikasi Android pencari calon klien: tempat usaha (kafe, warung, hotel,
wisata, bengkel, salon, toko, restoran, dll) yang **belum punya website**,
lengkap dengan nomor telepon/WhatsApp pemiliknya bila terdata — untuk
ditawari jasa pembuatan website & aplikasi.

Oleh **Duha / DWDA**, Lombok Timur.

## Sumber data — jujur dulu

Aplikasi ini **tidak mengambil data dari Google Maps** (scraping Google
melanggar ketentuan Google dan gampang diblokir). Datanya dari
**OpenStreetMap**, peta terbuka yang diisi kontributor sukarela:

- **Nominatim** (nominatim.openstreetmap.org) — mencari kota/daerah.
- **Overpass API** (overpass-api.de + server cadangan) — mencari tempat
  di sekitar titik itu yang tidak punya tag website.

Konsekuensinya: **kelengkapan tergantung kontributor**. Di kota besar
datanya lumayan; di daerah yang jarang dipetakan, hasil bisa sedikit
atau nomor teleponnya kosong. Contoh uji saat v1.0.0 dibuat: "kafe" di
Lombok Timur radius 10 km hanya ketemu 1 tempat bernama dan belum ada
nomor teleponnya. Coba radius lebih besar atau kota yang lebih ramai
(Mataram, Denpasar, Surabaya, Jakarta) untuk hasil lebih banyak.
Data © kontributor OpenStreetMap, lisensi ODbL.

## Fitur

- Pencarian kategori/kata kunci + kota/daerah (default Lombok Timur)
  + radius 3–40 km, chip kategori cepat.
- Hasil: nama, kategori, alamat, nomor telepon, penanda
  "Belum ada website".
- Filter "Hanya yang ada nomor telepon" (default nyala).
- Tombol per tempat: Telepon, WhatsApp (langsung dengan pesan
  penawaran terisi), Salin Nomor, Buka Peta.
- Tandai "Sudah dihubungi" + catatan per tempat, tersimpan otomatis.
- Ekspor CSV & TXT ke folder Downloads, dan Bagikan hasil.
- Pesan penawaran siap salin (tanpa harga).
- Auto-cek update repo `asdania77-oss/scooby-leads` + tombol CEK UPDATE;
  popup Download & Install hanya bila ada versi lebih baru.
- Mobile-first, tombol besar, status bar (baterai/sinyal/jam) tidak tertutup.

## Teknis

- Paket `com.dwda.scoobyleads`, minSdk 26, targetSdk 35, Kotlin native.
- Build: `scripts/build-apk.sh` (aapt2 → kotlinc → d8 → zipalign → apksigner).
- Sertifikat CN=Duha DWDA.

## Changelog

### v1.0.0
- Rilis pertama: pencarian calon klien belum punya website dari
  OpenStreetMap, filter nomor telepon, tombol telepon/WhatsApp/salin/peta,
  status sudah dihubungi + catatan tersimpan, ekspor CSV/TXT ke Downloads,
  bagikan hasil, pesan penawaran siap salin, auto-cek update.

### v1.1.0
- Model/kategori jauh lebih banyak: 12 kelompok, 77 model (Kuliner,
  Penginapan & Wisata, Kesehatan, Kecantikan, Otomotif, Toko & Retail,
  Jasa, Pendidikan, Olahraga & Hiburan, Peternakan/Pertanian/Perikanan,
  UMKM & Produsen Lokal, Semua Usaha), chip berkelompok bisa scroll,
  kata kunci bebas tetap. Tiap model memetakan ke banyak tag OSM.
- Hasil jauh lebih banyak: node+way+relation, batas 2.000, tampil
  bertahap 50 per halaman + tombol Muat Lebih Banyak, dedupe, urut
  WhatsApp/telepon dulu lalu nama. Radius 5/10/20/40/60/100 km +
  ketik manual. Kota/daerah lebih toleran.
- Filter hasil Semua / Ada Telepon / Ada WhatsApp / Belum Ada Website /
  Sudah Ada Website + sakelar hanya ada nomor telepon.
- Export CSV/TXT/Bagikan/Pesan Penawaran mencakup semua hasil sesuai
  filter aktif, jumlahnya disebut.
- Semua tombol lebih kecil, proporsional, profesional: tinggi/padding
  ramping konsisten, sudut membulat seragam, tetap mudah diketuk.
