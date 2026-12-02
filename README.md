# Kelompok 2 — Pengaruh Resampling dan Filter Anti-Aliasing pada Suara Serangga Orthoptera

## Anggota
- Pramita Nur'aini - 09011182429017
- Rihhadatul Aisy - 09011282429042
- Vina Azahra - 09011282429048
- Fira Rahmadani - 09011282429052
- Leri Pasha Alpadilah - 09011282429055
- Meisya Peni Nurulita - 09011282429056
- Mayyada Shafira - 09011282429065
- M. Nouval - 09011282429070
- Ahmad Yusra Ihsanuddin - 09011382429150
- Bagas Perdana Putra - 09011382429157
- Fitri Cristina Simamarta - 09011282429046
- M. Bariq Al Faiz

## Ringkasan
Penelitian ini mengukur pengaruh penurunan sample rate (48; 22,05; 16 kHz) dan filter
anti-aliasing FIR terhadap suara 5 spesies Orthoptera. Hasil utama:
- H1 diterima: tanpa filter, error spektral naik hingga 11–14 dB pada 22,05 dan 16 kHz.
- H2 tidak didukung untuk rata-rata 5 spesies, tetapi terlihat pada *Phaneroptera nana*.
- H3 diterima kecuali pada 16 kHz dengan FIR.
- Rekomendasi: minimal 48 kHz dengan filter anti-aliasing untuk belalang dan katydid.

## Data
InsectSet459 (Faiß & Stowell, 2025), partisi Validation.
25 rekaman: 5 spesies × 5 file, fs asli 96–384 kHz.
Daftar file yang dipakai: `Hasil_Topik2/daftar_file_terpilih.csv`.

## Cara menjalankan
1. Buka `Kelompok_Serangga_Topik2_revisi.ipynb` di Google Colab.
2. Tambahkan shortcut folder Validation ke Google Drive, lalu sesuaikan `DRIVE_DIR` di Sel 1.
3. Jalankan Sel 1–2, isi `SPESIES` di Sel 3, lalu jalankan sampai Sel 14.
4. Semua hasil tersimpan di folder `Hasil_Topik2` dan diunduh sebagai ZIP.

## Isi repositori
| File / folder | Isi |
|---|---|
| `Kelompok_Serangga_Topik2_revisi.ipynb` | Notebook analisis |
| `Hasil_Topik2/` | Tabel CSV, grafik, parameter eksperimen, versi pustaka |
| `Laporan_Kelompok2_Serangga.docx` | Laporan akhir |
