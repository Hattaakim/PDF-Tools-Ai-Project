# Laporan Pengujian — Ruang Kerja Edit PDF, Anotasi, dan Riwayat Backup

Tanggal: 23 November 2026
Cabang: `opencode/45125279255`
Lingkungan: Chromium headless (Playwright), server lokal `http://127.0.0.1:8123`, file uji `edit-test.pdf` (2 halaman).

## Ringkasan

| Pengujian | Hasil |
| --- | --- |
| Regresi utama fitur baru (21 kasus) | **21/21 lulus** |
| Regresi offline/regresi lama yang disesuaikan (5 kasus) | **5/5 lulus** |
| Pemulihan offline semua fitur (11 kasus) | **11/11 lulus** |
| Navigasi offline (5 kasus) | **5/5 lulus** |
| **Total** | **42/42 lulus** |

Tidak ada error JavaScript atau consoles error yang tercatat selama seluruh pengujian.

## Detail pengujian fitur baru

1. Halaman dimuat tanpa error JS awal.
2. Tombol **Riwayat backup** tersembunyi saat belum ada backup untuk semua fitur.
3. Kartu **Edit PDF** membuka halaman mandiri (`#editPage.open`), bukan modal alat, dengan layar awal pilih file.
4. PDF uji termuat; workspace aktif, label `Halaman 1 dari 2`, tombol **Simpan PDF** aktif.
5. Anotasi **Teks** ditambahkan lewat klik; penanda **Belum disimpan** muncul.
6. Anotasi **Sorot** ditambahkan lewat seret; elemen DOM dan model sesuai.
7. Anotasi **Garis bawah**, **Coret**, dan **Kotak** ditambahkan lewat seret pada area berbeda.
8. Anotasi **Catatan** ditambahkan dengan kolom teks yang bisa diketik.
9. Coretan **Pensil** ditambahkan; model menyimpan lebih dari satu titik.
10. Backup otomatis tersimpan di IndexedDB (berisi ArrayBuffer PDF), dan tombol riwayat langsung tampil.
11. Dialog riwayat terbuka dengan judul `Riwayat backup — Tulis & Sunting` dan minimal satu entri.
12. **Simpan salinan sekarang** menghasilkan dua entri backup yang hidup berdampingan.
13. **Pulihkan** dari entri lama menutup dialog, menjaga halaman editor tetap terbuka, dan memulihkan isi anotasi.
14. Tombol **Simpan PDF** membuka dialog simpan dengan nama `edit-test-suntingan`.
15. `saveEditorPDF()` menghasilkan data valid (`%PDF-`, > 1,5 KB) yang memuat anotasi.
16. Tata letak responsif pada viewport 390×844: bilah atas tidak melebihi lebar layar, area pratinjau dapat digulirkan horizontal.
17. Tombol **Kembali** memunculkan konfirmasi saat ada suntingan.
18. **Tetap di sini** mempertahankan halaman editor.
19. **Ya, tutup** menutup halaman mandiri dan menghapus kelas `editing` dari body.
20. Tombol riwayat muncul untuk **Edit PDF, Pembuat PDF, PDF Sheet, dan Database SQLite** saat backup tersedia.
21. Tidak ada error JS selama seluruh alur.

## Pengujian regresi

- **Regresi lama yang disesuaikan dengan arsitektur baru** (5/5): peringatan `beforeunload` masih aktif, pindah alat meminta konfirmasi, konfirmasi membuka alat tujuan, tombol unduh pratinjau sheet tetap terlihat di layar 375 px, tanpa error runtime.
- **Pemulihan offline seluruh fitur** (11/11): backup dokumen, sheet, dan database berisi konten unik, ukuran backup dihitung benar, pemulihan mengembalikan isi/nama/variabel/tabel, dan retensi membatasi jumlah entri. Adapter pengujian menggunakan `kind` karena ID backup sekarang unik per entri.
- **Navigasi offline** (5/5): cache aset siap, backup ada sebelum reload, shell aplikasi dimuat dari cache saat offline, backup dipulihkan tanpa jaringan (termasuk nama file asli), tanpa error.

