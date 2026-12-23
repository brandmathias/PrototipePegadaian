<a id="ruang-agunan"></a>

<p align="center">
  <img src="public/brand/ruang-agunan-icon.png" alt="Logo Ruang Agunan" width="112" />
</p>

<h1 align="center">Ruang Agunan</h1>

<p align="center"><strong>Sistem Informasi Pengelolaan Aset Agunan dan Penjualan Digital</strong></p>

<p align="center"><em>Prototype aplikasi web yang menghubungkan pengelolaan aset, penjualan Harga Tetap, dan Lelang Tertutup berbasis Vickrey Auction dalam satu alur transaksi lintas unit.</em></p>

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

Dokumentasi ini disesuaikan dengan implementasi pada repository, termasuk pembayaran Harga Tetap melalui **Midtrans Snap**, pembatasan transaksi aktif, penyelesaian oleh buyer, notifikasi perangkat, dan pelanggaran berjenjang. Galeri memuat **seluruh 68 screenshot** dalam [`docs/Antarmuka Sistem`](docs/Antarmuka%20Sistem/): 26 gambar antarmuka berdasarkan peran, 15 gambar Harga Tetap terbaru, 18 gambar Lelang Tertutup beserta variasinya, 3 gambar pembatasan akun, dan 6 gambar arsip Harga Tetap.

> Aplikasi ini merupakan prototype akademik, bukan layanan resmi lembaga atau platform transaksi komersial. Screenshot merupakan rekaman skenario demonstrasi pada saat pengambilan; nominal, waktu, pengguna, dan status di dalamnya bukan data langsung dari aplikasi yang sedang berjalan.

## Daftar isi

