<p align="center">
  <img src="public/brand/ruang-agunan-icon.png" alt="Logo Ruang Agunan" width="92" />
</p>

<h1 align="center">Ruang Agunan</h1>

<p align="center"><strong>Prototype Sistem Informasi Pengelolaan Aset Agunan, Harga Tetap, dan Lelang Tertutup</strong></p>
<p align="center">Tugas akhir Program Studi Teknik Informatika — Universitas Sam Ratulangi</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&amp;logo=nextdotjs&amp;logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&amp;logo=react&amp;logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS 3.4" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Drizzle_ORM-Data_Layer-C5F74F?style=for-the-badge&amp;logo=drizzle&amp;logoColor=111827" alt="Drizzle ORM" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Node.js-22-5FA04E?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js 22 pada Docker" />
  <img src="https://img.shields.io/badge/Better_Auth-Authentication-111827?style=for-the-badge" alt="Better Auth" />
  <img src="https://img.shields.io/badge/Midtrans-Snap-00A5CF?style=for-the-badge" alt="Midtrans Snap" />
  <img src="https://img.shields.io/badge/Web_Push-Notifications-166534?style=for-the-badge" alt="Web Push" />
  <img src="https://img.shields.io/badge/Vitest-Testing-6E9F18?style=for-the-badge&amp;logo=vitest&amp;logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/Docker-Deployment-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker" />
