# Catatan Bayi · Tumbuh Jenius Kids

Tracker harian bayi **0–24 bulan**: menyusui & MPASI, reaksi alergi, tidur,
popok & kesehatan, milestone, dan imunisasi. Aplikasi ke-5 keluarga TJK.

## Cara menerapkan

Unggah seluruh isi folder ini ke repositori, aktifkan GitHub Pages.
Semua jalur relatif (`./`). Service worker **hanya jalan di HTTPS**.

Setiap `index.html` diubah, **naikkan `VERSI` di `sw.js`**.

---

## PERINGATAN PENTING — baca sebelum jual

Aplikasi ini memuat **data medis**, dan ada dua hal yang **wajib** diperhatikan:

### 1. Jadwal imunisasi & daftar milestone HARUS diverifikasi

Isi `IMUNISASI` dan `MILESTONE` di dalam `index.html` adalah **struktur contoh**
yang mengikuti pola umum (CDC/WHO/IDAI), **bukan jadwal resmi terverifikasi.**

**Sebelum dipakai komersial, cocokkan dengan Kemenkes / IDAI / buku KIA terbaru.**
Kedua daftar mudah ditemukan di `index.html` (cari `const IMUNISASI` dan
`const MILESTONE`) dan mudah diedit. Aplikasi sudah menampilkan disclaimer
"ikuti dokter/posyandu" di dalamnya, tapi tanggung jawab isi tetap di tangan Bapak.

### 2. Modul alergi bukan alat diagnosis

Aplikasi **berkata tegas** bahwa reaksi alergi adalah catatan, bukan diagnosis.
Reaksi berat (sesak, bengkak, muntah hebat, lemas) **memicu peringatan merah**
yang mengarahkan langsung ke **IGD / 119** — bukan menyuruh mencatat lalu menunggu.

Ini disengaja. Reaksi alergi berat pada bayi bisa fatal. Jangan mengubah bagian
ini menjadi seolah aplikasi cukup untuk menangani darurat.

---

## Desain

Tema **mint** dengan bahasa visual **"kartu catatan bayi"**: lembut, bulat, tenang.
Font **Quicksand + Nunito** (belum dipakai aplikasi TJK lain).

| | App 1 & 2 | App 3 | App 4 | Aplikasi ini |
|---|---|---|---|---|
| Font | Baloo 2 | Space Grotesk | Fredoka | **Quicksand** |
| Warna | krem+teal | kertas+kakao | krem+oranye | **mint** |
| Rasa | buku anak | dokumen | stiker kulkas | **kartu bayi lembut** |

**Ikon aplikasi sementara** memakai emblem pohon TJK di atas latar mint.
Kalau Bapak kirim lockup "CATATAN BAYI" seperti aplikasi lain, tinggal diganti.

---

## Empat tab

1. **Hari Ini** — empat kartu cepat (Menyusui, Tidur, Popok, Kesehatan),
   jam terisi otomatis, garis waktu kejadian hari itu.
2. **MPASI** — feeding log + riwayat coba makanan dengan reaksinya. Terkumpul
   jadi daftar makanan aman & pemicu alergi.
3. **Tumbuh** — milestone per usia + jadwal imunisasi dengan penanda telat.
4. **Atur** — profil, cadangan, laporan PDF, data contoh, reset.

---

## Data

| Kunci | Isi | Dipakai oleh |
|---|---|---|
| `tjk_bayi_v1` | catatan harian, alergi, milestone, imunisasi | aplikasi ini |
| `tjk_profil_anak` | nama, tanggal lahir, warna | **dipakai bersama 5 app** |
| `tjk_profil_keluarga` | nama keluarga | **dipakai bersama** |
| `tjk_bayi_ui` | posisi terakhir | aplikasi ini |

Kelima aplikasi TJK harus **origin sama** agar profil anak terhubung. Bayi yang
dicatat di sini otomatis muncul di Rutinitas Harian dan Catatan Tumbuh Kembang
saat anaknya besar.

**Reset tidak menghapus profil bayi & nama keluarga** — keduanya milik bersama.