## Catatan implementasi

- Edit PDF tidak lagi memakai modal alat; status halaman kini ikut dijaga saat berpindah alat, menutup halaman, dan memuat ulang tab.
- Anotasi baru: sorotan, garis bawah, coretan teks, kotak, dan catatan, ditambahkan ke teks/gambar/pensil yang sudah ada.
- Backup kini dibuat dengan ID unik, maksimal 5 entri per fitur dan 12 entri total; salinan manual selalu dibuat sebagai entri baru.
- Cache aset dan query string versi dinaikkan ke `v50` agar service worker tidak menyajikan berkas lama.

---

# Putaran Pengujian Lanjutan — 24 November 2026

Cabang: `opencode/45331698890`
Lingkungan: Chromium headless (Playwright), server lokal `http://127.0.0.1:8123`, file uji `fixture.pdf` (2 halaman dengan teks asli).

## Ringkasan

| Pengujian | Hasil |
| --- | --- |
| Verifikasi fitur baru (18 kasus) | **18/18 lulus** |
| Regresi inti aplikasi (14 kasus) | **14/14 lulus** |
| **Total** | **32/32 lulus** |

Tidak ada error JavaScript atau console error yang tercatat.

## Cakupan fitur baru

1. Pratinjau Edit PDF dirender tajam pada layar high-DPI: canvas 1904 px untuk tampilan CSS 952 px (rasio 2×), bukan lagi dibatasi 720 px.
2. Tombol **zoom +** memperbesar halaman dari 952 px ke 1095 px dan label berubah menjadi `115%`.
3. Tombol **Fit** mengembalikan tampilan ke `100%` dan lebar awal.
4. Mode **Pilih teks** mengaktifkan lapisan teks PDF; 3 span teks terdeteksi dan menerima pointer event.
5. Teks PDF dapat diblok dan disalin; hasil seleksi berisi `Hello Paperly selection test`.
6. Anotasi teks tetap dapat ditambahkan setelah mode pilih teks dinonaktifkan.
7. Backup **Tulis & Sunting** menyimpan beberapa entri sekaligus; 8 penyimpanan manual dipangkas menjadi 5 entri terbaru dengan ID unik.
8. Dialog riwayat menampilkan kelima entri beserta tombol **Pulihkan**, **Hapus**, dan **Simpan salinan sekarang**.
9. Entri backup dapat dipulihkan lengkap dengan anotasi, halaman, dan lapisan teks.
10. Kolom judul Pembuat PDF memiliki nilai awal **Dokumen baru**.
11. Judul yang diketik dipakai sebagai nama file pada dialog simpan (`Laporan-Uji-Paperly`).
12. Metadata PDF memakai judul yang diketik (`Laporan Uji Paperly`).
13. Backup Pembuat PDF ikut menyimpan judul dokumen.
14. Tombol riwayat backup PDF Sheet berubah menjadi ikon 34 px di layar mobile.
15. Tombol riwayat backup tidak lagi menutupi judul sheet pada 390 px.
16. Tombol ikon tetap membuka dialog riwayat PDF Sheet.
17. Workspace Edit PDF menyesuaikan lebar layar mobile tanpa overflow horizontal.
18. Tidak ada error JavaScript.

## Cakupan regresi

- Halaman utama dan 25 kartu alat termuat; service worker tersedia.
- Hanya satu workspace mandiri (Edit PDF, Pembuat PDF, PDF Sheet, Database SQLite) aktif saat berpindah alat.
- PDF 2 halaman dimuat dengan pratinjau dan label halaman yang benar.
- Enam jenis anotasi tampil di halaman pertama; penanda **Belum disimpan** aktif.
- Navigasi halaman 1 → 2 → 1 bekerja dan memuat anotasi halaman yang sesuai.
- `saveEditorPDF()` menghasilkan PDF valid 2 halaman (12.166 byte) dengan anotasi di kedua halaman.
- Backup Edit PDF tersimpan, tombol riwayat muncul, dan penghapusan entri dari dialog mengurangi jumlah entri.
- Tombol riwayat backup merespons di keempat fitur dengan judul dialog yang benar.
- Judul dokumen dipakai pada dialog simpan (`Regresi-Dokumen`).
- Tombol backup PDF Sheet tidak menutupi judul pada lebar 390, 360, dan 320 px; tidak ada overflow horizontal.
- Kolom judul Pembuat PDF tetap terlihat dan dapat dipakai pada lebar 360 px.
- Service worker memakai cache `paperly-ui-v51` dan aset `app.js?v=51`.

