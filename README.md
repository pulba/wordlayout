# WordLayout Pro

Auto-formatter dokumen Word (`.docx`) untuk karya ilmiah, skripsi, buku cetak,
dan novel. Satu file `index.html`, pemrosesan 100% di browser (OpenXML via
JSZip dari CDN) — dokumen tidak diunggah ke server.

Live: https://wordlayout.pages.dev/

## Cara pakai

1. Buka situsnya, atau buka `index.html` langsung di browser modern.
2. Pilih preset, atau sesuaikan parameter margin/font/spasi. Atur juga
   **Kedalaman Heading**: Heading 1 saja, Heading 1 + 2, atau
   Heading 1 + 2 + 3 (bawaan). Level di bawah kedalaman terpilih menjadi
   list biasa dan tidak masuk daftar isi.
3. Unggah file `.docx` (atau klik **Test Sample** untuk dokumen contoh).
4. Periksa panel **Hasil Deteksi Struktur**: sampul, bagian awal, dan titik
   mulai nomor Arab yang terdeteksi. Bila BAGIAN I/BAB I tidak terdeteksi, pilih titik
   mulai nomor Arab manual dari dropdown — alat ini tidak menebak.
5. Klik **Format Sekarang & Download**. File hasil bernama
   `..._FORMATTED_...docx`; file asli tidak diubah.

## Penomoran halaman

Maksimal tiga section:

| Section | Isi | Nomor |
|---|---|---|
| Sampul | Halaman sampul | Kosong (Different First Page), tetapi dihitung `i` |
| Bagian awal | Pengesahan, kata pengantar, daftar isi, abstrak | Romawi kecil mulai `ii` |
| Inti | BAGIAN I/BAB I sampai lampiran | Arab mulai `1` di yang paling awal di antara BAGIAN I dan BAB 1, menerus ke bab berikutnya, daftar pustaka, dan lampiran |

Tanpa sampul, bagian awal mulai `i`. Tanpa bagian awal, tidak ada nomor
Romawi. Bila ada BAGIAN I, halaman BAGIAN I adalah halaman Arab `1` —
termasuk bila BAB 1 juga ada sesudahnya; tanpa BAB 1, BAGIAN I berperan
sebagai awal isi. BAGIAN II/III meneruskan nomor sebagai halaman pembatas. Preset buku/novel tanpa Romawi: Arab menerus dari awal isi.
Footer diganti nomor halaman tengah bawah pada section yang diatur; header
asli dipertahankan kecuali pada sampul.

## Yang diformat

- Kertas, margin (termasuk mirror margins untuk cetak bolak-balik), font,
  ukuran, spasi, dan first-line indent sesuai preset. Pilihan kertas:
  A3, A4, A5, B4 ISO, B4 JIS, B5, F4/Folio (21,0 × 33,0 cm), Letter,
  Legal, dan Kustom (lebar × tinggi cm, 5–60 cm). Section break sampul
  ke halaman berikutnya dan bagian awal ke inti selalu *next page*.
  Rentang *landscape* asli di dokumen (mis. lampiran tabel lebar)
  dipertahankan per section: ukuran kertas pilihan ditukar
  lebar/tingginya, margin kiri/kanan landscape disamakan ke margin sisi
  terkecil preset agar tabel lebar lega, tabel/gambar di dalamnya
  diskalakan ke lebar teks landscape, dan nomor halaman menerus tanpa
  restart.
- Judul bagian awal (termasuk identitas modul dan petunjuk penggunaan),
  pembatas BAGIAN I/II/III, bab (termasuk judul + subjudul beberapa baris),
  subbab `A.` / `1.1` / `1.1.1`, daftar pustaka, dan lampiran bernomor
  dikenali sebagai heading, dibatasi kedalaman heading terpilih. Baris
  daftar isi manual, kalimat isi yang diawali kata "Bab", dan item daftar
  bernomor tidak dianggap heading.
- List bertingkat pola Indonesia dikenali dari urutan konteks:
  judul besar → `A.` → `1.` → `a.` → `1)` → `a)`. Level hanya aktif di
  bawah induknya (`a.` butuh `1.` aktif, `1)` butuh `a.`, `a)` butuh
  `1)`). Nomor manual di teks dilepas dan diganti **penomoran otomatis
  Word** (numbering multilevel) dengan restart: `A, B, C, D` mulai lagi
  dari `A` setiap ganti bab/judul besar atau section break (termasuk
  sesudah judul UNIT/MODUL), `1, 2, 3` restart dari `1` setiap `A` baru,
  `a, b, c` reset dari `a` setiap poin `1/2/3` baru, `1)` reset setiap
  `a` baru, `a)` reset setiap `1)` baru. Indentasi standar rapat:
  nomor `A.` di margin, teks 0,51 cm; `1.` nomor 0,63 teks 1,03 cm;
  `a.` 1,27/1,67 cm; `1)` 1,90/2,30 cm; `a)` 2,54/2,94 cm, hanging
  indent tanpa first-line indent sehingga baris bungkus item sejajar
  huruf pertama teksnya, bukan nomornya. Isi paragraf di bawah poin
  `1.`/`a.` adalah paragraf isi biasa (margin + first-line indent
  preset); hanya isi tepat di bawah item `1)`/`a)` yang sejajar huruf
  pertama teks itemnya seperti enter manual di dalam list.
  Heading 2/3 yang sudah bernomor otomatis bawaan Word diadopsi ke
  penomoran ini agar poin di bawahnya tidak kehilangan label, termasuk
  item judul bernomor bawaan di bawahnya (mis. poin Peta Konsep) yang
  masuk instance yang sama dengan induknya. Semua definisi penomoran
  yang masih dirujuk output, termasuk lewat style dan lvlOverride,
  direset ke standar rapat yang sama. List bullet
  dan nomor asli Word indentasinya direset ke standar rapat yang sama
  (penanda di indent level, teks 0,40 cm sesudahnya). Sampul, wilayah
  daftar isi, tabel, dan daftar pustaka tidak disentuh pola ini;
  memformat ulang hasil WordLayout tidak menggandakan nomor.
  Panel deteksi dan log menyebut jumlah tiap level dan heading yang
  diturunkan menjadi list.
- DAFTAR ISI yang kosong diisi field TOC dari heading terdeteksi sesuai
  kedalaman terpilih (entri langsung tampil; di Word klik kanan > Update
  Field untuk nomor halaman).
  Gambar sampul yang melebihi lebar teks diskalakan proporsional.
  Rangkaian paragraf kosong berlebih di isi dibersihkan.
- Sampul, caption tabel/gambar, daftar, dan daftar pustaka (hanging indent)
  tidak kena first-line indent paragraf isi.
- Kutipan panjang menjadi style Intense Quote bila checkbox aktif, termasuk
  kutipan blok akademik dan kutipan dengan sitasi. Dialog novel tidak diubah.
- Paragraf sel SEMUA tabel dinormalisasi: first-line 0, spacing
  before/after 0, spasi tunggal, rata kiri kecuali yang aslinya tengah.
  Tabel data di bagian inti diformat gaya APA: tanpa border vertikal, tiga
  garis horizontal, header bold 10pt dan berulang di tiap halaman; gaya
  tabel berwarna asli dilepas agar tidak bertumpuk. Tabel di luar bagian
  inti (mis. tabel tanda tangan) tidak di-APA-kan.
- Style dokumen asli dipertahankan; hanya Normal, Heading 1–3, Intense
  Quote, dan TOC 1–3 yang diperbarui/ditambahkan.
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
