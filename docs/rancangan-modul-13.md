# Rancangan Praktikum Modul 13 – Perencanaan Praktik Aplikasi Terintegrasi

## 1. Lembar Kebutuhan Pengguna
| Pengguna | Masalah Saat Ini | Kebutuhan Terukur |
| :--- | :--- | :--- |
| **Admin** (Petugas Laboratorium) | Daftar buku sulit ditelusuri ketika koleksi bertambah banyak. | Dapat mencari buku berdasarkan judul dan memfilter kategori, serta tetap bisa menambah, mengubah, dan menghapus data buku. |
| **Pembaca** (Mahasiswa) | Tidak dapat menemukan buku tertentu dengan cepat pada daftar katalog. | Dapat mencari buku berdasarkan judul dan memfilter kategori tanpa akses fungsi tulis (tambah, ubah, hapus). |

## 2. Matriks Kebutuhan dan Hak Akses
| Fitur | Admin | Pembaca | Kriteria Penerimaan |
| :--- | :---: | :---: | :--- |
| Login / Logout | Ya | Ya | Password ber-hash; tombol Keluar menghapus sesi dan mengarahkan ke `/login`. |
| Daftar dan Cari Judul | Ya | Ya | `GET /buku?cari=Laravel` menghasilkan hanya baris `BK002` (*Belajar Laravel*). |
| Filter Kategori | Ya | Ya | Kategori *Pemrograman* menampilkan `BK001` dan `BK002`. |
| Tambah / Ubah / Hapus | Ya | Tidak | Pembaca ditolak dengan status `403 Forbidden` walau mengetik URL tulis langsung. |

## 3. Skema Tiga Tabel Basis Data
| Entitas | Atribut Pokok | Kunci, Relasi, dan Aturan Integritas |
| :--- | :--- | :--- |
| `users` | `id`, `name`, `email`, `password`, `role` | `id` (PK); `email` (`UNIQUE`); `role` (`admin` / `pembaca`). |
| `kategoris` | `id`, `nama` | `id` (PK); `nama` (`UNIQUE`); relasi `1:N` ke `bukus`. |
| `bukus` | `id`, `kode`, `judul`, `kategori_id` | `id` (PK); `kode` (`UNIQUE`); `kategori_id` (FK ke `kategoris.id`). |

## 4. Alur MVC Pencarian dan Otorisasi
1. **Validasi Input (`GET /buku?cari=Laravel` -> `BukuController@index`):** Memvalidasi parameter query `cari` (maksimal 100 karakter) dan `kategori_id` (`exists:kategoris,id`).
2. **Penyaringan Data (`Model Buku` & `Kategori`):** Query Eloquent menyaring data buku dan hanya mengembalikan record `BK002`.
3. **Penyajian Tampilan (`resources/views/buku/index.blade.php`):** Menampilkan form filter HTML polos tanpa CSS dan tabel 1 baris (`BK002`) tanpa kolom Aksi untuk peran `pembaca`.
4. **Proteksi Rute Tulis (`GET /buku/create` atau `POST /buku`):** Middleware `auth` dan `can:kelola-buku` menolak akses `pembaca` dengan status `403 Forbidden`.

## 5. Backlog Praktik Individu (Acuan Modul 14)
1. Validasi parameter `cari` (<= 100 karakter) dan `kategori_id` yang terdaftar pada `BukuController@index`.
2. Memfilter koleksi data pada `BukuController@index` menggunakan Eloquent (`BK002` saja saat `cari=Laravel`).
3. Menambahkan form filter `GET` pada `resources/views/buku/index.blade.php` dengan tetap membedakan tampilan peran via `@can('kelola-buku')`.
4. Menguji CRUD admin, pencarian, filter kategori, dan larangan akses tulis pembaca (`403 Forbidden`).
5. Melakukan *commit* bertahap pada *branch* `praktik/filter-buku`, menggabungkan ke `main`, dan menyusun laporan Modul 14.

## 6. Kriteria Penerimaan (*Acceptance Criteria*)
1. **Cari Judul (Pembaca):** Diberikan akun `pembaca` dan data `BK001`/`BK002`; ketika `GET /buku?cari=Laravel`; maka hanya `BK002` tampil tanpa kolom Aksi.
2. **Filter Kategori (Pembaca):** Diberikan akun `pembaca`; ketika memilih kategori *Pemrograman*; maka `BK001` dan `BK002` tampil tanpa kolom Aksi.
3. **Cari & Filter (Admin):** Diberikan akun `admin`; ketika `GET /buku?cari=Laravel`; maka `BK002` tampil beserta tautan Tambah Buku dan kolom Aksi.
4. **Input Kosong:** Diberikan pengguna login; ketika `GET /buku` tanpa parameter filter; maka seluruh daftar buku tampil normal.
5. **Validasi Batas Karakter:** Diberikan pengguna login; ketika `cari` melebihi 100 karakter; maka sistem menolak masukan melalui validasi.
6. **Proteksi Rute Tulis:** Diberikan akun `pembaca`; ketika mengakses `GET /buku/create` atau `POST /buku`; maka server menolak dengan `403 Forbidden`.