## Pemeriksaan tambahan manajemen backup

- 20 entri uji dipangkas menjadi 12 entri (batas total); distribusi merata menghasilkan 3 entri per fitur.
- Entri berumur lebih dari 30 hari dan entri yang tidak diakses lebih dari 14 hari dihapus.
- Tiga entri berukuran 30 MB dipangkas menjadi dua entri (60 MB) agar tetap di bawah batas 80 MB.
- Tombol **Simpan salinan sekarang** menambah tepat satu entri baru; timer autosave yang tertunda dibatalkan agar tidak membuat entri duplikat.
- Setiap entri memakai ID unik dan dapat dipulihkan atau dihapus satu per satu.

## Catatan implementasi

- Render Edit PDF memakai `devicePixelRatio` (dibatasi agar canvas maksimal 4096 px) dan skala fit terhadap lebar wadah.
- Lapisan teks dibangun dari `page.getTextContent()` dan hanya menerima pointer event saat mode **Pilih teks** aktif.
- `touch-action` halaman diubah menjadi `pan-x pan-y` untuk alat non-gambar dan `none` untuk pensil/bentuk agar kontrol lebih nyaman.
- Judul Pembuat PDF disimpan di backup dan ditulis ke metadata PDF melalui `doc.setTitle()`.
- Tombol riwayat backup di layar ≤640 px tampil sebagai ikon `↺` dengan `aria-label` dan `title` tetap terbaca.
- Cache aset dan query string versi dinaikkan ke `v51`.

---

# Putaran Pengujian — Pintasan, Tema Kustom, dan Perbaikan Italic

Tanggal: 6 Desember 2026
Lingkungan: Chromium headless (Playwright), server lokal `http://127.0.0.1:8123`.

## Ringkasan

| Pengujian | Hasil |
| --- | --- |
| Perbaikan italic dan fokus toolbar Pembuat PDF | **6/6 lulus** |
| Pintasan papan ketik Pembuat PDF | **8/8 lulus** |
| Pintasan papan ketik dan toolbar PDF Sheet | **6/6 lulus** |
| Dokumentasi pintasan dinamis | **4/4 lulus** |
| Tema kustom dan penyimpanan IndexedDB | **9/9 lulus** |
| Ekspor PDF Pembuat PDF dan PDF Sheet | **2/2 lulus** |
| Regresi antarmuka utama | **5/5 lulus** |
| **Total** | **40/40 lulus** |

Tidak ada error JavaScript yang tercatat selama pengujian.

## Detail

1. Teks yang diblok lalu diberi italic lewat toolbar tetap terpilih dan fokus bertahan di `.doc-page`; mengetik setelahnya menghasilkan teks italic.
2. Kursor runtuh (collapsed) lalu tombol italic ditekan: fokus tidak berpindah ke tombol dan teks baru masuk sebagai italic.
3. `Ctrl+B`, `Ctrl+I`, `Ctrl+U`, `Ctrl+Shift+X`, `Ctrl+Shift+7`, `Ctrl+Shift+8`, dan perataan `Ctrl+Shift+L/E/R/J` bekerja pada Pembuat PDF.
4. Perubahan font dan warna teks mempertahankan pilihan serta mengembalikan fokus ke halaman dokumen.
5. Tambah/hapus halaman, ekspor PDF (`%PDF-`), dan toolbar tidak menimbulkan error.
6. PDF Sheet: `Ctrl+B`/`Ctrl+I` saat menyunting sel menyimpan teks, menerapkan gaya sel, dan melanjutkan penyuntingan; pintasan juga bekerja saat sel tidak dalam mode edit.
7. Toolbar PDF Sheet, tombol pintasan, `Enter`, dan ekspor PDF Sheet berfungsi.
8. Dokumentasi pintasan dibuka lewat tombol ⌨, menu sidebar **Pintasan**, dan `Ctrl+/`; label `Ctrl`/`⌘` mengikuti platform, tab Pembuat PDF/PDF Sheet berisi 12 dan 17 baris pintasan.
9. Mode tema Terang/Gelap/Ikuti sistem, warna aksen/latar/permukaan/teks, slider sudut, reset per warna, dan reset seluruh tema berfungsi.
10. Data tema tersimpan sebagai record `{id:'theme', mode, accent, background, surface, text, radius, updatedAt}` di IndexedDB `paperly-theme` → object store `settings`, dan tetap diterapkan setelah reload.
11. Tema bawaan, toggle mode cepat, serta seluruh alur utama beranda (21 kartu alat, navigasi, alat populer) tetap berjalan.

