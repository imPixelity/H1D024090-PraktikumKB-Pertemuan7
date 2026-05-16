## Iris Flower Classification

Klasifikasi bunga Iris menggunakan Neural Network dengan TensorFlow/Keras.

### Deskripsi

Model ini memprediksi spesies bunga Iris (Setosa, Versicolor, Virginica) berdasarkan 4 fitur:

- Sepal length & width
- Petal length & width

### Arsitektur Model

```
Input → Dense(1000, ReLU) → Dense(500, ReLU) → Dense(300, ReLU) → Dense(3, Softmax)
```

### Cara Pakai

**1. Install dependensi**

```bash
pip install tensorflow pandas numpy scikit-learn matplotlib seaborn
```

**2. Pastikan file `iris.data` ada di direktori yang sama**

**3. Jalankan**

```bash
python main.py
```

Setelah training selesai, program akan meminta input manual untuk prediksi:

```
Masukkan sepal length: 5.1
Masukkan sepal width: 3.5
Masukkan petal length: 1.4
Masukkan petal width: 0.2
→ Prediksi kelas: Iris-setosa
```

### Output

- Grafik akurasi & loss selama training
- Confusion matrix hasil evaluasi
- Prediksi untuk data input baru
