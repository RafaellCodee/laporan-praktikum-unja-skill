# Laporan Praktikum UNJA — Antigravity Skill

Skill Antigravity siap pakai untuk menyusun **Laporan Praktikum / Makalah Biokimia Tanaman (Universitas Jambi, Jurusan Agroekoteknologi, Fakultas Pertanian)** secara otomatis di **Google Docs**, lengkap dengan verifikasi **jurnal Indonesia 10 tahun terakhir (Crossref DOI)** dan impor referensi otomatis ke **Mendeley Reference Manager**.

## Fitur Utama
- **Cover Akademik UNJA** otomatis lengkap dengan logo Universitas Jambi (`assets/logo-unja.png`), identitas penyusun, dosen pengampu, dan asisten dosen.
- **Format Akademik Standar**: Kertas A4, margin 4–3–3–3 cm, Times New Roman 12 pt, spasi 1,5, rata kanan-kiri (*justified*), *first line indent* 1 cm.
- **Heading 1 & Heading 2**: Tanpa kata *"BAB"* (`I. PENDAHULUAN`, `II. PEMBAHASAN`, `III. KESIMPULAN`, `DAFTAR ISI`, `DAFTAR PUSTAKA` memakai Heading 1 Bold; sub-bab memakai Heading 2 Bold).
- **Gaya Penulisan Bersih**: Kesimpulan dalam bentuk paragraf dan bebas tanda hubung panjang (`—`).
- **Sitasi Asli + Mendeley**: Mengutip jurnal Indonesia terbitan 10 tahun terakhir yang terverifikasi DOI, menghasilkan file `.ris`, dan mengimpornya langsung ke *Library* Mendeley Web.

## Pemasangan di Antigravity (Global Skill)

Clone repository ini ke direktori skill global Antigravity:

```powershell
git clone https://github.com/RafaellCodee/laporan-praktikum-unja-skill.git "$env:USERPROFILE\.gemini\config\skills\laporan-praktikum-unja"
```

Setelah terpasang, di percakapan Antigravity baru Anda cukup menulis misalnya:
> *"Buatkan laporan praktikum Uji Lugol dengan sub-bab 2.1 ... 2.2 ..."*

Antigravity akan otomatis memuat skill `laporan-praktikum-unja` tanpa perlu briefing format dan Mendeley ulang.