---

# Putaran Pengujian — Tema Menyeluruh dan Transparansi IndexedDB

Tanggal: 6 Desember 2026
Lingkungan: Chromium headless (Playwright), server lokal `http://127.0.0.1:8123`, viewport desktop 1280×950 dan mobile 390×844.

## Ringkasan

| Pengujian | Hasil |
| --- | --- |
| Audit cakupan tema kustom (47 elemen antarmuka) | **47/47 sesuai** |
| Fungsi tema, border, dan transparansi penyimpanan (13 kasus) | **13/13 lulus** |
| Navigasi dan tata letak mobile panel penyimpanan (5 kasus) | **5/5 lulus** |
| Regresi penuh fitur dan alur utama (27 pemeriksaan) | **27/27 lulus** |
| **Total** | **45/45 lulus** |

Tidak ada error JavaScript yang tercatat.

## Audit tema kustom

Sebelum perbaikan, pengukuran `getComputedStyle` pada 47 elemen beranda menemukan:

- 20 elemen tidak berubah saat warna aksen diganti (mis. `.brand-icon`, `.date-chip`, `.bottom-banner strong`, `.banner-icon`).
- 47 elemen tidak berubah saat slider sudut diganti (hanya `body` yang menerima radius).
- Warna border belum tersedia sebagai pengaturan dan `--th-border` selalu diturunkan dari warna teks, sehingga kontrol border tidak ada.

Setelah perbaikan:

- Aksen mengalir ke navigasi aktif, ikon alat/cepat, statistik, badge, tombol utama, chip, tab, dan aksen judul di seluruh ruang kerja. Hanya `.brand` dan `.page-wrap` yang tetap (keduanya memang tidak memakai warna aksen).
- Border memakai variabel `--th-border` yang dapat dipilih pengguna dan diterapkan ke sidebar, topbar, kartu, modal, tabel, sel sheet, editor, serta panel pengaturan/pintasan/penyimpanan.
- Slider sudut kini memengaruhi kartu, tombol, kolom isian, panel, tab, chip, sel tabel, dan panel variabel dengan skala yang konsisten.
- Mengubah radius saja atau border saja tetap mengaktifkan tema kustom (`data-custom-theme="on"`), sehingga perubahan tidak diabaikan.

## Cakupan transparansi penyimpanan

1. Panel **Penyimpanan** dapat dibuka dari sidebar, dari tombol di pengaturan tema, dan menutup sidebar mobile secara otomatis.
2. Kartu **Tema & tampilan** menampilkan mode, warna, border, sudut, waktu perubahan, serta nama database/object store (`paperly-theme` → `settings`).
3. Kartu **Cadangan pekerjaan** menampilkan daftar backup per fitur (nama, waktu, ukuran, otomatis/manual), jumlah, total ukuran, dan preferensi kecil (urutan pintasan cepat).
4. Perkiraan pemakaian kuota browser ditampilkan lewat `navigator.storage.estimate()`.
5. **Reset tema** meminta konfirmasi, menghapus record `theme` dari IndexedDB, membersihkan salinan `localStorage`, dan mengembalikan mode/warna/sudut ke bawaan.
6. **Hapus semua cadangan** menghapus backup pekerjaan, membatalkan timer autosave tertunda, dan menyembunyikan tombol riwayat backup yang kosong.
7. **Hapus semua data** menghapus tema sekaligus seluruh backup, termasuk preferensi.
8. Tombol batal pada konfirmasi tidak mengubah data.
9. `Escape`, klik latar, dan tombol **Selesai** menutup panel dengan fokus kembali ke pemicu.
10. Panel tidak melebihi lebar layar 390 px dan tidak menimbulkan overflow horizontal.

