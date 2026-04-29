# Learnify – Chatbot Pendidikan Menggunakan TF-IDF dan Cosine Similarity

## Overview

Learnify merupakan chatbot pendidikan sederhana yang dirancang untuk menjawab pertanyaan seputar pendidikan, Artificial Intelligence (AI), Machine Learning, Data Science, pemrograman, serta metode belajar yang efektif. Sistem ini menggunakan Natural Language Processing (NLP) dengan metode TF-IDF (Term Frequency-Inverse Document Frequency) dan Cosine Similarity untuk mencocokkan pertanyaan pengguna dengan dataset pertanyaan dan jawaban yang telah disediakan.

Chatbot ini dibangun menggunakan Python dan Streamlit untuk menyediakan platform berbasis web yang interaktif sebagai pendukung pembelajaran secara real-time dan akses cepat terhadap informasi edukatif.

---

## Fitur Utama

* Chatbot pendidikan interaktif
* Menjawab pertanyaan seputar pendidikan dan teknologi
* Menggunakan TF-IDF untuk vektorisasi teks
* Menggunakan Cosine Similarity untuk pencocokan pertanyaan
* Respon fallback untuk pertanyaan yang tidak dikenali
* Tampilan web sederhana dan mudah digunakan
* Interaksi chatbot secara real-time

---

## Tech Stack

### Bahasa Pemrograman

* Python

### Framework

* Streamlit

### Libraries

* Pandas
* Scikit-learn
* TF-IDF Vectorizer
* Cosine Similarity

### Deployment Tool

* Pyngrok

### Environment

* Google Colab

---

## Cara Kerja Sistem

### 1. Persiapan Dataset

Chatbot menggunakan dataset pertanyaan dan jawaban yang telah disiapkan sebelumnya.

Contoh topik:

* Artificial Intelligence
* Machine Learning
* Deep Learning
* Data Science
* Pemrograman
* Literasi Digital
* Metode Belajar Efektif

---

### 2. Vektorisasi Teks

Sistem menggunakan TF-IDF Vectorizer untuk mengubah seluruh pertanyaan menjadi bentuk vektor numerik.

Hal ini membantu sistem memahami tingkat kemiripan antar teks secara matematis.

---

### 3. Pencocokan Kemiripan

Ketika pengguna mengajukan pertanyaan:

* Input akan diubah menjadi vektor TF-IDF
* Cosine Similarity dihitung terhadap seluruh pertanyaan pada dataset
* Nilai kemiripan tertinggi akan dipilih

Jika nilai similarity melebihi threshold, chatbot akan memberikan jawaban yang paling sesuai.

Jika tidak, chatbot akan memberikan respon fallback.

---

## Struktur Project

```bash
Learnify/
│
├── app.py
├── README.md
└── requirements.txt
```

---

## Instalasi

### Clone Repository

```bash
git clone https://github.com/yourusername/Learnify-Educational-Chatbot.git
cd Learnify-Educational-Chatbot
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

Contoh isi requirements.txt:

```txt
streamlit
pandas
scikit-learn
pyngrok
```

---

## Menjalankan Project

```bash
streamlit run app.py
```

Aplikasi akan berjalan di:

```bash
http://localhost:8501
```

---

## Contoh Pertanyaan

* Apa itu Artificial Intelligence?
* Apa perbedaan AI dan Machine Learning?
* Bagaimana cara belajar Data Science untuk pemula?
* Apa itu Deep Learning?
* Bagaimana cara belajar efektif?

---

## Manfaat

* Mendukung pembelajaran digital
* Memberikan bantuan edukasi secara cepat
* Mudah digunakan oleh siswa dan pemula
* Sistem interaktif dan ringan
* Dapat dikembangkan dengan dataset yang lebih besar

---

## Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan:

* Menambahkan dataset pertanyaan dan jawaban yang lebih banyak
* Mendukung Bahasa Indonesia dan Bahasa Inggris
* Meningkatkan NLP menggunakan model transformer
* Menambahkan fitur voice input
* Integrasi dengan database
* Deploy ke cloud hosting

---

## Author

Dikembangkan sebagai project chatbot pendidikan untuk mendukung pembelajaran dan akses pengetahuan secara interaktif.
