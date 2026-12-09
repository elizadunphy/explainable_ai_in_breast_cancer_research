# 🧬 Explainable AI in Breast Cancer Research

Exploring machine learning and explainable AI (XAI) in breast cancer research using gene expression data.

---

## 📌 Project Overview

This project explores differences between primary breast tumours and brain metastases using machine learning and explainable AI.

---

## 🎯 Research Question

Can machine learning distinguish between primary breast tumours and brain metastases, and can explainable AI help us understand these predictions?

---

## 📊 Dataset

The project uses the publicly available GSE184869 dataset from NCBI Gene Expression Omnibus (GEO).

- 45 patients
- 90 tumour samples (45 matched pairs)
- 16,714 protein-coding genes
- Batch-corrected, log2 TMM-normalised RNA sequencing data

---

## 🗂️ Methodology

- Data preparation and exploratory data analysis
- Principal Component Analysis (PCA)
- K-means clustering
- Feature selection using SelectKBest (100 gene features)
- Logistic regression
- Decision tree classification
- Five-fold patient-grouped cross-validation
- Explainable AI using SHAP

Samples from the same patient were kept together during model validation to reduce data leakage.

Feature selection and standardisation, where applicable, were performed within each training fold.

---

## 📈 Key Findings

PCA and K-means clustering showed partial separation between primary breast tumours and brain metastases.

- PCA explained variance: 17.95%
- K-means silhouette score: 0.3292

### Classification Results

| Metric | Logistic Regression | Decision Tree |
| --- | ---: | ---: |
| Accuracy | 98.89% | 93.33% |
| Precision | 98.00% | 94.14% |
| Recall | 100.00% | 93.33% |
| F1-score | 0.9895 | 0.9328 |
| ROC-AUC | 1.0000 | 0.9333 |

Results represent mean scores across five-fold patient-grouped cross-validation.

Logistic regression performed better across all five evaluation metrics.

### Explainable AI

SHAP was used to examine the gene features influencing logistic regression predictions for 18 testing samples from nine patients.

ENSG00000050555 was identified as the most influential gene feature in this analysis.

SHAP feature importance and beeswarm plots were used to improve model interpretability.

---

## 📓 Project Notebooks

All three notebooks are available in the [notebooks folder](notebooks/).

| Notebook | Description |
| --- | --- |
| 01 – Data Preparation and Exploration | Data preparation, EDA, PCA and K-means clustering |
| 02 – Classification and Evaluation | Logistic regression, decision tree and model evaluation |
| 03 – Explainable AI | SHAP feature importance and beeswarm visualisation |

---

## 🛠️ Tools Used

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- GEOparse
- SHAP

---

## 💡 Skills Applied

- Biomedical data analysis
- Data preparation and visualisation
- Unsupervised machine learning
- Supervised machine learning
- Model evaluation
- Explainable AI
- Responsible AI
- Reproducible research

---

## ⚠️ Limitations

- The dataset contains only 45 patients.
- The original batch correction may have influenced model performance.
- The number of selected gene features was not optimised.
- SHAP analysis was performed using one validation fold.
- Independent validation is required to assess model generalisability.

SHAP explains model predictions but does not establish biological causation.

---

## ✅ Project Status

Completed.

This is an exploratory research project and is not intended for clinical use.

---

## 📚 References

- [NCBI GEO Dataset – GSE184869](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE184869)
- [Cosgrove et al. (2022) – Nature Communications](https://doi.org/10.1038/s41467-022-27987-5)
- [SHAP Documentation](https://shap.readthedocs.io/)