## Regresi penuh

- Toolbar italic Pembuat PDF mempertahankan fokus dan seleksi; mengetik setelahnya tetap italic, termasuk pada kursor runtuh.
- Pintasan `Ctrl+B`, `Ctrl+I`, `Ctrl+U`, `Ctrl+Shift+X`, `Ctrl+Shift+7`, dan `Ctrl+Shift+E` bekerja pada Pembuat PDF.
- Tambah/hapus halaman dan ekspor PDF (`%PDF-`) berjalan.
- Dokumentasi pintasan dinamis membuka 12 baris untuk Pembuat PDF dan 17 baris untuk PDF Sheet.
- PDF Sheet: `Ctrl+B`/`Ctrl+I` saat menyunting tetap menyimpan teks dan gaya, `Enter` memindahkan pilihan, ekspor PDF valid.
- Halaman awal Edit PDF dan Database SQLite terbuka dengan benar.
- Pengaturan tema menyimpan `{mode, accent, background, surface, text, border, radius}` ke IndexedDB dan tetap diterapkan setelah reload.
- Toggle mode cepat, autosave backup Pembuat PDF, dan seluruh alur utama beranda tetap berjalan.

## Catatan implementasi

- `THEME_DEFAULTS`, palet terang/gelap, penyimpanan, dan pemuatan tema kini menyertakan `border`.
- Cakupan tema kustom ditambahkan sebagai satu blok CSS di akhir `styles.css` agar menang atas aturan tema terang/gelap tanpa mengubah gaya bawaan.
- Panel transparansi memakai kembali koneksi IndexedDB yang ada (`paperly-theme` dan `paperly-offline`) dan tidak membuat database baru.
- Cache aset dan query string versi dinaikkan ke `v58`.

# Putaran Pengujian — Tema Global dan Tema Berdasarkan Waktu

Tanggal: 7 Desember 2026

## Ringkasan

| Pengujian | Hasil |
| --- | --- |
| Audit kebocoran palet lama di 17 tampilan × 3 konfigurasi (tema waktu malam, kustom terang, kustom gelap) | **47/47 tampilan bersih** |
| Kontras palet tema waktu (24 jam × 40 hari variasi) | **960/960 lolos**, teks minimum 12,04:1 |
| Kontras aksen ekstrem jitter sesi + harian (7 pita × 25 × 9 kombinasi) | **lolos**, aksen minimum 3,7:1 |
| Fungsi tema waktu dan persistensi | **13/13 lulus** |
| Overflow horizontal mobile 390×844 | **0 px** |
| Error JavaScript | **tidak ada** |

## Audit tema global

1. Token lama (`--ink`, `--muted`, `--blue`, `--line`, `--paper`, `--tone-*`, `--ui-*`, `--gold-*`) dipetakan ulang ke token tema saat tema kustom/tema waktu aktif.
2. Lapisan penegakan akhir menimpa aturan mode gelap yang memakai warna cokelat hardcoded pada kartu alat, grup alat, tautan cepat, ilustrasi hero, halaman Tentang, panel Penyimpanan, spreadsheet, pratinjau tanda air/nomor, ringkasan split/JPG, area redaksi, dan Database SQLite.
3. Teks bergradasi (nama merek, judul sapaan, aksen hero) ikut memakai gradasi aksen tema, bukan emas bawaan.
4. Audit otomatis mencari warna hangat sisa palet lama pada latar dan gradien di Beranda, Alat, Tentang, 8 modal alat, Pembuat PDF, PDF Sheet, Database, pengaturan tema, pintasan, dan penyimpanan. Hasil: **0 kebocoran** pada ketiga konfigurasi.

