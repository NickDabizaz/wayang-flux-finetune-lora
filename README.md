# 🎭 Wayang Flux LoRA Finetune

![Project Status](https://img.shields.io/badge/Status-Experimental-orange)
![Model](https://img.shields.io/badge/Model-Flux.1-blue)
![Method](https://img.shields.io/badge/Method-LoRA-green)

Repository ini berisi hasil eksperimental dan model **Low Rank Adaptation (LoRA)** yang dilatih di atas base model **Flux** untuk menghasilkan ilustrasi Wayang Indonesia. 

Tujuan utama dari eksperimen ini adalah melakukan uji coba kemampuan model *text-to-image* modern dalam merepresentasikan seni budaya tradisional Indonesia dengan akurasi visual yang tinggi.

## 📂 Tentang Proyek

Proyek ini berfokus pada pelestarian digital budaya wayang melalui *Generative AI*. Model ini dilatih (finetuned) agar memahami gaya artistik, ornamen, dan karakteristik unik dari object wayang seperti wayang kulit.

- **Base Model:** Flux.1
- **Training Method:** LoRA (Low Rank Adaptation)
- **Format Model:** `.safetensors`

## 📚 Dataset

Kualitas model ini sangat bergantung pada dataset yang dikurasi dengan cermat. Sumber data yang digunakan dalam proses pelatihan meliputi:

### 1. Indonesian Wayang (Traditional Puppet Show)
Dataset publik yang diambil dari Kaggle, berisi koleksi digital wayang kulit berwarna.
- **Jumlah Data:** 6.576 gambar.
- **Konten:** 22 karakter dari kisah Mahabharata (seperti Abimanyu, Anoman, Arjuna, Semar, dan Gatotkaca).
- **Sumber:** [Kaggle - Indonesian Wayang by Achmatim](https://www.kaggle.com/datasets/achmatim/indonesian-wayang-traditional-puppet-show)

### 2. Buku "Rupa & Karakter Wayang Purwa"
Referensi visual tambahan yang mendalam diambil dari literatur fisik untuk memperkaya detail model.
- **Penulis:** Heru S. Sudjarwo, Sumari, dan Undung Wiyono.
- **Konten:** Informasi detail mengenai karakter wayang Purwa dari cerita Dewa, Ramayana, dan Mahabharata.
- **Kegunaan:** Buku ini menyediakan ilustrasi wayang dalam bentuk gambar **hitam putih**, yang sangat berguna untuk melatih model agar memahami struktur garis dan bentuk wayang secara lebih konsisten.

---

## 🖼️ Hasil Eksperimen (Gallery)

Berikut adalah beberapa contoh hasil generasi gambar menggunakan model LoRA ini (Uncurated):

> *Catatan: Gambar di bawah ini dihasilkan murni oleh AI menggunakan prompt tertentu.*

| Hasil 1 | Hasil 2 | Hasil 3 |
| :---: | :---: | :---: |
| ![Wayang 1](ResultExample/1.png) | ![Wayang 2](ResultExample/2.png) | ![Wayang 3](ResultExample/3.png) |
| ![Wayang 4](ResultExample/4.png) | ![Wayang 5](ResultExample/5.png) | ![Wayang 6](ResultExample/6.png) |

*(Lihat folder `ResultExample` untuk hasil selengkapnya)*

---

## 🚀 Cara Penggunaan

Anda dapat menggunakan file `.safetensors` yang ada di repository ini menggunakan **ComfyUI**.

---

# Pengaturan yang Disarankan
## ⚙️ Konfigurasi Parameter Optimal & Hasil Eksperimen

Berikut adalah rangkuman hasil uji coba serta penetapan konfigurasi parameter yang dinilai paling optimal untuk melakukan *finetuning* model Flux.1 menggunakan metode LoRA pada objek Wayang. Konfigurasi ini disusun berdasarkan evaluasi kualitatif dan kuantitatif.

### 1. Konfigurasi Dataset
Kualitas dataset terbukti menjadi faktor krusial. Jumlah data yang terlalu sedikit menyebabkan *underfitting*, sedangkan terlalu banyak menyebabkan *overfitting*.

| Parameter | Nilai Optimal | Alasan Pemilihan |
| :--- | :--- | :--- |
| **Jumlah Gambar (Buku)** | 20 - 30 gambar | Menghasilkan bentuk Wayang utuh tanpa membuatnya kaku akibat *overfitting*. |
| **Jumlah Gambar (Kaggle)** | 20 - 30 gambar | Membuat model mampu menggambar Wayang dengan benar dalam berbagai gaya dan konsep. |

> **Analisis:** Proses training model sangat sensitif terhadap jumlah dataset. Rentang 20-30 gambar total adalah titik keseimbangan terbaik untuk kualitas hasil akhir.

---

### 2. Konfigurasi Finetuning (Training)
Parameter pelatihan dibagi menjadi pengontrol stabilitas (Optimizer, LR) dan pengatur kapasitas pembelajaran (Epoch, Dimensi).

| Parameter | Nilai Optimal | Alasan Pemilihan |
| :--- | :--- | :--- |
| **Epoch** | 9 - 12 | Menghasilkan detail ornamen paling jelas sebelum hasil menjadi kaku. |
| **Total Steps** | 2800 - 4000 | Mencapai tingkat detail visual terbaik secara konsisten pada hasil akhir. |
| **Optimizer** | `AdamW8bit` | Memberikan keseimbangan visual terbaik dan menghindari hasil yang kaku. |
| **Learning Schedule** | `linear` | Memastikan model belajar secara stabil dan progresif menuju hasil terbaik. |
| **Network Dimension** | 32 | Memberikan kemampuan belajar yang cukup untuk detail tanpa membuat visual berantakan. |
| **Network Alpha** | 32 | Mengatur kekuatan adaptasi LoRA agar cukup untuk detail tanpa mendominasi gambar. |
| **Learning Rate Unet** | `0.0001` | Mencegah model gagal belajar atau menghasilkan gambar yang tidak jelas. |
| **LR Text Encoder** | `0.00001` | Menyeimbangkan pemahaman prompt dengan fleksibilitas model tanpa gangguan visual. |
| **Multires Noise Discount** | 0.9 | Mempertahankan struktur gambar yang tegas meski dengan risiko detail lebih sederhana. |
| **Multires Noise Iterations**| 40 | Mengoptimalkan rekonstruksi detail tanpa menyebabkan distorsi pada gambar. |
| **Noise Offset** | 0.1 | Mengurangi *overfitting* struktural sambil mempertahankan ketepatan bentuk. |
| **Clip Skip** | None | Memastikan pemahaman prompt paling akurat dengan menggunakan seluruh lapisan CLIP. |

> **Analisis:** Terdapat hierarki pengaruh antar parameter. Optimizer dan Learning Rate menjaga stabilitas, sementara Epoch dan Network Dimension mengatur kedalaman pembelajaran untuk mencapai kualitas visual puncak.

---

### 3. Konfigurasi Inferensi (Generasi Gambar)
Pengaturan ini dilakukan saat menggunakan model (testing) untuk mengatur tampilan akhir tanpa mengubah "otak" model yang sudah dilatih.

| Parameter | Nilai Optimal | Alasan Pemilihan |
| :--- | :--- | :--- |
| **LoRA Strength** | 0.6 - 0.8 | Menyeimbangkan keutuhan bentuk Wayang dengan fleksibilitas gaya baru (agar tidak terlalu kaku). |
| **Guidance Scale** | 4.0 - 5.0 | Menyeimbangkan ketaatan pada instruksi prompt dengan kebebasan kreatif model. |

> **Analisis:** Parameter *Strength* berfungsi menyeimbangkan antara keaslian bentuk wayang dengan modifikasi gaya baru, sedangkan *Guidance* menjaga agar model tetap patuh pada teks prompt tanpa kehilangan variasi visual.

