# StokAman

Aplikasi web **PHP murni tanpa framework dan tanpa login** untuk manajemen stok barang serta bahan usaha kecil atau kos. Pengguna langsung membuka halaman utama, melihat ringkasan stok, dan mengelola barang lewat formulir serta tabel.

StokAman memakai **Opsi B: penyimpanan JSON (`data.json`)** dengan penguncian berkas `flock`. Tidak ada database MySQL, jadi aplikasi langsung jalan di InfinityFree tanpa membuat database. Karena itu `database.sql` tidak disertakan.

---

## 1. Ringkasan Fitur

| Fitur | Keterangan |
|---|---|
| Tanpa login | `index.php` langsung dapat dibuka. |
| Data contoh bawaan | 6 barang contoh tersedia otomatis saat pertama kali dijalankan. |
| Ringkasan stok | Kartu **Total Barang**, **Stok Menipis**, dan **Stok Aman** dihitung dari data terkini. |
| Tambah barang (Create) | Form `nama_barang`, `kategori`, `jumlah_stok`, `batas_minimum` dengan validasi server. |
| Kategori fleksibel | Pilih kategori umum dari daftar (`datalist`) atau ketik kategori baru. |
| Baca & cari (Read) | Cari berdasarkan nama atau kategori, lalu saring status **Semua**, **Stok Menipis**, atau **Aman**. |
| Edit (Update) | Tombol **Edit** memuat data ke formulir dan menyimpan perubahan. |
| Quick adjust | Tombol **−1** dan **+1** di tiap baris untuk mengubah stok tanpa membuka formulir. Stok tidak pernah di bawah 0. |
| Hapus (Delete) | Tombol **Hapus** dengan konfirmasi sederhana. |
| Reset Data Contoh | Mengembalikan data ke 6 barang contoh awal (dengan konfirmasi). |
| Responsif | Tabel berubah menjadi kartu per barang di layar HP. |
| Pesan jelas | Notifikasi sukses/galat dan pesan galat per kolom; input lama tetap terisi saat validasi gagal. |

Status stok **tidak disimpan** di `data.json`. Status selalu dihitung dari `jumlah_stok` dan `batas_minimum`, sehingga tidak pernah tidak sinkron dengan data.

---

## 2. Struktur File

```text
StokAman/
├── index.php       Halaman utama: ringkasan, formulir tambah/edit, pencarian, filter, tabel, pesan.
├── config.php      Konfigurasi terpusat: nama aplikasi, lokasi data.json, kategori umum, zona waktu.
├── functions.php   Logika bisnis murni, penyimpanan JSON aman, CRUD, reset, utilitas sesi & escape.
├── actions.php     Pemroses POST: create, update, quick adjust, hapus, reset. Redirect + exit (PRG).
├── style.css       Tampilan bersih dan responsif (desktop, tablet, HP).
├── data.json       Penyimpanan data awal berisi 6 barang contoh.
├── .htaccess       (Opsional) Menolak akses HTTP langsung ke data.json di server Apache/InfinityFree.
└── README.md       Panduan ini.
```

Tidak ada berkas JavaScript terpisah. Satu-satunya JavaScript adalah atribut `onsubmit="return confirm(...)"` untuk konfirmasi hapus dan reset. Tanpa JavaScript, tombol tetap berfungsi, hanya tanpa dialog konfirmasi.

---

## 3. Data Contoh Bawaan

| No | Nama Barang | Kategori | Stok | Batas Minimum | Status otomatis |
|---:|---|---|---:|---:|---|
| 1 | Gelas Plastik Cup 16oz | Kemasan | 15 | 25 | Stok Menipis (`15 <= 25`) |
| 2 | Gula Pasir | Bahan Baku | 8 | 5 | Aman (`8 > 5`) |
| 3 | Kopi Bubuk Robusta | Bahan Baku | 5 | 5 | Stok Menipis (`5 <= 5`) |
| 4 | Sabun Cuci Piring | Perlengkapan Kos | 2 | 4 | Stok Menipis (`2 <= 4`) |
| 5 | Air Galon Isi Ulang | Perlengkapan Kos | 6 | 2 | Aman (`6 > 2`) |
| 6 | Tisu Gulung | Perlengkapan Kos | 3 | 3 | Stok Menipis (`3 <= 3`) |