## Tema berdasarkan waktu

1. Delapan pita jam (Malam, Subuh, Pagi, Siang, Sore, Senja, Magrib, Malam) menghasilkan palet latar, permukaan, aksen, teks, dan border yang berbeda.
2. Sakelar aktif → `data-time-theme="on"`, token tema langsung berubah, mode terang/gelap mengikuti pita, dan lima swatch palet ditampilkan.
3. Input warna kustom dan pilihan mode dinonaktifkan sementara; slider sudut tetap aktif. Hint menjelaskan cara mengembalikannya.
4. Seed harian + seed sesi menggeser hue agar tiap pembukaan terasa unik, tetapi stabil selama sesi.
5. Preferensi `timeTheme` tersimpan di `localStorage` dan IndexedDB, lalu tetap aktif setelah reload.
6. Tombol topbar menonaktifkan tema waktu dan memilih mode terang/gelap kebalikannya; **Reset semua** mematikan tema waktu.
7. Ringkasan **Penyimpanan** menampilkan pita aktif, mode otomatis, latar, aksen, border, dan sudut.
8. Uji jam simulasi: 12.30 **Siang** → 13.30 tetap **Siang** → 17.30 **Senja** → 21.30 **Malam**; tema berubah otomatis saat melewati batas pita tanpa reload.
9. Pita terang diuji terpisah: `data-theme="light"`, token latar/aksen terang, dan status menampilkan **Siang** dengan benar.

## Regresi dan dokumentasi

- Tidak ada error konsol maupun `pageerror` sepanjang pengujian.
- Layout 390×844 tidak menghasilkan overflow horizontal (`scrollWidth === clientWidth`).
- Tangkapan terbaru tersimpan di `docs/preview/`: desktop Senja, desktop pengaturan Malam, mobile Malam, mobile pengaturan Senja, serta tampilan alat desktop/mobile.
- Cache aset dan query string dinaikkan ke `v59`.

## Catatan implementasi

- `THEME_DEFAULTS.timeTheme`, `THEME_TIME_BANDS`, `themeSky()`, `themeSessionSeed()`, `setTimeTheme()`, dan `themeTimeTick()` ditambahkan di `app.js`.
- Peta ulang token dan lapisan penegakan tema ditambahkan di akhir `styles.css`, memakai selektor `body[data-custom-theme="on"][data-theme]` agar menang atas aturan mode gelap yang lebih spesifik.
- `sw.js` memakai cache `paperly-ui-v59`.

# Putaran Pengujian — Spektrum Warna Tunggal, Saran Dinamis, dan Halaman Penyimpanan

Tanggal: 7 Desember 2026

## Perubahan yang diverifikasi

### Warna kustom sederhana
- Lima pemilih warna manual (aksen, latar, permukaan kartu, teks, garis/border) dihapus dari pengaturan tema dan diganti satu widget spektrum warna.
- Pengguna dapat memilih warna dengan pointer, keyboard panah, atau mengeklik salah satu dari 12 saran warna. Saran diurutkan ulang secara acak setiap kali aplikasi dibuka; urutan disimpan di IndexedDB key `theme-suggestions`. Pengguna juga dapat mengacak urutan manual dari tombol **Acak urutan**.
- Satu warna dasar menghasilkan aksen, latar, permukaan, teks, border, dan aksen pendukung secara otomatis. Hue/kecerahan warna pilihan pada spektrum menentukan warna dasar; saturasi dinormalisasi dan token turunan dipilih per mode terang/gelap serta dicek kontras.
- Konfigurasi tema tetap menyimpan `accent`, `background`, `surface`, `text`, `border`, dan `radius`, kini ditambah `baseColor`. Perubahan diterapkan menyeluruh dan disimpan di IndexedDB key `theme`, plus salinan `localStorage`.
- Reset tema memakai `storageResetTheme()` yang sama dari Pengaturan dan Penyimpanan. Seluruh kunci warna kustom dibersihkan dan tema kembali `system` + bawaan.

