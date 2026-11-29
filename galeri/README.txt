PANDUAN FOLDER FOTO GALERI RW 18
================================

LOKASI PENYIMPANAN FOTO
-----------------------
Semua foto galeri website disimpan di folder:

    galeri/foto/

Daftar foto yang ditampilkan di website tersimpan di:

    galeri/galeri.json

CARA MENAMBAHKAN FOTO BARU
--------------------------
1. Siapkan foto dokumentasi RW 18 dalam format JPG, JPEG, PNG, atau WEBP.
2. Beri nama file yang sederhana, huruf kecil, tanpa spasi. Contoh:
       kerja-bakti-2026.jpg
       rapat-warga-november.jpg
       lapangan-fasum.jpg
3. Upload/copy foto ke folder galeri/foto/ pada project website / repository hosting.
4. Buka galeri/galeri.json dan tambahkan satu objek foto ke dalam array.
5. Simpan lalu unggah/deploy perubahan website. Semua warga akan melihat foto yang sudah dipublikasikan.

CONTOH DATA JSON
----------------
{
  "file": "foto/kerja-bakti-2026.jpg",
  "title": "Kerja Bakti Warga",
  "category": "kegiatan",
  "description": "Dokumentasi kerja bakti lingkungan RW 18.",
  "alt": "Warga RW 18 melakukan kerja bakti"
}

Pilihan category yang didukung:
- fasilitas
- kegiatan
- kebersamaan

CATATAN AKSES
-------------
Galeri pada website bersifat publik: semua warga dapat melihat foto yang sudah dipublikasikan.
Tautan folder pada website membuka halaman panduan folder ini. Pengunjung tidak diberi hak upload langsung.
Upload dilakukan oleh pengurus/pengelola melalui GitHub repository, cPanel/File Manager, atau media hosting yang digunakan.

Jangan unggah foto dokumen pribadi, alamat/nomor identitas, atau foto warga tanpa izin yang sesuai.
