# Diabetes-Common-Biomarkers
Integrative transcriptomic analysis identifies common biomarkers in type 1 and type 2 diabetes using WGCNA and machine learning

Type 1 (T1D) and type 2 diabetes (T2D) have distinct causes but overlapping clinical features. This project combines weighted gene co-expression network analysis (WGCNA) and differential expression analysis on PBMC microarray data (GEO: GSE9006, Affymetrix U133A/B) to find genes shared by both subtypes, then checks their classification value with machine learning.

## Highlights
- Three genes upregulated in both T1D and T2D: **MXD1**, **NAMPT** and **KCNJ15**
- WGCNA modules intersected with DEGs (|log2FC| > 0.5, Benjamini-Hochberg adjusted p < 0.05)
- Four probes used as classifier features: `NAMPT_217738_at`, `KCNJ15_210119_at`, `KCNJ15_211806_s_at`, `MXD1_228846_at`
- Classifiers compared: LazyPredict model sweep, logistic regression and SVC with 10-fold cross-validation

## Results
Hold-out split (stratified 80/20, `random_state=42`; test set of 14 T1D/control and 8 T2D/control samples), from the LazyPredict sweep:

| Dataset | Model | Accuracy | Balanced accuracy | F1 |
|---|---|---|---|---|
| T1D vs Control | SVC | 0.857 | 0.889 | 0.860 |
| T1D vs Control | Random Forest | 0.857 | 0.800 | 0.846 |
| T1D vs Control | Logistic Regression | 0.857 | 0.800 | 0.846 |
| T2D vs Control | SVC / Random Forest / Logistic Regression | 0.875 | 0.833 | 0.868 |

Note: LazyPredict's "ROC AUC" column is computed from hard class labels and equals balanced accuracy, so it is not a probability-based AUC. The full model table is in `results/`.

10-fold cross-validated ROC AUC from predicted probabilities (`figures/`):

| Dataset | Logistic Regression | SVC |
|---|---|---|
| T1D vs Control | 0.76 | 0.76 |
| T2D vs Control | 0.88 | 0.89 |

With only 12 T2D and 43 T1D samples, and features chosen on the same cohort, these estimates are optimistic and uncertain; external validation is needed.

## Repository Structure
```
Diabetes-Common-Biomarkers/
├── notebooks/
│   ├── ML_diabet.ipynb            # classification: LazyPredict, hold-out and 10-fold CV ROC
│   └── pvalue_difference.ipynb    # Welch t-tests + BH adjustment for the four probes
├── data/                          # expression matrices (see data/README.md)
├── results/                       # LazyPredict model tables (T1D, T2D)
├── figures/                       # ROC curves
├── requirements.txt
└── LICENSE
```
The WGCNA and limma steps were run in R (WGCNA v1.73, limma v3.62.2) and are not part of this repository.

## Open Data Declaration
All data are publicly available from the Gene Expression Omnibus (https://www.ncbi.nlm.nih.gov/geo/). GSE9006 is the primary T1D/T2D PBMC dataset. The independent validation datasets are listed in the paper.

## Publication
M R Rasyak et al., "Integrative transcriptomic analysis identifies common biomarkers in type 1 and type 2 diabetes using WGCNA and machine learning", IOP Conf. Ser.: Earth Environ. Sci. 1550 012002 (2025), The 6th International Conference on Biosciences (ICoBio) 2025.

https://doi.org/10.1088/1755-1315/1550/1/012002

## Citation
If you use the data or code of this research, kindly cite:

> Rasyak, M.R., Turyadi, Nirwantono, R., Mozar, F.S., Imani, A., Desandros, A., & Pardamean, B. (2025). Integrative transcriptomic analysis identifies common biomarkers in type 1 and type 2 diabetes using WGCNA and machine learning. *IOP Conference Series: Earth and Environmental Science*, 1550, 012002. https://doi.org/10.1088/1755-1315/1550/1/012002

## Reproduction
```bash
git clone https://github.com/rezkirasyak/Diabetes-Common-Biomarkers.git
cd Diabetes-Common-Biomarkers
pip install -r requirements.txt
cd notebooks
jupyter notebook
```
Run `ML_diabet.ipynb` and `pvalue_difference.ipynb` from the `notebooks/` folder; they read from `../data` and write to `../results` and `../figures`. The notebooks were developed with Python 3.8 (conda env `eda2`). LazyPredict timings and SVC probability estimates can vary slightly between runs.

## Acknowledgment
Muhammad Rezki Rasyak led conceptualization, methodology, data curation, resources, the original draft and supervision. Turyadi contributed to conceptualization, methodology and supervision. Rudi Nirwantono supported data curation, resources and supervision. Fitya Syarifa Mozar contributed to methodology, formal analysis and manuscript review. Alyssa Imani and Advendio Desandros supported data curation, resources and manuscript review. Bens Pardamean assisted with manuscript review and supervision.
