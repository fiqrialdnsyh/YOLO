# 📊 Laporan Benchmark: Plain-34 vs. ResNet-34

Anggota : 
1. Fiqri Aldiansayah - 122140152
2. Aldi Sanjaya - 122140150
3. Lois Novel E Guring - 122140098
   
Laporan ini menyajikan perbandingan performa antara arsitektur jaringan **Plain-34** (tanpa *residual connection*) dan **ResNet-34** pada dataset **5 Makanan Indonesia**.  
Tujuan eksperimen ini adalah untuk menganalisis dampak dari *residual connection* terhadap masalah degradasi pada jaringan dalam (*deep network*).

## 📈 Perbandingan Performa dan Arsitektur (Epoch Terakhir)

| Model     | Train Acc | Val Acc | Train Loss | Val Loss   | Jumlah Layer | Jumlah Parameter |
|-----------|----------:|--------:|-----------:|-----------:|-------------:|-----------------:|
| Plain-34  | 0.2656    | 0.2188  | 1.6082     | 1.7970     | 34           | 21,282,117       |
| ResNet-34 | 0.3594    | 0.2723  | 1.3450     | 1036.3773  | 36           | 21,285,125       |

---

![Grafik Perbandingan](grafik.png)

---
## 🔎 Analisis Performa

- **Plain-34**  
  Model dasar Plain-34 menunjukkan performa yang sangat terbatas, dengan akurasi validasi akhir hanya **21.88%** setelah 2 *epoch*.  
  Hasil ini setara dengan tingkat tebakan acak (20% untuk 5 kelas) dan merupakan contoh klasik dari **masalah degradasi** (*degradation problem*).  
  Meskipun memiliki banyak lapisan, jaringan gagal belajar secara efektif, yang terlihat dari nilai *loss* yang tinggi.

- **ResNet-34**  
  Implementasi *residual connection* pada ResNet-34 diharapkan dapat mengatasi degradasi, namun hasil menunjukkan masalah berbeda.  
  Walaupun akurasi validasi sedikit lebih baik (**27.23%**), model mengalami ketidakstabilan *training* yang ekstrem, terbukti dari *validation loss* yang meledak hingga **1036.38** (*exploding gradients*).

---

## ⚙️ Konfigurasi Hyperparameter

Eksperimen untuk kedua model dijalankan dengan konfigurasi yang identik untuk memastikan perbandingan yang adil (kecuali *learning rate* untuk ResNet yang diturunkan untuk stabilitas).

- **Optimizer**: Adam  
- **Learning Rate**:  
  - Plain-34: `0.001`  
  - ResNet-34: `0.001`  
- **Jumlah Epoch**: 2  
- **Batch Size**: 32  
- **Loss Function**: Cross-Entropy Loss  
- **Jumlah Sampel Data**: 300  

---

## 📝 Kesimpulan

Pada konfigurasi ini, *residual connection* **gagal memberikan dampak positif** yang diharapkan, bahkan memicu masalah instabilitas *training*.  
Penyebab paling mungkin adalah **hyperparameter yang tidak sesuai**, terutama *learning rate* (`0.001`) yang terlalu agresif untuk ResNet.  

Eksperimen ini menegaskan bahwa arsitektur *deep network* sangat sensitif terhadap pemilihan hyperparameter, sehingga **tuning lebih hati-hati** diperlukan untuk melatih ResNet-34 secara stabil.
