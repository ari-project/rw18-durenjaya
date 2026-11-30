PAKET GALERI RW 18 - STRUKTUR SIAP PAKAI

1. Ekstrak ZIP ini ke folder baru, misalnya D:\RW18-GALERI\
2. Setelah diekstrak, struktur harus terlihat seperti ini:

   D:\RW18-GALERI\index.html
   D:\RW18-GALERI\lapangan.jpg
   D:\RW18-GALERI\galeri\galeri.json
   D:\RW18-GALERI\galeri\foto\kpu.jpg
   D:\RW18-GALERI\galeri\foto\lapangan-fasum.jpg

3. Buka file D:\RW18-GALERI\index.html (jangan buka index.html dari folder paket lain/versi lama).
4. Masuk menu Galeri > pilih kategori Kegiatan RW. Foto KPU akan tampil sebagai foto cadangan lokal.
5. Untuk menambah foto saat memakai file://, letakkan file di galeri\foto\ dan tambahkan entri ke galeri\galeri.json. Foto yang didaftarkan juga harus ada di folder itu.
6. Untuk membaca daftar galeri.json secara penuh dengan fetch, jalankan situs melalui server lokal (contoh VS Code Live Server) atau hosting HTTP/HTTPS.

CATATAN:
- Gunakan paket ini sebagai satu folder utuh; jangan ambil index.html saja.
- Jangan mengubah nama kpu.jpg kecuali nama di galeri.json dan fallback di index.html ikut disesuaikan.
- Warga hanya dapat melihat galeri. Pengelolaan file dilakukan oleh pengurus melalui folder/hosting.