Ringkasan awal: **Total Barang 6**, **Stok Menipis 4**, **Stok Aman 2**.

Data contoh disiapkan otomatis bila `data.json` belum ada atau isinya masih kosong. Jika semua barang dihapus, berkas berisi `[]` dan **tidak** di-seed ulang otomatis (daftar tetap kosong sampai Anda menekan **Reset Data Contoh**).

---

## 4. Menjalankan di Lokal

### Syarat

- PHP **8.0 atau lebih baru** (diuji di PHP 8.x).
- Ekstensi PHP standar: `json` (bawaan), `session` (bawaan). `mbstring` dipakai bila tersedia; bila tidak ada, aplikasi memakai fallback.
- Folder aplikasi dapat ditulis oleh PHP (untuk membuat/menulis `data.json`).

### Cara A - XAMPP / Laragon

1. Salin seluruh folder proyek ke folder web server:
   - Laragon: `C:\laragon\www\StokFlow`
   - XAMPP: `C:\xampp\htdocs\StokFlow`
2. Pastikan Apache (dan PHP 8.x) berjalan. Untuk Laragon, cukup klik **Start All**.
3. Buka browser:
   - Laragon: `http://localhost/StokFlow/`
   - XAMPP: `http://localhost/StokFlow/`
4. Tidak perlu membuat database atau mengimpor SQL.

Jika memakai Linux/macOS dan muncul galat izin tulis, jalankan dari folder aplikasi:

```bash
chmod 664 data.json
chmod 775 .
```

Di Windows, izin tulis folder bawaan biasanya sudah cukup.

### Cara B - Server bawaan PHP (`php -S`)

Dari folder aplikasi:

```bash
php -S localhost:8000
```

Lalu buka `http://localhost:8000` di browser.

Catatan: server bawaan PHP mengabaikan `.htaccess`, sehingga `http://localhost:8000/data.json` dapat diakses langsung saat pengembangan lokal. Ini hanya untuk lokal. Di InfinityFree, `.htaccess` yang disertakan menolak akses langsung ke `data.json`.

### Menghentikan server

Tekan `Ctrl + C` di terminal tempat `php -S` berjalan.

---

## 5. Upload ke InfinityFree

InfinityFree menjalankan PHP 8.x dan mendukung `.htaccess`. Tidak ada database yang perlu dibuat.

1. Daftar/masuk ke akun InfinityFree, lalu buat **hosting account** baru (pilih subdomain gratis atau domain sendiri).
2. Tunggu sampai akun aktif, lalu buka **Control Panel** dan pilih **Online File Manager** (atau gunakan FileZilla/FTP dengan detail FTP dari panel).
3. Masuk ke folder **`htdocs`**. Folder ini adalah akar situs (`http://domainanda/`).
4. Unggah **isi** folder proyek langsung ke dalam `htdocs` (jangan mengunggah folder induknya):
   - `index.php`
   - `config.php`
   - `functions.php`
   - `actions.php`
   - `style.css`
   - `data.json`
   - `.htaccess` (pastikan tampilan file tersembunyi aktif di FTP client/File Manager)
   - `README.md` (opsional, tidak dipakai aplikasi)
5. Jangan menaruh berkas di subfolder seperti `htdocs/StokFlow/` kecuali Anda memang ingin membuka `http://domainanda/StokFlow/`.
6. Pastikan nama berkas persis sama (huruf kecil semua) dan berada dalam satu folder yang sama. `require_once __DIR__ . '/...'` mencari berkas di folder yang sama dengan `index.php`.
7. Buka domain Anda di browser. Enam data contoh langsung tampil.
8. Uji sekali: tambah barang, edit, tekan **+1/−1**, hapus, lalu **Reset Data Contoh**.

