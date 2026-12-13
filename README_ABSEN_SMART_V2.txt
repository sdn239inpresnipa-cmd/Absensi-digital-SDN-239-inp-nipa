===================================================================
ABSEN SMART v2.0 — MODE SUPABASE + GITHUB PAGES
===================================================================

FITUR LENGKAP VERSI 2.0:
1. MULTI-JADWAL KUSTOM BERBEDA PER HARI (Menu "Jadwal Kustom"):
   - Buat banyak jadwal (Reguler Pagi, Shift Siang, Ramadhan, Piket, TU, dll.)
     dengan pengaturan jam masuk, jam pulang, dan status Aktif/Libur yang
     bisa berbeda untuk setiap hari (Senin s.d. Minggu), ditambah tombol
     cepat "Samakan Jam Senin ke Semua Hari Aktif".
   - Data siswa diatur per kelas (termasuk input Nama Wali Kelas).
   - Data guru dapat diatur massal (semua guru mengikuti Jadwal Default)
     sekaligus pengecualian khusus pada guru tertentu.
   - Server PostgreSQL (`resolve_jadwal_hari_ini`) otomatis membaca hari
     berjalan saat validasi terlambat siswa maupun guru.

2. LAPORAN & CETAK TERPISAH (Menu "Laporan Guru" & "Laporan Siswa"):
   - Halaman, filter, ekspor Excel/CSV, Kop Surat Resmi (Logo Sekolah),
     dan blok tanda tangan (Kepala Sekolah & Wali Kelas) terpisah penuh
     untuk Guru dan Siswa, siap cetak A4 / Simpan PDF.

3. KARTU PELAJAR LANDSCAPE MODERN + FOTO (Menu "Kartu Pelajar"):
   - Format ID Card CR80 Landscape (85.6mm x 54mm) muat 8 kartu per A4
     dengan garis potong, foto siswa 3x4, logo sekolah, tahun ajaran,
     badge kelas, info jadwal kelas, QR Code, Barcode 1D opsional, dan
     4 tema warna.

4. INTEGRASI FONNTE REAL-TIME WA ORANG TUA (Panel Admin -> WA Fonnte):
   - Pengiriman asinkron langsung dari server PostgreSQL (`pg_net`) sehingga
     token Fonnte terkunci aman (RLS) dan antrean scan tetap cepat.
   - Mendukung variabel `{jadwal}`, uji kirim WA, dan log status HTTP.

5. ANTARMUKA MODERN v2.0:
   - Panel Admin menggunakan 4 tombol tab besar berikon besar (Sekolah & Kop,
     WA Fonnte, Data Siswa, Data Guru).
   - Tambah/Edit Siswa, Impor CSV, Tambah/Edit Guru, dan Buat/Edit Jadwal
     seluruhnya menggunakan sistem Modal Dialog.
   - Efek Toast Notification melayang untuk setiap aksi simpan, edit, hapus,
     impor, unggah foto/logo, uji WA, dan presensi.

LANGKAH INSTALASI / UPGRADE:
A. Proyek Supabase BARU:
   1. Buka Supabase -> SQL Editor -> New Query.
   2. Jalankan seluruh isi `supabase_setup_v2.sql`.
   3. Isi `SUPABASE_URL` & `SUPABASE_ANON_KEY` di `config.js`.
   4. Upload `index.html`, `config.js`, dan folder `assets/` ke GitHub Pages.

B. Upgrade dari v1.x:
   1. Buka Supabase -> SQL Editor -> New Query.
   2. Jalankan seluruh isi `supabase_upgrade_v2.sql` (data lama 100% aman).
   3. Timpa `index.html`, `assets/`, dan pastikan `config.js` memuat
      `FOTO_BUCKET: 'foto-siswa'`.

AKUN LOGIN BAWAAN:
- Admin         : admin / admin123
- Petugas Piket : piket / piket123
- Guru Contoh   : 198501012010011001 / guru123
