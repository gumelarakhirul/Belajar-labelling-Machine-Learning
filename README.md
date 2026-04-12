# 📊 Belajar Labelling Machine Learning

Repository ini berisi tugas praktikum Machine Learning mengenai **labelling data menggunakan Python**, termasuk pembuatan *labelling guideline*, proses pelabelan dataset, serta analisis data pelanggan dan review.

---

## 📌 Deskripsi
Project ini dibuat untuk memahami konsep dasar **data labelling** dalam Machine Learning, yang meliputi:
- Pembuatan aturan (guideline) pelabelan
- Implementasi pelabelan menggunakan Python
- Analisis dataset kepuasan pelanggan
- Prediksi churn pelanggan
- Klasifikasi review e-commerce

---

## 🎯 Tujuan
- Memahami konsep dan pentingnya data labelling
- Mampu membuat *labelling guideline*
- Mengimplementasikan pelabelan data dengan Python
- Menganalisis data untuk kebutuhan Machine Learning

---

## 🧠 Studi Kasus

### 1. Kepuasan Pelanggan Restoran
Dataset berisi review pelanggan yang dikategorikan menjadi:
- ✅ Puas
- ❌ Tidak Puas
- ⚪ Netral

---

### 2. Prediksi Churn Pelanggan
Menentukan apakah pelanggan akan berhenti menggunakan layanan berdasarkan:
- Lama berlangganan
- Jumlah transaksi
- Frekuensi login
- Jumlah komplain
- Hari tidak aktif
- Rating kepuasan

Label:
- 🔴 Churn
- 🟢 Tidak Churn

---

### 3. Review E-Commerce
Klasifikasi review produk menjadi:
- 👍 Positif
- 👎 Negatif
- 😐 Netral

---

## 🏷️ Labelling Guideline

### 📌 Contoh Aturan:
- **Positif** → Review menunjukkan kepuasan
- **Negatif** → Review mengandung keluhan
- **Netral** → Informasi / pertanyaan

### ⚠️ Aturan Tambahan:
- Jika ada positif + negatif → prioritaskan **Negatif**
- Jika ambigu → beri label **Ambigu** untuk pengecekan manual

---

## 🛠️ Teknologi yang Digunakan
- Python 🐍
- Jupyter Notebook (.ipynb)
- GitHub

---

## 📈 Hasil
- Dataset berhasil dilabeli sesuai guideline
- Model sederhana dapat digunakan untuk analisis awal
- Dataset lebih siap digunakan untuk Machine Learning

---

## 📌 Catatan
Project ini dibuat untuk keperluan pembelajaran dan praktikum Machine Learning.