### Izin berkas

- Di InfinityFree, berkas PHP dan `data.json` dimiliki oleh akun hosting yang sama dengan PHP, sehingga umumnya langsung dapat ditulis.
- Jika muncul pesan **"Berkas data tidak dapat dibuka. Periksa izin tulis folder aplikasi."**:
  1. Pastikan `data.json` berada di folder yang sama dengan `config.php`.
  2. Lewat File Manager/FTP, atur izin `data.json` menjadi `644` (atau `664` bila perlu) dan folder `htdocs` tetap dapat ditulis.
  3. Muat ulang halaman lalu coba simpan lagi.
- Jika `data.json` tidak sengaja terhapus, aplikasi akan membuatnya lagi dengan data contoh pada akses berikutnya (selama folder dapat ditulis).

### Pembaruan aplikasi

Saat memperbarui berkas PHP/CSS di hosting, **jangan menimpa `data.json`** kecuali Anda memang ingin mengembalikan data ke contoh awal. Cadangkan `data.json` terlebih dahulu lewat File Manager/FTP.

---

## 6. Aturan Bisnis Utama

| Aturan | Keterangan |
|---|---|
| Status stok | Stok `<=` batas minimum → **Stok Menipis**; stok `>` batas minimum → **Aman**. Status tidak disimpan, selalu dihitung dari data. |
| Validasi nama barang | Wajib diisi (spasi tepi dipangkas dulu), maksimal 120 karakter. |
| Validasi kategori | Wajib diisi (spasi tepi dipangkas dulu), maksimal 60 karakter. Pilih kategori umum atau ketik kategori baru. |
| Validasi angka | `jumlah_stok` dan `batas_minimum` wajib bilangan bulat minimal 0. Negatif, desimal, dan teks ditolak. |
| Ringkasan | Total Barang = jumlah semua barang; Stok Menipis dan Stok Aman dihitung dari status tiap barang. |
| Quick adjust | `-1` mengurangi 1 dan `+1` menambah 1. Stok tidak pernah di bawah 0. Tombol `-1` nonaktif saat stok 0. |
| Pencarian | Cocokkan kata kunci pada nama atau kategori, tanpa membedakan huruf besar/kecil. |
| Filter | `Semua`, `Stok Menipis`, atau `Aman`; dapat digabung dengan pencarian. |

Alur penyimpanan: formulir mengirim **POST** ke `actions.php` → server memvalidasi lalu menyimpan ke `data.json` → server membalas redirect ke `index.php` → halaman menampilkan pesan sukses atau galat. Dengan pola redirect ini, refresh (F5) tidak menggandakan data.

---

## 7. Pengujian White Box (UTS)

Pengujian dilakukan dari sisi kode dengan metode **white box**, yaitu menguji jalur logika di dalam fungsi. Fokus pengujian adalah **basis path testing**: setiap fungsi dihitung kompleksitas siklomatisnya (McCabe, `V(G)`), lalu setiap jalur independen dibuat minimal satu kasus uji.

Pengujian dijalankan langsung ke fungsi di `functions.php` memakai PHP CLI dan berkas data uji sementara, sehingga `data.json` asli tidak berubah. Fungsi yang menerima parameter `$file` diarahkan ke berkas sementara tersebut.

- **Hasil akhir:** 51 dari 51 kasus uji **Lulus**.
- **Lingkungan:** PHP 8.5.3 CLI di Windows.
- **Cakupan:** seluruh fungsi murni, fungsi penyimpanan JSON, CRUD, reset, dan escape output di `functions.php`.
- **Catatan:** `actions.php` dan `index.php` tidak dijalankan oleh skrip karena keduanya mengirim redirect/HTML. Alur cabangnya diperiksa lewat analisis kode (tabel 7.2).
- Setelah pengujian, berkas uji sementara dan skrip uji dihapus.