### Penyimpanan menjadi halaman dinamis + Tree View
- Dialog/pop-up `storageDialog` dihapus. Menu **Penyimpanan** membuka rute `#storage`, halaman `#storagePage`, judul, breadcrumb, dan status navigasi. Dari pengaturan tema tersedia tautan **Buka halaman penyimpanan**.
- Halaman memuat ulang data secara dinamis. Ringkasan memuat tema, jumlah cadangan, total record, dan perkiraan pemakaian/kuota. Kartu memisahkan **Tema & tampilan** dan **Cadangan pekerjaan**.
- Tree view yang bisa dilipat memetakan `paperly-theme` / `settings` dan `paperly-offline` / `backups`. Setiap record bisa dibuka untuk melihat field, `id`, `kind`, warna, `updatedAt`, `savedAt`, `lastAccessed`, `docKey`, `name`, `size`, `data`, dan preferensi kecil bila tersedia. Nilai panjang dipendekkan; data biner diringkas ukurannya.
- Reset bertahap dengan konfirmasi dua langkah dipertahankan: `theme`, `backups`, `all`; penghapusan backup membedakan preferensi kecil seperti `quick-shuffle`; reset semua mengosongkan data aplikasi di IndexedDB. Data luar aplikasi, file asli, dan cache service worker tidak disentuh sebagai syarat reset.
- Handler klik dipasang pada container `#storagePage`, termasuk tombol di `#storageCards`, `#storageBody`, konfirmasi, dan reset.

## Hasil pengujian

| Pengujian | Hasil |
| --- | --- |
| Suite browser lengkap (spektrum, saran, derivasi warna, kontras, persistensi reload, tema waktu, halaman penyimpanan, tree view, reset, responsif, runtime) | **47/47 lulus** |
| Kontras saran terang/gelap: teks vs latar, teks vs permukaan, aksen vs permukaan, seluruh saran (12 × 2 mode) | **24/24 palet lolos** |
| Urutan saran dinamis pada 4 pembukaan ulang aplikasi | **berubah; urutan terakhir tersimpan/diubah** |
| `node --check app.js` | **lulus** |
| `node --check sw.js` | **lulus** |
| Error JavaScript / console error selama suite | **tidak ada** |
| Overflow horizontal Beranda + Penyimpanan + Pengaturan tema desktop 1440 px dan mobile 390×844 | **tidak ada** |

### Screenshot utama
- Beranda utama desktop: `docs/preview/main-page-desktop.png`
- Beranda utama mobile 390×844: `docs/preview/main-page-mobile.png`
- Spektrum + saran + warna otomatis desktop: `docs/preview/spectrum-theme-settings-desktop.png`, `docs/preview/spectrum-color-desktop.png`
- Spektrum + saran mobile: `docs/preview/spectrum-theme-settings-mobile.png`
- Halaman Penyimpanan desktop/mobile: `docs/preview/storage-page-desktop.png`, `docs/preview/storage-page-mobile.png`
- Tree view data desktop: `docs/preview/storage-tree-desktop.png`

### Catatan implementasi
- `THEME_SUGGESTIONS`, `themeSuggestionOrder`, `themeSpectrumState`, `themeSpectrumCurrent()`, `themeSpectrumPaint()`, `themeRenderSuggestions()`, `themeInitSuggestions()`, `themePersistSuggestions()`, `themePaletteFromBase()`, `themeApplyBaseColor()`, `themeEnsureContrast()`, `themeContrast()`, `themeRelativeLuminance()`, dan `themeSpectrumPick()`.
- Palette menyamakan teks/background, teks/permukaan, dan aksen/permukaan dengan target kontras aman pada pengujian; tema waktu tetap memakai palette yang sudah diuji.
- CSS baru `.theme-picker-*`, `.theme-spectrum`, `.theme-suggestion*`, `.storage-hero`, `.storage-overview`, `.storage-stat`, `.storage-card-grid`, `.storage-tree-panel`, `.storage-tree-root`, `.storage-tree-branch`, `.storage-tree-fields`, `.storage-tree-data`, responsif, plus padanan mode gelap dan tema kustom `--th-*`.
- Cache service worker dan query aset dinaikkan ke `paperly-ui-v62`, `app.js?v=62`, `styles.css?v=62`; `PRECACHE` lama `v59` disesuaikan.
- Ambiguitas: saran disiapkan sebagai palet saran dasar yang diacak dinamis dan urutan terakhir disimpan; bukan meminta lima warna manual lagi. Karena satu halaman Penyimpanan tidak sedang di modal, sumber cadangan tetap IndexedDB yang ada dan reset menyediakan tingkat tema/cadangan/semua, tanpa menambah level aksi reset tambahan.

