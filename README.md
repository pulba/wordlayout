# WordLayout Pro

Auto-formatter dokumen Word (`.docx`) untuk karya ilmiah, skripsi, buku cetak,
dan novel. Satu file `index.html`, pemrosesan 100% di browser (OpenXML via
JSZip dari CDN) — dokumen tidak diunggah ke server.

Live: https://wordlayout.pages.dev/

## Cara pakai

1. Buka situsnya, atau buka `index.html` langsung di browser modern.
2. Pilih preset, atau sesuaikan parameter margin/font/spasi.
3. Unggah file `.docx` (atau klik **Test Sample** untuk dokumen contoh).
4. Periksa panel **Hasil Deteksi Struktur**: sampul, bagian awal, dan titik
   mulai nomor Arab yang terdeteksi. Bila BAB I tidak terdeteksi, pilih titik
   mulai nomor Arab manual dari dropdown — alat ini tidak menebak.
5. Klik **Format Sekarang & Download**. File hasil bernama
   `..._FORMATTED_...docx`; file asli tidak diubah.

## Penomoran halaman

Maksimal tiga section:

| Section | Isi | Nomor |
|---|---|---|
| Sampul | Halaman sampul | Kosong (Different First Page), tetapi dihitung `i` |
| Bagian awal | Pengesahan, kata pengantar, daftar isi, abstrak | Romawi kecil mulai `ii` |
| Inti | BAB I sampai lampiran | Arab mulai `1` di BAB I, menerus ke bab berikutnya, daftar pustaka, dan lampiran |

Tanpa sampul, bagian awal mulai `i`. Tanpa bagian awal, tidak ada nomor
Romawi. Preset buku/novel tanpa Romawi: Arab menerus dari awal isi.
Footer diganti nomor halaman tengah bawah pada section yang diatur; header
asli dipertahankan kecuali pada sampul.

## Yang diformat

- Kertas, margin (termasuk mirror margins untuk cetak bolak-balik), font,
  ukuran, spasi, dan first-line indent sesuai preset.
- Judul bagian awal, bab (termasuk judul dua baris), subbab `A.` / `1.1` /
  `1.1.1`, daftar pustaka, dan lampiran bernomor dikenali sebagai heading.
  Baris daftar isi manual dan kalimat isi yang diawali kata "Bab" tidak
  dianggap bab.
- Sampul, caption tabel/gambar, daftar, dan daftar pustaka (hanging indent)
  tidak kena first-line indent paragraf isi.
- Kutipan panjang menjadi style Intense Quote bila checkbox aktif, termasuk
  kutipan blok akademik dan kutipan dengan sitasi. Dialog novel tidak diubah.
- Tabel data di bagian inti diformat gaya APA: tanpa border vertikal, tiga
  garis horizontal, header bold 10pt spasi tunggal dan berulang di tiap
  halaman. Tabel di luar bagian inti (mis. tabel tanda tangan) tidak diubah.
- Style dokumen asli dipertahankan; hanya Normal, Heading 1–3, dan Intense
  Quote yang diperbarui/ditambahkan.
- Spasi ganda dibersihkan. Format ulang file hasil aman (idempoten).

## Preset

| Preset | Kertas | Margin kiri-atas-kanan-bawah | Font | Spasi | Indent |
|---|---|---|---|---|---|
| Karya Ilmiah Standar | A4 | 4-3-3-3 cm | Arial 11pt | 1.5 | 1.27 cm |
| Buku Cetak (Mirror) | B5 18.2×25.7 cm | 2.5-2.5-2.0-2.0 cm | Book Antiqua 10.5pt | 1.15 | 0.68 cm |
| Skripsi Standar | A4 | 4-4-3-3 cm | Times New Roman 12pt | 2.0 | 1.27 cm |
| Novel Cetak (A5) | A5 14.8×21.0 cm | 2.0-2.0-1.5-1.5 cm | Garamond 11pt | 1.15 | 0.68 cm |

## Catatan

- Format file yang didukung hanya `.docx` (Office OpenXML), maks. 50 MB.
- JSZip dan font antarmuka dimuat dari CDN, jadi membuka halaman pertama
  kali butuh koneksi internet; pemrosesan dokumennya sendiri lokal.
- Selalu periksa hasil akhir di Microsoft Word/LibreOffice sebelum dicetak
  atau dikumpulkan, terutama titik mulai nomor Arab pada dokumen yang
  strukturnya tidak baku.
