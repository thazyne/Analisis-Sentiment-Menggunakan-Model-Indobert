# Analisis Sentimen Ulasan TikTok

Pipeline ini memakai model `w11wo/indonesian-roberta-base-sentiment-classifier` untuk membuat label sentimen otomatis, lalu membandingkan performa model klasik `SVM` dan `Random Forest`.

## Isi Data

File utama:

```text
ulasan_com.ss.android.ugc.trill.csv.csv
```

Kolom dataset:

```text
Nama User, Ulasan, Rating, Tanggal, Likes, Versi App
```

## Instalasi

```bash
pip install -r requirements.txt
```

Jika instalasi `torch` gagal di Windows, gunakan perintah resmi dari PyTorch sesuai perangkat kamu:

```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

## Menjalankan Pipeline

Uji cepat dengan sebagian data:

```bash
python sentiment_analysis.py --max-rows 1000
```

Jalankan seluruh data:

```bash
python sentiment_analysis.py
```

Kalau file label sudah dibuat dan hanya ingin melatih ulang model komparasi:

```bash
python sentiment_analysis.py --skip-labeling
```

## Output

Semua hasil masuk ke folder `outputs`:

```text
outputs/labeled_reviews.csv
outputs/model_comparison.csv
outputs/classification_reports.json
outputs/confusion_matrix_svm.csv
outputs/confusion_matrix_random_forest.csv
outputs/svm_model.joblib
outputs/random_forest_model.joblib
```

File `model_comparison.csv` berisi metrik utama untuk membandingkan `SVM` dan `Random Forest`: accuracy, macro F1, dan weighted F1.
