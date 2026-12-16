# Jalur Cerna

Situs belajar interaktif **Sistem Pencernaan Manusia** untuk siswa SMP–SMA, disusun dari Modul Ajar IPA Kelas VIII (Kurikulum Merdeka, model Problem Based Learning).

## Isi

Urutan halaman:

1. **Cover identitas**: logo Universitas Jambi, nama penyusun, program studi, dan pilihan akses (Murid atau Guru).
2. **Capaian Pembelajaran (CP)** IPA Fase D, dua elemen.
3. **Alur Tujuan Pembelajaran (ATP)**: empat tahap beserta integrasi indikator berpikir kritis (FRISCO) dan kolaborasi.
4. **Tujuan Pembelajaran (TP)** 8.1–8.4.
5. **Materi**: diagram organ yang bisa diketuk, animasi perjalanan makanan, skala pH, enzim, perubahan zat makanan, dan gangguan di setiap organ. Dilengkapi latihan memilah pencernaan mekanis/kimiawi dan tabel ringkasan enzim.
6. **Model PBL**: pengertian, ciri, dan identitas modul.
7. **Sintaks PBL**: lima fase menurut Arends (2012) beserta aktivitas LKPD berbasis kasus Dimas; Fase 4 memuat **LKPD Kelompok** lengkap (kegiatan 1–6).
8. **Kisi-kisi** berpikir kritis dan kemampuan kolaborasi *(guru)*.
9. **Asesmen**: soal esai berpikir kritis 1–6, serta lembar observasi kolaborasi dengan jumlah skor otomatis *(lembar observasi: guru)*.
10. **Rubrik** penilaian berpikir kritis dan kolaborasi *(guru)*.
11. **Kuis**: 12 soal dengan pembahasan langsung.

### Akses guru dan murid

Di cover, pengunjung memilih **Masuk sebagai Murid** (langsung) atau **Masuk sebagai Guru** (meminta kode akses, minta kepada penyusun). Bagian bertanda *(guru)* hanya tampil untuk guru. Peran tersimpan di browser; tombol **Ganti akses** di header mengembalikan ke cover.

Ini hanya penyaring tampilan di situs statis, bukan pengaman: seluruh isi tetap ada di sumber halaman, dan kode hanya disimpan sebagai hash SHA-256.

## Struktur

```
index.html        seluruh halaman (HTML, CSS, JS dalam satu file)
favicon.svg       ikon tab
aset/             gambar (logo-unja.png)
.github/workflows/pages.yml   deploy otomatis ke GitHub Pages
```

Tidak ada proses build atau dependensi. Untuk mencoba di komputer, buka `index.html` langsung di browser (atau jalankan `python3 -m http.server` di folder ini).

## Deploy

Situs live: https://wellkitdev.github.io/jalur-cerna/

Setiap push ke branch `main` menjalankan GitHub Actions (`.github/workflows/pages.yml`): file situs dicek, lalu diterbitkan ke branch `gh-pages`. GitHub Pages menayangkan branch `gh-pages` (Settings → Pages → Source: Deploy from a branch → `gh-pages` / root). Jangan mengedit branch `gh-pages` langsung, karena isinya ditimpa setiap kali `main` berubah.

## Catatan

Isian LKPD, jawaban esai, lembar observasi, peran akses, centang refleksi, dan skor kuis tersimpan di browser masing-masing siswa (localStorage), tidak dikirim ke server.
