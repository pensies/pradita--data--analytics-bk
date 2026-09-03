# Primary Data Collection, Analysis, and Model Evaluation
**Master of Information Technology (MIT) - Pradita University**  
*Project Title: Decision Intelligence System for High School Career Stream Recommendation based on Longitudinal Academic Records (Kepmendikdasmen No. 102/M/2025 & Kurikulum Merdeka 4 Electives Rule)*

---

## 📌 1. Project Overview & Objective
This repository contains the primary dataset, exploratory data analysis, machine learning pipelines, and model performance evaluations for predicting high school students' higher education academic pathways (*Rumpun Keilmuan*). The study utilizes a longitudinal 5-semester primary dataset ($N = 250$ students) gathered under Indonesia's *Kurikulum Merdeka* framework, strictly enforcing the **4 elective subjects per student constraint** in Semesters 3, 4, and 5.

### Target Classes (3 Rumpun Keilmuan):
1. **Humaniora & Sosial (Soshum / Bisnis / Pendidikan)**: 120 students (48.0%)
2. **Teknik & Komputasi (Rekayasa / IT / Sains Data)**: 99 students (39.6%)
3. **Ilmu Hayati & Kesehatan (Kedokteran / Farmasi / Hayati)**: 31 students (12.4%)
*Class distribution strictly aligns with national higher education enrollment data published by PDDikti & BPS.*

---

## 📂 2. Repository Structure
```
Data Analytics 3/
│
├── 📊 Dataset3.xlsx                   # Master Excel primary dataset (N = 250, Clean Integers, 4 Electives Rule)
├── 📊 Dataset3_RAW.csv                # Flat CSV export for reproducibility
├── 📑 Dataset3_FEATURE_ENGINEERED.xlsx # 12 Foundation Predictors + 3 Target Branches
├── 🟧 Dataset3_3_RUMPUN_ORANGE.tab     # Native Orange 3.40 format with target class roles
├── 🟧 WORKFLOW_DECISION_INTELLIGENCE_BK.ows # Interactive Orange Data Mining Canvas Workflow
│
├── 📓 notebook_reproducible_analysis.ipynb # End-to-end Python / Scikit-Learn reproducible code
├── 🖼️ charts/                         # 8 Publication-grade 300 DPI visualizations
├── 📄 METRICS_EVALUATION_DATASET3.json # JSON output of 10-Fold Cross-Validation metrics
└── 📄 LAPORAN_AKHIR_DAN_PANDUAN_BACA_ORANGE.pdf # Comprehensive Presentation Guide & Final Report
```

---

## 🔬 3. Machine Learning Benchmark (10-Fold Stratified Cross-Validation)

| Model Architecture | Accuracy (CA) | Precision (Weighted) | Recall (Weighted) | F1-Score (Weighted) | ROC-AUC (Macro) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **SVM (RBF Kernel)** | **81.20%** | **83.70%** | **81.20%** | **79.95%** | **0.8927** |
| **k-Nearest Neighbors (k=5)** | **77.60%** | **77.45%** | **77.60%** | **77.29%** | **0.9000** |
| **Random Forest (100 Trees)** | **76.80%** | **76.58%** | **76.80%** | **76.30%** | **0.8920** |
| **Logistic Regression** | **75.20%** | **74.97%** | **75.20%** | **74.80%** | **0.8727** |
| **Gradient Boosting** | **73.20%** | **73.13%** | **73.20%** | **73.14%** | **0.8817** |

---

## 🚀 4. How to Reproduce

### Running in Orange Data Mining:
1. Open **Orange Data Mining 3.40+**.
2. Click `File -> Open` and select `WORKFLOW_DECISION_INTELLIGENCE_BK.ows`.
3. In `1. File` widget, select `Dataset3_3_RUMPUN_ORANGE.tab`.
4. Inspect `7. Test & Score` (10-Fold CV), `8. Confusion Matrix`, and `9. ROC Analysis`.

### Running in Python / Jupyter:
```bash
pip install pandas numpy scikit-learn matplotlib openpyxl
jupyter notebook notebook_reproducible_analysis.ipynb
```
