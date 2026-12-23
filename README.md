# 🧬 Explainable AI in Breast Cancer Research

Exploring machine learning and explainable AI (XAI) in breast cancer research using gene expression data.

---

## 📌 Project Overview

This project explores differences between primary breast tumours and brain metastases using machine learning and explainable AI.

The analysis focuses on data exploration, classification, model interpretability and responsible AI within a biomedical research context.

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
- Two research cohorts: MAYO and PITT-RCSI

### Dataset Access

The original dataset is available from:

[NCBI GEO – GSE184869](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE184869)

Download the following Excel file from the supplementary files section:

`GSE184869_rna_seq_batch_corrected_log2_TMM_normalised_CPM_protein_coding_genes.xlsx`

The original dataset is not redistributed within this repository. Sample metadata is retrieved directly from GEO using GEOparse.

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

Samples from the same patient were kept together during model validation to reduce patient-level data leakage.

Feature selection and standardisation, where applicable, were performed within each training fold.

---

## 📈 Key Findings

PCA and K-means clustering showed partial separation between primary breast tumours and brain metastases.

- Combined explained variance of the first two principal components: 17.95%
- K-means silhouette score: 0.3292

### Principal Component Analysis

![PCA of Gene Expression by Tumour Type](figures/03_pca_by_tumour_type.png)

### Classification Results

| Metric | Logistic Regression | Decision Tree |
| --- | ---: | ---: |
| Accuracy | 98.89% | 93.33% |
| Precision | 98.00% | 94.14% |
| Recall | 100.00% | 93.33% |
| F1-score | 0.9895 | 0.9328 |
| ROC-AUC | 1.0000 | 0.9333 |

Results represent mean scores across five-fold patient-grouped cross-validation.

Logistic regression performed better across all five evaluation metrics. However, the high classification accuracy should be interpreted with caution given the small patient population and the large number of gene features available for analysis.

These results reflect internal validation within this dataset. Independent external validation would be required to assess whether the models perform consistently in other patient populations.

![Classification Model Performance](figures/05_classification_performance.png)

### Explainable AI

SHAP was used to examine the gene features influencing logistic regression predictions for 18 held-out samples from nine patients.

ENSG00000050555 was identified as the most influential gene feature in this analysis.

SHAP feature importance and beeswarm plots were used to improve model interpretability.

![SHAP Gene Feature Importance](figures/06_shap_feature_importance.png)

---

## 📓 Project Notebooks

All three notebooks are available in the [notebooks folder](notebooks/).

| Notebook | Description |
| --- | --- |
| 01 – Data Preparation and Exploration | Data preparation, EDA, PCA and K-means clustering |
| 02 – Classification and Evaluation | Logistic regression, decision tree and model evaluation |
| 03 – Explainable AI | SHAP feature importance and beeswarm visualisation |

---

## 📄 Research Reports

Two supporting reports document the research methodology, findings and governance considerations.

- [Technical Research Report](reports/Breast_Cancer_XAI_Research_Report.pdf) – Research methodology, analytical findings, model evaluation, explainability and limitations.

- [AI & Research Governance](reports/AI_and_Research_Governance.pdf) – Data governance, patient-level data leakage, reliability, ethical considerations, transparency and reproducibility.

---

## 📉 Visualisations

All seven research visualisations are available in the [figures folder](figures/).

- Gene expression distribution
- Expression distribution by tumour type
- PCA by tumour type
- K-means clustering
- Classification model performance
- SHAP feature importance
- SHAP beeswarm plot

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

## 🔄 Reproducing the Analysis

The notebooks were developed using Google Colab.

1. Download or clone this repository.
2. Open the notebooks in Google Colab.
3. Download the original Excel dataset from NCBI GEO.
4. Upload the dataset to the Colab runtime.
5. Install the required Python packages where necessary.
6. Run each notebook from top to bottom.

The required Python packages are listed in [requirements.txt](requirements.txt).

For a local Python environment, install the dependencies using:

```bash
pip install -r requirements.txt
```

The dataset file paths may need to be adjusted for a local environment.

Random seeds are used where applicable to support reproducibility. Exact package versions have not been pinned, so results may vary slightly between software environments.

---

## 🛡️ AI & Research Governance

Responsible AI and research integrity were considered throughout the project.

- Data quality and sample metadata validation
- Verification of all 45 matched patient pairs
- Patient-grouped cross-validation
- Training-only feature selection and standardisation
- Separation of patient identifiers from predictive features
- Transparent reporting of results and limitations
- Responsible interpretation of SHAP explanations
- Acknowledgement of AI assistance during project development

Further details are provided in the AI & Research Governance report.

---

## 💡 Skills Applied

- Biomedical data analysis
- Data preparation and visualisation
- Unsupervised machine learning
- Supervised machine learning
- Model evaluation
- Explainable AI
- Data governance
- Responsible AI
- Reproducible research

---

## ⚠️ Limitations

- The dataset contains only 45 patients.
- All patients in the dataset had brain metastases.
- The original gene filtering and batch correction may have influenced model performance.
- The number of selected gene features was not optimised.
- SHAP analysis was performed using one validation fold.
- No independent external validation or subgroup fairness assessment was performed.
- Independent validation is required to assess model generalisability.

SHAP explains model predictions but does not establish biological causation.

The models distinguish between existing tumour tissue types. They do not predict whether a patient will develop brain metastases.

---

## ✅ Project Status

Completed December 2026.

This is an independent exploratory research and portfolio project and is not intended for clinical use.

---

## 📚 References

- [NCBI GEO Dataset – GSE184869](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE184869)
- [Cosgrove et al. (2022) – Nature Communications](https://doi.org/10.1038/s41467-022-27987-5)
- [Lundberg and Lee (2017) – A Unified Approach to Interpreting Model Predictions](https://proceedings.neurips.cc/paper_files/paper/2017/hash/8a20a8621978632d76c43dfd28b67767-Abstract.html)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [SHAP Documentation](https://shap.readthedocs.io/)
