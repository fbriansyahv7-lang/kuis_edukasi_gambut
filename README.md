# Gambut Sabangau: belajar dari data sensor

UAS Sistem Informasi Kehutanan, Politeknik Pertanian Negeri Samarinda.
**Konsep (digit NIM 8): Kuis dan Edukasi Gambut**, untuk penyuluhan masyarakat desa. Materi dan jawaban kuis dihitung dari data Sabangau.

- URL aplikasi (Vercel): (https://kuisedukasigambut.vercel.app/)
- Repositori: (https://github.com/fbriansyahv7-lang/kuis_edukasi_gambut.git)

## Cara menjalankan
Aplikasi statis, tanpa build. Buka `index.html` di peramban, atau jalankan `npx serve .`.

Deploy ke Vercel: unggah folder ini ke repositori GitHub publik, lalu di Vercel pilih *Add New Project*, impor repositori, framework **Other**, tanpa build command, lalu Deploy. Pastikan Deployment Protection tidak memaksa login Vercel.

## Tangkapan layar

![Belajar](screnshot/Belajar.png)
![data](screnshot/data.png)
![kuis](screnshot/kuis.png)
![proyeksi](screnshot/proyeksi.png)
![metodologi](screnshot/metodologi.png)

## Ringkasan satu halaman
- **Imputasi terbaik:** interpolasi linier. Muka air tanah RMSE 0,0311 m, MAPE 1,76%. Rata-rata 4 tetangga: 0,0371 m / 2,67%. Nilai terakhir: 0,0437 m / 3,49% (10% data disembunyikan, 50 pengulangan, seed 2026).
- **Proyeksi:** regresi linier dari 14 hari terakhir, h = 4.
- **Aturan risiko:** WT ≥ −0,4 m Rendah; −0,7 ≤ WT < −0,4 Sedang; −0,9 ≤ WT < −0,7 Tinggi; WT < −0,9 Ekstrem. Bila kelembapan tanah < 50% dan kelas dasar Sedang/Tinggi, naik satu kelas. Tiap kelas punya rekomendasi tindakan.
- **Keterbatasan:** satu lokasi dan periode, regresi linier tidak menangkap hujan mendadak, aturan belum divalidasi dengan data titik api. Bukan alat peringatan resmi.

## Sumber dan pustaka
- Tanpa pustaka JavaScript; font Bricolage Grotesque dan Literata dari Google Fonts.
- Mahdiyasa et al. (2025), Ecological Informatics, doi:10.1016/j.ecoinf.2025.103532; Taufik et al. (2022), Agricultural and Forest Meteorology; paket R peatfr (dipelajari sebagai rujukan, kode tidak disalin).
- PP No. 57 Tahun 2016. Syam'ani (2025), *Pemrosesan Citra Penginderaan Jauh Berbasis Python dan Google Earth Engine, Vol. 1* (ULM Press).
- Data: `data/sabangau_sample.csv`, dibagikan dosen (sudah memuat kekosongan alami). Aplikasi memakai salinan data yang tertanam di `index.html`.
