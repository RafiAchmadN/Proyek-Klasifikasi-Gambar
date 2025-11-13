# 🌸 Flower Classification using MobileNetV2

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![MobileNetV2](https://img.shields.io/badge/Model-MobileNetV2-success?style=for-the-badge)

## 📌 Project Overview
Proyek ini adalah model *Deep Learning* untuk mengklasifikasikan gambar bunga ke dalam 5 kategori yang berbeda. Model ini dibangun menggunakan teknik **Transfer Learning** dengan *base model* **MobileNetV2** yang telah dilatih sebelumnya pada dataset ImageNet.

Proyek ini dikembangkan sebagai submisi akhir untuk kelas Machine Learning (Dicoding), mencakup pipeline data, augmentasi gambar, pelatihan model, hingga konversi ke format deployment (TFLite & TFJS).

## 📂 Dataset
Dataset yang digunakan bersumber dari TensorFlow Datasets: **Flower Photos**.
* **Total Data:** ~3,670 gambar.
* **Pembagian Data (Split-Folders):**
    * **Train:** 80%
    * **Validation:** 10%
    * **Test:** 10%
* **Kelas (5 Kategori):**
    1. Daisy
    2. Dandelion
    3. Roses
    4. Sunflowers
    5. Tulips

## ⚙️ Model Architecture & Training Strategy
Model dibangun menggunakan TensorFlow/Keras dengan arsitektur sebagai berikut:

1.  **Pre-trained Model:** MobileNetV2 (frozen weights from ImageNet).
2.  **Global Average Pooling:** Untuk mereduksi dimensi spasial.
3.  **Dense Layer:** 512 neuron (ReLU activation) + Dropout (0.5) untuk mencegah overfitting.
4.  **Output Layer:** 5 neuron (Softmax activation) untuk klasifikasi multi-kelas.

**Strategi Pelatihan:**
* **Data Augmentation:** Rescaling, Rotation, Horizontal Flip.
* **Optimizer:** Adam.
* **Fine Tuning:** Melatih ulang sebagian layer atas MobileNetV2 dengan *learning rate* sangat kecil (1e-5) untuk meningkatkan akurasi.
* **Callback:** Menghentikan pelatihan otomatis jika akurasi validasi > 85%.

## 📊 Performance Results
Setelah melalui proses pelatihan dan *fine-tuning*, model dievaluasi menggunakan data **Test Set** (data yang tidak pernah dilihat model sebelumnya):

| Metric | Result |
| :--- | :--- |
| **Test Accuracy** | **86.29%** |
| **Test Loss** | 0.3543 |

*(Model berhasil melampaui target akurasi minimum 85%)*

## 📦 Deployment Formats
Model telah diekspor ke dalam berbagai format untuk kebutuhan deployment:
* `saved_model/`: Format standar TensorFlow.
* `model.tflite`: Untuk deployment di perangkat mobile (Android/iOS) atau IoT.
* `tfjs_model/`: Untuk deployment di browser menggunakan TensorFlow.js.

## 🚀 How to Run
1.  **Clone Repository:**
    ```bash
    git clone [https://github.com/RafiAchmadN/Proyek-Klasifikasi-Gambar.git](https://github.com/RafiAchmadN/Proyek-Klasifikasi-Gambar.git)
    cd Proyek-Klasifikasi-Gambar
    ```

2.  **Install Dependencies:**
    ```bash
    pip install -r submission/requirements.txt
    ```

3.  **Run Notebook:**
    Jalankan file `KlasifikasiGambar.ipynb` menggunakan Jupyter Notebook atau Google Colab. Script akan otomatis mengunduh dataset dan memulai proses training.

---
**Author:** Rafi Achmad Nabihan
[LinkedIn](https://www.linkedin.com/in/rafi-achmad-n-3081b6271)
