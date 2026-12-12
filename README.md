# PDF-Tools-Ai-Project

<!-- omgithub:readme:start -->
## 🚀 Build, play, and remix with OMGithub

**Remixed using [OMGithub.com](https://go.ondev.store/).**

[![OMGithub](https://img.shields.io/badge/OMGithub-Open%20project-orange?style=for-the-badge)](https://go.ondev.store/Hattaakim/PDF-Tools-Ai-Project)
[![GitHub](https://img.shields.io/badge/GitHub-Source-181717?logo=github&style=for-the-badge)](https://github.com/Hattaakim/PDF-Tools-Ai-Project)

- 🎮 [Open the project](https://go.ondev.store/Hattaakim/PDF-Tools-Ai-Project).
- ✨ [Remix this project](https://go.ondev.store/Hattaakim/PDF-Tools-Ai-Project?remix=1).
- 💻 [Explore the source](https://github.com/Hattaakim/PDF-Tools-Ai-Project).
- 🛠️ [Check build runs](https://github.com/Hattaakim/PDF-Tools-Ai-Project/actions).
- 🐛 [Report an issue](https://github.com/Hattaakim/PDF-Tools-Ai-Project/issues).
- 👤 [Explore the creator's projects](https://go.ondev.store/Hattaakim).
- 🌍 [Create with OMGithub](https://go.ondev.store/).
- 🧬 [Explore the remix source](https://github.com/Hattaakim/PDF-Tools-Ai-Project).
<!-- omgithub:readme:end -->

## Pembuat PDF

**Pembuat PDF** menulis dokumen baru langsung di browser lalu mengekspornya menjadi PDF. Selain format teks dasar, editor menyediakan pengaturan tata letak:

- Pita perintah bertab **File**, **Beranda**, **Sisipkan**, **Tata Letak**, dan **Tampilan** yang menempel di atas layar. Pita dapat disematkan (pin) atau ditutup otomatis saat pengguna kembali menulis, dan tombol **Keluar** langsung menutup dokumen tanpa dialog tambahan.
- Tab **File** memuat kolom **Nama dokumen**, tombol **Riwayat backup**, dan **Buat PDF**. Nama wajib diisi sebelum ekspor; nama yang diketik dipakai sebagai nama file PDF dan metadata judul di dalam dokumen.
- Widget status ringkas di kiri bawah menampilkan jumlah halaman dan jumlah kata yang diperbarui secara dinamis.
- Ukuran kertas (A4, A5, B5, Letter, Legal, F4/Folio, A3) dan margin atas, kanan, bawah, kiri.
- Orientasi halaman portrait atau landscape.
- Pratinjau kertas memakai proporsi dan pembungkusan baris yang sama dengan PDF, dengan kontrol zoom serta tombol Fit untuk layar kecil.
- Jumlah kolom yang berlaku khusus pada teks yang dipilih/diblok, bukan seluruh dokumen.
- Inden kiri, inden baris pertama, spasi baris, spasi paragraf, dan spasi huruf.
- Perataan teks rata kiri, tengah, kanan, dan rata kiri-kanan (justify).

Semua proses dokumen berjalan lokal di perangkat; tidak ada file yang diunggah ke server.

### Pintasan papan ketik

Pembuat PDF dan PDF Sheet meneruskan pintasan papan ketik desktop ke area penyuntingan. Contoh yang paling sering dipakai:

| Pintasan | Pembuat PDF | PDF Sheet |
| --- | --- | --- |
| `Ctrl/⌘ + B` | Tebal | Tebal pada sel terpilih |
| `Ctrl/⌘ + I` | Miring | Miring pada sel terpilih |
| `Ctrl/⌘ + U` | Garis bawah | — |
| `Ctrl/⌘ + Shift + X` | Coret teks | — |
| `Ctrl/⌘ + Shift + 7/8` | Daftar bernomor / poin | — |
| `Ctrl/⌘ + Shift + L/E/R/J` | Rata kiri / tengah / kanan / justify | — |
| `Ctrl/⌘ + Z` / `Ctrl/⌘ + Y` | Urungkan / ulangi bawaan browser | Urungkan / ulangi |
| `Ctrl/⌘ + S` | — | Buka pratinjau PDF |
| `Ctrl/⌘ + /` | Buka dokumentasi pintasan | Buka dokumentasi pintasan |

Dokumentasi pintasan di dalam aplikasi dibuat dari registri yang sama dengan penanganan tombolnya, sehingga label `Ctrl`/`⌘` menyesuaikan platform dan daftar tidak mudah basi. Buka lewat tombol **⌨** di toolbar, menu **Pintasan** di sidebar, atau `Ctrl/⌘ + /`.

## Tema aplikasi

Tombol **⚙** di topbar membuka pengaturan tema:

- Mode **Terang**, **Gelap**, atau **Ikuti sistem**.
- Satu **widget spektrum warna** menggantikan pengaturan warna satu per satu. Pilih warna dengan menggeser spektrum atau ketuk salah satu **saran warna** yang muncul; saran diurutkan secara dinamis setiap kali aplikasi dibuka. Saran dan urutan terakhir dapat disimpan di IndexedDB.
- Dari satu warna pilihan, aplikasi menghasilkan dan menyelaraskan otomatis **aksen, latar, permukaan kartu, teks, dan garis/border**. Tidak perlu mengatur warna manual satu per satu; palet dipilih agar hierarki dan kontras tetap konsisten.
- Sudut komponen dapat diatur lewat slider; seluruh tema dapat direset. Mengubah warna dasar atau sudut juga mengaktifkan tema kustom.
- Setiap perubahan langsung berlaku menyeluruh: navigasi, kartu alat, modal, pengaturan, Pembuat PDF, PDF Sheet, Edit PDF, Database SQLite, hingga halaman awal tiap ruang kerja ikut memakai aksen, border, dan sudut yang sama.
- Pengaturan disimpan otomatis di IndexedDB (`paperly-theme`, object store `settings`, key `theme`) agar rapi dan tetap ada setelah halaman dimuat ulang. Salinan ringan di `localStorage` dipakai supaya tema langsung tampil sebelum IndexedDB selesai dibaca.
- Penerapan tema bersifat global tanpa pengecualian: warna dasar, ikon alat, border, kartu, modal, tabel, pratinjau, teks bergradasi, hingga scrim dialog ikut memakai token tema yang sama. Aturan mode gelap yang memakai warna hardcoded ditimpa oleh lapisan penegakan tema di akhir `styles.css`.

| Spektrum & saran (desktop) | Pengaturan (mobile) |
| --- | --- |
| ![Spektrum warna dan saran di desktop](docs/preview/spectrum-theme-settings-desktop.png) | ![Spektrum warna dan saran di mobile](docs/preview/spectrum-theme-settings-mobile.png) |

| Tema diterapkan otomatis | Beranda utama desktop |
| --- | --- |
| ![Seluruh warna disesuaikan otomatis](docs/preview/spectrum-color-desktop.png) | ![Beranda utama desktop](docs/preview/main-page-desktop.png) |

| Beranda utama mobile |
| --- |
| ![Beranda utama mobile](docs/preview/main-page-mobile.png) |

### Tema berdasarkan waktu

Sakelar **Tema berdasarkan waktu** di pengaturan tema membuat seluruh aplikasi mengikuti nuansa langit sesuai jam lokal perangkat:

- Delapan pita waktu: Malam, Subuh, Pagi, Siang, Sore, Senja, Magrib, lalu Malam kembali. Tiap pita menyimpan konstanta latar, permukaan, aksen, teks, dan border sendiri.
- Mode terang/gelap dipilih otomatis dari pita yang aktif, sehingga kontras teks tetap aman. Warna kustom manual dinonaktifkan sementara dan kembali dipakai saat tema waktu dimatikan.
- Palet digeser hue-nya memakai seed harian ditambah seed sesi, jadi setiap pembukaan aplikasi terasa sedikit unik namun tetap stabil selama sesi berlangsung.
- Tema diperbarui otomatis setiap menit dan saat tab kembali aktif, termasuk saat melewati batas pita waktu. Preferensi `timeTheme` ikut tersimpan di IndexedDB.
- Tombol mode cepat di topbar dan ringkasan **Penyimpanan** menampilkan status pita aktif; klik tombol topbar saat tema waktu aktif akan mematikannya.

| Desktop — alat, pita Senja | Mobile — alat, pita Malam |
| --- | --- |
| ![Tema waktu Senja di desktop](docs/preview/time-theme-desktop-tools-senja.png) | ![Tema waktu Malam di mobile](docs/preview/time-theme-mobile-tools-malam.png) |

| Pengaturan tema (desktop, Malam) | Pengaturan tema (mobile, Senja) |
| --- | --- |
| ![Sakelar tema waktu di desktop](docs/preview/time-theme-desktop-settings-malam.png) | ![Sakelar tema waktu di mobile](docs/preview/time-theme-mobile-settings-senja.png) |

### Transparansi data di perangkat

**Halaman Penyimpanan** di sidebar (atau tautan **Buka halaman penyimpanan** di pengaturan tema) menampilkan isi IndexedDB dalam satu halaman dinamis, bukan pop-up. Halaman ini tidak mengirim data ke mana pun dan bisa dimuat ulang kapan saja.

- Ringkasan data, kartu **Tema & tampilan**, kartu **Cadangan pekerjaan**, dan perkiraan pemakaian/kuota browser.
- **Tree view** yang bisa dilipat memetakan database → object store → record → field. Klik cabang untuk melihat key, tema warna, `updatedAt`, `savedAt`, ukuran, konten cadangan, preferensi, dan objek `data` bila tersedia. Nilai besar atau biner diringkas agar tree tetap rapi.
- **Tema & tampilan** — ringkasan mode, warna dasar, aksen, latar, permukaan, teks, border, sudut, dan waktu perubahan. Saat tema waktu aktif, ringkasan menampilkan nama pita, mode otomatis, dan palet langit yang sedang dipakai.
- **Cadangan pekerjaan** — salinan otomatis per fitur beserta waktu, ukuran, dan data yang tersimpan, ditambah preferensi kecil di object store yang sama.
- Reset bertahap dengan konfirmasi dua langkah: **Reset tema**, **Hapus semua cadangan**, atau **Hapus semua data**. Penghapusan hanya menyentuh data aplikasi di browser, bukan file asli di perangkat.

| Halaman Penyimpanan desktop | Halaman Penyimpanan mobile |
| --- | --- |
| ![Halaman Penyimpanan dengan ringkasan di desktop](docs/preview/storage-page-desktop.png) | ![Halaman Penyimpanan di mobile](docs/preview/storage-page-mobile.png) |

| Tree view data |
| --- |
| ![Tree view database, object store, record, dan field](docs/preview/storage-tree-desktop.png) |

## Database File (SQLite)

**Database File** membuka file `.db`, `.sqlite`, atau `.sqlite3` dan menampilkannya sebagai spreadsheet yang bisa disunting langsung di browser:

- Pilih atau seret file SQLite untuk melihat daftar tabel, kolom, dan baris.
- Ubah nilai sel, tambah baris, dan hapus baris; perubahan ditandai "Belum disimpan" sampai diekspor.
- Simpan kembali hasil edit sebagai file `.db` yang valid, atau ekspor satu tabel/seluruh database ke PDF.
- Wizard empat langkah membantu pengguna awam membuat database baru: nama file, struktur tabel dan kolom (Teks, Angka, Angka desimal, Tanggal, Tanggal & waktu, Ya/Tidak), data awal, lalu unduh.
- Tabel dengan kunci utama tetap bisa disunting, termasuk tabel `WITHOUT ROWID`.

Mesin SQLite memakai [sql.js](https://sql.js.org/) yang disimpan lokal di `vendor/`. Lisensinya ada di `vendor/SQLJS-LICENSE.txt`. File database tidak pernah dikirim ke server dan hanya disimpan di tab sampai pengguna mengunduhnya.

## PDF Sheet

**PDF Sheet** menyediakan spreadsheet ringan di browser dengan formula bar, variabel, format sel, dan ekspor PDF.

- Rumus kondisional didukung: `IF(kondisi; nilai_benar; nilai_salah)`, `IFS(...)` untuk beberapa kondisi, `IFERROR(rumus; cadangan)`, dan fungsi `ELSE(nilai)` sebagai penanda nilai cadangan.
- Contoh: `=IF(B2>=75;"Lulus";ELSE("Belum"))`, `=IFS(A1>=90;"A";A1>=75;"B";A1>=0;"C")`.
- Mengetik saat beberapa sel sedang diblok memakai sel aktif (titik awal blok) sebagai tujuan, sehingga nilai langsung terlihat dan tidak jatuh ke sel terakhir yang tersorot.
- **Pemutus Halaman** membagi ekspor per baris/kolom, dan tombol **Tandai tabel terpilih** menyimpan rentang sel sebagai tabel yang bisa diekspor sendiri.
- Pratinjau ekspor menyediakan cakupan **Seluruh tabel**, **Tabel terpilih**, atau **Bagian aktif**, plus warna tabel otomatis, putih, hitam, krem, atau warna khusus.

## Tampilan beranda & performa

- **Animasi dokumen di mobile**: animasi dokumen hero tetap tampil pada layar kecil dengan tata letak yang disesuaikan agar tidak menutupi konten.
- **Tombol Jelajahi Alat**: jarak tombol ke statistik/konten di bawahnya diperbaiki agar tidak terlihat menempel.
- **Performa/lazy loading**: animasi hero dan ambient dijeda saat pengguna meninggalkan beranda atau saat ada proses berat berlangsung (`home-away` / `is-busy`), sehingga beban UI dinamis berkurang.
- **Widget Alat Populer**: alat populer di sidebar diacak otomatis sekali per hari dan riwayat shuffle disimpan di IndexedDB, sehingga daftar terasa dinamis saat jendela dibuka di hari berbeda.

## Perbaikan progress bar

Progress bar pada alat PDF tidak lagi terlihat penuh (100%) saat file diganti atau saat proses baru dimulai:

- Indikator "sedang menyiapkan" tidak lagi bergantung pada animasi transform. Jika animasi dinonaktifkan (misalnya karena pengaturan *reduced motion*), indikator tampil sebagai pita 35%, bukan bar penuh.
- Setiap proses kini punya penanda sesi. Mengganti/menambah file, menutup dialog, atau membuka alat lain otomatis membatalkan proses lama sehingga hasil dan progresnya tidak lagi menimpa file yang baru dipilih.
- Saat progress bar disembunyikan, lebar isi dan nilai `aria-valuenow` direset ke nol, jadi proses berikutnya selalu mulai dari keadaan bersih.
- Tombol aksi kembali aktif setelah file diganti, sehingga file baru bisa langsung diproses tanpa menunggu proses lama selesai.

## Antarmuka liquid glass yang ringan

Tampilan Paperly diperbarui menjadi lebih modern dan minimalis tanpa meninggalkan nuansa kaca:

- Sidebar dan topbar kini berupa panel kaca mengambang dengan sudut membulat, sehingga ruang kerja terasa lebih lega di layar besar.
- Kartu alat, panduan, dan hero memakai gradien lembut serta sorotan kursor (liquid glass) yang halus. Sorotan hanya aktif pada perangkat dengan pointer presisi.
- Tata letak menyesuaikan diri dari layar 320 px hingga desktop lebar: grid alat otomatis menjadi 1, 2, 3, atau 4 kolom, dan topbar berubah menjadi kapsul ringkas di ponsel.
- Judul halaman aktif ditampilkan di topbar, sedangkan navigasi utama tetap berada di sidebar.

Agar tetap ringan di perangkat kecil, efek mahal dibatasi:

- `backdrop-filter` hanya dipakai pada sidebar, topbar, modal, dan lapisan overlay. Kartu alat tidak memakai blur per kartu.
- Animasi memakai `transform`/`opacity` agar diproses compositor. Animasi hero dan ambient berhenti saat tab tidak terlihat atau hero keluar dari layar.
- Profil `lite` otomatis aktif saat perangkat memiliki RAM/CPU rendah atau mode hemat data, dan mematikan blur serta animasi non-esensial.
- Preferensi `prefers-reduced-motion` dan `prefers-reduced-transparency` dihormati, termasuk indikator progres yang tetap terbaca tanpa animasi.

## Konsistensi tema terang dan gelap

Warna kaca kini memakai satu set token untuk kedua tema, sehingga tidak ada lagi permukaan yang saling bertabrakan:

- Mode terang memakai latar krem hangat dengan kaca susu yang lebih tenang. Intensitas putih dikurangi, tepi panel dipertegas, dan teks sekunder dibuat lebih gelap agar layar tidak terasa menyilaukan.
- Mode gelap memakai palet espresso hangat yang seragam untuk sidebar, topbar, kartu, modal, dan editor. Ikon alat, avatar, serta penanda kecil tidak lagi berupa kotak krem terang.
- Ilustrasi hero, kartu panduan, banner privasi, dan halaman Tentang mengikuti tema yang sama; gradien emas tetap dipakai sebagai aksen, bukan sebagai latar yang membanjiri layar.
- Warna `theme-color` dan scrollbar browser ikut berubah saat tema diganti, termasuk scrollbar akar halaman.
- Kontras teks sekunder pada modal, tabel rentang halaman, dan catatan pratinjau dinaikkan agar tetap terbaca di latar gelap.
- Wizard pembuatan database SQLite ikut memakai palet gelap penuh: kepala, isi, dan kaki wizard, kartu tabel, kolom, pratinjau data, serta stepper langkah tidak lagi menyisakan panel krem terang yang membuat judul dan label sulit dibaca.

## PWA: pasang di perangkat dan pakai offline

Paperly dapat dipasang sebagai aplikasi (PWA) di Chrome, Edge, Samsung Internet, Safari iOS/iPadOS, dan browser lain yang mendukung pemasangan web app:

- `manifest.webmanifest` menyediakan nama, ikon 192/512 (termasuk versi *maskable*), warna tema, `start_url`, dan pintasan ke halaman **Alat per kategori** serta **Penyimpanan**.
- Tombol **pasang** (ikon unduh) tersedia di topbar pada koneksi aman. Di browser yang mendukung, tombol membuka dialog pemasangan resmi; di browser lain tombol menampilkan panduan pemasangan yang sesuai. Di iPhone/iPad panduannya adalah **Bagikan → Tambah ke Layar Utama** karena Safari tidak memakai dialog pemasangan otomatis. Saat aplikasi sudah berjalan dari layar utama, tombol disembunyikan.
- Saat dijalankan dari layar utama, aplikasi memakai mode `standalone` tanpa bilah alamat browser. Ikon `apple-touch-icon` disediakan untuk iOS, dan `theme-color` ikut berubah mengikuti tema terang/gelap.
- Service worker menyimpan HTML, CSS, JavaScript, pustaka PDF, dan WASM ke cache. Setelah kunjungan pertama, halaman dapat dibuka kembali tanpa koneksi dan alat PDF tetap berjalan karena semua pemrosesan dilakukan di perangkat.
- Indikator **Diproses lokal di perangkat** berubah menjadi **Mode offline — alat tetap berjalan** saat koneksi terputus, sehingga pengguna tahu aplikasi masih dapat dipakai.
- Navigasi yang gagal saat offline memakai fallback ke `index.html` yang sudah di-cache, bukan halaman error kosong.

## Penyimpanan offline dan pemulihan otomatis

Pekerjaan di grup **Tulis & Sunting** kini memiliki salinan lokal yang dibuat otomatis di browser:

- **Edit PDF, Pembuat PDF, PDF Sheet, dan Database SQLite** menyimpan salinan dokumen beserta suntingannya ke IndexedDB setiap kali ada perubahan. File PDF asli dan data SQLite ikut disimpan, sehingga pekerjaan tidak hilang saat tab atau browser ditutup.
- Saat situs dibuka kembali, aplikasi menampilkan dialog **Lanjutkan pekerjaan Anda?** dengan ringkasan backup terbaru. Pilih **Muat backup** untuk melanjutkan atau **Mulai dari awal** untuk menghapus salinan lokal tersebut.
- Aset antarmuka (HTML, CSS, JavaScript, pustaka vendor, dan WASM) disimpan dalam cache service worker. Halaman tetap dapat dibuka dan dipakai tanpa koneksi setelah kunjungan pertama.
- Manajemen cache berjalan di latar belakang: entri cache yang lebih tua dari 30 hari atau melebihi batas jumlah dihapus, cache versi lama dibersihkan saat service worker diperbarui, dan backup IndexedDB yang sudah tidak diakses lebih dari 14 hari ikut dibuang.
- Status **PDF siap disimpan** kini berada di dalam dialog **Simpan sebagai**, bukan lagi mengambang di bilah judul editor.

## Ruang kerja Edit PDF mandiri dan anotasi

**Edit PDF** sekarang dibuka sebagai halaman kerja penuh yang terpisah dari dialog alat:

- Halaman mandiri memakai seluruh area layar dengan bilah atas berisi tombol **Kembali**, **Ganti PDF**, **Simpan PDF**, penanda **Belum disimpan**, dan **Riwayat backup**.
- File PDF dapat dipilih lewat tombol **Pilih file PDF**, **Ganti PDF**, atau dengan menyeret dan melepaskan file ke area utama.
- Tata letak menyesuaikan layar ponsel, tablet, dan desktop. Pratinjau halaman tetap bisa digulirkan tanpa mengubah lebar jendela.
- Pratinjau dirender mengikuti kerapatan piksel layar (high-DPI) sehingga teks dan garis tidak lagi blur, termasuk saat diperbesar.
- Kontrol **zoom − / + / Fit** membantu membaca dan menempatkan anotasi dengan presisi; **100%** berarti halaman pas dengan lebar layar.
- Mode **Pilih teks** mengaktifkan lapisan teks asli PDF agar pengguna dapat memblok dan menyalin isi dokumen. Saat teks diblok, bilah anotasi muncul untuk menerapkan **Sorot**, **Garis bawah**, atau **Coret** langsung pada teks tersebut. Sorotan digambar sebagai lapisan datar sehingga teks tidak terlihat mengambang atau bergeser dari posisi aslinya.
- Kotak **Ukuran** dapat diketik bebas (6–200) dan pilihan **Font** mendukung Sans/Serif/Mono serta font kustom TTF/OTF yang diunggah dari perangkat. Perubahan ukuran, font, atau warna langsung berlaku pada teks yang sedang dipilih.
- Peringatan **Suntingan Anda belum disimpan** muncul saat menutup halaman, berpindah alat, atau memuat ulang tab selama masih ada anotasi.

Anotasi yang tersedia langsung di atas pratinjau halaman:

- **Teks** — klik untuk menambah teks yang bisa diketik, dipindah lewat handle ⠿, diubah ukuran/font/warnanya, diduplikasi, atau dihapus.
- **Sorot**, **Garis bawah**, **Coret**, dan **Kotak** — seret untuk menandai area; warna bisa dipilih dari toolbar. Sorot/Garis bawah/Coret juga bisa diterapkan langsung pada teks lewat **Pilih teks**.
- **Catatan** — klik untuk menaruh catatan berisi teks bebas.
- **Gambar** — sisipkan PNG/JPG, lalu seret atau ubah ukurannya.
- **Pensil** — gambar coretan bebas.

Objek yang dipilih menampilkan handle geser, tombol hapus cepat, dan bilah aksi **Ubah / Duplikat / Hapus** yang ramah sentuh. Di ponsel, handle dan tombol diperbesar (30 px) agar mudah diakses tanpa perlu presisi tinggi.

Semua anotasi ikut ditulis ke PDF saat **Simpan PDF** ditekan. Teks asli halaman tidak dirasterisasi, sehingga hasil tetap bisa dicari dan dipilih.

## Beberapa backup dan riwayat per fitur

Penyimpanan lokal tidak lagi dibatasi satu salinan per fitur:

- Tombol **Riwayat backup** muncul otomatis pada **Edit PDF, Pembuat PDF, PDF Sheet, dan Database SQLite** begitu ada backup untuk fitur tersebut. Di layar sempit tombol ini tampil sebagai ikon riwayat agar tidak menutupi judul sheet atau bilah alat.
- Dialog riwayat menampilkan setiap salinan beserta waktu, ukuran, dan jenisnya (otomatis atau manual). Salinan dapat **dipulihkan** atau **dihapus** satu per satu.
- Tombol **Simpan salinan sekarang** membuat salinan manual tambahan tanpa menunggu penulisan otomatis.
- Setiap dokumen memiliki identitas backup sendiri. Membuka **file PDF baru** di Edit PDF tidak lagi menimpa backup file sebelumnya, meski dilakukan dalam jendela 2 menit; backup lama tetap muncul di riwayat dan dapat dipulihkan. Autosave hanya menggabungkan perubahan pada dokumen yang sama.
- Pemulihan menerima backup lama yang tersimpan sebagai `ArrayBuffer`, `Uint8Array`, maupun `Blob`, dan tetap bekerja walau halaman kerjanya sedang tertutup.
- Autosave memakai ID unik per salinan, menggabungkan penulisan dalam jendela 2 menit, dan membatasi penyimpanan menjadi 5 salinan per fitur / 12 salinan total / 80 MB / 30 hari.
