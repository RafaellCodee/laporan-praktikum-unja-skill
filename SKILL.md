---
name: laporan-praktikum-unja
description: >-
  Menyusun Laporan Praktikum / Makalah Biokimia Tanaman (Universitas Jambi,
  Jurusan Agroekoteknologi, Fakultas Pertanian) secara lengkap di Google Docs
  dengan format akademik standar (A4, margin 4-3-3-3 cm, Times New Roman 12 pt,
  spasi 1,5, first line 1 cm, Heading 1 & 2 tanpa kata BAB, Kesimpulan paragraf,
  tanpa tanda hubung panjang), menggunakan jurnal Indonesia 10 tahun terakhir
  terverifikasi Crossref DOI yang langsung diimpor ke Mendeley Reference Manager.
  Aktifkan skill ini setiap kali pengguna meminta pembuatan laporan praktikum,
  makalah kuliah, cover laporan UNJA, atau tugas penulisan ilmiah di Google Docs
  dengan sitasi Mendeley.
---

# Laporan Praktikum Biokimia Tanaman (UNJA) + Mendeley

## Overview

Skill ini mengotomatiskan pembuatan **Laporan Praktikum / Makalah** di **Google Docs** sesuai standar akademik Universitas Jambi (Jurusan Agroekoteknologi, Fakultas Pertanian) lengkap dengan pencarian dan verifikasi **jurnal Indonesia terbitan 10 tahun terakhir** (via Google Scholar & Crossref DOI), penulisan sitasi APA 7th, penyusunan Daftar Pustaka, serta impor otomatis referensi ke **Mendeley Reference Manager Web**.

## Dependencies

Skill ini mengoordinasikan fitur dan subagent yang sudah terpasang di Antigravity:

1. **`gdocs` skill** (Google Docs CLI) — untuk membuat dokumen paged, mengatur margin/ukuran kertas, *Named Styles*, batch konten, menyisipkan logo, dan mengekspor PDF pratinjau.
2. **`browser` subagent** (`Model: "flash"`) — untuk mengimpor file `.ris` langsung ke akun **Mendeley Reference Manager Web** (`https://www.mendeley.com/reference-manager/library/all-references/`).
3. **`search_web` & Crossref API** — untuk menemukan jurnal ilmiah nasional Indonesia (10 tahun terakhir) dan memverifikasi metadata resmi (penulis, tahun, judul, nama jurnal, volume, nomor, halaman, DOI).

## Identitas & Cover Standar

Gunakan identitas default berikut kecuali pengguna meminta perubahan (misalnya mata kuliah, judul, dosen, atau tahun berbeda):

- **Judul Header (14 pt, Bold, Center)**:
  - `LAPORAN PRAKTIKUM BIOKIMIA TANAMAN`
  - `<JUDUL PRAKTIKUM DALAM HURUF KAPITAL>`
- **Logo Universitas Jambi**: Gunakan file aset lokal yang tersimpan di dalam folder skill ini:
  - `C:\Users\LENOVO\.gemini\config\skills\laporan-praktikum-unja\assets\logo-unja.png`
  - Sisipkan tepat di bawah judul praktikum (rata tengah).
- **Disusun Oleh (12 pt, Center; label Bold)**:
  - `Disusun Oleh:`
  - `Rafael Putra Hangoluan Sitinjak`
  - `D1A025214`
  - `N(2)`
- **Dosen Pengampu (12 pt, Center; label Bold)**:
  - `Dosen Pengampu:`
  - `Hajar Setyaji, S.TP., M.P`
  - `Ir. Neliyati, M.Si`
- **Asisten Dosen (12 pt, Center; label Bold)**:
  - `Asisten Dosen:`
  - `Eva Riana (D1A023069)`
  - `Elfrando Girsang (D1A023100)`
- **Instansi (14 pt, Bold, Center)**:
  - `JURUSAN AGROEKOTEKNOLOGI`
  - `FAKULTAS PERTANIAN`
  - `UNIVERSITAS JAMBI`
  - `2026`

## Aturan Format Wajib

1. **Halaman & Margin**:
   - Buat dokumen **paged** (`--pageless=false`).
   - Ukuran kertas **A4** (`width: 595.28 PT`, `height: 841.89 PT`).
   - Margin **4–3–3–3 cm**: Kiri `113.39 PT`, Atas `85.04 PT`, Kanan `85.04 PT`, Bawah `85.04 PT`.
