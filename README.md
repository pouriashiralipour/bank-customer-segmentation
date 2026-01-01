# Bank Customer Segmentation & Classification (KMeans / DBSCAN + ML)

Segment bank customers based on transactional behavior to enable better service personalization, risk-aware offerings, and targeted engagement.

This project includes:

- **Unsupervised learning** (KMeans, DBSCAN) for **customer segmentation**
- **Supervised learning** (SVM, KNN, RandomForest, etc.) for **segment classification**
- A clear preprocessing + feature engineering pipeline designed for real-world tabular banking data

---

## ✨ Key Features

- ✅ Data cleaning (NaNs removed, type fixes, column renaming for easier handling)
- ✅ Feature engineering from raw transactional signals
- ✅ Scaling/normalization for clustering sensitivity
- ✅ Cluster evaluation using **Elbow (Inertia)** + **Silhouette Score**
- ✅ Outlier detection via **DBSCAN**
- ✅ Multiple classifiers with **GridSearchCV** for hyperparameter tuning
- ✅ Reproducible notebooks + labeled output datasets

---

## 🧠 Project Overview

### 1) Data Preparation

- Column names were replaced with English equivalents for easier processing.
- Some numerical dtypes were corrected (e.g., float → int where appropriate).
- Missing/unknown values were removed.
- Several low-impact / high-noise columns were dropped to reduce computational overhead and improve clustering robustness.

### 2) Feature Engineering

Two derived features are used:

- **DBNCD**: difference between _creditor_ and _debtor_ transaction counts
- **DFACD**: difference between _average creditor_ and _average debtor_ transaction amounts

### 3) Scaling / Normalization

Clustering algorithms are scale-sensitive, so scaling was applied:

- Standardization and normalization were both considered.
- The clustering stage is performed using the normalized dataset.

### 4) Clustering (Segmentation)

Algorithms used:

- **KMeans** (final choice: **k = 3**)
- **DBSCAN** for outliers + alternative segmentation

Evaluation:

- **Elbow method** (Inertia)
- **Silhouette score** tested across a range of cluster counts

Interpretation (business-friendly):

- Customers were grouped into **good / medium / bad** segments based on behavioral patterns.

DBSCAN notes:

- DBSCAN detected **11 noisy rows** (outliers) which were removed.
- Cluster ordering differs between KMeans and DBSCAN, but both map to the same semantic segments.

---

## 📦 Repository Structure (Suggested)

```text
.
├── notebooks/
│   ├── clustering_bank.ipynb
│   └── classification_bank.ipynb
├── data/
│   ├── bank.xlsx
│   ├── bank_label_just_kmeans.csv
│   └── bank_DBSCAN_label.csv
├── reports/
│   └── Persian_Report.pdf
└── README.md
```

---

## ⚙️ Installation

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/Mac: source .venv/bin/activate

pip install -U pip
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl
```

---

## ▶️ Usage

### A) Clustering (Segmentation)

Open and run:

- `notebooks/clustering_bank.ipynb`

Outputs:

- `bank_label_just_kmeans.csv` (KMeans labels)
- `bank_DBSCAN_label.csv` (DBSCAN labels with outliers removed)

### B) Classification (Predicting Segment)

Open and run:

- `notebooks/classification_bank.ipynb`

What happens:

- A labeled dataset (e.g., DBSCAN labels) is used to train multiple classifiers.
- Hyperparameters are optimized using **GridSearchCV**.
- Model performance is reported via classification metrics (report + confusion matrix).

---

## 📊 Models Used (Classification)

- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Logistic Regression
- Random Forest
- AdaBoost
- Bagging
- MLP (Neural Network)

---

## 📝 Notes

- If notebook paths are hardcoded (e.g., `D://project/...`), update them to your local paths or use the suggested `data/` directory layout.
- Banking datasets can be sensitive; consider excluding raw data from the public repo and keep only anonymized samples or generated outputs.

---

## 📌 License

Choose one:

- MIT (recommended for open-source)
- Apache-2.0
- Proprietary (if dataset/code should not be reused)

---

## 📬 Contact

Pouria — Backend (Django/DRF) & Flutter Developer
LinkedIn: https://linkedin.com/in/pouriashiralipour
Instagram: https://instagram.com/pouria.shirali
