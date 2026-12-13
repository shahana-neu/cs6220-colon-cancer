# Colon Cancer Subtypes and Survival Prediction from Gene Expression

CS6220 Data Mining Techniques, Prof. Mirek Riedewald

**Team:** Rajarshi Dey, Guevna Prosper, Shahana Yasmeen Shaik, Nikhil Singh Shekhawat

## Project overview

We apply data mining to colon cancer microarray data to:

1. **Clustering:** find groups of tumors with similar expression profiles and compare them with the six published molecular subtypes (Marisa et al., 2013) and with clinical features (MSI status, tumor location, stage, survival).
2. **Prediction:** predict death from any cause within 3 years, training on GSE39582 and testing on the independent cohort GSE17536.
3. **Outlier detection:** identify atypical tumors and the genes that make them unusual.

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Data

The data is not stored in this repository. Both cohorts are public on NCBI GEO:

- [GSE39582](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE39582): 585 tumors, used for clustering, training and outlier detection
- [GSE17536](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE17536): 177 tumors, used only as the independent test set

`notebooks/00_preprocessing.ipynb` downloads the two series matrix files (about 225 MB) into `data/raw/` and writes the four preprocessed files the other notebooks read:

```
data/GSE39582_expression_1500.csv   data/GSE39582_metadata.csv
data/GSE17536_expression_1500.csv   data/GSE17536_metadata.csv
```

It also writes `data/Preprocessed_Datasets.zip` with the same four files. If you already have that zip, unzip it into `data/` and skip notebook 00.

## Running the analysis

Run the notebooks in order, from the `notebooks/` folder:

| Notebook | What it does |
|---|---|
| `00_preprocessing.ipynb` | Downloads the GEO data, removes non-tumor samples, picks the 1,500 most variable probes, cleans the metadata |
| `01_clustering.ipynb` | PCA + k-means/Ward/GMM, comparison with the published subtypes, survival by cluster, tumor-pair analysis |
| `02_prediction.ipynb` | 3-year death prediction with cross-validation on GSE39582 and a single test on GSE17536 |
| `03_outlier_detection.ipynb` | Hotelling T², Q residual, Isolation Forest and LOF, consensus outliers and the genes behind them |

From the command line:

```bash
cd notebooks
for nb in 00_preprocessing 01_clustering 02_prediction 03_outlier_detection; do
  jupyter nbconvert --to notebook --execute --inplace \
    --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=3600 $nb.ipynb
done
```

Notebooks 00 and 01 need an internet connection: 00 downloads from GEO, and 01 looks up gene symbols with `mygene` (cached in `data/probe_symbols.csv` after the first run). The results in the report come from the package versions pinned in `requirements.txt`. Other scikit-learn versions can change the third decimal of some scores.

## Sources and citations

- Marisa L, et al. Gene expression classification of colon cancer into molecular subtypes. *PLoS Medicine*, 2013.
- Smith JJ, et al. Experimentally derived metastasis gene expression profile predicts recurrence and death in patients with colon cancer. *Gastroenterology*, 2010.

Any publicly available code we use will be cited here and in the final report.