### 7.1 Analisis Kompleksitas Siklomatis

`V(G) = P + 1`, dengan `P` adalah jumlah keputusan (kondisi) pada fungsi. Semakin besar `V(G)`, semakin banyak jalur independen yang perlu diuji.

| No | Fungsi | Keputusan Utama (`P`) | `V(G)` | Jalur/Kasus Uji |
|---:|---|---|---:|---:|
| 1 | `tentukanStatusStok` | stok <= batas minimum (ternary) | 2 | 2 |
| 2 | `parseBilanganBulatNonNegatif` | cek int, cek >= 0, cek string, cek kosong/format, cek nol di depan, cek `filter_var` | 8 | 8 |
| 3 | `validasiInputBarang` | validasi nama (3), kategori (3), stok (1), batas (1) | 9 | 7 |
| 4 | `normalisasiInputBarang` | dua penggabungan nilai kosong (`??`) | 3 | 1 |
| 5 | `hitungRingkasanStok` | baris bukan array, status Menipis | 3 | 4 |
| 6 | `sesuaikanStok` | batas bawah 0 (`max`) | 2 | 2 |
| 7 | `filterBarang` | baris bukan array, filter status (2), kata kunci aktif, cocok nama/kategori (2) | 7 | 7 |
| 8 | `ambilIdBarang` | nilai tidak null dan > 0 | 3 | 3 |
| 9 | `dekodeData` | isi kosong, JSON bukan array, baris bukan array | 4 | 4 |
| 10 | `denganKunciData` | gagal buka, gagal kunci, gagal baca, pilihan isi lama | 5 | Lewat CRUD |
| 11 | `tambahBarang` | validasi gagal | 2 | 2 |
| 12 | `ubahBarang` | validasi gagal, ID tidak ditemukan | 3 | 2 |
| 13 | `sesuaikanStokBarang` | ID tidak ditemukan | 2 | 3 |
| 14 | `hapusBarang` | ID tidak ditemukan | 2 | 2 |
| 15 | `resetDataContoh` | tanpa cabang | 1 | 1 |
| 16 | `e` | tanpa cabang | 1 | 1 |

### 7.2 Analisis Cabang `actions.php`

| No | Titik Cabang | Jalur yang Diperiksa |
|---:|---|---|
| 1 | Metode bukan POST | Set flash galat, redirect, keluar |
| 2 | `switch ($aksi)` | `create`, `update`, `sesuaikan`, `hapus`, `reset`, `default` (aksi tidak dikenal) |
| 3 | `create` | Gagal validasi (flash galat + input lama) dan berhasil (flash sukses) |
| 4 | `update` | ID tidak valid, validasi gagal, ID tidak ditemukan, berhasil |
| 5 | `sesuaikan` | Delta hanya menerima `-1`, `1`, `+1`; delta lain ditolak; ID tidak ditemukan |
| 6 | `hapus` | ID tidak valid, ID tidak ditemukan, berhasil |
| 7 | Pengecualian | `RuntimeException` ditangkap dan diubah menjadi flash galat |
| 8 | Akhir proses | Semua jalur berakhir di `header('Location: index.php')` lalu `exit` |

### 7.3 Tabel Hasil Pengujian White Box

