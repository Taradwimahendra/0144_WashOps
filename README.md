# WashOps — Aplikasi Manajemen Pemesanan & Operasional Jasa Laundry

WashOps merupakan sistem mandiri (*self-contained product*) yang dikembangkan untuk menggantikan pencatatan manual pada UMKM *laundry*. WashOps memisahkan tampilan dan logika antarmuka di sisi perangkat Android menggunakan **Kotlin Jetpack Compose** serta pola **MVVM** dan menghubungkan melalui REST API ke **Backend** serta **cloud database Supabase (PostgreSQL)** untuk menyimpan dan mengolah data operasional. Sistem ini juga terhubung secara fungsional dengan aplikasi WhatsApp melalui mekanisme **Android Intent** untuk mendukung pengiriman struk digital serta notifikasi selesai dan layanan antar.

## Arsitektur Backend & Basis Data

Lapisan *backend* **WashOps** dirancang untuk menangani logika bisnis transaksi, autentikasi sesi kasir, dan penyimpanan data operasional secara terpusat:

* **Backend REST API (Node.js & Express.js):** Bertindak sebagai perantara (*middleware*) komunikasi data berformat JSON antara aplikasi Android (Retrofit) dengan layanan *cloud* Supabase, termasuk validasi *Bearer Token* (JWT) pada setiap endpoint terproteksi.
* **Cloud Database (Supabase PostgreSQL):** Menyimpan struktur basis data relasional yang terdiri dari 5 entitas utama (`users`, `pelanggan`, `layanan`, `pesanan`, dan `pembayaran`) untuk menjaga integritas data transaksi dan riwayat pembayaran.
* **Autentikasi & Keamanan (Supabase Auth):** Mengelola registrasi akun kasir, enkripsi kata sandi otomatis, penerbitan token sesi **JWT** secara *stateless*, serta pembatasan akses data operasional.

## Progres Proyek

### 1. Dokumentasi Spesifikasi (SRS)
- [x] **Bab 1 — Introduction**
  - *1.1 : Menetapkan tujuan dokumen SRS sebagai acuan pengembangan sistem kasir dan operasional UMKM laundry WashOps*
  - *1.2 : Menentukan standar penulisan kebutuhan fungsional, kebutuhan kinerja, serta penekanan istilah teknis dalam dokumen*
  - *1.3 : Menganalisis target pembaca dokumentasi beserta urutan pembacaan dokumentasi tiap bab*
  - *1.4 : Mengidentifikasi batasan ruang lingkup WashOps sebagai aplikasi Android self-contained untuk pencatatan pesanan, perhitungan biaya otomatis, pelacakan status cucian, rekap pembayaran, dan pengiriman nota/notifikasi via WhatsApp*
  - *1.5 : Mencantumkan referensi standar penyusunan SRS serta dokumentasi teknis pendukung (Android Jetpack Compose, Supabase, dan Android Intent)*
- [x] **Bab 2 — Overall Description**
  - *2.1 : Menjelaskan arsitektur yang menghubungkan aplikasi mobile Android (MVVM) dengan REST API Backend dan cloud database Supabase (PostgreSQL)*
  - *2.2 : Merangkum enam fungsi utama sistem (Autentikasi Kasir, Katalog Layanan, Data Pelanggan, Pencatatan & Pelacakan Pesanan, Pembayaran & Rekapitulasi, serta Struk Digital & Automasi WhatsApp)*
  - *2.3 : Menetapkan model pengguna tunggal yaitu Staf Kasir / Admin, beserta karakteristik kebutuhan operasionalnya di meja kasir*
  - *2.4 : Menentukan spesifikasi lingkungan operasi perangkat lunak dan perangkat keras (perangkat Android minimal Android 8.0, koneksi internet aktif, dan aplikasi WhatsApp terpasang)*
  - *2.5 : Mengidentifikasi batasan teknis sistem, antara lain tidak menggunakan WhatsApp Business API berbayar (Android Intent) dan tidak menyimpan database lokal (Room DB)*
  - *2.6 : Merencanakan dokumentasi pendukung penggunaan aplikasi seperti panduan operasional kasir dan README.md repositori*
  - *2.7 : Menjelaskan ketergantungan eksternal, seperti ketersediaan jaringan internet saat transaksi, layanan Supabase aktif, serta izin penyimpanan internal untuk pembuatan berkas struk*
- [x] **Bab 3 — System Features**
  - *Spesifikasi Kebutuhan Fungsional (FR-01 – FR-32): Menjabarkan stimulus/response sequences dan kebutuhan fungsional lengkap untuk 6 fitur utama (Autentikasi Kasir, Manajemen Katalog Layanan, Manajemen Data Pelanggan, Pencatatan & Pelacakan Pesanan, Pembayaran & Rekapitulasi Keuangan, serta Struk Digital & Automasi WhatsApp)*
  - *Pemodelan Alur Proses: Menyusun Activity Diagram (dengan swimlane Kasir, Aplikasi WashOps, Supabase, dan WhatsApp) serta Flowchart untuk setiap fitur*
  - *Perancangan Basis Data: Merancang Entity Relationship Diagram (ERD) dan skema tabel relasional (RAT) pada PostgreSQL Supabase*