## Pembaruan — Perombakan Pita Perintah Pembuat PDF (12 Desember 2026)

Cabang: `opencode/49039961000`
Lingkungan: Chromium headless (Puppeteer), server lokal `http://127.0.0.1:8123`.

### Perubahan yang diuji
- Pita perintah bertab **File**, **Beranda**, **Sisipkan**, **Tata Letak**, dan **Tampilan** menempel penuh di atas layar; bilah atas lama dihapus.
- Tombol **pin**, **sembunyikan/tampilkan**, dan **Keluar** berada di pita tanpa halaman. Saat tidak di-pin, pita menutup otomatis setelah perintah atau saat pengguna kembali menulis; status pin disimpan di `localStorage`.
- Tab **File** memuat kolom **Nama dokumen**, **Riwayat backup**, dan **Buat PDF**. Nama wajib diisi sebelum ekspor; kolom nama difokuskan dengan pesan kesalahan inline, tanpa dialog nama terpisah.
- Tombol **Keluar** menutup dokumen langsung tanpa dialog, setelah menyimpan backup perangkat.
- Grup **Gaya** digabung menjadi **Sunting & Gaya** (urungkan/ulangi, gaya paragraf, perataan, daftar, hapus format) agar tidak ada ruang kosong; unggah font dipindah ke grup **Huruf**.
- Widget status kiri bawah diperkecil dan menampilkan **jumlah halaman** serta **jumlah kata** dinamis; rumus `doc-eq` dihitung satu kata.

### Hasil
| Pengujian | Hasil |
| --- | --- |
| Perilaku pita desktop (tab, pin, auto-tutup, File, nama wajib, status, keluar) | **24/24 lulus** |
| Ekspor PDF dari nama inline, unduhan, validitas PDF, pemulihan backup, status pin | **12/12 lulus** |
| Regresi penggaris, dialog rumus, tema gelap, Escape dua tahap | **10/10 lulus** |
| Kontrol pita (tebal, ukuran huruf, zoom, tambah halaman, pintasan, preset margin) | **7/7 lulus** |
| Responsif 390×844 dan 360×740 (overflow, pita penuh, status, File, collapse) | **26/26 lulus** |
| `node --check app.js` dan `node --check sw.js` | **lulus** |
| Error JavaScript / console error | **tidak ada** |

### Catatan implementasi
- `docRibbonPinned`, `setDocRibbonPinned()`, `setDocRibbonCollapsed()`, `setDocRibbonTab()`, `docRibbonAutoClose()`, `focusDocNameField()`, `docWordCount()`, `initDocLabelObserver()`, `exitDocPage()`.
- Kontrol pita diikat pada cakupan `#docWritePage` karena pita kini berada di luar `#docBuilder`.
- Cache dinaikkan ke `paperly-ui-v93`, `app.js?v=93`, dan `styles.css?v=93`.
- Ambiguitas diselesaikan dengan asumsi: pin bersifat permanen sampai dilepas; auto-tutup terjadi setelah perintah dijalankan atau saat pengguna menyentuh dokumen; nama diisi inline di tab File; keluar langsung tanpa dialog tetapi tetap menyimpan backup; hitungan kata mencakup paragraf, judul, daftar, dan tabel, dengan setiap rumus dihitung satu kata.