| No | Fungsi | Jalur/Kasus Uji | Hasil |
|---:|---|---|---|
| 1 | `tentukanStatusStok` | stok = batas (5,5) -> Menipis | Lulus |
| 2 | `tentukanStatusStok` | stok > batas (6,5) -> Aman | Lulus |
| 3 | `parseBilanganBulatNonNegatif` | int 10 -> 10 | Lulus |
| 4 | `parseBilanganBulatNonNegatif` | int -1 -> null | Lulus |
| 5 | `parseBilanganBulatNonNegatif` | array -> null | Lulus |
| 6 | `parseBilanganBulatNonNegatif` | string kosong -> null | Lulus |
| 7 | `parseBilanganBulatNonNegatif` | teks "abc" -> null | Lulus |
| 8 | `parseBilanganBulatNonNegatif` | string "000" -> 0 | Lulus |
| 9 | `parseBilanganBulatNonNegatif` | string "05" -> 5 | Lulus |
| 10 | `parseBilanganBulatNonNegatif` | string terlalu besar -> null | Lulus |
| 11 | `validasiInputBarang` | input valid -> tanpa galat | Lulus |
| 12 | `validasiInputBarang` | nama kosong -> galat nama | Lulus |
| 13 | `validasiInputBarang` | nama 121 karakter -> galat nama | Lulus |
| 14 | `validasiInputBarang` | kategori kosong -> galat kategori | Lulus |
| 15 | `validasiInputBarang` | kategori 61 karakter -> galat kategori | Lulus |
| 16 | `validasiInputBarang` | stok -3 -> galat stok | Lulus |
| 17 | `validasiInputBarang` | batas "abc" -> galat batas | Lulus |
| 18 | `normalisasiInputBarang` | trim teks dan ubah angka ke int | Lulus |
| 19 | `hitungRingkasanStok` | daftar kosong -> 0/0/0 | Lulus |
| 20 | `hitungRingkasanStok` | campuran Menipis dan Aman | Lulus |
| 21 | `hitungRingkasanStok` | baris bukan array dilewati | Lulus |
| 22 | `hitungRingkasanStok` | 6 data contoh -> 6/4/2 | Lulus |
| 23 | `sesuaikanStok` | 6 + 1 -> 7 | Lulus |
| 24 | `sesuaikanStok` | 0 - 1 -> 0 (batas bawah) | Lulus |
| 25 | `filterBarang` | tanpa filter -> semua 6 | Lulus |
| 26 | `filterBarang` | filter menipis -> 4 | Lulus |
| 27 | `filterBarang` | filter aman -> 2 | Lulus |
| 28 | `filterBarang` | cari "GULA" -> 1 | Lulus |
| 29 | `filterBarang` | cari kategori "kos" -> 3 | Lulus |
| 30 | `filterBarang` | cari "kopi" + aman -> 0 | Lulus |
| 31 | `filterBarang` | baris bukan array dilewati | Lulus |
| 32 | `ambilIdBarang` | id 7 -> 7 | Lulus |
| 33 | `ambilIdBarang` | id 0 -> 0 | Lulus |
| 34 | `ambilIdBarang` | id "abc" -> 0 | Lulus |
| 35 | `dekodeData` | isi kosong -> data contoh (6) | Lulus |
| 36 | `dekodeData` | JSON valid -> daftar | Lulus |
| 37 | `dekodeData` | JSON rusak -> `RuntimeException` | Lulus |
| 38 | `dekodeData` | baris bukan array dilewati | Lulus |
| 39 | `bacaData` | berkas belum ada -> seed 6 data contoh | Lulus |
| 40 | `tambahBarang` | input valid -> berhasil, id 7 | Lulus |
| 41 | `tambahBarang` | input tidak valid -> gagal, data tetap 7 | Lulus |
| 42 | `ubahBarang` | id ada -> berhasil ubah | Lulus |
| 43 | `ubahBarang` | id tidak ada -> gagal | Lulus |
| 44 | `sesuaikanStokBarang` | delta +1 -> stok naik | Lulus |
| 45 | `sesuaikanStokBarang` | coba turun di bawah 0 -> tetap >= 0 | Lulus |
| 46 | `sesuaikanStokBarang` | id tidak ada -> gagal | Lulus |
| 47 | `hapusBarang` | id ada -> berhasil hapus | Lulus |
| 48 | `hapusBarang` | id tidak ada -> gagal | Lulus |
| 49 | `resetDataContoh` | pulihkan 6 data contoh | Lulus |
| 50 | `tulisData` / `bacaData` | daftar kosong "[]" dihormati (tidak seed ulang) | Lulus |
| 51 | `e` | escape tag HTML | Lulus |

