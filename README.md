# Tugas 2 Analisis Runtun Waktu

**Nama:** Safina Zahra
**NIM:** 52250033
**Mata kuliah:** Analisis Runtun Waktu (SDT-3329)
**Program Studi:** Sains Data, Institut Teknologi Sains Bandung
**Dosen pengampu:** Bakti Siregar, S.Si., M.Sc

## Deskripsi
Repositori ini berisi notebook praktikum dan pengerjaan Tugas 2: peramalan
penjualan mobil bulanan Quebec (Januari 1960 sampai Desember 1968, 108 bulan).
Data dibagi menjadi 96 bulan latih dan 12 bulan uji (tahun 1968).

## Isi Repositori
| File | Isi | Bagian Tugas 2 |
|---|---|---|
| `P05_Pemulusan_Eksponensial_52250033.ipynb` | Pemulusan eksponensial (SES, Holt, Holt-Winters) | Langkah 1 |
| `P06_Identifikasi_ARIMA_SARIMA_52250033.ipynb` | Identifikasi model ARIMA/SARIMA | Langkah 2 |
| `P07_Pembangunan_Model_ARIMA_SARIMA_52250033.ipynb` | Pembangunan model SARIMA dan peramalan | Langkah 3 dan 4 |
| `P09_Evaluasi_Model_52250033.ipynb` | Evaluasi model (MAE, RMSE, MAPE, MASE, rolling origin) | Langkah 5 |
| `P10_Diagnostik_Model_52250033.ipynb` | Diagnostik residu dan outlier | Langkah 6 |

Jawaban Tugas 2 ada pada bagian **Latihan 1** di setiap notebook.

## Ringkasan Hasil
- Model terbaik: **Holt-Winters aditif** (MAPE 7,21% pada tahun uji 1968).
- Model SARIMA terpilih: **SARIMA(2,0,0)(0,1,1)12 dengan konstanta** (MAPE 7,60%).
- Pada rolling origin, keunggulan model musiman atas seasonal naive hanya sekitar
  1,6% dan belum signifikan secara statistik.
- Residu Holt-Winters aditif hampir memenuhi syarat (Ljung-Box p = 0,043);
  perbaikan yang dicoba tidak menambah akurasi.

## Data
Data dibaca langsung dari URL GitHub bawaan notebook praktikum
(penjualan mobil Quebec dan penumpang pesawat Airline), jadi tidak ada file data tambahan.

## Cara Menjalankan
1. Buka notebook di Google Colab (File, lalu Upload notebook).
2. Jalankan sel dari atas ke bawah (Runtime, lalu Run all).