1. [Gambaran sistem dan peran](#gambaran-sistem)
2. [Fitur dan aturan bisnis terbaru](#fitur-terbaru)
3. [Alur proses menyeluruh](#alur-proses)
4. [Antarmuka Guest atau Publik](#antarmuka-publik)
5. [Antarmuka Buyer](#antarmuka-buyer)
6. [Antarmuka Admin Unit](#antarmuka-admin)
7. [Antarmuka Superadmin](#antarmuka-superadmin)
8. [Dokumentasi proses Harga Tetap](#proses-harga-tetap)
9. [Dokumentasi proses Lelang Tertutup](#proses-lelang)
10. [Pelanggaran dan pembatasan akun](#pembatasan-akun)
11. [Arsip implementasi Harga Tetap lama](#arsip-lama)
12. [Tech Stack, arsitektur, dan struktur proyek](#arsitektur)
13. [Dokumentasi analisis dan desain sistem](#dokumentasi-sistem)
14. [Performance Testing](#performance-testing)
15. [Konteks akademik dan batasan penggunaan](#disclaimer)

<a id="gambaran-sistem"></a>
## 1. Gambaran sistem dan peran

Sistem menghubungkan kegiatan operasional unit dengan pengalaman pembeli. Barang dicatat bersama identitas nasabah, kode SBG, spesifikasi, media, serta jatuh tempo. Setelah memenuhi ketentuan pemasaran, Admin Unit menerbitkan sesi penjualan. Buyer bertransaksi melalui katalog, sementara Superadmin memantau hasil lintas unit.

| Peran | Tanggung jawab |
| --- | --- |
| Guest / Publik | Menelusuri katalog, membaca detail barang dan bantuan, mendaftar atau masuk. |
| Buyer | Menyimpan wishlist, membeli Harga Tetap, mengikuti lelang, membayar, mengonfirmasi transaksi selesai, serta membaca notifikasi dan riwayat pelanggaran. |
| Admin Unit | Mengelola barang dan pemasaran unit sendiri, memproses pembayaran lelang, mengunggah bukti serah-terima, serta membaca laporan dan riwayat. |
| Superadmin | Mengelola unit, rekening, Admin Unit dan akun Superadmin; memantau transaksi, barang, laporan, serta pelanggaran lintas unit. |

Pendaftaran publik ditujukan bagi buyer. Akun pengelola mengikuti pembagian peran dan kewenangan masing-masing.

<a id="fitur-terbaru"></a>
## 2. Fitur dan aturan bisnis terbaru

| Modul | Perilaku yang tersedia |
| --- | --- |
| Katalog | Pencarian dan filter barang, detail media dan spesifikasi, identitas unit, status ketersediaan, Harga Tetap dan Lelang Tertutup. |
| Inventaris | Pencatatan dan koreksi data barang/nasabah, media, jatuh tempo, perpanjangan, penebusan, jaminan kembali, pemasaran, serta riwayat perubahan. |
| Harga Tetap | Checkout melalui Midtrans Snap; reservasi pembayaran 15 menit; satu invoice Harga Tetap aktif per buyer dan perlindungan barang dari klaim bersamaan. |
| Lelang Tertutup | Penawaran privat selama sesi aktif, pembatasan mengikuti sesi lain saat masih memiliki penawaran aktif, penentuan pemenang dan harga bayar setelah deadline. |
| Pembayaran lelang | Unggah bukti transfer untuk diverifikasi/ditolak Admin Unit, atau konfirmasi pembayaran langsung oleh Admin Unit. |
| Penyelesaian | Pembayaran lunas dilanjutkan bukti serah-terima dari Admin Unit dan konfirmasi selesai oleh buyer; tersedia penyelesaian otomatis setelah tenggang 3 hari dari unggah bukti melalui proses otomatis. |
| Notifikasi | Pusat notifikasi sesuai peran, penanda belum dibaca, tandai semua dibaca, dan Web Push setelah pengguna memberi izin perangkat. |
| Laporan | Ringkasan nilai dan volume transaksi, tren Harga Tetap dan Lelang Tertutup, filter periode, serta monitoring unit. |
| Pelanggaran | Riwayat gagal bayar lelang lintas unit, eskalasi pembatasan akun, dan informasi masa pembatasan. |
| Nota | Halaman nota transaksi untuk buyer dan pengelola dengan tampilan siap cetak. |

**Makna status transaksi:** `menunggu_pembayaran` menunjukkan tagihan aktif; `bukti_diunggah` merupakan tahap pemeriksaan bukti pada alur pembayaran manual lelang; `lunas` berarti pembayaran sudah sah, tetapi penyelesaian serah-terima masih perlu dipantau; `selesai` berarti transaksi telah dituntaskan. Pembayaran gagal dan bukti ditolak ditampilkan sebagai kondisi tersendiri. Karena itu, **pembayaran berhasil tidak langsung berarti buyer sudah menyelesaikan transaksi**.

Harga Tetap terbaru menggunakan konfirmasi pembayaran dari server Midtrans. Admin Unit tidak lagi memverifikasi bukti transfer manual untuk transaksi Harga Tetap Midtrans. Konfirmasi pada browser memperbarui tampilan, sedangkan status pembayaran berasal dari pemeriksaan server. Galeri implementasi lama tetap tersedia pada bagian arsip.

<a id="alur-proses"></a>
## 3. Alur proses menyeluruh

```text
Superadmin menyiapkan unit, rekening, dan akun pengelola
  → Admin Unit mencatat barang, nasabah, spesifikasi, media, dan jatuh tempo
  → Barang yang memenuhi syarat dipasarkan
      ├─ Harga Tetap → reservasi → Midtrans → pembayaran lunas
      └─ Lelang Tertutup → bid → deadline → hasil → pembayaran pemenang
  → Admin Unit mengunggah bukti serah-terima setelah pembayaran sah
  → Buyer mengonfirmasi transaksi selesai
      └─ Sistem dapat menyelesaikan otomatis setelah tenggang 3 hari
  → Nota, riwayat, notifikasi, dan monitoring mencerminkan progres transaksi
```

Jika pembayaran Harga Tetap gagal atau kedaluwarsa, reservasi dilepas sesuai proses sinkronisasi dan barang dapat tersedia kembali. Jika pemenang lelang gagal membayar sampai batas waktu, sistem memproses pelanggaran dan pembatasan akun sesuai kebijakan. Barang yang akan dijual kembali mengikuti proses pemasaran ulang.

## Panduan membaca galeri

Setiap tampilan disajikan dengan judul halaman atau tahapan proses, fungsi layar, dan penjelasan posisinya dalam alur. Klik gambar untuk melihat berkas pada resolusi aslinya. Nama dan lokasi berkas sumber dipertahankan; spasi pada tautan dikodekan agar gambar dapat ditampilkan di repository. Tampilan berdasarkan peran dijelaskan lebih dahulu, kemudian proses bisnis disusun dari awal sampai selesai.


<a id="antarmuka-publik"></a>
## 4. Antarmuka Guest / Publik

Area publik menjadi pintu masuk untuk mengenali barang dan memahami prosedur pembelian sebelum pengguna melakukan transaksi melalui akun buyer.


### Katalog publik

Menampilkan daftar barang dalam kartu produk beserta harga, mode penjualan, dan statusnya. Panel pencarian serta filter membantu mempersempit pilihan sebelum pengunjung membuka detail barang.

![Katalog publik](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Katalog.png)


### Login

Form masuk menggunakan identitas akun dan kata sandi. Setelah autentikasi, sistem mengarahkan pengguna sesuai perannya; buyer yang terkena penangguhan login menerima informasi pembatasan.

![Login](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Login.png)


### Registrasi buyer

Form pendaftaran memuat nama lengkap, nomor telepon, alamat email, dan kata sandi. Akun ini digunakan untuk wishlist, pembelian, penawaran, serta pemantauan transaksi.

![Registrasi buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Register.png)


### Pusat Bantuan

Menyediakan pencarian dan daftar pertanyaan mengenai pembayaran, penawaran, hasil lelang, serta penggunaan aplikasi. Pengunjung dapat membaca panduan sebelum masuk ke alur transaksi.

![Pusat Bantuan](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Guest%20%28Publik%29/Halaman%20Pusat%20Bantuan.png)


<a id="antarmuka-buyer"></a>
## 5. Antarmuka Buyer

Buyer memperoleh ringkasan aktivitas, daftar barang yang disimpan, progres transaksi, dan informasi pembatasan melalui halaman berikut.


### Beranda buyer

Menampilkan sapaan pengguna, status pembatasan akun, ringkasan aktivitas, serta tautan menuju pekerjaan yang perlu ditindaklanjuti. Beranda membantu buyer mengetahui kondisi akun sebelum membeli atau menawar.

![Beranda buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Beranda%20Buyer.png)


### Wishlist

Mengumpulkan barang yang ditandai oleh buyer. Informasi harga dan mode penjualan tetap ditampilkan agar buyer dapat membuka kembali detail barang yang diminati.

![Wishlist](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Wishlist.png)


### Daftar transaksi buyer

Menyajikan transaksi dengan barang, nominal, dan status progresnya. Filter dan tab membantu membedakan transaksi yang masih perlu dibayar, diproses, atau sudah masuk riwayat.

![Daftar transaksi buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Transaksi.png)


### Pelanggaran buyer

Menjelaskan pembatasan yang sedang berlaku, fitur yang terdampak, sisa waktu, dan riwayat pelanggaran. Buyer dapat menelusuri penyebab pembatasan tanpa bergantung pada pesan singkat saat tombol transaksi ditolak.

![Pelanggaran buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Pelanggaran.png)


### Pusat notifikasi buyer

Menampilkan pemberitahuan terkait pembayaran, lelang, dan aktivitas transaksi. Tersedia penyaringan notifikasi belum dibaca serta tindakan tandai semua dibaca.

![Pusat notifikasi buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Notifikasi.png)


### Notifikasi buyer pada perangkat

Mendokumentasikan pusat notifikasi pada layar ponsel dan pemberitahuan yang tampil melalui sistem perangkat. Notifikasi membantu buyer mengetahui perubahan transaksi di luar halaman detail.

![Notifikasi buyer pada perangkat](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Notifikasi%20Buyer.png)


### Web Push pada ponsel

Memperlihatkan notifikasi aplikasi pada panel notifikasi perangkat. Pengiriman memerlukan dukungan browser, izin pengguna, dan konfigurasi Web Push; penerimaan tidak mewajibkan pemasangan PWA atau fitur offline.

![Web Push pada ponsel](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Notifikasi%20Mobile.jpg)


### Profil buyer

Merangkum identitas, informasi kontak, keamanan akun, sesi, dan informasi pembatasan. Pengguna dapat memperbarui profil dan mengelola kata sandi melalui tindakan yang disediakan.

![Profil buyer](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Buyer/Halaman%20Profil%20Buyer.png)


<a id="antarmuka-admin"></a>
## 6. Antarmuka Admin Unit

Area operasional dibatasi pada unit milik Admin Unit yang masuk. Urutan halaman mendukung pemantauan, pencatatan barang, pemasaran, pemeriksaan riwayat, dan tindak lanjut transaksi.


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

Daftar pengguna bermasalah menampilkan tingkat pembatasan dan informasi pelanggaran. Admin dapat meninjau kasus yang berkaitan dengan unit serta riwayat yang relevan untuk pemantauan.

![Pelanggaran pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Pelanggaran%20Pada%20Admin%20Unit.png)


### Notifikasi Admin Unit

Pusat notifikasi operasional unit mengumpulkan peristiwa yang perlu diperiksa, seperti perubahan pembayaran dan transaksi. Penanda baca membantu memisahkan pemberitahuan baru dan yang sudah ditindaklanjuti.

![Notifikasi Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Notifikasi%20Admin%20Unit.png)


### Profil Admin Unit

Menampilkan identitas admin, unit penugasan, informasi akun, dan keamanan sesi. Pengubahan kata sandi tersedia melalui tindakan profil.

![Profil Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Antarmuka%20Sistem/Admin%20Unit/Halaman%20Profil%20Admin%20Unit.png)


<a id="antarmuka-superadmin"></a>
## 7. Antarmuka Superadmin

Superadmin menangani pengelolaan organisasi dan pengawasan lintas unit. Ringkasan nasional terhubung dengan detail unit, barang, transaksi, serta pelanggaran.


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

Menampilkan grafik perbandingan dan tabel performa unit. Detail monitoring digunakan untuk menelusuri barang serta tahap transaksi, termasuk pembayaran lunas yang masih menunggu penyelesaian buyer.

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


<a id="proses-harga-tetap"></a>
## 8. Proses bisnis Harga Tetap — implementasi terbaru

Harga Tetap menjual barang pada nominal yang ditentukan Admin Unit. Buyer membuat reservasi dan membayar melalui Midtrans Snap. Pembayaran yang sah dilanjutkan dengan serah-terima dan penyelesaian transaksi.

1. Admin memilih Harga Tetap dan menerbitkan pemasaran.
2. Buyer membuka detail dan memulai pembelian.
3. Sistem membuat reservasi 15 menit; buyer memilih metode pembayaran.
4. Server menyinkronkan hasil Midtrans menjadi menunggu, lunas, atau gagal.
5. Setelah lunas, Admin Unit mengunggah bukti serah-terima.
6. Buyer mengonfirmasi selesai, atau sistem menyelesaikan secara otomatis setelah tenggang yang berlaku.

Reservasi barang mencegah pembelian bersamaan oleh buyer lain. Pembatasan invoice aktif juga mencegah buyer membuka pembayaran Harga Tetap lain selama tagihan sebelumnya masih aktif.


### Memilih mode Harga Tetap

Admin Unit menetapkan mode Harga Tetap dan nominal penjualan melalui dialog pemasaran barang. Penerbitan sesi membuat penawaran tersedia bagi buyer sesuai status dan ketentuan barang.

![Memilih mode Harga Tetap](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pemilihan%20Mode%20Penjualan%20Harga%20Tetap%20oleh%20Admin%20Unit.png)


### Detail pemasaran Harga Tetap pada Admin Unit

Menampilkan harga, identitas barang, progres penjualan, dan informasi aktivitas pemasaran. Halaman ini menjadi tempat admin memantau perubahan pembayaran sampai serah-terima.

![Detail pemasaran Harga Tetap pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Detail%20Pemasaran%20Harga%20Tetap%20pada%20Admin%20Unit.png)


### Detail Harga Tetap pada buyer

Buyer membaca media, spesifikasi, harga, informasi unit, dan tombol pembelian. Harga yang ditampilkan menjadi dasar tagihan dari data server saat checkout.

![Detail Harga Tetap pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Detail%20Barang%20Harga%20Tetap%20pada%20Buyer.png)


### Barang Harga Tetap tidak tersedia

Detail barang menampilkan keadaan tidak tersedia ketika barang tidak dapat diklaim untuk pembelian baru. Buyer memperoleh alasan status sehingga tidak melanjutkan checkout pada barang yang sedang terkunci atau sudah tidak tersedia.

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


### Pembayaran Harga Tetap berhasil pada buyer

Status pembayaran berubah menjadi berhasil setelah sinkronisasi server. Tahap berikutnya menunjukkan kebutuhan serah-terima; buyer dapat membaca ringkasan transaksi tanpa mengulangi pembayaran.

![Pembayaran Harga Tetap berhasil pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Berhasil%20pada%20Buyer.png)


### Pembayaran Harga Tetap berhasil pada Admin Unit

Admin melihat pembayaran sudah lunas dan dapat melanjutkan pekerjaan serah-terima. Transaksi Midtrans tidak membutuhkan unggah atau verifikasi bukti transfer manual oleh Admin Unit.

![Pembayaran Harga Tetap berhasil pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Berhasil%20pada%20Admin%20Unit.png)


### Pembayaran Harga Tetap gagal pada buyer

Buyer memperoleh status gagal pada detail pembayaran. Informasi ini membedakan kegagalan pembayaran dari transaksi yang sudah lunas atau masih menunggu gateway.

![Pembayaran Harga Tetap gagal pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Gagal%20pada%20Buyer.png)


### Pembayaran Harga Tetap gagal pada Admin Unit

Admin dapat memantau kegagalan pembayaran dan status pemasaran barang. Pelepasan reservasi serta ketersediaan kembali mengikuti proses sinkronisasi atau pemasaran ulang sistem.

![Pembayaran Harga Tetap gagal pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Pembayaran%20Harga%20Tetap%20Gagal%20pada%20Admin%20Unit.png)


### Menunggu penyelesaian buyer pada Admin Unit

Bukti serah-terima sudah terlihat, tetapi tahap penyelesaian buyer belum tuntas. Tampilan menjaga agar pembayaran lunas dan unggah bukti tidak dibaca sebagai konfirmasi selesai dari buyer.

![Menunggu penyelesaian buyer pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Belum%20Selesai%20pada%20Admin%20Unit.png)


### Menunggu konfirmasi selesai pada buyer

Buyer dapat memeriksa bukti serah-terima dan menggunakan tindakan penyelesaian setelah barang diterima. Jika belum dikonfirmasi, transaksi masih berada pada tahap menunggu penyelesaian.

![Menunggu konfirmasi selesai pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Belum%20Selesai%20pada%20Buyer.png)


### Transaksi Harga Tetap selesai pada Admin Unit

Progres transaksi sudah menampilkan penyelesaian, beserta bukti serah-terima yang terkait. Admin dapat membedakannya dari transaksi yang baru dibayar atau masih menunggu buyer.

![Transaksi Harga Tetap selesai pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Selesai%20pada%20Admin%20Unit.png)


### Transaksi Harga Tetap selesai pada buyer

Seluruh tahap pembelian, pembayaran, dan penyelesaian telah terlewati. Detail menjadi catatan akhir transaksi dan mendukung akses ke informasi atau nota yang tersedia.

![Transaksi Harga Tetap selesai pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Gambar%20Transaksi%20Harga%20Tetap%20Selesai%20pada%20Buyer.png)


<a id="proses-lelang"></a>
## 9. Proses bisnis Lelang Tertutup berbasis Vickrey Auction

Lelang Tertutup menerima nominal penawaran yang tidak ditampilkan kepada peserta lain selama sesi aktif. Setelah deadline, sistem menentukan pemenang berdasarkan penawaran tertinggi, sedangkan harga bayar mengikuti penawaran peringkat kedua. Jika hanya ada satu penawaran valid, harga bayar menggunakan harga dasar.

| Kondisi hasil | Penentuan sistem |
| --- | --- |
| Beberapa penawaran valid | Penawar tertinggi menang dan membayar nilai penawaran peringkat kedua. |
| Penawaran tertinggi sama | Penawaran yang masuk lebih awal menang; jika waktu sama, ID menjadi urutan penentu. Harga bayar mengikuti peringkat kedua yang bernilai sama. |
| Satu penawaran valid | Penawar tersebut menang dengan harga bayar sebesar harga dasar. |
| Tanpa penawaran | Sesi gagal tanpa pemenang dan tanpa harga akhir. |

Hasil diproses melalui settlement setelah tenggat, sehingga tersedianya hasil bergantung pada proses pemrosesan otomatis. Pembayaran pemenang menggunakan alur bukti transfer atau bayar langsung yang ditangani Admin Unit; integrasi Midtrans Harga Tetap tidak menggantikan alur ini.

### 9.1 Skenario utama dengan beberapa penawaran valid


#### Memilih mode Lelang Tertutup

Admin menetapkan mode lelang, harga dasar, dan durasi sebelum menerbitkan sesi. Perhitungan waktu mendukung pengaturan yang lebih rinci daripada tanggal saja.

![Memilih mode Lelang Tertutup](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pemilihan%20Mode%20Penjualan%20Lelang%20Tertutup%20oleh%20Admin%20Unit.png)


#### Sesi lelang aktif pada Admin Unit

Admin memantau identitas barang, harga dasar, countdown, dan aktivitas sesi. Nominal penawaran peserta tidak dibuka melalui tampilan operasional sebelum batas waktu sesi berakhir.

![Sesi lelang aktif pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Sesi%20Lelang%20Tertutup%20Aktif%20pada%20Admin%20Unit.png)


#### Detail barang lelang pada buyer

Buyer membaca harga dasar, spesifikasi, unit, dan sisa waktu sesi sebelum menawar. Tombol penawaran membawa buyer ke formulir setelah pemeriksaan sesi dan pembatasan akun.

![Detail barang lelang pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Detail%20Barang%20Lelang%20Tertutup%20pada%20Buyer.png)


#### Mengajukan penawaran

Form penawaran memuat nominal serta ketentuan lelang yang harus dipahami buyer. Penawaran dikirim untuk sesi aktif dan baru dibandingkan dalam penentuan hasil setelah deadline.

![Mengajukan penawaran](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pengajuan%20Penawaran%20Lelang%20Tertutup.jpeg)


#### Pembatasan penawaran pada sesi lain

Buyer yang masih mengikuti Lelang Tertutup aktif diberi informasi pembatasan ketika membuka sesi lain. Aturan ini membantu menjaga satu partisipasi lelang aktif sesuai pemeriksaan sistem.

![Pembatasan penawaran pada sesi lain](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pembatasan%20Penawaran%20Selama%20Mengikuti%20Lelang%20Tertutup%20Aktif%20.png)


#### Hasil lelang pada Admin Unit

Setelah settlement, admin dapat membaca hasil, peringkat penawaran, pemenang, dan harga bayar. Data hasil menjadi dasar tindak lanjut pembayaran pemenang.

![Hasil lelang pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Hasil%20Lelang%20Tertutup%20pada%20Admin%20Unit.png)


#### Hasil lelang pada pemenang

Buyer pemenang menerima pemberitahuan kemenangan, harga yang harus dibayar, dan batas waktu pembayaran. Nilai tagihan dapat berbeda dari nominal penawaran pemenang karena aturan Vickrey.

![Hasil lelang pada pemenang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Hasil%20Lelang%20Tertutup%20pada%20Peserta%20Pemenang%20.png)


#### Hasil lelang pada peserta yang tidak menang

Peserta memperoleh informasi bahwa penawarannya tidak memenangkan sesi. Halaman ini membedakan hasil partisipasi dari tagihan pembayaran yang hanya menjadi kewajiban pemenang.

![Hasil lelang pada peserta yang tidak menang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Hasil%20Lelang%20Tertutup%20pada%20Bukan%20Peserta%20Pemenang%20.png)


#### Pembayaran pemenang lelang

Detail pembayaran menjelaskan nominal, rekening/instruksi, dan tindakan pengiriman bukti. Pemenang wajib menindaklanjuti sebelum deadline pembayaran untuk menghindari pelanggaran gagal bayar.

![Pembayaran pemenang lelang](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pembayaran%20Pemenang%20Lelang%20Tertutup.png)


#### Konfirmasi pembayaran langsung oleh Admin Unit

Dialog ini digunakan saat pemenang membayar langsung kepada unit. Admin memeriksa nominal dan rincian transaksi sebelum mencatat pembayaran; jalur ini berbeda dari pemeriksaan unggahan bukti transfer.

![Konfirmasi pembayaran langsung oleh Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Konfirmasi%20Pembayaran%20Pemenang%20oleh%20Admin%20Unit.png)


#### Pembayaran lelang terverifikasi pada Admin Unit

Progres menunjukkan pembayaran telah disahkan, sementara bukti serah-terima masih menjadi pekerjaan berikutnya. Admin memantau metode serta riwayat pembayaran dari detail pemasaran/transaksi.

![Pembayaran lelang terverifikasi pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Lelang%20Tertutup%20Berbasis%20Vickrey%20Auction/Skenario%20Utama%20Lelang%20dengan%20Beberapa%20Penawaran%20Valid/Gambar%20Pembayaran%20Lelang%20Tertutup%20Terverifikasi%20pada%20Admin%20Unit.png)


#### Pembayaran lelang terverifikasi pada pemenang

Pemenang melihat pembayaran sah dan tahap menunggu serah-terima. Status ini belum menyatakan bahwa penerimaan barang telah dikonfirmasi selesai oleh buyer.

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


### 9.2 Variasi kondisi penentuan hasil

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


<a id="pembatasan-akun"></a>
## 10. Gagal bayar lelang, pelanggaran, dan pembatasan akun

Gagal bayar pemenang lelang ditangani melalui pencatatan pelanggaran dan pembatasan berjenjang. Riwayat lintas unit membantu sistem serta pengelola melihat kejadian terkait akun yang sama.

| Level | Durasi standar | Dampak |
| --- | --- | --- |
| 1 | 7 hari | Mengikuti Lelang Tertutup dibatasi; Harga Tetap tetap tersedia. |
| 2 | 30 hari | Mengikuti Lelang Tertutup dan pembelian Harga Tetap dibatasi. |
| 3 | 365 hari | Login ditangguhkan, serta pembelian dan penawaran dibatasi. |

Eskalasi dihitung dari kejadian yang memenuhi ketentuan dan urutan masa pembatasan; angka riwayat kejadian tidak selalu sama dengan level pembatasan. Kebijakan level 1 dan 2 tidak memblokir penyelesaian kewajiban transaksi yang sudah ada. Pada level 3, penangguhan login turut membatasi akses akun.



### Pembatasan akun Level 1

Detail lelang memperlihatkan bahwa buyer tidak dapat mengajukan penawaran selama masa pembatasan Level 1. Informasi pembatasan menjelaskan status akun sebelum buyer melanjutkan aktivitas.

![Pembatasan akun Level 1](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penanganan%20Gagal%20Bayar%20Pemenang%20Lelang%20melalui%20Pelanggaran%20dan%20Pembatasan%20Akun/Gambar%20Pembatasan%20Akun%20Buyer%20Level%201.png)


### Pembatasan akun Level 2

Contoh detail Harga Tetap dan Lelang Tertutup menunjukkan kedua jalur transaksi baru dibatasi. Buyer dapat membaca penyebab dan masa pembatasan melalui halaman pelanggaran.

![Pembatasan akun Level 2](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penanganan%20Gagal%20Bayar%20Pemenang%20Lelang%20melalui%20Pelanggaran%20dan%20Pembatasan%20Akun/Gambar%20Pembatasan%20Akun%20Buyer%20Level%202.png)


### Penangguhan login Level 3

Halaman login menampilkan penolakan masuk bagi akun yang sedang ditangguhkan. Kondisi ini merupakan tingkat pembatasan tertinggi dengan durasi standar 365 hari.

![Penangguhan login Level 3](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penanganan%20Gagal%20Bayar%20Pemenang%20Lelang%20melalui%20Pelanggaran%20dan%20Pembatasan%20Akun/Gambar%20Pembatasan%20Akun%20Buyer%20Level%203.png)


<a id="arsip-lama"></a>
## 11. Arsip implementasi Harga Tetap lama

Enam gambar dalam folder **Implementasi Lama** tetap disertakan agar seluruh dokumentasi sumber tercakup. Gambar ini merekam alur Harga Tetap dengan unggah bukti transfer dan verifikasi manual yang telah digantikan Midtrans pada implementasi terbaru. Gunakan bagian 8 sebagai acuan operasional Harga Tetap saat ini.

<details>
<summary>Buka 6 screenshot arsip Harga Tetap dengan verifikasi manual</summary>



### Arsip — pemilihan Harga Tetap

Dialog versi lama saat Admin Unit memilih mode Harga Tetap. Gambar dipertahankan sebagai dokumentasi perkembangan antarmuka pemasaran.

![Arsip — pemilihan Harga Tetap](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Pemilihan%20Mode%20Penjualan%20Harga%20Tetap%20oleh%20Admin%20Unit%20.png)


### Arsip — detail barang Harga Tetap

Detail barang pada implementasi lama sebelum integrasi pembayaran Midtrans. Tombol pembelian mengarah pada alur pembayaran manual versi tersebut.

![Arsip — detail barang Harga Tetap](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Detail%20Barang%20Harga%20Tetap%20pada%20Buyer%20.png)


### Arsip — detail pembayaran manual

Buyer membaca rekening tujuan dan mengunggah bukti transfer. Proses ini memerlukan pemeriksaan admin dan bukan checkout Harga Tetap terbaru.

![Arsip — detail pembayaran manual](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Detail%20Pembayaran%20Harga%20Tetap%20pada%20Buyer%20.png)


### Arsip — verifikasi atau penolakan pembayaran

Dialog Admin Unit memperlihatkan pemeriksaan bukti dan pilihan verifikasi/penolakan. Tindakan manual ini tidak digunakan untuk transaksi Harga Tetap Midtrans terbaru.

![Arsip — verifikasi atau penolakan pembayaran](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Verifikasi%20Pembayaran%20Pembelian%20Barang.jpeg)


### Arsip — bukti Harga Tetap ditolak pada Admin Unit

Tampilan admin menunjukkan hasil penolakan bukti dalam proses lama. Status ini mendokumentasikan penanganan bukti transfer pada versi sebelum Midtrans.

![Arsip — bukti Harga Tetap ditolak pada Admin Unit](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%20Transaksi%20Harga%20Tetap%20Ditolak%20pada%20Admin%20Unit%20.png)


### Arsip — bukti Harga Tetap ditolak pada buyer

Buyer menerima informasi penolakan bukti pada detail pembayaran lama. Contoh ini dipisahkan dari pembayaran gagal melalui gateway pada implementasi terbaru.

![Arsip — bukti Harga Tetap ditolak pada buyer](docs/Antarmuka%20Sistem/Implementasi%20Proses%20Bisnis%20Utama/Implementasi%20Penjualan%20Barang%20Melalui%20Harga%20Tetap/Implementasi%20Lama/Gambar%204.46%20Transaksi%20Harga%20Tetap%20Ditolak%20pada%20Buyer%20.png)


</details>


<a id="arsitektur"></a>
## 12. Tech Stack, arsitektur, dan struktur proyek

Next.js App Router menangani halaman dan API. Komponen tampilan memanggil layanan bisnis, sementara Drizzle ORM mengakses PostgreSQL. Better Auth menyediakan sesi dan autentikasi; pemeriksaan peran dan unit diterapkan pada jalur yang memerlukan otorisasi.

### 12.1 Tech Stack

Badge di bagian atas menampilkan versi paket yang dikunci dalam [`package-lock.json`](package-lock.json), serta Node.js 22 sesuai Dockerfile. Versi server PostgreSQL dan Docker Engine tidak dikunci di repository, sehingga badgenya hanya menampilkan nama dan logo.

Tabel berikut merangkum teknologi antarmuka, layanan server, dan penyimpanan data. Rentang versi pada tabel mengikuti deklarasi [`package.json`](package.json).

| Lapisan | Teknologi / versi deklarasi | Penggunaan dalam proyek |
| --- | --- | --- |
| Runtime | Node.js 22 Alpine pada Dockerfile | Menjalankan build dan server aplikasi. |
| Framework full-stack | Next.js `^15.3.1` | App Router, Server Components, halaman, layout, dan route handler API. |
| Antarmuka | React dan React DOM `^19.0.0` | Komponen UI, interaksi pengguna, dan render halaman. |
| Bahasa | TypeScript `^5.8.3` | Tipe data untuk komponen, kontrak API, layanan, dan skema. |
| Styling | Tailwind CSS `^3.4.17` | Utility class, layout responsif, dan konsistensi tampilan. |
| Varian komponen | class-variance-authority `^0.7.1` | Mendefinisikan varian gaya komponen UI. |
| Penggabungan class | clsx `^2.1.1`, tailwind-merge `^3.3.0` | Menyusun class kondisional dan menyelesaikan konflik utility Tailwind. |
| Ikon | lucide-react `^0.511.0` | Ikon navigasi, status, dan tindakan pada antarmuka. |
| Database | PostgreSQL | Menyimpan akun, unit, barang, pemasaran, bid, transaksi, dan notifikasi. Versi server bergantung pada lingkungan database. |
| ORM | Drizzle ORM `^0.45.2` | Definisi skema, query bertipe, dan akses data relasional. |
| Driver database | pg `^8.20.0` | Koneksi PostgreSQL dari server Node.js dan skrip operasional. |
| Autentikasi | Better Auth dan @better-auth/drizzle-adapter `^1.6.7` | Autentikasi dan sesi dengan penyimpanan melalui adapter Drizzle. |
| PDF dan tangkapan elemen | jsPDF `^4.2.1`, html2canvas `^1.4.1` | Mendukung pembuatan dokumen PDF dan pengubahan elemen tampilan menjadi gambar. |
| Pencetakan | Browser print | Mencetak halaman nota transaksi. |

### 12.2 Tooling pengembangan dan pengujian

| Kategori | Teknologi / versi deklarasi | Kegunaan |
| --- | --- | --- |
| Build CSS | PostCSS `^8.5.3`, Autoprefixer `^10.4.20` | Memproses CSS dan menambahkan prefix sesuai target browser. |
| Pengelolaan skema | drizzle-kit `^0.31.7` | Menghasilkan migrasi, menyinkronkan skema, dan membuka Drizzle Studio. |
| Eksekusi skrip TypeScript | tsx `^4.20.6` | Menjalankan skrip migrasi, perbaikan, dan skenario data. |
| Pengujian UI | @testing-library/react `^16.3.0`, @testing-library/dom `^10.4.1` | Menguji komponen melalui elemen dan perilaku antarmuka. |
| Simulasi interaksi | @testing-library/user-event `^14.6.1` | Mensimulasikan tindakan pengguna pada pengujian UI. |
| Assertion DOM | @testing-library/jest-dom `^6.6.3` | Menambahkan matcher untuk kondisi elemen DOM. |
| Lingkungan DOM | jsdom `^26.1.0` | Menyediakan lingkungan DOM untuk pengujian di Node.js. |
| Analisis kode | ESLint `^9.25.1`, eslint-config-next `^15.3.1` | Dependency analisis statis dan aturan Next.js dalam proyek. |
| Definisi tipe | @types/node, @types/react, @types/react-dom, @types/pg | Definisi TypeScript untuk runtime dan pustaka terkait. |
| Pengelolaan dependency | npm dan package-lock.json | Menjaga konsistensi versi dependency proyek. |

### 12.3 Arsitektur aplikasi

| Lapisan | Tanggung jawab |
| --- | --- |
| Presentasi | Halaman dan komponen sesuai peran untuk katalog, administrasi, transaksi, dan monitoring. |
| Layanan aplikasi | Menjalankan aturan inventaris, pemasaran, hasil lelang, pembayaran, dan penyelesaian transaksi. |
| Akses data | Mengelola query dan relasi data melalui Drizzle ORM serta PostgreSQL. |
| Identitas dan akses | Menyediakan sesi pengguna serta pembatasan kewenangan menurut peran dan unit. |

Pemisahan lapisan membantu menjaga konsistensi aturan bisnis antara antarmuka buyer, operasional Admin Unit, dan monitoring Superadmin. Rincian konfigurasi lingkungan dan prosedur operasional tidak dicantumkan dalam dokumentasi publik ini.

### 12.4 Struktur proyek

```text
app/                         Halaman dan layanan aplikasi
components/                  Komponen antarmuka yang digunakan kembali
lib/                         Aturan bisnis, kontrak data, dan akses data
public/                      Identitas visual dan aset statis
tests/                       Pengujian otomatis
docs/                        Dokumentasi analisis, desain, dan evaluasi
```

<a id="dokumentasi-sistem"></a>
## 13. Dokumentasi analisis dan desain sistem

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

### 13.1 Kerangka Berpikir

Menjelaskan urutan penelitian dari pengumpulan data, pengembangan sistem, hingga penyusunan laporan.

<details>
<summary>Lihat diagram Kerangka Berpikir</summary>

#### Kerangka Berpikir

![Kerangka Berpikir](docs/Kerangka%20Berpikir/Kerangka%20Berpikir.png)


</details>

### 13.2 Use Case

Memetakan aktor dan layanan sistem sehingga cakupan kebutuhan setiap peran dapat ditinjau sebelum membaca alur implementasi.

<details>
<summary>Lihat diagram Use Case</summary>

- [Use Case Ruang Agunan (PDF)](docs/Use%20Case/Use%20Case%20Ruang%20Agunan.pdf)
#### Use Case Ruang Agunan

![Use Case Ruang Agunan](docs/Use%20Case/Use%20Case%20Ruang%20Agunan.png)


</details>

### 13.3 Activity Diagram

Menggambarkan aktivitas, pembagian tanggung jawab, keputusan, dan jalur alternatif dalam proses aplikasi.

<details>
<summary>Lihat diagram Activity Diagram</summary>

- [Activity Diagram Lengkap Ruang Agunan (PDF)](docs/Activity%20Diagram/Activity%20Diagram%20Lengkap%20Ruang%20Agunan.pdf)
#### Activity Diagram Lengkap Ruang Agunan

![Activity Diagram Lengkap Ruang Agunan](docs/Activity%20Diagram/Activity%20Diagram%20Lengkap%20Ruang%20Agunan.png)

#### Activity Diagram Login

![Activity Diagram Login](docs/Activity%20Diagram/Activity%20Diagram%20Login.png)

#### Activity Diagram Manajemen Unit dan Akun Admin Unit

![Activity Diagram Manajemen Unit dan Akun Admin Unit](docs/Activity%20Diagram/Activity%20Diagram%20Manajemen%20Unit%20dan%20Akun%20Admin%20Unit.png)

#### Activity Diagram Monitoring Unit oleh Superadmin

![Activity Diagram Monitoring Unit oleh Superadmin](docs/Activity%20Diagram/Activity%20Diagram%20Monitoring%20Unit%20oleh%20Superadmin.png)

#### Activity Diagram Pelanggaran dan Pembatasan Akun

![Activity Diagram Pelanggaran dan Pembatasan Akun](docs/Activity%20Diagram/Activity%20Diagram%20Pelanggaran%20dan%20Pembatasan%20Akun.png)

#### Activity Diagram Pembelian Barang Harga Tetap

![Activity Diagram Pembelian Barang Harga Tetap](docs/Activity%20Diagram/Activity%20Diagram%20Pembelian%20Barang%20Harga%20Tetap.png)

#### Activity Diagram Pembelian Barang Lelang Tertutup

![Activity Diagram Pembelian Barang Lelang Tertutup](docs/Activity%20Diagram/Activity%20Diagram%20Pembelian%20Barang%20Lelang%20Tertutup.png)


</details>

### 13.4 Sequence Diagram

Menjelaskan urutan interaksi aktor, antarmuka, layanan, dan penyimpanan data untuk setiap skenario utama.

<details>
<summary>Lihat diagram Sequence Diagram</summary>

#### Sequence Diagram Kelola Unit dan Akun Admin Unit

![Sequence Diagram Kelola Unit dan Akun Admin Unit](docs/Sequence%20Diagram/Sequence%20Diagram%20Kelola%20Unit%20dan%20Akun%20Admin%20Unit.png)

#### Sequence Diagram Login

![Sequence Diagram Login](docs/Sequence%20Diagram/Sequence%20Diagram%20Login.png)

#### Sequence Diagram Manajemen Unit dan Akun Admin Unit

![Sequence Diagram Manajemen Unit dan Akun Admin Unit](docs/Sequence%20Diagram/Sequence%20Diagram%20Manajemen%20Unit%20dan%20Akun%20Admin%20Unit.png)

#### Sequence Diagram Monitoring Unit oleh Superadmin

![Sequence Diagram Monitoring Unit oleh Superadmin](docs/Sequence%20Diagram/Sequence%20Diagram%20Monitoring%20Unit%20oleh%20Superadmin.png)

#### Sequence Diagram Pelanggaran dan Pembatasan Akun

![Sequence Diagram Pelanggaran dan Pembatasan Akun](docs/Sequence%20Diagram/Sequence%20Diagram%20Pelanggaran%20dan%20Pembatasan%20Akun.png)

#### Sequence Diagram Pembelian Barang Harga Tetap

![Sequence Diagram Pembelian Barang Harga Tetap](docs/Sequence%20Diagram/Sequence%20Diagram%20Pembelian%20Barang%20Harga%20Tetap.png)

#### Sequence Diagram Pembelian Lelang Tertutup

![Sequence Diagram Pembelian Lelang Tertutup](docs/Sequence%20Diagram/Sequence%20Diagram%20Pembelian%20Lelang%20Tertutup.png)

#### Sequence Diagram Pengelolaan Barang

![Sequence Diagram Pengelolaan Barang](docs/Sequence%20Diagram/Sequence%20Diagram%20Pengelolaan%20Barang.png)


</details>

### 13.5 Flowchart

Merangkum percabangan proses bisnis utama serta menyediakan referensi simbol yang digunakan dalam diagram.

<details>
<summary>Lihat diagram Flowchart</summary>

#### Flowchart Proses Bisnis Utama

![Flowchart Proses Bisnis Utama](docs/Flowchart/Flowchart%20Proses%20Bisnis%20Utama.png)

#### Simbol-Simbol Flowchart (1)

![Simbol-Simbol Flowchart (1)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%281%29.png)

#### Simbol-Simbol Flowchart (2)

![Simbol-Simbol Flowchart (2)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%282%29.png)

#### Simbol-Simbol Flowchart (3)

![Simbol-Simbol Flowchart (3)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%283%29.png)

#### Simbol-Simbol Flowchart (4)

![Simbol-Simbol Flowchart (4)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%284%29.png)

#### Simbol-Simbol Flowchart (5)

![Simbol-Simbol Flowchart (5)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%285%29.png)

#### Simbol-Simbol Flowchart (6)

![Simbol-Simbol Flowchart (6)](docs/Flowchart/Simbol-Simbol%20Flowchart%20%286%29.png)


</details>

### 13.6 Perancangan Database

Menyajikan hubungan entitas melalui ERD dan struktur penyimpanan melalui physical database diagram.

<details>
<summary>Lihat diagram Perancangan Database</summary>

#### Entity Relationship Diagram (ERD)

![Entity Relationship Diagram (ERD)](docs/Database/ERD/FIX%20ERD.png)

#### Physical Database

![Physical Database](docs/Database/Physcial%20Database/Physical%20Database.png)


</details>

<a id="performance-testing"></a>
## 14. Performance Testing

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

![Hasil pengujian Akses Katalog](docs/Performance%20Testing/Akses%20Katalog/Gambar%20Performance%20Test%20Akses%20Katalog.png)

### Akses Login

![Hasil pengujian Akses Login](docs/Performance%20Testing/Akses%20Login/Gambar%20Performance%20Test%20Akses%20Login.png)

### Akses Transaksi

![Hasil pengujian Akses Transaksi](docs/Performance%20Testing/Akses%20Transaksi/Gambar%20Performance%20Test%20Akses%20Transaksi.png)

### Pembelian Barang Harga Tetap

![Hasil pengujian Pembelian Barang Harga Tetap](docs/Performance%20Testing/Pembelian%20Barang%20Harga%20Tetap/Gambar%20Performance%20Test%20Pembelian%20Barang%20Harga%20Tetap.png)

### Pengajuan Penawaran Lelang Tertutup

![Hasil pengujian Pengajuan Penawaran Lelang Tertutup](docs/Performance%20Testing/Pengajuan%20Penawaran%20Lelang%20Tertutup/Gambar%20Performance%20Test%20Pengajuan%20Penawaran%20Lelang%20Tertutup.png)

</details>

---

<a id="disclaimer"></a>
## 15. Konteks akademik dan batasan penggunaan

### Konteks pengembangan

Ruang Agunan dikembangkan sebagai tugas akhir pada **Program Studi Teknik Informatika, Universitas Sam Ratulangi**. Proyek ini menerapkan analisis kebutuhan, pemodelan sistem, perancangan data, implementasi aplikasi, dan pengujian pada proses pengelolaan aset agunan serta penjualan digital.

### Ruang lingkup evaluasi

Dokumentasi antarmuka, diagram perancangan, dan laporan pengujian mendukung penelusuran kebutuhan hingga implementasi. Hasil pengujian merepresentasikan skenario dan lingkungan saat evaluasi dilakukan; hasil tersebut tidak menetapkan kapasitas layanan atau kesiapan operasional produksi.

> **Batasan penggunaan**<br />
> Aplikasi ini merupakan prototype untuk penelitian dan demonstrasi akademik. Ruang Agunan bukan layanan transaksi resmi dan tidak mewakili sistem internal lembaga mana pun.

---

<p align="center">
  <img src="public/brand/ruang-agunan-icon.png" alt="Logo Ruang Agunan" width="48" />
</p>

<p align="center">
  <strong>RUANG AGUNAN</strong><br />
  <em>Sistem Informasi Pengelolaan Aset Agunan dan Penjualan Digital</em>
</p>

<p align="center">
  Tugas Akhir · Program Studi Teknik Informatika<br />
  <strong>Universitas Sam Ratulangi</strong>
</p>

<p align="center">
  <a href="#ruang-agunan">Beranda Dokumentasi</a> ·
  <a href="#dokumentasi-sistem">Desain Sistem</a> ·
  <a href="#performance-testing">Evaluasi Performa</a>
</p>
