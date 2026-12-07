# Tubes_AI_ModelANN — UAS Inteligensi Buatan 2026

Eksplorasi arsitektur Artificial Neural Network (ANN) dengan Python / TensorFlow Keras pada dua dataset UCI:

| Kasus | Dataset | File | Target |
|---|---|---|---|
| Binary-class | PhiUSIIL Phishing URL (Website) | `PhiUSIIL_Phishing_URL_Dataset.csv` | `label` (1 = legitimate, 0 = phishing) |
| Multi-class | Dry Bean | `Dry_Bean_Dataset.xlsx` | `Class` (7 varietas: Seker, Barbunya, Bombay, Cali, Dermosan, Horoz, Sira) |

Notebook utama: `Tubes_AI_ModelANN.ipynb`

## Cara menjalankan
1. Simpan kedua file dataset (atau file `.zip`-nya) di `MyDrive/Tubes_AI_2026/` (untuk Colab), atau atur variabel lingkungan `TUBES_BASE` jika ingin menjalankan secara lokal.
2. Buka `Tubes_AI_ModelANN.ipynb` dan jalankan semua sel dari atas.
3. Model terbaik per kasus akan tersimpan sebagai `phishing_best.keras` dan `drybean_best.keras`; plot tersimpan di folder `plots/`.

Referensi dataset:
- https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset
- https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