2. **Tipografi**:
   - Font seluruh dokumen: **Times New Roman**, warna hitam (`#000000`).
   - Ukuran teks isi & judul bab/sub-bab: **12 pt** (Cover judul & instansi **14 pt Bold**).
   - **Line spacing**: **1,5** (`lineSpacing: 150`) untuk seluruh teks isi, judul, dan sub-bab.
   - **Perataan paragraf isi**: Rata kanan-kiri (`JUSTIFIED`) dengan **first line indent 1 cm** (`indentFirstLine: 28.35 PT`).
3. **Struktur Judul & Heading (Tanpa Kata "BAB")**:
   - Atur *Named Styles* `HEADING_1` dan `HEADING_2` menjadi **Times New Roman, 12 pt, Bold (weight 700), `#000000`** melalui `gdocs mutate format-named-styles`.
   - **Heading 1 (Bold)**:
     - `DAFTAR ISI` (Center)
     - `I. PENDAHULUAN` (Left / `START`)
     - `II. PEMBAHASAN` (Left / `START`)
     - `III. KESIMPULAN` (Left / `START`)
     - `DAFTAR PUSTAKA` (Center)
   - **Heading 2 (Bold, Left / `START`)**: Seluruh sub-bab (`1.1 Latar Belakang`, `1.2 Tujuan`, `2.1 ...`, `2.2 ...`, dst.).
4. **Gaya Bahasa & Penulisan**:
   - **Dilarang menggunakan tanda hubung panjang (`—`)** atau en-dash (`–`) sebagai penghubung klausa/rentang angka dalam paragraf prosa. Gunakan koma (`,`) untuk anak kalimat dan kata *"hingga"* untuk rentang angka (misal: `3 hingga 5 menit`, `15 hingga 30%`). Hanya gunakan tanda hubung baku pada istilah kimia/ilmiah (`α-amylase`, `α-1,4-glikosidik`, `UV-Vis`, `Michaelis-Menten`) dan kata ulang baku bahasa Indonesia (`Faktor-Faktor`, `biji-bijian`).
   - **Kesimpulan (`III. KESIMPULAN`) wajib berbentuk paragraf** (2 paragraf padu yang merangkum seluruh tujuan dan pembahasan), bukan daftar bernomor.
5. **Daftar Isi (Halaman 2)**:
   - Sisipkan setelah halaman cover (dipisahkan `page-break`).
   - Gunakan tabel 2 kolom **tanpa garis tepi** (`table_border_color: "#ffffff"`, `table_border_width: 0`, lebar kolom `[350, 46]` pt), judul rata kiri, nomor halaman rata kanan (`END`), baris judul utama dicetak tebal.
6. **Daftar Pustaka (Halaman Terakhir)**:
   - Format **APA 7th Edition**, terurut abjad berdasarkan nama belakang penulis pertama.
   - Gunakan *hanging indent* (`indent_start: 28.35`, `indent_first_line: 0`), `line_spacing: 115`, `space_below: 8`.
   - Cetak miring nama ilmiah spesies, nama jurnal, dan nomor volume; sertakan tautan DOI lengkap (`https://doi.org/...`).

## Workflow

### 1. Kumpulkan Topik & Penuntun
- Jika pengguna memberikan judul, daftar sub-bab, atau foto halaman penuntun praktikum (terutama bagian **Tujuan**), ikuti struktur dan tujuan tersebut secara persis.
- Jika pengguna belum memberikan foto penuntun, susun `1.2 Tujuan` secara ilmiah sesuai topik praktikum dan informasikan bahwa bagian tersebut dapat disesuaikan kapan saja bila penuntunnya dikirimkan.

### 2. Cari & Verifikasi Jurnal Indonesia (10 Tahun Terakhir)
- Gunakan `search_web` dan Crossref API (`https://api.crossref.org/works/<DOI>` dengan header `User-Agent: BiokimiaTanamanReport/1.0 (mailto:student@unja.ac.id)`) untuk mengumpulkan **6 hingga 10 jurnal ilmiah Indonesia terbitan 10 tahun terakhir** yang relevan dengan setiap sub-bab.
- **Dilarang keras mengarang referensi, nama penulis, atau DOI.** Setiap jurnal yang dikutip harus terverifikasi ada di Crossref / portal jurnal resmi Indonesia.
- Pastikan setiap penjelasan di `I. PENDAHULUAN` dan `II. PEMBAHASAN` mencantumkan sitasi in-text `(Penulis, Tahun)` atau `(Penulis et al., Tahun)` yang benar-benar sesuai dengan isi jurnalnya.