Ringkasan: **51 kasus uji, 51 Lulus, 0 Gagal.** Semua jalur logika utama di `functions.php` tercakup, dan setiap cabang di tabel 7.2 sesuai dengan perilaku yang dirancang.

Catatan:

- Pengujian white box memeriksa logika internal fungsi. Tampilan visual (warna, jarak, tata letak responsif) dan dialog konfirmasi `confirm()` tidak diperiksa oleh skrip; periksa tampilan secukupnya saat mencoba manual di browser.
- Perlindungan `.htaccess` untuk `data.json` tidak aktif di server bawaan PHP (`php -S`), jadi tidak termasuk pengujian ini. Perlindungan ini hanya berlaku di Apache/InfinityFree.

---

## 8. Keamanan & Kualitas Kode

- **Escape output:** semua nilai dinamis yang dicetak ke HTML melewati `e($nilai)` yang memanggil `htmlspecialchars((string) $nilai, ENT_QUOTES, 'UTF-8')`.
- **Validasi server:** seluruh input CREATE dan UPDATE divalidasi `validasiInputBarang()`; quick adjust hanya menerima `delta` `-1` atau `1`; ID harus bilangan bulat positif.
- **Post/Redirect/Get:** `actions.php` tidak merender HTML; ia menyimpan pesan flash di sesi lalu redirect dan `exit`.
- **Penyimpanan aman:** baca-ubah-tulis berjalan di bawah `flock(LOCK_EX)`, penulisan memakai `ftruncate` + `fwrite` sampai selesai + `fflush`. Tidak ada query SQL, jadi tidak ada risiko SQL injection.
- **Data rusak tidak ditimpa diam-diam:** JSON yang tidak valid memunculkan galat, bukan langsung diganti data contoh.
- **Tanpa warning PHP 8.x:** akses array memakai `??`, input non-teks ditolak dengan aman, dan output tidak bergantung pada indeks yang belum tentu ada.
- **Perlindungan data.json:** `.htaccess` menolak akses HTTP langsung ke `data.json` di Apache/InfinityFree. Ini bukan pengganti autentikasi: siapa pun yang tahu URL aplikasi tetap dapat membuka dan mengubah data, sesuai rancangan tanpa login. Gunakan di alamat yang tidak dipublikasikan bila data bersifat sensitif.

### Batasan yang disengaja

- Tidak ada login, hak akses, atau riwayat perubahan (sesuai permintaan).
- Penyimpanan JSON cocok untuk satu usaha kecil dengan sedikit pengguna bersamaan. Untuk banyak pengguna serentak atau data besar, pertimbangkan database.
- Zona waktu aplikasi diatur ke `Asia/Jakarta` di `config.php`.

---

## 9. Pemecahan Masalah Singkat

| Gejala | Penyebab & solusi |
|---|---|
| "Berkas data tidak dapat dibuka..." | Folder/berkas tidak dapat ditulis PHP. Periksa keberadaan dan izin `data.json` serta folder aplikasi. |
| "Format berkas data.json tidak valid." | Isi JSON rusak (misalnya akibat disunting manual). Klik **Reset Data Contoh** untuk memulihkan 6 data contoh; reset tidak perlu membaca isi lama yang rusak. Jika tombol tidak tersedia, ganti isi `data.json` dengan `[]` lalu muat ulang halaman. |
| Halaman tampil tanpa gaya | `style.css` belum terunggah atau berada di folder berbeda dari `index.php`. |
| Perubahan hilang setelah upload ulang | `data.json` lama tertimpa berkas contoh saat upload. Cadangkan dan unggah ulang `data.json` yang terbaru. |
| Tombol simpan tidak bereaksi | Pastikan `actions.php` terunggah dan nama berkas sama persis. |
