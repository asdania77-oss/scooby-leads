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
- Pesan penawaran WhatsApp GLOBAL semua jenis usaha, 2 varian
  (Lengkap / Singkat, pilihan tersimpan): detail website, aplikasi
  Android native, cara kerja/sistem (offline & online), contoh tampilan
  gratis tanpa kewajiban. Nama usaha, kategori, dan kota terisi otomatis
  dari hasil; istilah menyesuaikan kategori (kuliner menu/pesanan,
  penginapan kamar/reservasi, laundry antar jemput, kesehatan/kecantikan
  booking jadwal, toko produk/pesanan, jasa layanan/permintaan).
  Ada keterangan teknologi diutamakan bahasa Rust (teknologi lain
  menyesuaikan kebutuhan, hasil cepat, stabil, dan ringan), harga
  mulai Rp250.000 (bisa lebih mahal bila ada
  fitur penyesuaian tambahan), harga bisa nego menyesuaikan kebutuhan
  dan budget, dan bisa custom logo/foto/isian/kata-kata sendiri.
  Sistem tidak harus hanya melalui WhatsApp: pesanan/reservasi/booking
  bisa masuk WhatsApp pemilik, dikelola lewat panel admin, atau cara
  lain sesuai kebutuhan klien. Ada URL portofolio
  https://asdania77-oss.github.io/portfolio/ untuk melihat-lihat
  contoh proyek dan keterangan harga.
  Tanpa janji deadline. Template ikut di export TXT.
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

### v1.1.1
- Format pesan penawaran WhatsApp jauh lebih lengkap & profesional,
  GLOBAL untuk semua jenis usaha: salam + nama usaha otomatis,
  perkenalan Duha dari DWDA DEV Lombok Timur, detail Website (browser
  tanpa install, ditemukan di internet/Google, layanan/produk/menu/kamar
  sesuai usaha, lokasi & jam buka, tombol masuk WhatsApp pemilik),
  detail Aplikasi Android Native (diinstall seperti aplikasi biasa,
  bukan website dibungkus, offline untuk lihat-lihat), Cara kerja/sistem
  (buka → pilih → isi form → WhatsApp pemilik → konfirmasi; pilihan
  offline/online server), contoh tampilan gratis tanpa kewajiban,
  penutup terima kasih. Tanpa harga, tanpa janji deadline.
- 2 varian template: Lengkap dan Singkat (pilihan di aplikasi,
  tersimpan), konsisten di tombol WhatsApp per hasil, Pesan Penawaran
  Siap Salin (bisa salin kedua versi), dan export TXT/Bagikan.
- Istilah otomatis per kategori hasil: kuliner menu/pesanan, penginapan
  kamar/reservasi, laundry layanan/antar jemput, kesehatan/kecantikan
  layanan/booking jadwal, toko produk/pesanan, jasa layanan/permintaan,
  wisata paket/reservasi, bengkel booking servis, rental booking sewa,
  pendidikan program/pendaftaran; tanpa kategori = istilah global.

### v1.1.2
- Template pesan penawaran (Lengkap dan Singkat) ditambah bagian
  *Teknologi*: diutamakan memakai bahasa Rust, bahasa/teknologi lain
  menyesuaikan kebutuhan, supaya hasilnya cepat, stabil, dan ringan.
- Ditambah juga bagian *Harga & custom*: harga mulai Rp250.000, bisa lebih mahal bila ada
  fitur penyesuaian tambahan dari klien; harga masih bisa nego,
  dibicarakan menyesuaikan kebutuhan dan budget usaha; tampilan bisa
  custom pakai logo sendiri, foto sendiri, isian dan kata-kata
  sendiri, warna serta layanan disesuaikan usaha pemilik.
- Konsisten di tombol WhatsApp per hasil, Pesan Penawaran Siap Salin,
  dan export TXT/Bagikan. Istilah otomatis per kategori, nama usaha/
  kategori/kota otomatis, contoh gratis tanpa kewajiban tetap.
  Tanpa janji deadline.

### v1.1.3
- Template pesan penawaran (Lengkap dan Singkat) kini menegaskan sistem
  tidak harus hanya melalui WhatsApp: pesanan/reservasi/booking bisa
  masuk ke WhatsApp pemilik, dikelola lewat panel admin, atau cara
  lain sesuai kebutuhan klien. Wording website, aplikasi, dan cara
  kerja disesuaikan, tidak dikunci hanya WhatsApp.
- Ditambah URL portofolio https://asdania77-oss.github.io/portfolio/
  untuk dikunjungi melihat-lihat contoh proyek dan mengetahui
  keterangan harga.
- Konsisten di tombol WhatsApp per hasil, Pesan Penawaran Siap Salin,
  dan export TXT/Bagikan. Detail website/aplikasi native/sistem
  offline-online, teknologi Rust cepat stabil ringan, harga mulai
  Rp250.000 bisa nego, custom logo/foto/isi/kata sendiri, contoh
  gratis tanpa kewajiban tetap. Tanpa janji deadline.