</p>
<p align="center"><a href="#arsitektur">Lihat Tech Stack lengkap dan arsitektur proyek</a></p>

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
13. [Menjalankan proyek dan konfigurasi](#menjalankan-proyek)
14. [Verifikasi dan pengoperasian](#verifikasi-operasional)
15. [Dokumentasi pendukung dan batasan](#dokumentasi-pendukung)

<a id="gambaran-sistem"></a>
## 1. Gambaran sistem dan peran

Sistem menghubungkan kegiatan operasional unit dengan pengalaman pembeli. Barang dicatat bersama identitas nasabah, kode SBG, spesifikasi, media, serta jatuh tempo. Setelah memenuhi ketentuan pemasaran, Admin Unit menerbitkan sesi penjualan. Buyer bertransaksi melalui katalog, sementara Superadmin memantau hasil lintas unit.

| Peran | Tanggung jawab | Halaman utama |
| --- | --- | --- |
| Guest / Publik | Menelusuri katalog, membaca detail barang dan bantuan, mendaftar atau masuk. | `/katalog`, `/katalog/[id]`, `/bantuan`, `/login`, `/register` |
| Buyer | Menyimpan wishlist, membeli Harga Tetap, mengikuti lelang, membayar, mengonfirmasi transaksi selesai, serta membaca notifikasi dan riwayat pelanggaran. | `/dashboard`, `/wishlist`, `/transaksi`, `/riwayat-bid`, `/pelanggaran`, `/notifikasi`, `/profil` |
| Admin Unit | Mengelola barang dan pemasaran unit sendiri, memproses pembayaran lelang, mengunggah bukti serah-terima, serta membaca laporan dan riwayat. | `/admin`, `/admin/barang`, `/admin/pemasaran`, `/admin/transaksi`, `/admin/blacklist` |
| Superadmin | Mengelola unit, rekening, Admin Unit dan akun Superadmin; memantau transaksi, barang, laporan, serta pelanggaran lintas unit. | `/superadmin`, `/superadmin/manajemen-unit`, `/superadmin/manajemen-superadmin`, `/superadmin/monitoring-unit`, `/superadmin/blacklist` |

Akses `/` mengarahkan pengunjung ke katalog atau halaman sesuai sesi dan perannya. Pendaftaran publik membuat akun buyer; akun pengelola ditangani melalui area administrasi.

<a id="fitur-terbaru"></a>
## 2. Fitur dan aturan bisnis terbaru

| Modul | Perilaku yang tersedia |
| --- | --- |
| Katalog | Pencarian dan filter barang, detail media dan spesifikasi, identitas unit, status ketersediaan, Harga Tetap dan Lelang Tertutup. |
| Inventaris | Pencatatan dan koreksi data barang/nasabah, media, jatuh tempo, perpanjangan, penebusan, jaminan kembali, pemasaran, serta riwayat perubahan. |
| Harga Tetap | Checkout melalui Midtrans Snap; reservasi pembayaran 15 menit; satu invoice Harga Tetap aktif per buyer dan perlindungan barang dari klaim bersamaan. |
| Lelang Tertutup | Penawaran privat selama sesi aktif, pembatasan mengikuti sesi lain saat masih memiliki penawaran aktif, penentuan pemenang dan harga bayar setelah deadline. |
| Pembayaran lelang | Unggah bukti transfer untuk diverifikasi/ditolak Admin Unit, atau konfirmasi pembayaran langsung oleh Admin Unit. |
| Penyelesaian | Pembayaran lunas dilanjutkan bukti serah-terima dari Admin Unit dan konfirmasi selesai oleh buyer; tersedia penyelesaian otomatis setelah tenggang 3 hari dari unggah bukti melalui cron. |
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
      └─ Cron dapat menyelesaikan otomatis setelah tenggang 3 hari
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
6. Buyer mengonfirmasi selesai, atau cron menyelesaikan setelah tenggang yang berlaku.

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

Hasil diproses melalui settlement setelah tenggat, sehingga tersedianya hasil bergantung pada proses server/cron. Pembayaran pemenang menggunakan alur bukti transfer atau bayar langsung yang ditangani Admin Unit; integrasi Midtrans Harga Tetap tidak menggantikan alur ini.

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

Untuk demonstrasi lokal, `BLACKLIST_DURATION_UNIT=hours` mengganti satuan durasi menjadi jam dengan angka yang sama. Nilai standar `days` memakai hari.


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

Teknologi berikut digunakan untuk membangun antarmuka, layanan server, penyimpanan data, pembayaran, dan notifikasi. Rentang versi pada tabel mengikuti deklarasi [`package.json`](package.json), sedangkan versi dependency yang dikunci untuk instalasi berada pada [`package-lock.json`](package-lock.json).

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
| Pembayaran | Midtrans Snap melalui integrasi HTTP | Checkout Harga Tetap, pemilihan metode bayar, dan sinkronisasi status pembayaran server. |
| Notifikasi perangkat | web-push `^3.6.7`, VAPID, service worker | Langganan browser dan pengiriman Web Push setelah izin pengguna. |
| PDF dan tangkapan elemen | jsPDF `^4.2.1`, html2canvas `^1.4.1` | Mendukung pembuatan dokumen PDF dan pengubahan elemen tampilan menjadi gambar. |
| Pencetakan | Browser print | Mencetak halaman nota transaksi. |
| Environment skrip | dotenv `^17.4.2` | Memuat konfigurasi environment untuk skrip yang memerlukannya. |

### 12.2 Tooling pengembangan dan pengujian

| Kategori | Teknologi / versi deklarasi | Kegunaan |
| --- | --- | --- |
| Build CSS | PostCSS `^8.5.3`, Autoprefixer `^10.4.20` | Memproses CSS dan menambahkan prefix sesuai target browser. |
| Pengelolaan skema | drizzle-kit `^0.31.7` | Menghasilkan migrasi, menyinkronkan skema, dan membuka Drizzle Studio. |
| Eksekusi skrip TypeScript | tsx `^4.20.6` | Menjalankan skrip migrasi, perbaikan, dan skenario data. |
| Test runner | Vitest `^3.1.3` | Menjalankan pengujian otomatis dan mode watch. |
| Pengujian UI | @testing-library/react `^16.3.0`, @testing-library/dom `^10.4.1` | Menguji komponen melalui elemen dan perilaku antarmuka. |
| Simulasi interaksi | @testing-library/user-event `^14.6.1` | Mensimulasikan tindakan pengguna pada pengujian UI. |
| Assertion DOM | @testing-library/jest-dom `^6.6.3` | Menambahkan matcher untuk kondisi elemen DOM. |
| Lingkungan DOM | jsdom `^26.1.0` | Menyediakan lingkungan DOM untuk pengujian di Node.js. |
| Analisis kode | ESLint `^9.25.1`, eslint-config-next `^15.3.1` | Dependency analisis statis dan aturan Next.js dalam proyek. |
| Definisi tipe | @types/node, @types/react, @types/react-dom, @types/pg, @types/web-push | Definisi TypeScript untuk runtime dan pustaka terkait. |
| Instalasi dependency | npm dan package-lock.json | Instalasi dependency konsisten melalui `npm ci`. |

### 12.3 Pengemasan dan operasional

| Komponen | Teknologi / mekanisme | Kegunaan |
| --- | --- | --- |
| Container | Docker multi-stage | Memisahkan tahap dependency, build, dan runtime. |
| Output server | Next.js standalone | Mengemas server beserta dependency runtime untuk container. |
| Konfigurasi deployment | Docker dan environment Dokploy | Pengoperasian container mengikuti Dockerfile, konfigurasi domain, dan environment deployment. |
| Penyimpanan media | Filesystem melalui `UPLOADS_DIR` dan volume persisten | Menyimpan media barang, bukti pembayaran, dan bukti serah-terima lintas redeploy. |
| Proses terjadwal | Scheduler Node.js dan endpoint cron aplikasi | Menjalankan settlement lelang dan pemrosesan transaksi berkala. |
| Format waktu | Intl.DateTimeFormat dengan `Asia/Jakarta` | Menampilkan tanggal dan waktu aplikasi dalam WIB. |

### 12.4 Struktur proyek

```text
app/                         Halaman, layout, route handler, dan API
components/                  Komponen UI dan workspace sesuai peran
lib/auth/                    Session, role guard, dan pemeriksaan akses
lib/services/                Logika bisnis dan integrasi data
lib/db/schema/               Skema PostgreSQL melalui Drizzle
lib/payments/                Kontrak dan integrasi pembayaran Midtrans
lib/blacklist/               Kebijakan, eskalasi, dan riwayat pelanggaran
lib/transactions/            Ketentuan finalisasi serah-terima
public/                      Brand, aset statis, dan service worker push
drizzle/                     Berkas migrasi database
scripts/                     Migrasi, perbaikan data, startup, dan cron
tests/                       Pengujian otomatis
docs/Antarmuka Sistem/       68 screenshot antarmuka dan proses bisnis
docs/diagrams/               Diagram sistem dan sumber diagram
docs/superpowers/            Dokumen desain dan rencana implementasi
docs/runbooks/               Panduan operasional khusus
docs/uat/                    Dokumen User Acceptance Testing
```

<a id="menjalankan-proyek"></a>
## 13. Menjalankan proyek dan konfigurasi

### 13.1 Persiapan lokal

Siapkan Node.js 22 agar konsisten dengan Dockerfile, npm, serta PostgreSQL yang dapat diakses. Buat database kosong untuk pengembangan sebelum menerapkan skema.

```bash
npm ci
```

Salin [`.env.example`](.env.example) menjadi `.env.local`. Pada PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Pada shell Unix:

```bash
cp .env.example .env.local
```

Isi konfigurasi berikut sesuai lingkungan. Jangan memasukkan kredensial sebenarnya ke Git.

| Variabel | Kegunaan |
| --- | --- |
| `DATABASE_URL` | Koneksi PostgreSQL untuk database aplikasi. |
| `BETTER_AUTH_SECRET` | Secret autentikasi; ganti contoh dengan secret acak minimal 32 karakter. |
| `BETTER_AUTH_URL` | URL dasar autentikasi, misalnya `http://localhost:3000`. |
| `NEXT_PUBLIC_APP_URL` | URL publik aplikasi; samakan dengan domain yang digunakan. |
| `CRON_SECRET` | Bearer secret untuk endpoint pemrosesan otomatis. |
| `MIDTRANS_SERVER_KEY` | Server Key Midtrans; hanya untuk lingkungan server. |
| `NEXT_PUBLIC_MIDTRANS_CLIENT_KEY` | Client Key publik untuk antarmuka Snap. |
| `MIDTRANS_IS_PRODUCTION` | `false` untuk Sandbox; sesuaikan dengan key server yang digunakan. |
| `NEXT_PUBLIC_MIDTRANS_IS_PRODUCTION` | Mode Snap pada browser; samakan dengan mode server. |
| `VAPID_SUBJECT` | Identitas kontak pengirim push, misalnya `mailto:admin@example.com`. |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Public key VAPID untuk langganan browser. |
| `VAPID_PRIVATE_KEY` | Private key VAPID di server. |
| `UPLOADS_DIR` | Lokasi penyimpanan unggahan; kosong secara lokal memakai `public/uploads`. |
| `BLACKLIST_DURATION_UNIT` | `days` untuk standar, `hours` untuk simulasi singkat. |

### 13.2 Database dan aplikasi

Untuk database pengembangan baru, terapkan skema lalu jalankan aplikasi:

```bash
npm run db:push
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000). Data unit, akun pengelola, barang, dan transaksi memerlukan penyiapan terpisah; `db:push` menerapkan skema dan tidak otomatis menyediakan seluruh data demonstrasi. Repository menyediakan skrip skenario khusus, tetapi skrip tersebut perlu ditinjau sesuai tujuan karena dapat mengubah data.

Untuk database yang sudah memiliki data, tinjau migrasi di [`drizzle/`](drizzle/) dan skrip dalam [`scripts/`](scripts/) sebelum menerapkannya. Contoh perintah migrasi fitur yang tersedia:

```bash
npm run db:migrate:handover-proof
npm run db:migrate:handover-auto-completion
npm run db:migrate:fixed-price-claim-lock
npm run db:migrate:fixed-price-buyer-invoice-lock
npm run db:migrate:midtrans-fixed-price
npm run db:migrate:web-push-notifications
```

Jalankan sesuai kondisi skema tujuan; daftar ini bukan pengganti pemeriksaan urutan seluruh migrasi database lama. Cadangkan data sebelum perubahan skema atau perbaikan data pada lingkungan yang sudah digunakan.

### 13.3 Midtrans Snap Sandbox

Isi Server Key dan Client Key Sandbox pada environment, dengan kedua penanda production bernilai `false`. Pada Midtrans MAP, arahkan Notification URL ke:

```text
https://<domain-aplikasi>/api/payments/midtrans/notification
```

Endpoint harus dapat dijangkau Midtrans untuk menerima pembaruan server. Pengujian dari localhost memerlukan URL publik yang sesuai untuk webhook. Gunakan transaksi Sandbox untuk demonstrasi; perubahan ke production memerlukan key dan konfigurasi domain production yang konsisten.

### 13.4 Web Push

Buat pasangan VAPID:

```bash
npx web-push generate-vapid-keys --json
```

Simpan `publicKey` dan `privateKey` pada variabel VAPID yang sesuai, lalu isi `VAPID_SUBJECT` secara terpisah. Setelah skema notifikasi tersedia dan aplikasi berjalan melalui konteks browser yang mendukung notifikasi, pengguna menekan **Aktifkan notifikasi perangkat** di pusat notifikasi dan menyetujui izin browser. Web Push tidak menambahkan kemampuan offline pada aplikasi.

<a id="verifikasi-operasional"></a>
## 14. Verifikasi dan pengoperasian

### 14.1 Pengujian dan build

```bash
npm test
npx tsc --noEmit --pretty false
npm run build
npm run start
```

Contoh menjalankan satu berkas test dengan mengabaikan worktree lokal:

```bash
npx vitest run tests/admin-marketing-form.test.tsx --exclude ".worktrees/**"
```

Perintah di atas merupakan panduan verifikasi, bukan pernyataan bahwa seluruh pemeriksaan telah dijalankan pada setiap pembaruan dokumentasi. Pengujian alur pembayaran nyata juga memerlukan database, konfigurasi Midtrans, dan webhook yang dapat diakses.

### 14.2 Pemrosesan otomatis / cron

Endpoint `/api/cron/proses-lelang` menerima `GET` atau `POST` dengan header `Authorization: Bearer <CRON_SECRET>`. Proses ini menangani settlement lelang dan pemrosesan transaksi terkait, termasuk finalisasi serah-terima yang sudah melewati tenggang.

Contoh pemanggilan lokal pada PowerShell:

```powershell
$cronHeaders = @{ Authorization = "Bearer <nilai-CRON_SECRET-lokal>" }
Invoke-RestMethod -Method Post -Uri "http://localhost:3000/api/cron/proses-lelang" -Headers $cronHeaders
```

Saat memakai `npm run dev` atau `npm run start`, siapkan pemanggilan cron sendiri. Pada container dengan startup bawaan [`Dockerfile`](Dockerfile), [`scripts/start-production.mjs`](scripts/start-production.mjs) menjalankan scheduler: percobaan pertama 10 detik setelah startup dan pengulangan setiap 5 menit. Hasil lelang atau penyelesaian otomatis dapat baru terlihat setelah siklus pemrosesan berikutnya.

### 14.3 Docker dan penyimpanan unggahan

Dockerfile menggunakan build multi-stage dan output standalone. Pada Dokploy, gunakan environment domain serta database tujuan yang benar, sediakan `CRON_SECRET`, dan arahkan volume persisten ke lokasi `UPLOADS_DIR` agar media barang, bukti pembayaran, dan bukti serah-terima tetap tersedia setelah redeploy. Contoh lokasi volume: `/app/uploads`.

Startup container juga menjalankan migrasi/perbaikan data serta audit yang tercantum dalam `start-production.mjs`. Tinjau script dan cadangan database sebelum memakai container terhadap database yang sudah berisi data. Pembaruan README tidak dengan sendirinya melakukan deployment atau mengubah database.

### 14.4 Batas akses dan perlindungan data

Sesi membedakan buyer, Admin Unit, dan Superadmin; akses operasional Admin Unit dibatasi menurut unitnya. Nilai penawaran tidak dibuka melalui respons tampilan peserta/pengelola selama lelang aktif. Endpoint cron memerlukan secret, unggahan diperiksa sesuai jenis dan ukuran yang didukung, dan pembayaran Midtrans diperiksa pada server sebelum status transaksi berubah.

Konfigurasi respons menyertakan CSP, HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, dan `Permissions-Policy`. Perlindungan tersebut merupakan bagian implementasi, bukan pernyataan bahwa prototype telah melalui audit keamanan produksi menyeluruh.

<a id="dokumentasi-pendukung"></a>
## 15. Dokumentasi pendukung dan batasan

| Dokumen | Isi |
| --- | --- |
| [Antarmuka Sistem](docs/Antarmuka%20Sistem/) | Seluruh gambar asli yang ditampilkan dalam README ini. |
| [Diagram sistem](docs/diagrams/) | Diagram kelas, ERD, sequence diagram, dan berkas sumber yang tersedia. |
| [Desain implementasi](docs/superpowers/specs/) | Keputusan desain tiap fitur; dokumen historis perlu dibandingkan dengan kode terbaru. |
| [Rencana implementasi](docs/superpowers/plans/) | Rincian pekerjaan dan verifikasi fitur pada saat pengembangan. |
| [Runbook](docs/runbooks/) | Panduan operasional khusus yang tersedia di repository. |
| [Dokumen UAT](docs/uat/) | Kuesioner dan materi evaluasi pengguna. |
| [Konfigurasi contoh](.env.example) | Daftar environment tanpa kredensial nyata. |
| [Perintah proyek](package.json) | Script pengembangan, migrasi, pengujian, dan perbaikan data. |

Dokumentasi galeri mencakup semua gambar sumber yang tersedia, termasuk variasi kondisi dan arsip; bukan klaim bahwa setiap modal atau keadaan aplikasi telah direkam. Tampilan dapat berubah mengikuti ukuran layar, hak akses, konfigurasi, dan data pada saat aplikasi dijalankan.

Ruang Agunan dikembangkan untuk tugas akhir dan demonstrasi akademik. Penggunaan transaksi production memerlukan penyiapan operasional, kredensial, evaluasi keamanan, dan tata kelola data di luar cakupan dokumentasi prototype ini.
