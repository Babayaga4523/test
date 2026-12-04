# Rekap KKP Panin

Aplikasi HTML untuk membuka PDF tagihan Panin memakai daftar password yang sudah diketahui, mengekstrak transaksi, dan menghasilkan rekap Excel. Seluruh pemrosesan PDF dan daftar impor dilakukan di browser.

## Cara pakai

1. Unduh repository sebagai ZIP dan ekstrak, lalu buka `index.html` dengan Chrome atau Edge terbaru. Aplikasi juga dapat dijalankan melalui server statis, misalnya `python -m http.server 3000`.
2. Impor daftar Excel/CSV dengan kolom `nama_file` dan `password`. Gunakan nama PDF lengkap beserta `.pdf`. Template tersedia di folder `templates` atau melalui tombol aplikasi.
3. Jika diperlukan, impor master karyawan dengan kolom `nama` dan `id` pada lembar pertama. Formatkan ID dan password sebagai Teks sebelum mengisi Excel agar angka nol di depan tidak hilang.
4. Pilih PDF tagihan. Password dicocokkan berdasarkan nama file; password salah atau belum tersedia dapat diperbaiki per file.
5. Periksa nama, ID, tipe transaksi, dan status Confins/Medical, lalu unduh rekap Excel. Salinan PDF tanpa password dapat diunduh per file atau sebagai satu ZIP.

File PDF asli tidak ditimpa. Password pembuka yang benar tetap diperlukan untuk PDF yang terenkripsi. Daftar password dan master impor dipakai selama halaman terbuka. ID yang disimpan menggunakan **Ingat ID** disimpan di browser perangkat tersebut.

## Aturan rekap

| Jenis | Alokasi |
|---|---|
| Perjalanan Dinas, Service Mobil, Entertain | Sudah diupload Confins: Payment Request. Tidak diupload: Potong Gaji. |
| Pengembalian Gaji | Pengembalian Gaji setelah status upload Confins dikonfirmasi. |
| Notification Fee | Notification Fee, pada kolom tersendiri. |
| Materai | Materai. |
| Medical | Ada klaim setelah konfirmasi penanggung jawab Medical: Medical. Tidak ada klaim: Potong Gaji. |
| Penarikan Tunai | Potong Gaji. |
| Bunga Penarikan Tunai | Potong Gaji. |

- `PAYMENT AT PANIN AUTODEBIT` dengan penanda `CR` tidak diekspor.
- `Previous Balance` tepat Rp10.000 menjadi `Bea Materai Lunas`, dialokasikan ke Materai.
- Nominal rupiah `Bunga Bulanan/Tahunan` dicocokkan dengan total tagihan dan transaksi agar tidak dihitung dua kali. Tarif persentase tidak dianggap sebagai nominal bunga.
- Kredit mempertahankan tanda negatif pada nominal dan alokasi.
- ID, tipe, status konfirmasi, atau alokasi yang belum lengkap menghasilkan file bertanda `DRAF`.
- Keterangan transaksi yang belum jelas kategorinya harus dipilih saat review. Status Confins dan hasil konfirmasi Medical diisi pengguna.

## Data dan batas dukungan

Repository publik ini tidak menyertakan master karyawan asli, daftar password asli, PDF tagihan, atau hasil rekap. Impor data tersebut hanya melalui aplikasi di perangkat sendiri; jangan commit ke repository.

Pembaca transaksi mendukung PDF teks Panin Corporate dengan susunan tabel yang sesuai. PDF hasil scan belum mendukung OCR. Mengunduh dan menamai lampiran email masih dilakukan pengguna. Template lain atau bagian bunga yang tidak cocok akan ditandai untuk diperiksa.

Validasi dilakukan menggunakan PDF sintetis: password berbeda (AES-256, AES-128, RC4), impor XLSX/CSV, ekspor PDF tanpa enkripsi, seluruh cabang alokasi, autodebit, saldo awal, bunga, duplikat, dan nominal/totals Excel. Format PDF asli pengguna belum diverifikasi.

## Komponen

`index.html` memuat aset yang dibutuhkan agar dapat dipakai tanpa CDN: PDF.js 5.6.205, QPDF 12.2.0 melalui `@neslinesli93/qpdf-wasm` 0.3.1, dan SheetJS CE 0.20.3. Pemberitahuan lisensi komponen disertakan di dalam HTML.