- [x] **Bab 4 — External Interface Requirements**
  - *4.1 : Merancang spesifikasi antarmuka pengguna mobile berbasis Kotlin Jetpack Compose (halaman Login/Registrasi, Beranda, Katalog Layanan, Data Pelanggan, Form & Detail Pesanan, serta Rekapitulasi Keuangan)*
  - *4.2 : Menentukan kebutuhan antarmuka perangkat keras smartphone Android (layar sentuh, koneksi jaringan internet, dan media penyimpanan internal untuk berkas struk)*
  - *4.3 : Mendefinisikan integrasi perangkat lunak dengan REST API Backend (Node.js/Express), Supabase (Auth JWT & PostgreSQL), serta aplikasi WhatsApp via Android Intent (wa.me dan FileProvider)*
  - *4.4 : Menetapkan protokol komunikasi HTTP/HTTPS dengan pertukaran data format JSON serta otorisasi Bearer Token (JWT)*
- [x] **Bab 5 — Other Nonfunctional Requirements**
  - *5.1 Performance Requirements : Menetapkan standar waktu respons transaksi, pemuatan data dari REST API, dan pembuatan berkas struk digital agar operasional kasir berjalan cepat*
  - *5.2 Safety Requirements : Menentukan pencegahan kehilangan data transaksi dan validasi input untuk menghindari kesalahan perhitungan tagihan maupun nomor tujuan WhatsApp*
  - *5.3 Security Requirements : Menetapkan mekanisme keamanan autentikasi berbasis token JWT Supabase Auth, komunikasi terenkripsi HTTPS, dan pembatasan akses data operasional*
  - *5.4 Software Quality Attributes : Mendefinisikan atribut kualitas perangkat lunak meliputi usability (antarmuka ringkas untuk kasir), reliability, dan maintainability dengan arsitektur MVVM*
  - *5.5 Business Rules : Menetapkan aturan bisnis operasional laundry seperti alur status cucian berurutan, penomoran nota otomatis, dan syarat pelunasan sebelum pengiriman struk*
- [x] **Bab 6 — Other Requirements**
  - *6.1 Database & Storage Requirements : Menetapkan struktur penyimpanan cloud PostgreSQL pada Supabase dan pengelolaan direktori cache/internal perangkat untuk berkas struk sementara*
  - *6.2 Legal & Compliance Requirements : Memastikan kepatuhan terhadap privasi data pelanggan (nama, nomor WhatsApp, dan alamat) serta penggunaan Android Intent resmi tanpa melanggar ketentuan layanan WhatsApp*
  - *6.3 Appendix & Glossary : Melampirkan daftar istilah teknis, akronim sistem, dan referensi skema diagram pendukung*

### 2. Pengembangan Backend & Basis Data *(In Progress)*
- [x] **Perancangan & Migrasi Skema Supabase (PostgreSQL)**
  - *Inisialisasi proyek Supabase dan pembuatan draf tabel relasional (`users`, `pelanggan`, `layanan`, `pesanan`, dan `pembayaran`) beserta relasi Primary Key & Foreign Key (tahap penyesuaian struktur tabel).*
- [ ] **Implementasi REST API & Autentikasi JWT**
  - *Penyiapan endpoint CRUD operasional, integrasi Supabase Auth, dan konfigurasi keamanan akses data.*

## Fitur Utama

1. **Autentikasi Staf Kasir**
   Registrasi akun, login dengan token JWT dari Supabase Auth, serta manajemen sesi logout.
2. **Manajemen Katalog Layanan**
   Tambah, ubah, cari, dan hapus jenis layanan laundry beserta tarif dan satuan hitung (per kilogram).
3. **Manajemen Data Pelanggan**
   Simpan, cari, dan perbarui data pelanggan (nama, nomor WhatsApp, dan alamat) untuk transaksi berikutnya.
4. **Pencatatan & Pelacakan Pesanan**
   Pembuatan nomor nota otomatis, hitung total biaya (`harga/kg × berat`), pilihan ambil sendiri atau layanan antar, serta pembaruan status cucian (*Antre → Diproses → Sedang Diantar → Selesai*).
5. **Pembayaran & Rekapitulasi Keuangan**
   Pencatatan status pelunasan beserta waktu bayar, dan tampilan rekapitulasi total pendapatan.
6. **Struk Digital & Automasi WhatsApp**
   Pembuatan berkas struk ke penyimpanan internal perangkat serta pengiriman pesan status dan lampiran struk ke WhatsApp pelanggan via *Android Intent* dan `FileProvider`.
