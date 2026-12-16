# Jalur Cerna

Situs belajar interaktif **Sistem Pencernaan Manusia** untuk siswa SMP–SMA, disusun dari Modul Ajar IPA Kelas VIII (Kurikulum Merdeka, model Problem Based Learning).

## Isi

Urutan halaman:

1. **Cover identitas**: logo Universitas Jambi, program studi, dan pilihan akses (Murid dengan identitas, atau Guru dengan kode).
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

Di cover, pengunjung memilih **Masuk sebagai Murid** atau **Masuk sebagai Guru** (meminta kode akses, minta kepada penyusun). Bagian bertanda *(guru)* hanya tampil untuk guru. Peran tersimpan di browser; tombol **Ganti akses** di header mengembalikan ke cover.

### Masuk murid

Murid mengisi **Nama lengkap**, **Kelas** (mis. VIII-A), **Nomor absen** (angka 1–99), dan **Kelompok** (opsional). Tidak ada kode kelas. Setelah masuk, header menampilkan kelas dan nama murid. Untuk berganti murid di perangkat yang sama, tekan **Ganti akses** lalu masuk dengan identitas lain; isian murid itu yang dimuat.

### Penyimpanan per murid

Isian LKPD, jawaban esai, centang refleksi/kriteria, dan hasil kuis (skor, jumlah soal, jawaban terpilih) disimpan di localStorage dengan kunci `jc:v1:{kelas}:{absen}:{nama}`, mis. `jc:v1:viii-a:07:dimas-pratama` (kelas dan nama huruf kecil, spasi jadi `-`, karakter lain dibuang; absen dua digit). Isinya satu objek:

```json
{"versi":1,"siswa":{"nama":"…","kelas":"…","absen":"07","kelompok":"…"},"diperbarui":"2026-12-16T09:30:00+07:00","isian":{"es-s1":"…"},"kuis":{"skor":9,"dari":12,"jawaban":["…"]}}
```

Murid yang berbeda tidak saling melihat isian. Isian lama dari versi sebelum ada masuk murid dipindahkan sekali ke murid pertama yang masuk, lalu dihapus. Guru tetap memakai penyimpanan sendiri (lembar observasi). Data tidak pernah dikirim ke server; menghapus data browser berarti menghapus isian.

### Unduh lembar jawaban (PDF)

Murid menekan **Unduh lembar jawaban (PDF)** (di header atau di akhir halaman setelah kuis). Tampil lembar jawaban siap cetak: kop (logo UNJA, judul, identitas murid, tanggal), LKPD (pertanyaan dan jawaban, termasuk tabel organ/fungsi dan zat/enzim), soal esai 1–6 dan jawabannya, hasil kuis, dan refleksi diri. Isian kosong tertulis "(belum diisi)". Tekan **Simpan sebagai PDF**, pilih tujuan *Simpan sebagai PDF* di jendela cetak browser, lalu kirim berkasnya ke guru. Nama berkas yang disarankan: `Jawaban Jalur Cerna - {nama} - {kelas} - {absen}`.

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

Semua isian (per murid, lembar observasi guru, peran akses) tersimpan di browser perangkat itu (localStorage), tidak dikirim ke server. Lembar jawaban PDF dibuat lewat fitur cetak browser, tanpa pustaka tambahan.
