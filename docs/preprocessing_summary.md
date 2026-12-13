# Preprocessing Summary: GSE39582 & GSE17536

Full analysis: [`notebooks/00_preprocessing.ipynb`](../notebooks/00_preprocessing.ipynb).

## Setup

- **GSE39582:** Primary dataset used for clustering, outlier detection, and survival prediction model training.
- **GSE17536:** Independent testing dataset used to evaluate survival prediction models.
- **Data source:** NCBI Gene Expression Omnibus (GEO).
- **Platform:** Both datasets use the Affymetrix HG-U133 Plus 2.0 platform (GPL570), which is why the same probes are shared. This allows us to keep a consistent set of expression features for both datasets.
- Both datasets contain bulk microarray gene expression data and their associated clinical metadata.

## Data Extraction and Cleaning

- Extracted the gene expression matrices and clinical metadata from the GEO series matrix files.
- Organized clinical characteristics into individual metadata columns.
- Used GEO sample accession IDs to align the gene expression matrices with the corresponding clinical metadata. This ensures that the clinical metadata is associated with the correct patient's gene expression data.
- Removed 19 non-tumoral samples from GSE39582. Including non-tumoral samples could cause clustering algorithms to identify differences between normal and cancerous tissue rather than differences between cancer subtypes.
- Removed technical control probes beginning with `AFFX` because these probes monitor microarray performance rather than represent biological expression features.

## Quality Control

- Expression values are on a log2 scale.
- Examined the distribution of expression values across samples using boxplots. The boxplots showed consistent distributions across samples within each dataset, so no further normalization was applied during preprocessing.
- Compared median expression values to identify samples with unusually shifted expression distributions, which could indicate unusual biological characteristics or technical issues.
- Flagged samples whose median expression deviated from the overall median by more than five median absolute deviations (MAD). MAD is less sensitive to extreme values than standard deviation.
- Investigated whether flagged samples were associated with technical or biological characteristics.
- Retained flagged tumor samples in case they were needed for further investigation. There were 8 flagged samples in GSE39582 and 1 flagged sample in GSE17536.

## Feature Selection

Both datasets initially contained approximately 54,000 microarray probes. Variance-based feature selection was performed due to the high dimensionality of the expression data.

- Examined constant probes that exhibited no variation across patients; none were found (minimum variance of 0.008), so no probes were removed at this step.
- Calculated probe variance using only the 443 discovery samples from GSE39582.
- Selected the top 1,500 probes with the highest variance. Highly variable probes can help distinguish molecular subtypes because they capture differences in gene expression across patients. A total of 1,500 probes was chosen because it is comparable to the original GSE39582 study, which used 1,459 highly variable probes.
- Applied the same selected probes to the GSE39582 validation samples and the independent GSE17536 dataset.

Feature selection was performed using only the discovery samples to prevent information from the validation and independent testing datasets from influencing probe selection.

## Final Datasets

| Dataset | Samples | Selected probes | Purpose |
| --- | ---: | ---: | --- |
| GSE39582 — Discovery | 443 | 1,500 | Clustering and outlier model fitting |
| GSE39582 — Validation | 123 | 1,500 | Clustering and outlier validation |
| GSE39582 — Combined | 566 | 1,500 | Survival prediction training cohort |
| GSE17536 | 177 | 1,500 | Independent survival prediction testing cohort |

Expression matrices were transposed so that rows represent samples and columns represent expression features.

## Output Files

The preprocessing notebook generates four CSV files in the `data/` directory:

- `GSE39582_expression_1500.csv`
- `GSE39582_metadata.csv`
- `GSE17536_expression_1500.csv`
- `GSE17536_metadata.csv`

These files are the inputs for the clustering, prediction, and outlier detection notebooks.

## Limitations

- Differences in expression distributions between the two datasets may introduce technical variability and affect model generalizability.
- Variance-based feature selection may exclude probes with low overall variance but important biological information.
- Multiple microarray probes may correspond to the same gene.
- Bulk gene expression profiling does not account for cell-type-specific expression patterns within tumor tissue samples.
- Scaling and standardization were not performed during preprocessing. Although standardization was applied during downstream analyses, differences in expression baselines between the two datasets remain a potential limitation.
