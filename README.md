# 🧠 NLP dengan Python: Machine Learning, LSTM & Transformers

Repository ini merupakan halaman informasi dan dokumentasi untuk course Udemy:

## **NLP dengan Python: Machine Learning, LSTM & Transformers**

**Pelajari NLP dari tokenisasi dan TF-IDF hingga machine learning, LSTM, Transformers, Hugging Face, dan semantic search melalui studi kasus praktis.**

[🎓 Lihat Course di Udemy](https://www.udemy.com/course/ilmudata-nlp-id/?referralCode=D65A12490513D51D95D7)

> 📌 Repository ini digunakan sebagai landing page dan dokumentasi course.  
> Source code, notebook, dataset, dan materi pendukung tersedia melalui course Udemy dan tidak disediakan di repository ini.

---

## 🎯 Tentang Course

Natural Language Processing atau **NLP** mempelajari bagaimana komputer memproses, merepresentasikan, menganalisis, dan mengklasifikasikan bahasa manusia dalam bentuk teks.

Course ini membahas NLP secara bertahap menggunakan Python, mulai dari fundamental text preprocessing hingga model modern berbasis Transformer.

Materi mencakup:

- tokenization dan text normalization;
- stopwords, stemming, dan lemmatization;
- Bag of Words dan TF-IDF;
- N-grams dan analisis frekuensi kata;
- text classification dengan machine learning;
- LSTM dan Word2Vec;
- Transformers dan Hugging Face;
- fine-tuning model;
- semantic search;
- sentiment analysis;
- document classification;
- clustering teks.

Course juga membahas perbedaan **NLP dan LLM**, sehingga peserta dapat memahami hubungan antara teknik NLP klasik, deep learning, Transformers, dan model bahasa modern.

---

## ℹ️ Informasi Course

- **Bahasa:** Indonesia
- **Durasi video:** sekitar 4 jam 6 menit
- **Level:** Pemula hingga menengah
- **Bahasa Pemrograman:** Python
- **Machine Learning:** Naive Bayes, Logistic Regression, SVM, Random Forest
- **Deep Learning:** LSTM, Embedding, Word2Vec
- **Modern NLP:** Transformers, Hugging Face
- **Pendekatan:** Hands-on dan studi kasus
- **Fokus:** Text Processing, Text Classification, Semantic Search, dan NLP Modern

---

## 👥 Siapa yang Cocok Mengikuti Course Ini?

Course ini cocok untuk:

- Python Developer
- Data Scientist
- Machine Learning Engineer
- AI Engineer
- Backend Developer
- Data Analyst
- Mahasiswa dan dosen
- Peneliti
- Praktisi IT yang ingin mempelajari NLP
- Developer yang ingin memahami dasar sebelum mempelajari LLM dan Generative AI

Course dimulai dari konsep fundamental sehingga dapat diikuti oleh peserta yang belum memiliki pengalaman mendalam di bidang NLP.

---

## 🧠 Yang Akan Dipelajari

Peserta akan mempelajari cara:

- memahami konsep Natural Language Processing;
- membedakan NLP dan Large Language Model;
- melakukan tokenisasi dan normalisasi teks;
- menggunakan stopwords, stemming, dan lemmatization;
- merepresentasikan teks dengan Bag of Words dan TF-IDF;
- menggunakan N-grams;
- menganalisis word frequency;
- membuat WordCloud;
- melakukan visualisasi statistik teks;
- melakukan text vectorization;
- membangun text classification dengan Naive Bayes;
- menggunakan Logistic Regression untuk klasifikasi teks;
- menggunakan Support Vector Machine;
- membandingkan model dengan Random Forest;
- mengevaluasi model menggunakan accuracy, precision, recall, dan F1-score;
- memahami neural network untuk teks;
- membangun text classification dengan LSTM;
- menggunakan Embedding Layer dan Word2Vec;
- menggunakan Transformers dan Hugging Face;
- melakukan text classification dengan pretrained model;
- melakukan fine-tuning model Transformer;
- membangun semantic search dengan vector database;
- menerapkan NLP pada berbagai studi kasus nyata.

---

# 📚 Cakupan Materi

## 🏁 1. Pengenalan NLP dan Setup Python

Bagian awal membangun pemahaman dasar mengenai NLP dan lingkungan kerja yang digunakan.

Materi:

- pengantar course;
- pengenalan NLP dan aplikasinya;
- NLP vs LLM;
- komponen dasar NLP;
- setup environment.

---

## ✂️ 2. Text Preprocessing, Tokenization, Bag of Words & TF-IDF

Bagian ini membahas bagaimana teks mentah diubah menjadi representasi yang dapat diproses oleh model.

Topik:

- tokenization;
- text normalization;
- stopwords;
- stemming;
- lemmatization;
- Bag of Words;
- TF-IDF;
- N-grams;
- word frequency;
- WordCloud;
- visualisasi statistik teks.

---

## 🔤 NLP Processing Flow

```mermaid
flowchart TD
    A["Raw Text"] --> B["Tokenization"]
    B --> C["Normalization"]
    C --> D["Stopwords / Stemming / Lemmatization"]
    D --> E["Text Representation"]
    E --> F["Bag of Words / TF-IDF"]
    F --> G["Machine Learning Model"]
```

Workflow ini menggambarkan proses umum dari teks mentah menjadi fitur yang dapat digunakan oleh model machine learning.

---

## 🤖 3. Text Classification dengan Machine Learning

Course membahas beberapa algoritma machine learning untuk klasifikasi teks.

Materi meliputi:

- text vectorization;
- train-test split;
- Naive Bayes;
- Logistic Regression;
- Support Vector Machine;
- Random Forest;
- evaluasi model.

Metric evaluasi yang dibahas:

- Accuracy
- Precision
- Recall
- F1-Score

---

## 📊 Machine Learning Workflow untuk NLP

```mermaid
flowchart TD
    A["Text Dataset"] --> B["Preprocessing"]
    B --> C["Vectorization"]
    C --> D["Train / Test Split"]
    D --> E["Machine Learning Model"]
    E --> F["Prediction"]
    F --> G["Evaluation"]
```

---

## 🧬 4. NLP dengan Deep Learning, LSTM dan Word2Vec

Setelah memahami NLP klasik dan machine learning, course dilanjutkan ke deep learning untuk teks.

Topik:

- neural network untuk text data;
- LSTM;
- Keras;
- embedding layer;
- Word2Vec;
- evaluasi model deep learning;
- perbandingan pendekatan.

---

## 🔁 LSTM untuk Text Classification

```mermaid
flowchart TD
    A["Tokenized Text"] --> B["Word Index / Sequence"]
    B --> C["Embedding Layer"]
    C --> D["LSTM"]
    D --> E["Dense Layer"]
    E --> F["Text Classification"]
```

---

## 🧠 5. Transformers dan Hugging Face untuk NLP

Bagian ini memperkenalkan pendekatan NLP modern menggunakan pretrained Transformer models.

Materi:

- pengenalan Transformers;
- Hugging Face;
- library Transformers;
- library Datasets;
- pretrained model;
- text classification pipeline;
- fine-tuning Transformer;
- evaluasi model Transformer.

---

## ⚡ Transformer Workflow

```mermaid
flowchart TD
    A["Input Text"] --> B["Tokenizer"]
    B --> C["Token IDs"]
    C --> D["Pretrained Transformer"]
    D --> E["Classification Head"]
    E --> F["Prediction"]
```

---

# 🧪 Studi Kasus NLP

Course dilengkapi dengan berbagai studi kasus agar konsep NLP dapat diterapkan pada kebutuhan nyata.

## 😊 Sentiment Analysis

Analisis sentimen dari ulasan produk e-commerce.

## 📰 News Classification

Klasifikasi otomatis artikel berita.

## 📄 Information Extraction

Ekstraksi informasi dari teks email atau laporan PDF.

## 🔎 Semantic Search

Pencarian dokumen menggunakan representasi semantik dan vector database.

## ⚖️ Multi-Label Document Classification

Klasifikasi dokumen legal atau surat dinas dengan lebih dari satu label.

## 💬 Text Clustering

Pengelompokan komentar pelanggan berdasarkan kemiripan isi.

---

# 🔎 Semantic Search Workflow

```mermaid
flowchart TD
    A["Documents"] --> B["Text Processing"]
    B --> C["Embedding"]
    C --> D["Vector Database"]

    E["User Query"] --> F["Query Embedding"]
    F --> D

    D --> G["Similar Documents"]
    G --> H["Search Result"]
```

---

# 🧭 NLP, Transformers, dan LLM

Course ini juga membahas hubungan antara NLP dan LLM.

Secara sederhana, perkembangan teknologi pemrosesan bahasa dapat dilihat sebagai:

```mermaid
flowchart LR
    A["Classical NLP"] --> B["Machine Learning"]
    B --> C["Deep Learning"]
    C --> D["Transformers"]
    D --> E["Large Language Models"]
```

Tokenization tetap menjadi konsep penting di berbagai tahap tersebut.

Dalam aplikasi LLM modern, token juga berhubungan dengan:

- context window;
- prompt size;
- output size;
- latency;
- API usage;
- billing.

Karena itu, memahami NLP membantu memberikan fondasi yang lebih baik sebelum masuk lebih dalam ke LLM dan Generative AI.

---

# 📁 Tentang Repository Ini

Repository ini **tidak berisi source code, notebook, dataset, atau project lengkap dari course**.

Repository digunakan sebagai:

- landing page GitHub;
- dokumentasi course;
- learning roadmap;
- referensi materi NLP;
- penghubung menuju course Udemy.

Seluruh source code, notebook, dataset, latihan, dan materi pendukung tersedia melalui course Udemy.

---

# 🎓 Course Udemy

Untuk mengakses video pembelajaran, source code, notebook, latihan, dan studi kasus:

## [👉 NLP dengan Python: Machine Learning, LSTM & Transformers](https://www.udemy.com/course/ilmudata-nlp-id/?referralCode=D65A12490513D51D95D7)

**Fokus pembelajaran:**  
*Tokenization, TF-IDF, Machine Learning, LSTM, Word2Vec, Transformers, Hugging Face, Fine-Tuning, dan Semantic Search.*

---

## 🏷️ Topics

`nlp` · `natural-language-processing` · `python` · `machine-learning` · `text-classification` · `tokenization` · `tfidf` · `bag-of-words` · `lstm` · `word2vec` · `transformers` · `huggingface` · `deep-learning` · `semantic-search` · `sentiment-analysis` · `text-mining` · `artificial-intelligence`

---

## 📄 License

Repository ini digunakan untuk dokumentasi dan informasi course.

Video, source code, notebook, dataset, project, dan aset pembelajaran tetap mengikuti ketentuan penggunaan pada platform Udemy.