### 3. Buat Dokumen Google Docs
- Baca skill `gdocs` bila belum dimuat, lalu inisialisasi CLI bila perlu.
- Buat dokumen baru dengan `gdocs mutate create --title "Laporan Praktikum Biokimia Tanaman - <Judul>" --pageless=false --json`.
- Atur `HEADING_1` dan `HEADING_2` via `gdocs mutate format-named-styles`.
- Isi keseluruhan dokumen (Cover, Daftar Isi, I–III, Daftar Pustaka) melalui satu batch JSON (`gdocs mutate batch`).
- Sisipkan logo Universitas Jambi dari `assets/logo-unja.png` menggunakan `gdocs mutate insert-image-from-file <DOC_ID> "<path>/assets/logo-unja.png" --after "<JUDUL PRAKTIKUM>"` (tanpa flag `--alt-title` / `--alt-description`).

### 4. Impor Jurnal ke Mendeley Reference Manager
- Buat file `.ris` berformat UTF-8 berisi seluruh jurnal baru yang dikutip.
- Simpan cadangan file `.ris` di folder scratch proyek dan stage salinannya ke `<Artifact Directory Path>/browser_sandbox/uploads/<nama_file>.ris`.
- Jalankan subagent `browser` (`Model: "flash"`) ke `https://www.mendeley.com/reference-manager/library/all-references/`:
  - Jika diarahkan ke halaman login Elsevier/Mendeley, jeda dan minta pengguna login terlebih dahulu, lalu lanjutkan di tab yang sama via `send_message` (jangan lupa stage ulang file `.ris` ke `browser_sandbox/uploads/` sebelum melanjutkan).
  - Klik **+ Add references → Import library → RIS (*.ris)**, unggah file `.ris`, dan verifikasi jumlah referensi yang berhasil masuk.

### 5. Verifikasi Visual PDF & Sinkronisasi Daftar Isi
- Ekspor dokumen Google Docs ke PDF: `gdocs readonly export <DOC_ID> --format pdf -o <scratch>/preview.pdf`.
- Baca PDF dengan `read_file` untuk memeriksa:
  1. Cover pas 1 halaman penuh dan logo berada di tengah.
  2. Tidak ada halaman kosong di antara bab atau sebelum Daftar Pustaka.
  3. Setiap nomor halaman pada tabel **DAFTAR ISI** cocok 100% dengan halaman aktual di PDF (jika ada yang bergeser, perbaiki sel tabel menggunakan `raw` API range berdasarkan `dump-body`, bukan `mutate sed`).
- Berikan tautan Google Docs yang dapat diklik, ringkasan struktur, daftar jurnal yang telah masuk ke Mendeley, serta pengingat singkat bahwa nomor halaman footer otomatis dapat diaktifkan lewat menu **Sisipkan → Nomor halaman** di Google Docs.

## Common Mistakes

1. **Menambahkan `--alt-title` / `--alt-description` saat `insert-image-from-file`**: Pada versi CLI tertentu dapat memicu error *suggestion mode*. Sisipkan gambar tanpa flag alt-text.
2. **Menggunakan `gdocs mutate sed` untuk mengganti angka pendek di Daftar Isi**: Dapat secara tidak sengaja mengubah angka yang sama di dalam teks/Daftar Pustaka (misal `12` di dalam `120`). Selalu perbarui nomor halaman tabel Daftar Isi menggunakan `raw` `deleteContentRange` + `insertText` pada indeks sel tabel dari `dump-body`.
3. **Lupa mematikan `italic`/`bold` pada `rich-text` Daftar Pustaka**: Selalu tentukan `"bold": false, "italic": false, "font_family": "Times New Roman"` pada setiap *run* yang tidak dimiringkan agar gaya tidak bocor ke teks berikutnya.
4. **Menggunakan tanda hubung panjang (`—`) atau membuat Kesimpulan bernomor**: Selalu periksa ulang agar tidak ada `—` dan `III. KESIMPULAN` ditulis dalam bentuk paragraf utuh.
