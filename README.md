<a id="ruang-agunan"></a>

<p align="center">
  <img src="public/brand/ruang-agunan-icon.png" alt="Logo Ruang Agunan" width="112" />
</p>

<h1 align="center">Ruang Agunan</h1>

<p align="center"><strong>Sistem Informasi Pengelolaan Aset Agunan dan Penjualan Digital</strong></p>

<p align="center"><em>Prototipe aplikasi web yang menghubungkan pengelolaan aset, penjualan Harga Tetap, dan Lelang Tertutup berbasis Vickrey Auction dalam satu alur transaksi lintas unit.</em></p>

<p align="center">Tugas Akhir · Teknik Informatika · Universitas Sam Ratulangi</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15.5.15-000000?style=plastic&amp;logo=nextdotjs&amp;logoColor=white" alt="Next.js 15.5.15" />
  <img src="https://img.shields.io/badge/React-19.2.5-149ECA?style=plastic&amp;logo=react&amp;logoColor=white" alt="React 19.2.5" />
  <img src="https://img.shields.io/badge/TypeScript-5.9.3-3178C6?style=plastic&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 5.9.3" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4.19-38B2AC?style=plastic&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS 3.4.19" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=plastic&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Drizzle%20ORM-0.45.2-C5F74F?style=plastic&amp;logo=drizzle&amp;logoColor=111827" alt="Drizzle ORM 0.45.2" />
  <img src="https://img.shields.io/badge/Node.js-22-5FA04E?style=plastic&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js 22" />
  <img src="https://img.shields.io/badge/Better%20Auth-1.6.7-111827?style=plastic&amp;logo=betterauth&amp;logoColor=white" alt="Better Auth 1.6.7" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=plastic&amp;logo=docker&amp;logoColor=white" alt="Docker" />
</p>

<p align="center">
  <strong>Next.js & React</strong> untuk antarmuka dan layanan aplikasi · <strong>PostgreSQL & Drizzle</strong> untuk data relasional · <strong>Better Auth</strong> untuk autentikasi
</p>

<p align="center">
  <a href="#gambaran-sistem">📖 Ringkasan</a> ·
  <a href="#fitur-terbaru">✨ Fitur</a> ·
  <a href="#antarmuka-publik">🖥️ Antarmuka</a> ·
  <a href="#arsitektur">🧩 Tech Stack</a> ·
  <a href="#dokumentasi-sistem">📐 Desain Sistem</a> ·
  <a href="#performance-testing">📊 Pengujian</a> ·
  <a href="#disclaimer">⚠️ Disclaimer</a>
</p>

---

Ruang Agunan merupakan aplikasi web untuk mencatat aset agunan, memasarkan barang melalui Harga Tetap atau Lelang Tertutup berbasis Vickrey Auction, menangani pembayaran dan serah-terima, serta memantau operasional lintas unit.

Dokumentasi ini disesuaikan dengan implementasi pada repositori, termasuk pembayaran Harga Tetap melalui **Midtrans Snap**, pembatasan transaksi aktif, penyelesaian oleh Buyer, notifikasi perangkat, dan pelanggaran berjenjang. Galeri memuat **seluruh 68 tangkapan layar** dalam [`docs/Antarmuka Sistem`](docs/Antarmuka%20Sistem/): 26 gambar antarmuka berdasarkan peran, 15 gambar Harga Tetap terbaru, 18 gambar Lelang Tertutup beserta variasinya, 3 gambar pembatasan akun, dan 6 gambar arsip Harga Tetap.

> **Status proyek — Prototipe tugas akhir**<br />
> Ruang Agunan dikembangkan untuk penelitian, pengujian, dan demonstrasi dalam penyusunan tugas akhir. Aplikasi berjalan sebagai prototipe mandiri dan **belum terhubung dengan sistem maupun basis data internal lembaga mana pun**. Proyek ini bukan aplikasi operasional resmi atau layanan transaksi komersial.

Tangkapan layar merupakan rekaman skenario demonstrasi pada saat pengambilan; nominal, waktu, pengguna, dan status di dalamnya bukan data langsung dari aplikasi yang sedang berjalan.

## Daftar isi

1. [Gambaran sistem dan peran](#gambaran-sistem)
2. [Fitur dan aturan bisnis terbaru](#fitur-terbaru)
3. [Tech Stack, arsitektur, dan struktur proyek](#arsitektur)
4. [Dokumentasi analisis dan desain sistem](#dokumentasi-sistem)
5. [Alur proses menyeluruh](#alur-proses)
6. [Proses bisnis Harga Tetap — implementasi terbaru](#proses-harga-tetap)
7. [Proses bisnis Lelang Tertutup berbasis Vickrey Auction](#proses-lelang)
8. [Gagal bayar lelang, pelanggaran, dan pembatasan akun](#pembatasan-akun)
9. [Antarmuka Guest / Publik](#antarmuka-publik)
10. [Antarmuka Buyer](#antarmuka-buyer)
11. [Antarmuka Admin Unit](#antarmuka-admin)
12. [Antarmuka Superadmin](#antarmuka-superadmin)
13. [Performance Testing](#performance-testing)
14. [Arsip implementasi Harga Tetap lama](#arsip-lama)
15. [Konteks akademik dan batasan penggunaan](#disclaimer)

<a id="gambaran-sistem"></a>
## 1. Gambaran sistem dan peran

Sistem menghubungkan kegiatan operasional unit dengan pengalaman pembeli. Barang dicatat bersama identitas nasabah, kode SBG, spesifikasi, media, serta jatuh tempo. Setelah memenuhi ketentuan pemasaran, Admin Unit menerbitkan sesi penjualan. Buyer bertransaksi melalui katalog, sementara Superadmin memantau hasil lintas unit.

| Peran | Tanggung jawab |
| --- | --- |
| Guest (pengunjung publik) | Menelusuri katalog, membaca detail barang dan bantuan, mendaftar atau masuk. |
| Buyer (pembeli) | Menyimpan wishlist, membeli Harga Tetap, mengikuti lelang, membayar, mengonfirmasi transaksi selesai, serta membaca notifikasi dan riwayat pelanggaran. |
| Admin Unit | Mengelola barang dan pemasaran unit sendiri, memproses pembayaran lelang, mengunggah bukti serah-terima, serta membaca laporan dan riwayat. |
| Superadmin | Mengelola unit, rekening, Admin Unit dan akun Superadmin; memantau transaksi, barang, laporan, serta pelanggaran lintas unit. |

Pendaftaran publik ditujukan bagi Buyer. Akun pengelola mengikuti pembagian peran dan kewenangan masing-masing.

<a id="fitur-terbaru"></a>
## 2. Fitur dan aturan bisnis terbaru

| Modul | Perilaku yang tersedia |
| --- | --- |
| Katalog | Pencarian dan filter barang, detail media dan spesifikasi, identitas unit, status ketersediaan, Harga Tetap dan Lelang Tertutup. |
| Inventaris | Pencatatan dan koreksi data barang/nasabah, media, jatuh tempo, perpanjangan, penebusan, jaminan kembali, pemasaran, serta riwayat perubahan. |
| Harga Tetap | Proses pembelian melalui Midtrans Snap; reservasi pembayaran 15 menit; satu tagihan Harga Tetap aktif per Buyer dan perlindungan barang dari klaim bersamaan. |
| Lelang Tertutup | Penawaran privat selama sesi aktif, pembatasan mengikuti sesi lain saat masih memiliki penawaran aktif, penentuan pemenang dan harga bayar setelah batas waktu. |
| Pembayaran lelang | Unggah bukti transfer untuk diverifikasi/ditolak Admin Unit, atau konfirmasi pembayaran langsung oleh Admin Unit. |
| Penyelesaian | Pembayaran lunas dilanjutkan bukti serah-terima dari Admin Unit dan konfirmasi selesai oleh Buyer; penyelesaian otomatis tersedia setelah tenggang 3 hari sejak bukti diunggah. |
| Notifikasi | Pusat notifikasi sesuai peran, penanda belum dibaca, tandai semua dibaca, dan Web Push setelah pengguna memberi izin perangkat. |
| Laporan | Ringkasan nilai dan volume transaksi, tren Harga Tetap dan Lelang Tertutup, filter periode, serta monitoring unit. |
| Pelanggaran | Riwayat gagal bayar lelang lintas unit, eskalasi pembatasan akun, dan informasi masa pembatasan. |
| Nota | Halaman nota transaksi untuk Buyer dan pengelola dengan tampilan siap cetak. |

**Makna status transaksi:** `menunggu_pembayaran` menunjukkan tagihan aktif; `bukti_diunggah` merupakan tahap pemeriksaan bukti pada alur pembayaran manual lelang; `lunas` berarti pembayaran sudah sah, tetapi penyelesaian serah-terima masih perlu dipantau; `selesai` berarti transaksi telah dituntaskan. Pembayaran gagal dan bukti ditolak ditampilkan sebagai kondisi tersendiri. Karena itu, **pembayaran berhasil tidak langsung berarti Buyer sudah menyelesaikan transaksi**.

Harga Tetap terbaru menggunakan konfirmasi pembayaran dari server Midtrans. Admin Unit tidak lagi memverifikasi bukti transfer manual untuk transaksi Harga Tetap Midtrans. Konfirmasi pada browser memperbarui tampilan, sedangkan status pembayaran berasal dari pemeriksaan server. Galeri implementasi lama tetap tersedia pada bagian arsip.

<a id="arsitektur"></a>
## 3. Tech Stack, arsitektur, dan struktur proyek

Next.js App Router menangani halaman dan API. Komponen tampilan memanggil layanan bisnis, sementara Drizzle ORM mengakses PostgreSQL. Better Auth menyediakan sesi dan autentikasi; pemeriksaan peran dan unit diterapkan pada jalur yang memerlukan otorisasi.

### 3.1 Tech Stack

Badge di bagian atas menampilkan versi paket yang dikunci dalam [`package-lock.json`](package-lock.json), serta Node.js 22 sesuai Dockerfile. Versi server PostgreSQL dan Docker Engine tidak dikunci di repositori, sehingga badgenya hanya menampilkan nama dan logo.

Tabel berikut merangkum teknologi antarmuka, layanan server, dan penyimpanan data. Versi paket mengikuti [`package-lock.json`](package-lock.json), sehingga konsisten dengan badge. Batas versi dependensi pengembangan dideklarasikan pada [`package.json`](package.json).

| Lapisan | Teknologi / versi terkunci | Penggunaan dalam proyek |
| --- | --- | --- |
| Runtime | Node.js 22 Alpine pada Dockerfile | Menjalankan build dan server aplikasi. |
| Framework full-stack | Next.js `15.5.15` | App Router, Server Components, halaman, layout, dan route handler API. |
| Antarmuka | React dan React DOM `19.2.5` | Komponen UI, interaksi pengguna, dan render halaman. |
| Bahasa | TypeScript `5.9.3` | Tipe data untuk komponen, kontrak API, layanan, dan skema. |
| Styling | Tailwind CSS `3.4.19` | Utility class, layout responsif, dan konsistensi tampilan. |
| Varian komponen | class-variance-authority `0.7.1` | Mendefinisikan varian gaya komponen UI. |
| Penggabungan class | clsx `2.1.1`, tailwind-merge `3.5.0` | Menyusun class kondisional dan menyelesaikan konflik utility Tailwind. |
| Ikon | lucide-react `0.511.0` | Ikon navigasi, status, dan tindakan pada antarmuka. |
| Database | PostgreSQL | Menyimpan akun, unit, barang, pemasaran, bid, transaksi, dan notifikasi. Versi server bergantung pada lingkungan database. |
| ORM | Drizzle ORM `0.45.2` | Definisi skema, query bertipe, dan akses data relasional. |
| Driver database | pg `8.20.0` | Koneksi PostgreSQL dari server Node.js dan skrip operasional. |
| Autentikasi | Better Auth dan @better-auth/drizzle-adapter `1.6.7` | Autentikasi dan sesi dengan penyimpanan melalui adapter Drizzle. |
| PDF dan tangkapan elemen | jsPDF `4.2.1`, html2canvas `1.4.1` | Mendukung pembuatan dokumen PDF dan pengubahan elemen tampilan menjadi gambar. |
| Pencetakan | Browser print | Mencetak halaman nota transaksi. |

### 3.2 Tooling pengembangan dan pengujian

| Kategori | Teknologi / versi terkunci | Kegunaan |
| --- | --- | --- |
| Build CSS | PostCSS `8.5.10`, Autoprefixer `10.5.0` | Memproses CSS dan menambahkan prefix sesuai target browser. |
| Pengelolaan skema | drizzle-kit `0.31.10` | Menghasilkan migrasi, menyinkronkan skema, dan membuka Drizzle Studio. |
| Eksekusi skrip TypeScript | tsx `4.21.0` | Menjalankan skrip migrasi, perbaikan, dan skenario data. |
| Pengujian UI | @testing-library/react `16.3.2`, @testing-library/dom `10.4.1` | Menguji komponen melalui elemen dan perilaku antarmuka. |
| Simulasi interaksi | @testing-library/user-event `14.6.1` | Mensimulasikan tindakan pengguna pada pengujian UI. |
| Assertion DOM | @testing-library/jest-dom `6.9.1` | Menambahkan matcher untuk kondisi elemen DOM. |
| Lingkungan DOM | jsdom `26.1.0` | Menyediakan lingkungan DOM untuk pengujian di Node.js. |
| Analisis kode | ESLint `9.39.4`, eslint-config-next `15.5.15` | Dependency analisis statis dan aturan Next.js dalam proyek. |
| Definisi tipe | @types/node, @types/react, @types/react-dom, @types/pg | Definisi TypeScript untuk runtime dan pustaka terkait. |
| Pengelolaan dependensi | npm dan package-lock.json | Menjaga konsistensi versi dependensi proyek. |

### 3.3 Arsitektur aplikasi

| Lapisan | Tanggung jawab |
| --- | --- |
| Presentasi | Halaman dan komponen sesuai peran untuk katalog, administrasi, transaksi, dan monitoring. |
| Layanan aplikasi | Menjalankan aturan inventaris, pemasaran, hasil lelang, pembayaran, dan penyelesaian transaksi. |
| Akses data | Mengelola query dan relasi data melalui Drizzle ORM serta PostgreSQL. |
| Identitas dan akses | Menyediakan sesi pengguna serta pembatasan kewenangan menurut peran dan unit. |

Pemisahan lapisan membantu menjaga konsistensi aturan bisnis antara antarmuka Buyer, operasional Admin Unit, dan monitoring Superadmin. Rincian konfigurasi lingkungan dan prosedur operasional tidak dicantumkan dalam dokumentasi publik ini.

### 3.4 Struktur proyek

Struktur kode disusun berdasarkan area akses pengguna dan tanggung jawab modul. Pohon berikut menampilkan direktori utama serta subdirektori yang relevan untuk memahami implementasi dan artefak penelitian.

```text
.
├── app/
│   ├── (auth)/
│   ├── (public)/
│   ├── (user)/
│   ├── admin/
│   ├── superadmin/
│   └── api/
├── components/
│   ├── ui/
│   ├── shared/
│   ├── layout/
│   ├── auth/
│   ├── public/
│   ├── buyer/
│   ├── admin/
│   ├── admin-unit/
│   └── superadmin/
├── lib/
│   ├── auth/
│   ├── contracts/
│   ├── db/
│   ├── services/
│   ├── buyer/
│   ├── admin-unit/
│   └── superadmin/
├── drizzle/
├── public/
├── scripts/
├── tests/
└── docs/
    ├── Kerangka Berpikir/
    ├── Use Case/
    ├── Activity Diagram/
    ├── Sequence Diagram/
    ├── Flowchart/
    ├── Database/
    ├── Antarmuka Sistem/
    └── Performance Testing/
```

**Tanggung jawab direktori**

| Direktori | Tanggung jawab dan cakupan |
| --- | --- |
| [`app/`](app/) | Mendefinisikan halaman, layout, dan route handler. Grup `(auth)`, `(public)`, dan `(user)` mengelompokkan autentikasi, akses publik, dan area Buyer; `admin/` serta `superadmin/` memuat area pengelola, sedangkan `api/` menyediakan endpoint aplikasi. |
| [`components/`](components/) | Menyimpan komponen antarmuka. `ui/`, `shared/`, dan `layout/` mendukung penggunaan ulang elemen tampilan; subdirektori peran memuat komponen untuk konteks pengguna masing-masing. |
| [`lib/`](lib/) | Menampung logika pendukung aplikasi, layanan bisnis, kontrak data, autentikasi, dan akses database. Modul peran serta domain bisnis memisahkan kebutuhan katalog, inventaris, dan transaksi. |
| [`drizzle/`](drizzle/) | Menyimpan berkas migrasi SQL dan metadata migrasi untuk mencatat evolusi skema database. Definisi skema aplikasi berada di `lib/db/`. |
| [`public/`](public/) | Menyediakan aset yang dapat diakses browser, termasuk identitas visual, ikon, dan media aplikasi. |
| [`scripts/`](scripts/) | Menyimpan skrip pendukung migrasi, pemeliharaan data, serta proses server aplikasi. |
| [`tests/`](tests/) | Memuat pengujian aturan bisnis, layanan, route handler, dan komponen antarmuka untuk memeriksa perilaku serta mencegah regresi. |
| [`docs/`](docs/) | Menghimpun artefak penelitian dan rekayasa perangkat lunak, dari kerangka berpikir dan pemodelan sistem hingga dokumentasi antarmuka serta evaluasi performa. |

**Hubungan dengan arsitektur.** `app/` dan `components/` membentuk lapisan presentasi; `app/api/` menyediakan antarmuka layanan HTTP; sedangkan modul dalam `lib/` mendukung aturan bisnis dan akses data. `drizzle/` mendokumentasikan perubahan skema, `tests/` memverifikasi perilaku implementasi, dan `docs/` menjelaskan landasan analisis, rancangan, serta evaluasinya.

Pohon direktori ini merupakan ringkasan struktur, bukan inventaris seluruh berkas. Nama dalam tanda kurung pada `app/` merupakan *route group* Next.js untuk pengorganisasian halaman dan tidak menjadi segmen URL. Pembatasan akses tetap diterapkan melalui pemeriksaan sesi, peran, dan unit pada implementasi aplikasi.

<a id="dokumentasi-sistem"></a>
## 4. Dokumentasi analisis dan desain sistem

Dokumentasi disusun dari dasar penelitian dan kebutuhan pengguna, dilanjutkan pemodelan perilaku, interaksi antarkomponen, serta rancangan data. Urutan ini menghubungkan kebutuhan bisnis dengan implementasi yang ditampilkan pada galeri antarmuka.

| Artefak | Pertanyaan yang dijawab |
| --- | --- |
| Kerangka Berpikir | Bagaimana tahapan penelitian dan pengembangan disusun? |
| Use Case | Siapa yang menggunakan sistem dan layanan apa yang tersedia? |
| Activity Diagram | Bagaimana aktivitas dan keputusan dalam suatu proses berlangsung? |
| Sequence Diagram | Bagaimana komponen saling berinteraksi untuk menyelesaikan skenario? |
| Flowchart | Bagaimana percabangan proses bisnis utama dirangkum? |
| Database | Bagaimana entitas dan relasi data dimodelkan? |

Buka panah pada setiap kelompok untuk menampilkan seluruh diagram langsung di halaman ini. Klik gambar untuk melihat ukuran aslinya; tautan PDF tetap tersedia pada artefak yang memilikinya.

**Panduan pembacaan.** Penjelasan tiap diagram memuat tujuan, alur atau hubungan utama, dan hasil yang diharapkan. Pada Activity Diagram, swimlane menunjukkan pembagian tanggung jawab dan simpul keputusan menunjukkan cabang kondisi. Pada Sequence Diagram, lifeline mewakili pelaku atau komponen, pesan dibaca dari atas ke bawah, dan fragmen `alt` menunjukkan skenario alternatif. Diagram merupakan abstraksi desain; langkah yang diringkas tidak selalu berarti seluruh detail implementasi ditampilkan.

### 4.1 Kerangka Berpikir

Menjelaskan urutan penelitian dari pengumpulan data, pengembangan sistem, hingga penyusunan laporan.

<details>
<summary>Lihat diagram Kerangka Berpikir</summary>

#### Kerangka Berpikir

**Tujuan.** Diagram merangkum tahapan penelitian yang mendasari pengembangan Ruang Agunan, sehingga hubungan antara pengumpulan data, pembangunan aplikasi, dan penyusunan laporan dapat ditelusuri.

**Tahapan.** Penelitian dimulai dengan observasi, wawancara, dan studi literatur. Hasilnya menjadi masukan bagi pengembangan dengan metode Waterfall yang mencakup analisis kebutuhan, perancangan, implementasi, pengujian, serta produksi dan pemeliharaan. Rangkaian kegiatan kemudian didokumentasikan dalam laporan penelitian.

**Keterkaitan.** Use Case menjabarkan kebutuhan aktor; Activity Diagram dan Sequence Diagram menjelaskan perilaku sistem; rancangan database mendukung implementasi; hasil pengujian menjadi bahan evaluasi. Diagram ini menyajikan urutan metodologis, bukan jadwal pelaksanaan atau bukti bahwa seluruh kegiatan pemeliharaan telah selesai.

![Kerangka Berpikir](docs/Kerangka%20Berpikir/Kerangka%20Berpikir.png)


</details>

### 4.2 Use Case

Memetakan aktor dan layanan sistem sehingga cakupan kebutuhan setiap peran dapat ditinjau sebelum membaca alur implementasi.

<details>
<summary>Lihat diagram Use Case</summary>

- [Use Case Ruang Agunan (PDF)](docs/Use%20Case/Use%20Case%20Ruang%20Agunan.pdf)

#### Use Case Ruang Agunan

**Tujuan.** Diagram menetapkan batas fungsi aplikasi dan hubungan layanan dengan lima aktor: Guest, Buyer, Admin Unit, Superadmin, dan Scheduler System. Scheduler mewakili pemicu otomatis, bukan peran akun pengguna.

**Pembagian kewenangan.** Guest mengakses katalog, bantuan, registrasi, dan login. Buyer mengelola wishlist, mengajukan pembelian atau penawaran, menindaklanjuti transaksi, serta membaca status akun. Admin Unit menangani barang, sesi penjualan, transaksi, dan riwayat unit. Superadmin mengelola organisasi dan akun internal serta memantau unit. Scheduler menangani proses berbasis waktu, termasuk hasil lelang dan batas pembayaran.

**Pembacaan relasi.** Relasi `include` menyatakan fungsi yang menjadi bagian suatu layanan, sedangkan `extend` menunjukkan perilaku tambahan pada kondisi tertentu, misalnya menyimpan barang ke wishlist saat menelusuri katalog. Use Case menjelaskan cakupan kebutuhan; urutan pelaksanaannya dijabarkan pada Activity Diagram dan Sequence Diagram.

![Use Case Ruang Agunan](docs/Use%20Case/Use%20Case%20Ruang%20Agunan.png)


</details>

### 4.3 Activity Diagram

Menggambarkan aktivitas, pembagian tanggung jawab, keputusan, dan jalur alternatif dalam proses aplikasi.

<details>
<summary>Lihat diagram Activity Diagram</summary>

- [Activity Diagram Lengkap Ruang Agunan (PDF)](docs/Activity%20Diagram/Activity%20Diagram%20Lengkap%20Ruang%20Agunan.pdf)

#### Activity Diagram Lengkap Ruang Agunan

**Tujuan.** Diagram menggabungkan aktivitas utama sebagai peta navigasi perilaku aplikasi, mulai dari akses pengguna sampai pengelolaan unit, transaksi, dan pemantauan.

**Alur.** Aktivitas dikelompokkan menurut pelaku dan proses, sehingga pembaca dapat mengenali perpindahan tanggung jawab antara pengguna dan sistem. Titik keputusan memperlihatkan bahwa kelanjutan proses bergantung pada validasi, status akun, keadaan barang, atau hasil transaksi.

**Keterkaitan.** Diagram lengkap digunakan untuk membaca hubungan antarmodul. Detail kondisi dan hasil setiap proses dijelaskan melalui diagram khusus di bawah, sehingga alur keseluruhan tidak perlu dibaca sebagai satu rangkaian tindakan yang wajib dilakukan oleh semua peran.

![Activity Diagram Lengkap Ruang Agunan](docs/Activity%20Diagram/Activity%20Diagram%20Lengkap%20Ruang%20Agunan.png)

#### Activity Diagram Login

**Tujuan.** Diagram menjelaskan pemeriksaan akses sebelum pengguna memasuki area sesuai perannya.

**Alur dan keputusan.** Pengguna memasukkan identitas akun dan kata sandi, kemudian sistem memvalidasi data tersebut. Kredensial yang tidak valid menghasilkan pesan kesalahan. Untuk akun yang valid, sistem memeriksa status dan peran; Buyer dengan penangguhan Level 3 menerima informasi pembatasan, sedangkan akun yang diizinkan diarahkan ke dashboard Buyer, Admin Unit, atau Superadmin.

**Hasil.** Proses menghasilkan akses sesuai kewenangan atau penolakan yang disertai informasi relevan. Pemisahan validasi kredensial dan status akun menunjukkan bahwa data login yang benar belum tentu berarti akun sedang diizinkan masuk.

![Activity Diagram Login](docs/Activity%20Diagram/Activity%20Diagram%20Login.png)

#### Activity Diagram Manajemen Unit dan Akun Admin Unit

**Tujuan.** Diagram menggambarkan kegiatan Superadmin dalam menyiapkan unit operasional dan akun pengelolanya.

**Alur dan keputusan.** Superadmin membuka manajemen unit, memilih penambahan atau pengelolaan, lalu mengisi atau memperbarui data unit beserta akun Admin Unit. Sistem memvalidasi masukan sebelum menyimpan perubahan. Data yang tidak valid dikembalikan sebagai pesan kesalahan agar diperbaiki; data valid dilanjutkan ke penyimpanan dan pembaruan daftar.

**Hasil.** Informasi unit dan penugasan admin tersedia untuk kegiatan operasional. Validasi sebelum penyimpanan membantu menjaga konsistensi identitas unit serta keterkaitan akun dengan unit yang dikelolanya.

![Activity Diagram Manajemen Unit dan Akun Admin Unit](docs/Activity%20Diagram/Activity%20Diagram%20Manajemen%20Unit%20dan%20Akun%20Admin%20Unit.png)

#### Activity Diagram Monitoring Unit oleh Superadmin

**Tujuan.** Diagram menjelaskan peninjauan performa lintas unit oleh Superadmin tanpa menjalankan tindakan operasional atas barang.

**Alur dan keputusan.** Sistem menyajikan ringkasan setelah halaman monitoring dibuka. Superadmin memilih periode atau unit untuk memperoleh perbandingan yang relevan. Jika diperlukan pemeriksaan lebih lanjut, pengguna membuka detail unit yang memuat performa, barang, dan penjualan; jika tidak, proses tetap berada pada daftar perbandingan.

**Hasil.** Superadmin memperoleh informasi dari tingkat ringkasan menuju detail. Pola ini mendukung pengawasan dan penelusuran transaksi sambil mempertahankan pemisahan antara fungsi monitoring dan pengelolaan operasional Admin Unit.

![Activity Diagram Monitoring Unit oleh Superadmin](docs/Activity%20Diagram/Activity%20Diagram%20Monitoring%20Unit%20oleh%20Superadmin.png)

#### Activity Diagram Pelanggaran dan Pembatasan Akun

**Tujuan.** Diagram menunjukkan penanganan pemenang lelang yang tidak memenuhi kewajiban pembayaran dalam batas 24 jam.

**Alur.** Sistem mendeteksi keterlambatan, memeriksa riwayat pelanggaran, lalu menentukan pembatasan sesuai ketentuan eskalasi. Buyer menerima informasi level dan fitur yang terdampak. Setelah masa pembatasan berakhir, akses yang sebelumnya dibatasi dapat dipulihkan sesuai status akun.

**Hasil dan batasan.** Riwayat kejadian menjadi dasar penelusuran, sedangkan pembatasan mengendalikan akses selama periode tertentu. Akhir masa pembatasan tidak menghapus riwayat pelanggaran. Kebijakan level dan durasinya dijelaskan pada bagian pelanggaran; kegagalan pembayaran Harga Tetap tidak disamakan dengan gagal bayar pemenang lelang.

![Activity Diagram Pelanggaran dan Pembatasan Akun](docs/Activity%20Diagram/Activity%20Diagram%20Pelanggaran%20dan%20Pembatasan%20Akun.png)

#### Activity Diagram Pembelian Barang Harga Tetap

**Tujuan.** Diagram memisahkan tanggung jawab Buyer, Sistem, dan Admin Unit pada pembelian dengan nominal yang telah ditetapkan.

**Alur dan keputusan.** Sistem memeriksa ketersediaan barang, pembatasan akun, dan pembayaran aktif sebelum pembelian dilanjutkan. Buyer yang memenuhi syarat memperoleh transaksi, memilih metode, dan membayar melalui payment gateway dalam batas 15 menit. Pembayaran gagal atau melewati tenggat mengakhiri proses pembelian dan memungkinkan barang tersedia kembali; pembayaran berhasil dilanjutkan ke serah-terima.

**Hasil.** Admin Unit mengunggah dokumentasi serah-terima, kemudian Buyer mengonfirmasi penerimaan agar transaksi selesai. Pembayaran berhasil dan penyelesaian transaksi merupakan tahap yang berbeda. Diagram menekankan alur konfirmasi Buyer; ketentuan penyelesaian otomatis aplikasi dijelaskan pada bagian proses transaksi.

![Activity Diagram Pembelian Barang Harga Tetap](docs/Activity%20Diagram/Activity%20Diagram%20Pembelian%20Barang%20Harga%20Tetap.png)

#### Activity Diagram Pembelian Barang Lelang Tertutup

**Tujuan.** Diagram menjelaskan proses penawaran hingga penyelesaian pembelian pada sesi Lelang Tertutup.

**Alur dan keputusan.** Buyer membaca informasi barang dan aturan sebelum mengajukan nominal penawaran. Sistem memeriksa kelayakan penawaran dan memproses hasil setelah sesi berakhir. Ketersediaan penawaran valid menentukan apakah sesi memiliki pemenang; hasil kemudian menjadi dasar kewajiban pembayaran.

**Hasil.** Pemenang menindaklanjuti pembayaran, Admin Unit mengonfirmasi pembayaran yang sah dan mendokumentasikan serah-terima, lalu Buyer mengonfirmasi penyelesaian. Cabang gagal bayar mengarah pada pencatatan pelanggaran. Perhitungan harga bayar dan variasi hasil Vickrey dijelaskan lebih rinci pada bagian proses lelang.

![Activity Diagram Pembelian Barang Lelang Tertutup](docs/Activity%20Diagram/Activity%20Diagram%20Pembelian%20Barang%20Lelang%20Tertutup.png)


</details>

### 4.4 Sequence Diagram

Menjelaskan urutan interaksi aktor, antarmuka, layanan, dan penyimpanan data untuk setiap skenario utama.

<details>
<summary>Lihat diagram Sequence Diagram</summary>

#### Sequence Diagram Kelola Unit dan Akun Admin Unit

**Tujuan.** Diagram memusatkan perhatian pada pertukaran data saat Superadmin menggunakan formulir penambahan atau pengelolaan unit dan akun admin.

**Urutan interaksi.** Frontend meminta daftar melalui backend, lalu backend mengambil data dari database. Setelah Superadmin mengirim perubahan, backend memeriksa identitas unit dan data akun. Cabang alternatif membedakan masukan yang ditolak karena tidak valid atau telah digunakan dengan masukan yang dapat disimpan.

**Hasil.** Frontend menampilkan kesalahan untuk diperbaiki atau daftar terbaru setelah penyimpanan. Diagram ini melengkapi diagram manajemen di bawah dengan penekanan pada proses formulir dan validasi, bukan menggambarkan modul aplikasi yang terpisah.

![Sequence Diagram Kelola Unit dan Akun Admin Unit](docs/Sequence%20Diagram/Sequence%20Diagram%20Kelola%20Unit%20dan%20Akun%20Admin%20Unit.png)

#### Sequence Diagram Login

**Tujuan.** Diagram memperlihatkan urutan autentikasi antara Pengguna, Frontend, Backend, dan Database.

**Urutan interaksi.** Frontend mengirim data login kepada backend. Backend memeriksa kredensial, status, serta peran berdasarkan data tersimpan. Fragmen alternatif membedakan kredensial tidak valid, Buyer yang sedang ditangguhkan, dan akun yang dapat masuk. Pada alur berhasil, sesi dibuat sebelum hasil autentikasi dikembalikan.

**Hasil.** Frontend menampilkan pesan penolakan atau dashboard sesuai peran. Diagram menegaskan bahwa antarmuka menyajikan hasil pemeriksaan; keputusan akses berada pada proses autentikasi server.

![Sequence Diagram Login](docs/Sequence%20Diagram/Sequence%20Diagram%20Login.png)

#### Sequence Diagram Manajemen Unit dan Akun Admin Unit

**Tujuan.** Diagram menyajikan rangkaian layanan manajemen unit, rekening, dan akun Admin Unit dari pembacaan data sampai pembaruan.

**Urutan interaksi.** Backend mengambil data organisasi untuk ditampilkan kepada Superadmin. Setelah formulir diisi, data dikirim kembali untuk divalidasi, termasuk identitas unit tujuan dan informasi akun. Cabang validasi mencegah penyimpanan data yang tidak memenuhi ketentuan; pada jalur berhasil, perubahan tersimpan dan hasilnya dikirim ke frontend.

**Hasil.** Daftar yang ditampilkan mencerminkan hasil penyimpanan. Pemisahan proses baca, validasi, dan tulis membantu pembaca menelusuri tanggung jawab tiap lapisan serta lokasi penanganan kegagalan.

![Sequence Diagram Manajemen Unit dan Akun Admin Unit](docs/Sequence%20Diagram/Sequence%20Diagram%20Manajemen%20Unit%20dan%20Akun%20Admin%20Unit.png)

#### Sequence Diagram Monitoring Unit oleh Superadmin

**Tujuan.** Diagram menjelaskan pengambilan dan penyajian data monitoring secara bertahap.

**Urutan interaksi.** Frontend meminta ringkasan lintas unit, backend mengambil agregat operasional, lalu hasilnya ditampilkan kepada Superadmin. Perubahan filter periode atau unit memicu permintaan data perbandingan. Fragmen alternatif menunjukkan pengambilan detail hanya ketika Superadmin memilih unit tertentu.

**Hasil.** Ringkasan dan detail disajikan sesuai konteks peninjauan. Skenario bersifat baca-saja: interaksi monitoring tidak dimaksudkan untuk memperbarui barang atau menyelesaikan transaksi operasional unit.

![Sequence Diagram Monitoring Unit oleh Superadmin](docs/Sequence%20Diagram/Sequence%20Diagram%20Monitoring%20Unit%20oleh%20Superadmin.png)

#### Sequence Diagram Pelanggaran dan Pembatasan Akun

**Tujuan.** Diagram menjabarkan koordinasi pemrosesan otomatis, backend, penyimpanan, dan antarmuka saat kewajiban pembayaran lelang tidak dipenuhi.

**Urutan interaksi.** Pemrosesan waktu memicu pemeriksaan transaksi yang melewati tenggat. Sistem mencatat gagal bayar dan pelanggaran, membaca riwayat, lalu menerapkan level serta durasi pembatasan. Cabang level membedakan pembatasan lelang, pembatasan pembelian baru, dan penangguhan login.

**Hasil.** Buyer menerima status pembatasan sesuai kondisinya. Pemeriksaan masa berlaku memungkinkan pemulihan akses setelah pembatasan berakhir, sementara riwayat tetap tersedia untuk audit. Diagram menggambarkan koordinasi fungsi secara konseptual tanpa memaparkan konfigurasi pengoperasiannya.

![Sequence Diagram Pelanggaran dan Pembatasan Akun](docs/Sequence%20Diagram/Sequence%20Diagram%20Pelanggaran%20dan%20Pembatasan%20Akun.png)

#### Sequence Diagram Pembelian Barang Harga Tetap

**Tujuan.** Diagram memperlihatkan koordinasi Buyer, Frontend, Backend, Scheduler System, Database, dan Admin Unit dalam siklus pembelian Harga Tetap.

**Urutan interaksi.** Backend memeriksa ketersediaan, pembatasan akun, dan pembayaran aktif sebelum menyimpan transaksi serta reservasi. Pilihan metode pembayaran diteruskan untuk memperoleh instruksi. Fragmen alternatif memisahkan pembayaran gagal, batas waktu berakhir, dan pembayaran berhasil; dua kondisi pertama melepaskan reservasi sesuai pemrosesan status.

**Hasil.** Setelah pembayaran sah, Admin Unit mengirim bukti serah-terima dan Buyer mengonfirmasi selesai. Scheduler pada diagram mewakili penanganan kondisi berbasis waktu. Integrasi gateway diringkas sebagai bagian proses pembayaran; keputusan status sah tetap mengikuti pemeriksaan server, bukan konfirmasi tampilan browser semata.

![Sequence Diagram Pembelian Barang Harga Tetap](docs/Sequence%20Diagram/Sequence%20Diagram%20Pembelian%20Barang%20Harga%20Tetap.png)

#### Sequence Diagram Pembelian Lelang Tertutup

**Tujuan.** Diagram menelusuri pertukaran pesan dari pengajuan bid sampai pembayaran dan penyelesaian transaksi pemenang.

**Urutan interaksi.** Backend memvalidasi nominal terhadap harga dasar dan menyimpan penawaran valid tanpa membukanya pada tampilan selama sesi aktif. Setelah sesi berakhir, pemrosesan hasil membedakan lelang tanpa penawaran valid dan lelang yang menghasilkan pemenang. Penetapan hasil Vickrey diikuti pembuatan kewajiban pembayaran dengan batas 24 jam.

**Hasil dan alternatif.** Pembayaran yang disahkan Admin Unit dilanjutkan dengan bukti serah-terima serta konfirmasi selesai oleh Buyer. Jika batas pembayaran terlewati, sistem mencatat gagal bayar dan pelanggaran sesuai kebijakan. Urutan tersebut memperlihatkan bahwa penawaran tersimpan, kemenangan, pembayaran, dan penyelesaian adalah peristiwa yang berbeda.

![Sequence Diagram Pembelian Lelang Tertutup](docs/Sequence%20Diagram/Sequence%20Diagram%20Pembelian%20Lelang%20Tertutup.png)

#### Sequence Diagram Pengelolaan Barang

**Tujuan.** Diagram menjelaskan interaksi Admin Unit dengan lapisan aplikasi saat mengelola siklus hidup barang.

**Urutan interaksi.** Daftar barang dibaca melalui backend dan database. Pilihan tindakan membentuk cabang penambahan barang, perpanjangan, penebusan, atau pemasaran. Perpanjangan memperbarui jatuh tempo beserta riwayatnya; penebusan mengubah status barang; pemasaran diawali pemeriksaan status dan jatuh tempo sebelum sesi penjualan dibuat.

**Hasil.** Perubahan yang diterima ditampilkan kembali sebagai data terbaru, sedangkan pemasaran yang belum memenuhi syarat ditolak. Diagram membantu menelusuri keterkaitan perubahan inventaris dengan riwayat dan pembentukan sesi penjualan.

![Sequence Diagram Pengelolaan Barang](docs/Sequence%20Diagram/Sequence%20Diagram%20Pengelolaan%20Barang.png)


</details>

### 4.5 Flowchart

Merangkum percabangan proses bisnis utama serta menyediakan referensi simbol yang digunakan dalam diagram.

<details>
<summary>Lihat diagram Flowchart</summary>

#### Flowchart Proses Bisnis Utama

**Tujuan.** Flowchart merangkum hubungan inventaris, pemilihan mekanisme penjualan, pembayaran, dan penyelesaian dalam satu model proses bisnis.

**Percabangan utama.** Barang yang memenuhi syarat diteruskan ke Harga Tetap atau Lelang Tertutup. Harga Tetap memakai reservasi dan pembayaran berbatas waktu 15 menit; lelang memerlukan penawaran valid, penentuan hasil Vickrey, serta pembayaran pemenang dalam 24 jam. Cabang tanpa penawaran, pembelian tidak memenuhi syarat, dan pembayaran gagal memiliki tindak lanjut yang berbeda.

**Penyatuan alur.** Kedua jalur berhasil bertemu pada serah-terima oleh Admin Unit, konfirmasi penerimaan Buyer, dan pencatatan transaksi selesai. Gagal bayar lelang mengarah pada pelanggaran, sedangkan pembayaran Harga Tetap yang gagal melepaskan reservasi tanpa diperlakukan sebagai pelanggaran pemenang lelang.

![Flowchart Proses Bisnis Utama](docs/Flowchart/Flowchart%20Proses%20Bisnis%20Utama.png)

#### Simbol-Simbol Flowchart (1)

**Penghubung / connector.** Lingkaran menandai sambungan alur ke bagian lain pada diagram yang sama. Simbol ini digunakan ketika garis langsung terlalu panjang atau berpotongan; penanda pasangannya harus konsisten agar arah lanjutan proses tetap jelas.

![Simbol-Simbol Flowchart (1)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%281%29.png)

#### Simbol-Simbol Flowchart (2)

**Garis alir / flowline.** Panah menunjukkan arah perpindahan dari satu langkah ke langkah berikutnya. Pada percabangan, label seperti “Ya” dan “Tidak” menjelaskan kondisi yang menentukan jalur yang diikuti.

![Simbol-Simbol Flowchart (2)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%282%29.png)

#### Simbol-Simbol Flowchart (3)

**Keputusan / decision.** Belah ketupat menunjukkan pemeriksaan kondisi yang menghasilkan jalur alternatif. Pada proses utama, simbol ini digunakan untuk menilai kelayakan pemasaran, ketersediaan penawaran valid, atau keberhasilan pembayaran sebelum tenggat.

![Simbol-Simbol Flowchart (3)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%283%29.png)

#### Simbol-Simbol Flowchart (4)

**Masukan atau keluaran / input-output.** Jajar genjang menandai data yang dimasukkan atau informasi yang dikeluarkan. Contohnya adalah pengisian harga jual, pengajuan nominal penawaran, dan penyampaian informasi hasil kepada pengguna.

![Simbol-Simbol Flowchart (4)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%284%29.png)

#### Simbol-Simbol Flowchart (5)

**Proses / process.** Persegi panjang menunjukkan tindakan pengolahan atau perubahan keadaan. Pembentukan sesi pemasaran, penyimpanan transaksi, dan pencatatan pelanggaran merupakan contoh proses pada alur bisnis Ruang Agunan.

![Simbol-Simbol Flowchart (5)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%285%29.png)

#### Simbol-Simbol Flowchart (6)

**Awal atau akhir / terminator.** Bentuk bersudut membulat menandai titik masuk atau berakhirnya suatu alur. Satu flowchart dapat memiliki beberapa titik akhir untuk membedakan transaksi selesai, sesi tanpa pemenang, dan transaksi yang berakhir karena gagal bayar.

![Simbol-Simbol Flowchart (6)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%286%29.png)


</details>

### 4.6 Perancangan Database

Menyajikan hubungan entitas melalui ERD dan struktur penyimpanan melalui physical database diagram.

<details>
<summary>Lihat diagram Perancangan Database</summary>

#### Entity Relationship Diagram (ERD)

**Tujuan.** ERD menyajikan model konseptual entitas inti, atribut, relasi, dan kardinalitas yang mendukung proses bisnis. Diagram menggunakan persegi panjang untuk entitas, elips untuk atribut, serta belah ketupat untuk relasi.

**Hubungan utama.** Unit mengelola barang, barang dapat memiliki beberapa sesi pemasaran dan catatan perpanjangan, sedangkan sesi pemasaran menerima penawaran. Transaksi merekam kewajiban pembayaran dan penyelesaiannya. Data pengguna, pelanggaran, dan blacklist menghubungkan aktivitas akun dengan pembatasan yang berlaku.

| Kelompok entitas | Peran dalam model bisnis |
| --- | --- |
| Pengguna dan unit | Identitas pelaku serta lingkup organisasi pengelola. |
| Barang dan riwayat perpanjangan | Identitas aset, status, jatuh tempo, dan perubahan masa jaminan. |
| Pemasaran dan bid | Mekanisme penjualan, periode sesi, dan penawaran peserta lelang. |
| Transaksi | Nominal, pembayaran, serah-terima, dan penyelesaian pembelian. |
| Pelanggaran dan blacklist | Rekam kejadian serta status pembatasan akses akun. |

**Interpretasi.** Notasi `1` dan `M` menunjukkan hubungan satu-ke-banyak pada model yang digambarkan. Satu barang tetap dapat memiliki beberapa sesi pemasaran sepanjang riwayatnya; identitas barang tidak disamakan dengan identitas sesi. ERD berfokus pada domain inti, bukan inventaris lengkap seluruh tabel pendukung aplikasi.

![Entity Relationship Diagram (ERD)](docs/Database/ERD/FIX%20ERD.png)

#### Physical Database

**Tujuan.** Diagram physical database menerjemahkan model domain ke struktur tabel, kolom, tipe data, dan hubungan antardata yang lebih dekat dengan implementasi penyimpanan.

**Struktur.** Identitas dan referensi menghubungkan pengguna, unit, barang, sesi pemasaran, bid, transaksi, serta pelanggaran. Kolom numerik merepresentasikan nominal, kolom waktu merekam peristiwa dan tenggat, sedangkan kolom status membedakan tahap proses. Rincian pembayaran dan serah-terima pada transaksi memungkinkan pembayaran lunas ditelusuri terpisah dari penyelesaian pembelian.

**Catatan konsistensi.** Label `pemesanan` pada gambar digunakan untuk kelompok data sesi penjualan; pada implementasi proyek, entitas tersebut bernama `pemasaran`. Gambar merupakan dokumentasi tabel domain yang dipilih, bukan daftar lengkap seluruh tabel atau jaminan bahwa setiap detail skema telah ditampilkan. Perbedaan ini perlu diperhatikan ketika mencocokkan diagram konseptual, rancangan fisik, dan implementasi.

![Physical Database](docs/Database/Physcial%20Database/Physical%20Database.png)


</details>

<a id="alur-proses"></a>
## 5. Alur proses menyeluruh

```text
Superadmin menyiapkan unit, rekening, dan akun pengelola
  → Admin Unit mencatat barang, nasabah, spesifikasi, media, dan jatuh tempo
  → Barang yang memenuhi syarat dipasarkan
      ├─ Harga Tetap → reservasi → Midtrans → pembayaran lunas
      └─ Lelang Tertutup → bid → batas waktu → hasil → pembayaran pemenang
  → Admin Unit mengunggah bukti serah-terima setelah pembayaran sah
  → Buyer mengonfirmasi transaksi selesai
      └─ Sistem dapat menyelesaikan otomatis setelah tenggang 3 hari
  → Nota, riwayat, notifikasi, dan monitoring mencerminkan progres transaksi
```

Jika pembayaran Harga Tetap gagal atau kedaluwarsa, reservasi dilepas sesuai proses sinkronisasi dan barang dapat tersedia kembali. Jika pemenang lelang gagal membayar sampai batas waktu, sistem memproses pelanggaran dan pembatasan akun sesuai kebijakan. Barang yang akan dijual kembali mengikuti proses pemasaran ulang.

### Panduan membaca galeri

Setiap tampilan disajikan dengan judul halaman atau tahapan proses, fungsi layar, dan penjelasan posisinya dalam alur. Dokumentasi proses bisnis disusun dari awal sampai selesai, kemudian dilanjutkan dengan galeri antarmuka menurut peran. Buka panel untuk membaca penjelasan lengkap dan klik gambar untuk melihat ukuran aslinya.

Tangkapan layar ditampilkan sebagaimana dokumentasi aslinya. Identitas pengembang pada bagian afiliasi akademik dan footer dicantumkan sebagai atribusi karya.


<a id="proses-harga-tetap"></a>
## 6. Proses bisnis Harga Tetap — implementasi terbaru

Harga Tetap menjual barang pada nominal yang ditentukan Admin Unit. Buyer membuat reservasi dan membayar melalui Midtrans Snap. Pembayaran yang sah dilanjutkan dengan serah-terima dan penyelesaian transaksi.

<details>
<summary>Lihat alur, ketentuan, dan tampilan Harga Tetap</summary>

1. Admin memilih Harga Tetap dan menerbitkan pemasaran.
2. Buyer membuka detail dan memulai pembelian.
3. Sistem membuat reservasi 15 menit; Buyer memilih metode pembayaran.
4. Server menyinkronkan hasil Midtrans menjadi menunggu, lunas, atau gagal.
5. Setelah lunas, Admin Unit mengunggah bukti serah-terima.
6. Buyer mengonfirmasi selesai, atau sistem menyelesaikan secara otomatis setelah tenggang yang berlaku.

Reservasi barang mencegah pembelian bersamaan oleh Buyer lain. Pembatasan tagihan aktif juga mencegah Buyer membuka pembayaran Harga Tetap lain selama tagihan sebelumnya masih aktif.


### Memilih mode Harga Tetap

Admin Unit menetapkan mode Harga Tetap dan nominal penjualan melalui dialog pemasaran barang. Penerbitan sesi membuat penawaran tersedia bagi Buyer sesuai status dan ketentuan barang.

![Memilih mode Harga Tetap](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pemilihan%20Mode%20Penjualan%20Harga%20Tetap%20oleh%20Admin%20Unit.png)


### Detail pemasaran Harga Tetap pada Admin Unit

Menampilkan harga, identitas barang, progres penjualan, dan informasi aktivitas pemasaran. Halaman ini menjadi tempat admin memantau perubahan pembayaran sampai serah-terima.

![Detail pemasaran Harga Tetap pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Detail%20Pemasaran%20Harga%20Tetap%20pada%20Admin%20Unit.png)


### Detail Harga Tetap pada Buyer

Buyer membaca media, spesifikasi, harga, informasi unit, dan tombol pembelian. Harga yang ditampilkan menjadi dasar tagihan dari data server saat proses pembelian.

![Detail Harga Tetap pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Detail%20Barang%20Harga%20Tetap%20pada%20Buyer.png)


### Barang Harga Tetap tidak tersedia

Detail barang menampilkan keadaan tidak tersedia ketika barang tidak dapat diklaim untuk pembelian baru. Buyer memperoleh alasan status sehingga tidak melanjutkan proses pembelian pada barang yang sedang terkunci atau sudah tidak tersedia.

![Barang Harga Tetap tidak tersedia](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Detail%20Barang%20Harga%20Tetap%20dengan%20Status%20Tidak%20Tersedia%20pada%20Buyer.png)


### Pembelian dibatasi karena tagihan masih aktif

Buyer yang memiliki pembayaran Harga Tetap aktif menerima informasi pembatasan pada barang lain. Buyer perlu menindaklanjuti tagihan sebelumnya atau menunggu berakhirnya reservasi sebelum membuka pembelian baru.

![Pembelian dibatasi karena tagihan masih aktif](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembatasan%20Pembelian%20Harga%20Tetap%20saat%20Pembayaran%20Masih%20Aktif%20pada%20Buyer.png)


### Memilih metode pembayaran

Setelah tagihan dibuat, detail pembayaran menyediakan pilihan kanal melalui Midtrans. Buyer memeriksa nominal dan instruksi sebelum memilih cara bayar yang tersedia pada gateway.

![Memilih metode pembayaran](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pilihan%20Metode%20Pembayaran%20Harga%20Tetap%20pada%20Buyer.png)


### Instruksi metode pembayaran terpilih

Layar pembayaran menampilkan instruksi untuk kanal yang dipilih beserta progres dan batas waktunya. Tagihan tetap menunggu sampai server mendapatkan hasil pembayaran yang sah.

![Instruksi metode pembayaran terpilih](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Detail%20Pembayaran%20Harga%20Tetap%20dengan%20Metode%20Terpilih%20pada%20Buyer.png)


### Pembayaran Harga Tetap berhasil pada Buyer

Status pembayaran berubah menjadi berhasil setelah sinkronisasi server. Tahap berikutnya menunjukkan kebutuhan serah-terima; Buyer dapat membaca ringkasan transaksi tanpa mengulangi pembayaran.

![Pembayaran Harga Tetap berhasil pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Berhasil%20pada%20Buyer.png)


### Pembayaran Harga Tetap berhasil pada Admin Unit

Admin melihat pembayaran sudah lunas dan dapat melanjutkan pekerjaan serah-terima. Transaksi Midtrans tidak membutuhkan unggah atau verifikasi bukti transfer manual oleh Admin Unit.

![Pembayaran Harga Tetap berhasil pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Berhasil%20pada%20Admin%20Unit.png)


### Pembayaran Harga Tetap gagal pada Buyer

Buyer memperoleh status gagal pada detail pembayaran. Informasi ini membedakan kegagalan pembayaran dari transaksi yang sudah lunas atau masih menunggu gateway.

![Pembayaran Harga Tetap gagal pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Gagal%20pada%20Buyer.png)


### Pembayaran Harga Tetap gagal pada Admin Unit

Admin dapat memantau kegagalan pembayaran dan status pemasaran barang. Pelepasan reservasi serta ketersediaan kembali mengikuti proses sinkronisasi atau pemasaran ulang sistem.

![Pembayaran Harga Tetap gagal pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Gagal%20pada%20Admin%20Unit.png)


### Menunggu penyelesaian Buyer pada Admin Unit

Bukti serah-terima sudah terlihat, tetapi tahap penyelesaian Buyer belum tuntas. Tampilan menjaga agar pembayaran lunas dan unggah bukti tidak dibaca sebagai konfirmasi selesai dari Buyer.

![Menunggu penyelesaian buyer pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Belum%20Selesai%20pada%20Admin%20Unit.png)


### Menunggu konfirmasi selesai pada Buyer

Buyer dapat memeriksa bukti serah-terima dan menggunakan tindakan penyelesaian setelah barang diterima. Jika belum dikonfirmasi, transaksi masih berada pada tahap menunggu penyelesaian.

![Menunggu konfirmasi selesai pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Belum%20Selesai%20pada%20Buyer.png)


### Transaksi Harga Tetap selesai pada Admin Unit

Progres transaksi sudah menampilkan penyelesaian, beserta bukti serah-terima yang terkait. Admin dapat membedakannya dari transaksi yang baru dibayar atau masih menunggu Buyer.

![Transaksi Harga Tetap selesai pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Selesai%20pada%20Admin%20Unit.png)


### Transaksi Harga Tetap selesai pada Buyer

Seluruh tahap pembelian, pembayaran, dan penyelesaian telah terlewati. Detail menjadi catatan akhir transaksi dan mendukung akses ke informasi atau nota yang tersedia.

![Transaksi Harga Tetap selesai pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Selesai%20pada%20Buyer.png)

</details>

<a id="proses-lelang"></a>
## 7. Proses bisnis Lelang Tertutup berbasis Vickrey Auction

Lelang Tertutup menerima nominal penawaran yang tidak ditampilkan kepada peserta lain selama sesi aktif. Setelah batas waktu, sistem menentukan pemenang berdasarkan penawaran tertinggi, sedangkan harga bayar mengikuti penawaran peringkat kedua. Jika hanya ada satu penawaran valid, harga bayar menggunakan harga dasar.

<details>
<summary>Lihat alur, ketentuan, dan variasi hasil Lelang Tertutup</summary>

| Kondisi hasil | Penentuan sistem |
| --- | --- |
| Beberapa penawaran valid | Penawar tertinggi menang dan membayar nilai penawaran peringkat kedua. |
| Penawaran tertinggi sama | Penawaran yang masuk lebih awal menang; jika waktu sama, ID menjadi urutan penentu. Harga bayar mengikuti peringkat kedua yang bernilai sama. |
| Satu penawaran valid | Penawar tersebut menang dengan harga bayar sebesar harga dasar. |
| Tanpa penawaran | Sesi gagal tanpa pemenang dan tanpa harga akhir. |

Hasil diproses melalui penetapan hasil lelang setelah tenggat, sehingga tersedianya hasil bergantung pada pelaksanaan pemrosesan otomatis. Pembayaran pemenang menggunakan alur bukti transfer atau bayar langsung yang ditangani Admin Unit; integrasi Midtrans Harga Tetap tidak menggantikan alur ini.

### 7.1 Skenario utama dengan beberapa penawaran valid


#### Memilih mode Lelang Tertutup

Admin menetapkan mode lelang, harga dasar, dan durasi sebelum menerbitkan sesi. Perhitungan waktu mendukung pengaturan yang lebih rinci daripada tanggal saja.

![Memilih mode Lelang Tertutup](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pemilihan%20Mode%20Penjualan%20Lelang%20Tertutup%20oleh%20Admin%20Unit.png)


#### Sesi lelang aktif pada Admin Unit

Admin memantau identitas barang, harga dasar, hitung mundur, dan aktivitas sesi. Nominal penawaran peserta tidak dibuka melalui tampilan operasional sebelum batas waktu sesi berakhir.

![Sesi lelang aktif pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Sesi%20Lelang%20Tertutup%20Aktif%20pada%20Admin%20Unit.png)


#### Detail barang lelang pada Buyer

Buyer membaca harga dasar, spesifikasi, unit, dan sisa waktu sesi sebelum menawar. Tombol penawaran membawa Buyer ke formulir setelah pemeriksaan sesi dan pembatasan akun.

![Detail barang lelang pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Detail%20Barang%20Lelang%20Tertutup%20pada%20Buyer.png)


#### Mengajukan penawaran

Form penawaran memuat nominal serta ketentuan lelang yang harus dipahami Buyer. Penawaran dikirim untuk sesi aktif dan baru dibandingkan dalam penentuan hasil setelah batas waktu.

![Mengajukan penawaran](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pengajuan%20Penawaran%20Lelang%20Tertutup.jpeg)


#### Pembatasan penawaran pada sesi lain

Buyer yang masih mengikuti Lelang Tertutup aktif diberi informasi pembatasan ketika membuka sesi lain. Aturan ini membantu menjaga satu partisipasi lelang aktif sesuai pemeriksaan sistem.

![Pembatasan penawaran pada sesi lain](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pembatasan%20Penawaran%20Selama%20Mengikuti%20Lelang%20Tertutup%20Aktif%20.png)


#### Hasil lelang pada Admin Unit

Setelah penetapan hasil lelang, admin dapat membaca hasil, peringkat penawaran, pemenang, dan harga bayar. Data hasil menjadi dasar tindak lanjut pembayaran pemenang.

![Hasil lelang pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Hasil%20Lelang%20Tertutup%20pada%20Admin%20Unit.png)


#### Hasil lelang pada pemenang

Buyer pemenang menerima pemberitahuan kemenangan, harga yang harus dibayar, dan batas waktu pembayaran. Nilai tagihan dapat berbeda dari nominal penawaran pemenang karena aturan Vickrey.

![Hasil lelang pada pemenang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Hasil%20Lelang%20Tertutup%20pada%20Peserta%20Pemenang%20.png)


#### Hasil lelang pada peserta yang tidak menang

Peserta memperoleh informasi bahwa penawarannya tidak memenangkan sesi. Halaman ini membedakan hasil partisipasi dari tagihan pembayaran yang hanya menjadi kewajiban pemenang.

![Hasil lelang pada peserta yang tidak menang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Hasil%20Lelang%20Tertutup%20pada%20Bukan%20Peserta%20Pemenang%20.png)


#### Pembayaran pemenang lelang

Detail pembayaran menjelaskan nominal, rekening/instruksi, dan tindakan pengiriman bukti. Pemenang wajib menindaklanjuti sebelum batas waktu pembayaran untuk menghindari pelanggaran gagal bayar.

![Pembayaran pemenang lelang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pembayaran%20Pemenang%20Lelang%20Tertutup.png)


#### Konfirmasi pembayaran langsung oleh Admin Unit

Dialog ini digunakan saat pemenang membayar langsung kepada unit. Admin memeriksa nominal dan rincian transaksi sebelum mencatat pembayaran; jalur ini berbeda dari pemeriksaan unggahan bukti transfer.

![Konfirmasi pembayaran langsung oleh Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Konfirmasi%20Pembayaran%20Pemenang%20oleh%20Admin%20Unit.png)


#### Pembayaran lelang terverifikasi pada Admin Unit

Progres menunjukkan pembayaran telah disahkan, sementara bukti serah-terima masih menjadi pekerjaan berikutnya. Admin memantau metode serta riwayat pembayaran dari detail pemasaran/transaksi.

![Pembayaran lelang terverifikasi pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pembayaran%20Lelang%20Tertutup%20Terverifikasi%20pada%20Admin%20Unit.png)


#### Pembayaran lelang terverifikasi pada pemenang

Pemenang melihat pembayaran sah dan tahap menunggu serah-terima. Status ini belum menyatakan bahwa penerimaan barang telah dikonfirmasi selesai oleh Buyer.

![Pembayaran lelang terverifikasi pada pemenang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pembayaran%20Lelang%20Tertutup%20Terverifikasi%20pada%20Pemenang.png)


#### Menunggu penyelesaian lelang oleh pemenang

Bukti serah-terima sudah diunggah dan ditampilkan kepada pemenang. Buyer memeriksa penerimaan barang lalu menggunakan konfirmasi selesai; tenggang penyelesaian otomatis berlaku jika tidak ada konfirmasi.

![Menunggu penyelesaian lelang oleh pemenang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Menunggu%20Konfirmasi%20Penyelesaian%20Transaksi%20Lelang%20Tertutup%20pada%20Pemenang.png)


#### Transaksi lelang selesai pada Admin Unit

Admin melihat rangkaian hasil lelang, pembayaran, bukti serah-terima, dan penyelesaian yang telah tuntas. Riwayat membantu menelusuri langkah yang menghasilkan status akhir.

![Transaksi lelang selesai pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Transaksi%20Lelang%20Tertutup%20Selesai%20pada%20Admin%20Unit.png)


#### Transaksi lelang selesai pada pemenang

Pemenang memperoleh tampilan akhir dengan seluruh tahap transaksi selesai. Informasi barang, pembayaran, dan bukti serah-terima tetap tersedia sebagai rekam transaksi.

![Transaksi lelang selesai pada pemenang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Transaksi%20Lelang%20Tertutup%20Selesai%20pada%20Pemenang.png)


### 7.2 Variasi kondisi penentuan hasil

Tiga contoh berikut melengkapi skenario utama dan menunjukkan aturan hasil pada kondisi batas.


#### Penawaran tertinggi bernilai sama

Contoh hasil memperlihatkan penentuan pemenang ketika dua nilai tertinggi sama. Urutan waktu penawaran menjadi pembeda, sementara harga akhir mengikuti penawaran peringkat kedua dengan nominal yang sama.

![Penawaran tertinggi bernilai sama](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Variasi%20Kondisi%20Penentuan%20Hasil%20Lelang/Lelang%20dengan%20Penawaran%20Tertinggi%20yang%20Sama/Gambar%20Hasil%20Lelang%20Tertutup%20dengan%20Penawaran%20Tertinggi%20yang%20Sama.png)


#### Satu penawaran valid

Sesi tetap menghasilkan pemenang ketika hanya ada satu penawaran valid. Karena tidak ada peringkat kedua, harga bayar ditetapkan sebesar harga dasar sesi.

![Satu penawaran valid](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Variasi%20Kondisi%20Penentuan%20Hasil%20Lelang/Lelang%20Dengan%20Satu%20Penawaran%20Valid/Gambar%20Hasil%20Lelang%20Tertutup%20dengan%20Satu%20Penawaran%20Valid.png)


#### Tanpa penawaran

Sesi berakhir tanpa pemenang dan ditandai gagal. Admin dapat menilai tindak lanjut pemasaran ulang; tidak ada tagihan pemenang yang dibuat dari kondisi ini.

![Tanpa penawaran](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Variasi%20Kondisi%20Penentuan%20Hasil%20Lelang/Lelang%20Tanpa%20Penawaran/Gambar%20Hasil%20Lelang%20Tertutup%20Tanpa%20Penawaran.png)

</details>

<a id="pembatasan-akun"></a>
## 8. Gagal bayar lelang, pelanggaran, dan pembatasan akun

Gagal bayar pemenang lelang ditangani melalui pencatatan pelanggaran dan pembatasan berjenjang. Riwayat lintas unit membantu sistem serta pengelola melihat kejadian terkait akun yang sama.

<details>
<summary>Lihat ketentuan, level, dan tampilan pembatasan akun</summary>

| Level | Durasi standar | Dampak |
| --- | --- | --- |
| 1 | 7 hari | Mengikuti Lelang Tertutup dibatasi; Harga Tetap tetap tersedia. |
| 2 | 30 hari | Mengikuti Lelang Tertutup dan pembelian Harga Tetap dibatasi. |
| 3 | 365 hari | Login ditangguhkan, serta pembelian dan penawaran dibatasi. |

Eskalasi dihitung dari kejadian yang memenuhi ketentuan dan urutan masa pembatasan; angka riwayat kejadian tidak selalu sama dengan level pembatasan. Kebijakan level 1 dan 2 tidak memblokir penyelesaian kewajiban transaksi yang sudah ada. Pada level 3, penangguhan login turut membatasi akses akun.


### Pembatasan akun Level 1

Detail lelang memperlihatkan bahwa Buyer tidak dapat mengajukan penawaran selama masa pembatasan Level 1. Informasi pembatasan menjelaskan status akun sebelum Buyer melanjutkan aktivitas.

![Pembatasan akun Level 1](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penanganan%20Gagal%20Bayar%20Pemenang%20Lelang%20melalui%20Pelanggaran%20dan%20Pembatasan%20Akun/Gambar%20Pembatasan%20Akun%20Buyer%20Level%201.png)


### Pembatasan akun Level 2

Contoh detail Harga Tetap dan Lelang Tertutup menunjukkan kedua jalur transaksi baru dibatasi. Buyer dapat membaca penyebab dan masa pembatasan melalui halaman pelanggaran.

![Pembatasan akun Level 2](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penanganan%20Gagal%20Bayar%20Pemenang%20Lelang%20melalui%20Pelanggaran%20dan%20Pembatasan%20Akun/Gambar%20Pembatasan%20Akun%20Buyer%20Level%202.png)


### Penangguhan login Level 3

Halaman login menampilkan penolakan masuk bagi akun yang sedang ditangguhkan. Kondisi ini merupakan tingkat pembatasan tertinggi dengan durasi standar 365 hari.

![Penangguhan login Level 3](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penanganan%20Gagal%20Bayar%20Pemenang%20Lelang%20melalui%20Pelanggaran%20dan%20Pembatasan%20Akun/Gambar%20Pembatasan%20Akun%20Buyer%20Level%203.png)

</details>

<a id="antarmuka-publik"></a>
## 9. Antarmuka Guest / Publik

Area publik menjadi pintu masuk untuk mengenali barang dan memahami prosedur pembelian sebelum pengguna melakukan transaksi melalui akun Buyer.

<details>
<summary>Lihat antarmuka Guest / Publik dan penjelasannya</summary>


### Katalog publik

Menampilkan daftar barang dalam kartu produk beserta harga, mode penjualan, dan statusnya. Panel pencarian serta filter membantu mempersempit pilihan sebelum pengunjung membuka detail barang.

![Katalog publik](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Katalog.png)


### Login

Form masuk menggunakan identitas akun dan kata sandi. Setelah autentikasi, sistem mengarahkan pengguna sesuai perannya; Buyer yang terkena penangguhan login menerima informasi pembatasan.

![Login](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Login.png)


### Registrasi Buyer

Form pendaftaran memuat nama lengkap, nomor telepon, alamat email, dan kata sandi. Akun ini digunakan untuk wishlist, pembelian, penawaran, serta pemantauan transaksi.

![Registrasi buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Register.png)


### Pusat Bantuan

Menyediakan pencarian dan daftar pertanyaan mengenai pembayaran, penawaran, hasil lelang, serta penggunaan aplikasi. Pengunjung dapat membaca panduan sebelum masuk ke alur transaksi.

![Pusat Bantuan](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Pusat%20Bantuan.png)

</details>

<a id="antarmuka-buyer"></a>
## 10. Antarmuka Buyer

Buyer memperoleh ringkasan aktivitas, daftar barang yang disimpan, progres transaksi, dan informasi pembatasan melalui halaman berikut.

<details>
<summary>Lihat antarmuka Buyer dan penjelasannya</summary>


### Beranda Buyer

Menampilkan sapaan pengguna, status pembatasan akun, ringkasan aktivitas, serta tautan menuju pekerjaan yang perlu ditindaklanjuti. Beranda membantu Buyer mengetahui kondisi akun sebelum membeli atau menawar.

![Beranda buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Beranda%20Buyer.png)


### Wishlist

Mengumpulkan barang yang ditandai oleh Buyer. Informasi harga dan mode penjualan tetap ditampilkan agar Buyer dapat membuka kembali detail barang yang diminati.

![Wishlist](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Wishlist.png)


### Daftar transaksi Buyer

Menyajikan transaksi dengan barang, nominal, dan status progresnya. Filter dan tab membantu membedakan transaksi yang masih perlu dibayar, diproses, atau sudah masuk riwayat.

![Daftar transaksi buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Transaksi.png)


### Pelanggaran Buyer

Menjelaskan pembatasan yang sedang berlaku, fitur yang terdampak, sisa waktu, dan riwayat pelanggaran. Buyer dapat menelusuri penyebab pembatasan tanpa bergantung pada pesan singkat saat tombol transaksi ditolak.

![Pelanggaran buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Pelanggaran.png)


### Pusat notifikasi Buyer

Menampilkan pemberitahuan terkait pembayaran, lelang, dan aktivitas transaksi. Tersedia penyaringan notifikasi belum dibaca serta tindakan tandai semua dibaca.

![Pusat notifikasi buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Notifikasi.png)


### Notifikasi Buyer pada perangkat

Mendokumentasikan pusat notifikasi pada layar ponsel dan pemberitahuan yang tampil melalui sistem perangkat. Notifikasi membantu Buyer mengetahui perubahan transaksi di luar halaman detail.

![Notifikasi buyer pada perangkat](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Notifikasi%20Buyer.png)


### Web Push pada ponsel

Memperlihatkan notifikasi aplikasi pada panel notifikasi perangkat. Pengiriman memerlukan dukungan browser, izin pengguna, dan konfigurasi Web Push; penerimaan tidak mewajibkan pemasangan PWA atau fitur offline.

![Web Push pada ponsel](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Notifikasi%20Mobile.jpg)


### Profil Buyer

Merangkum identitas, informasi kontak, keamanan akun, sesi, dan informasi pembatasan. Pengguna dapat memperbarui profil dan mengelola kata sandi melalui tindakan yang disediakan.

![Profil buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Profil%20Buyer.png)

</details>

<a id="antarmuka-admin"></a>
## 11. Antarmuka Admin Unit

Area operasional dibatasi pada unit milik Admin Unit yang masuk. Urutan halaman mendukung pemantauan, pencatatan barang, pemasaran, pemeriksaan riwayat, dan tindak lanjut transaksi.

<details>
<summary>Lihat antarmuka Admin Unit dan penjelasannya</summary>


### Dashboard Admin Unit

Menampilkan ringkasan kondisi unit, checklist aktivitas, dan grafik laporan transaksi. Filter periode membantu membaca perkembangan Harga Tetap serta Lelang Tertutup.

![Dashboard Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Dashboard%20Admin%20Unit.png)


### Kelola Barang

Daftar inventaris memuat identitas barang, nasabah, tanggal, nilai, dan status. Admin dapat mencari/filter barang, menambah data, serta membuka detail untuk menjalankan tindakan sesuai tahap barang.

![Kelola Barang](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Kelola%20Barang%20Admin%20Unit.png)


### Pemasaran Admin Unit

Menggabungkan barang yang dipasarkan melalui Harga Tetap dan Lelang Tertutup. Ringkasan serta daftar sesi memudahkan admin membaca mode, harga, status, dan progres transaksi tiap barang.

![Pemasaran Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Pemasaran%20Admin%20Unit.png)


### Riwayat Barang

Mencatat perjalanan barang dari pencatatan awal sampai perubahan operasional berikutnya. Riwayat membantu menelusuri perpanjangan, penebusan, pemasaran, pembayaran, dan penyelesaian yang terkait.

![Riwayat Barang](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Riwayat%20Barang.png)


### Pelanggaran pada Admin Unit

Daftar pengguna dengan catatan pelanggaran menampilkan tingkat pembatasan dan informasi pelanggaran. Admin dapat meninjau kasus yang berkaitan dengan unit serta riwayat yang relevan untuk pemantauan.

![Pelanggaran pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Pelanggaran%20Pada%20Admin%20Unit.png)


### Notifikasi Admin Unit

Pusat notifikasi operasional unit mengumpulkan peristiwa yang perlu diperiksa, seperti perubahan pembayaran dan transaksi. Penanda baca membantu memisahkan pemberitahuan baru dan yang sudah ditindaklanjuti.

![Notifikasi Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Notifikasi%20Admin%20Unit.png)


### Profil Admin Unit

Menampilkan identitas admin, unit penugasan, informasi akun, dan keamanan sesi. Pengubahan kata sandi tersedia melalui tindakan profil.

![Profil Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Profil%20Admin%20Unit.png)

</details>

<a id="antarmuka-superadmin"></a>
## 12. Antarmuka Superadmin

Superadmin menangani pengelolaan organisasi dan pengawasan lintas unit. Ringkasan nasional terhubung dengan detail unit, barang, transaksi, serta pelanggaran.

<details>
<summary>Lihat antarmuka Superadmin dan penjelasannya</summary>


### Dashboard Superadmin

Menyediakan ringkasan unit, barang, transaksi, nilai transaksi terverifikasi, grafik tren, dan perbandingan performa. Data membantu membaca kondisi operasional secara nasional pada periode terpilih.

![Dashboard Superadmin](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Superadmin/Halaman%20Dashboard%20Superadmin.png)


### Manajemen Unit dan Admin Unit

Menampilkan daftar unit dan akun admin beserta statusnya. Superadmin dapat menambah atau mengubah unit dan penugasan admin; pengelolaan rekening tersedia melalui detail unit.

![Manajemen Unit dan Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Superadmin/Halaman%20Manajemen%20Unit%20Superadmin.png)


### Manajemen Superadmin

Mengelola akun pengawas, identitas, status, dan tindakan akun yang tersedia. Halaman ini membedakan pengelolaan sesama Superadmin dari pengelolaan Admin Unit.

![Manajemen Superadmin](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Superadmin/Halaman%20Manajemen%20Superadmin.png)


### Monitoring Unit

Menampilkan grafik perbandingan dan tabel performa unit. Detail monitoring digunakan untuk menelusuri barang serta tahap transaksi, termasuk pembayaran lunas yang masih menunggu penyelesaian Buyer.

![Monitoring Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Superadmin/Halaman%20Monitoring%20Unit%20Superadmin.png)


### Pelanggaran lintas unit

Mengumpulkan informasi pelanggaran pengguna dari berbagai unit, level pembatasan, dan statusnya. Detail pengguna mendukung penelusuran kejadian lintas unit dan riwayat eskalasi.

![Pelanggaran lintas unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Superadmin/Halaman%20Pelanggaran%20Superadmin.png)


### Notifikasi Superadmin

Pusat notifikasi nasional menyampaikan kejadian operasional lintas unit. Penyaringan belum dibaca membantu pengawas meninjau pembaruan yang belum diperiksa.

![Notifikasi Superadmin](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Superadmin/Halaman%20Notifikasi%20Superadmin.png)


### Profil Superadmin

Memuat informasi pribadi, peran, dan keamanan akun pengawas. Tindakan perubahan kata sandi tersedia pada halaman profil.

![Profil Superadmin](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Superadmin/Halaman%20Profil%20Superadmin.png)

</details>

<a id="performance-testing"></a>
## 13. Performance Testing

Pengujian performa mendokumentasikan perilaku aplikasi pada skenario akses dan transaksi menggunakan Apache JMeter. Laporan mencakup jumlah sampel, waktu respons, persentase kesalahan, dan throughput sesuai hasil pada masing-masing gambar.

| Skenario | Tujuan evaluasi |
| --- | --- |
| Akses Katalog | Mengamati respons saat pengguna membuka katalog barang. |
| Akses Login | Mengamati respons autentikasi pada variasi jumlah pengguna virtual. |
| Akses Transaksi | Mengamati respons ketika pengguna mengakses informasi transaksi. |
| Pembelian Barang Harga Tetap | Mengamati perilaku proses pembelian pada beban pengujian. |
| Pengajuan Penawaran Lelang Tertutup | Mengamati respons pengajuan bid pada variasi beban pengujian. |

Hasil merupakan rekaman pengujian pada lingkungan dan skenario tertentu, bukan jaminan kapasitas produksi. Persentase kesalahan perlu dibaca bersama beban dan skenario uji; keberadaan laporan tidak berarti seluruh skenario bebas kesalahan.

<details>
<summary>Lihat laporan Performance Testing</summary>

### Akses Katalog

Laporan mengevaluasi respons penelusuran katalog pada variasi beban pengguna virtual. Waktu respons dan throughput dibaca bersama jumlah sampel untuk menilai perubahan perilaku akses baca ketika beban meningkat; persentase kesalahan menunjukkan proporsi permintaan yang gagal pada skenario tersebut.

![Hasil pengujian Akses Katalog](docs/Performance%20Testing/Akses%20Katalog/Gambar%20Performance%20Test%20Akses%20Katalog.png)

### Akses Login

Laporan mengevaluasi proses autentikasi pada variasi jumlah pengguna virtual. Persentase kesalahan perlu diperhatikan bersama waktu respons karena respons yang cepat tidak selalu berarti login berhasil. Kesimpulan penyebab kegagalan memerlukan rincian hasil permintaan di luar ringkasan agregat ini.

![Hasil pengujian Akses Login](docs/Performance%20Testing/Akses%20Login/Gambar%20Performance%20Test%20Akses%20Login.png)

### Akses Transaksi

Laporan mengevaluasi akses informasi transaksi pada beban pengujian yang ditentukan. Nilai rata-rata merangkum kecenderungan umum, sedangkan persentil membantu menilai pengalaman permintaan yang lebih lambat. Hasilnya melengkapi pengujian fungsional terhadap hak akses dan ketepatan data transaksi.

![Hasil pengujian Akses Transaksi](docs/Performance%20Testing/Akses%20Transaksi/Gambar%20Performance%20Test%20Akses%20Transaksi.png)

### Pembelian Barang Harga Tetap

Laporan mengevaluasi proses pembelian yang melibatkan pemeriksaan ketersediaan dan perubahan status transaksi. Hasil perlu ditafsirkan dengan mempertimbangkan reservasi serta pembatasan pembelian aktif: penolakan oleh aturan bisnis harus dibedakan dari kegagalan teknis melalui pemeriksaan respons pengujian.

![Hasil pengujian Pembelian Barang Harga Tetap](docs/Performance%20Testing/Pembelian%20Barang%20Harga%20Tetap/Gambar%20Performance%20Test%20Pembelian%20Barang%20Harga%20Tetap.png)

### Pengajuan Penawaran Lelang Tertutup

Laporan mengevaluasi pengajuan penawaran pada variasi beban pengguna virtual. Interpretasi keberhasilan memerlukan nominal, kondisi sesi, dan kelayakan akun yang sesuai. Statistik agregat menggambarkan respons pengajuan bid, bukan membuktikan ketepatan penentuan pemenang yang diuji melalui skenario fungsional terpisah.

![Hasil pengujian Pengajuan Penawaran Lelang Tertutup](docs/Performance%20Testing/Pengajuan%20Penawaran%20Lelang%20Tertutup/Gambar%20Performance%20Test%20Pengajuan%20Penawaran%20Lelang%20Tertutup.png)

</details>

---

<a id="arsip-lama"></a>
## 14. Arsip implementasi Harga Tetap lama

Enam gambar dalam folder **Implementasi Lama** tetap disertakan agar seluruh dokumentasi sumber tercakup. Gambar ini merekam alur Harga Tetap dengan unggah bukti transfer dan verifikasi manual yang telah digantikan Midtrans pada implementasi terbaru. Gunakan [proses Harga Tetap](#proses-harga-tetap) sebagai acuan implementasi saat ini.

<details>
<summary>Buka 6 tangkapan layar arsip Harga Tetap dengan verifikasi manual</summary>


### Arsip — pemilihan Harga Tetap

Dialog versi lama saat Admin Unit memilih mode Harga Tetap. Gambar dipertahankan sebagai dokumentasi perkembangan antarmuka pemasaran.

![Arsip — pemilihan Harga Tetap](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Pemilihan%20Mode%20Penjualan%20Harga%20Tetap%20oleh%20Admin%20Unit%20.png)


### Arsip — detail barang Harga Tetap

Detail barang pada implementasi lama sebelum integrasi pembayaran Midtrans. Tombol pembelian mengarah pada alur pembayaran manual versi tersebut.

![Arsip — detail barang Harga Tetap](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Detail%20Barang%20Harga%20Tetap%20pada%20Buyer%20.png)


### Arsip — detail pembayaran manual

Buyer membaca rekening tujuan dan mengunggah bukti transfer. Proses ini memerlukan pemeriksaan admin dan bukan proses pembelian Harga Tetap terbaru.

![Arsip — detail pembayaran manual](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Detail%20Pembayaran%20Harga%20Tetap%20pada%20Buyer%20.png)


### Arsip — verifikasi atau penolakan pembayaran

Dialog Admin Unit memperlihatkan pemeriksaan bukti dan pilihan verifikasi/penolakan. Tindakan manual ini tidak digunakan untuk transaksi Harga Tetap Midtrans terbaru.

![Arsip — verifikasi atau penolakan pembayaran](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Verifikasi%20Pembayaran%20Pembelian%20Barang.jpeg)


### Arsip — bukti Harga Tetap ditolak pada Admin Unit

Tampilan admin menunjukkan hasil penolakan bukti dalam proses lama. Status ini mendokumentasikan penanganan bukti transfer pada versi sebelum Midtrans.

![Arsip — bukti Harga Tetap ditolak pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Transaksi%20Harga%20Tetap%20Ditolak%20pada%20Admin%20Unit%20.png)


### Arsip — bukti Harga Tetap ditolak pada Buyer

Buyer menerima informasi penolakan bukti pada detail pembayaran lama. Contoh ini dipisahkan dari pembayaran gagal melalui gateway pada implementasi terbaru.

![Arsip — bukti Harga Tetap ditolak pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%204.46%20Transaksi%20Harga%20Tetap%20Ditolak%20pada%20Buyer%20.png)


</details>


<a id="disclaimer"></a>
## 15. Konteks akademik dan batasan penggunaan

### Konteks pengembangan

Ruang Agunan dikembangkan sebagai tugas akhir pada **Program Studi Teknik Informatika, Universitas Sam Ratulangi**. Proyek ini menerapkan analisis kebutuhan, pemodelan sistem, perancangan data, implementasi aplikasi, dan pengujian pada proses pengelolaan aset agunan serta penjualan digital.

### Afiliasi akademik

| Keterangan | Identitas akademik |
| --- | --- |
| Pengembang / penulis tugas akhir | **Brando Mathias Zusriadi** |
| Nomor Induk Mahasiswa (NIM) | 220211060351 |
| Perguruan tinggi | Universitas Sam Ratulangi |
| Fakultas | Fakultas Teknik |
| Jurusan | Teknik Elektro |
| Program studi | Teknik Informatika |
| Lokasi | Manado, Sulawesi Utara |
| Tahun penyusunan | 2026 |

### Status integrasi sistem

Implementasi ini berdiri sendiri untuk memodelkan dan mengevaluasi alur bisnis dalam lingkup tugas akhir. **Belum terdapat integrasi atau sinkronisasi dengan sistem, basis data, maupun layanan internal lembaga mana pun.** Proses inventaris, pemasaran, transaksi, dan monitoring yang ditampilkan merupakan demonstrasi kemampuan prototipe, bukan representasi operasional lembaga secara langsung.

### Ruang lingkup evaluasi

Dokumentasi antarmuka, diagram perancangan, dan laporan pengujian mendukung penelusuran kebutuhan hingga implementasi. Hasil pengujian merepresentasikan skenario dan lingkungan saat evaluasi dilakukan; hasil tersebut tidak menetapkan kapasitas layanan atau kesiapan operasional produksi.

> **Batasan penggunaan**<br />
> Penggunaan aplikasi dibatasi pada penelitian, pengujian, dan demonstrasi akademik. Ruang Agunan bukan layanan resmi, tidak mewakili lembaga mana pun, dan belum ditujukan untuk penyelenggaraan transaksi operasional nyata.

---

<p align="center">
  <img src="public/brand/ruang-agunan-icon.png" alt="Logo Ruang Agunan" width="48" />
</p>

<p align="center">
  <strong>RUANG AGUNAN</strong><br />
  <em>Sistem Informasi Pengelolaan Aset Agunan dan Penjualan Digital</em>
</p>

<p align="center">
  Dikembangkan oleh<br />
  <strong>Brando Mathias Zusriadi</strong><br />
  NIM 220211060351
</p>

<p align="center">
  Tugas Akhir · Program Studi Teknik Informatika<br />
  Jurusan Teknik Elektro · Fakultas Teknik<br />
  <strong>Universitas Sam Ratulangi</strong><br />
  Manado, Sulawesi Utara · 2026
</p>

<p align="center">
  <a href="#ruang-agunan">Beranda Dokumentasi</a> ·
  <a href="#dokumentasi-sistem">Desain Sistem</a> ·
  <a href="#performance-testing">Evaluasi Performa</a>
</p>
