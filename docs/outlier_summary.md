# Outlier detection summary: GSE39582

Full analysis: [`notebooks/03_outlier_detection.ipynb`](../notebooks/03_outlier_detection.ipynb).

## Setup

- **Data:** GSE39582 tumors, 1,500 most variable probes (same input as clustering).
- **Fitting:** all models are fit on the **443 discovery** samples; the **123 validation** samples are only scored.
- **Four scores**, each looking for a different kind of "unusual":

| Score | What it flags |
|---|---|
| Hotelling T² (top 20 PCs) | Extreme along the main expression patterns |
| Q residual (top 20 PCs) | A pattern the main PCs don't contain |
| Isolation Forest (all 1,500 genes) | Easy to separate from the rest with random splits |
| Local Outlier Factor (all genes, 20 neighbors) | Sits in a sparser region than its neighbors |

- **Threshold:** each method flags the top 5% of discovery scores. A **consensus outlier** is flagged by at least 3 of the 4.
- **Out-of-fold scoring:** discovery samples are scored by models fit on the other 4 of 5 folds, so no sample is scored by a model that saw it.

## Why out-of-fold scoring matters

Scoring discovery samples with a model fit on them makes them look artificially typical. With notebook 01's 78-PC PCA, **55% of validation samples** exceeded the in-sample 95th percentile of reconstruction error (expected: 5%). With out-of-fold scores, the four methods flag 0.8–4.9% of validation samples.

## Results

| | Discovery | Validation |
|---|---:|---:|
| Consensus outliers (≥ 3 of 4 methods) | **12 of 443 (2.7%)** | 1 of 123 (GSM972479) |
| Expected if methods flagged independently at random | 0.2 | |

- **Agreement:** Spearman correlations between the scores range from 0.48 to 0.83. The two PCA scores, T² and Q, are the least similar pair (0.48), as intended: one measures "extreme along known patterns", the other "a pattern the PCs miss". Outliers fall in different parts of the T² vs. Q plot, which is why several methods are combined.
- **Stability:** at the 95% threshold, 11 of the 12 outliers are also found with 10 PCs and with 78 PCs. Changing the threshold mainly changes how many are flagged (21 at 90%, 8 at 97.5%; the 97.5% list is a subset of the main list).

## Technical or biological?

**Not technical, as far as we can tell:**
- **0 of the 8** samples flagged in preprocessing for a shifted median expression are outliers.
- Outlier rate does not depend on RNA extraction method (χ² p = 0.97).
- Outliers have more extreme genes than other tumors (median 43 vs. 16 genes with robust |z| > 4), but these are concentrated in coordinated blocks: several probes rising together, and the same genes recurring across outliers. Failed arrays would instead show noise spread across all genes.

**Clinical differences (discovery, outliers vs. other tumors):**

| Feature | Outliers | Others | p |
|---|---:|---:|---:|
| CIT subtype C1 | 0 of 12 | 95 of 431 | subtype χ² p = 0.51 (approximate) |
| Stage IV | 33% | 12% | Fisher 0.046 (uncorrected) |
| CIMP+ | 36% | 19% | 0.24 |
| MSI (dMMR) | 17% | 15% | 0.70 |
| 3-year overall survival | 57% | 79% | log-rank 0.014 |

- **Survival after adjustment:** Cox model OS ~ outlier + stage + age gives HR 1.7 (95% CI 0.8–3.7, p = 0.18). Much of the survival gap is explained by the extra stage IV patients, and with 12 outliers the test has little power.

## Genes

- **Recurrent:** some probes are extreme in 6–7 of the 12 outliers. 213953_at, 205043_at and 206312_at are strongly down; 212094_at and 237974_at are strongly up.
- **Shared spikes:** GSM972361, GSM972314 and GSM972294 all have 205625_s_at and 205626_s_at at robust z 17–29. GSM972361 and GSM972251 share 214612_x_at, 209942_x_at and 214603_at at z 15–25.
- **Gene names:** the notebook maps probe IDs to gene symbols with `mygene` (as notebook 02 does) when it can reach the service. The committed run could not, so probe IDs are shown. Re-run it with internet access to get symbols.

## Effect on clustering

Notebook 01's pipeline (PCA to 80% variance → k-means, k = 6) was refit without the 12 discovery outliers:

| k-means fit on | ARI, discovery non-outliers | ARI, validation |
|---|---:|---:|
| All 443 discovery | 0.444 | 0.370 |
| Without the 12 outliers | 0.404 | 0.407 |
| Without 12 **random** tumors (50 runs) | | 0.381 ± 0.026 |

12% of the random removals do at least as well on validation, so removing the outliers does not reliably change the clustering.

## Recommendation

**Keep the outliers** in the clustering and prediction analyses. They are not failed samples and they do not distort the clusters. Report them as a small group of atypical, higher-risk tumors. The strongest cases are GSM972311, GSM972361 and GSM972479.

## Limitations

- **The outlier set is small** (12), so clinical comparisons have low power, and the stage IV result does not survive correction for the 5 tests run.
- **The definition depends on choices:** 1,500 probes preselected by variance, a 95% threshold, 3 of 4 votes. Borderline outliers change with these choices; the strongest cases do not.
- **GSE17536 was not analyzed**, because it is on a different scale (see the prediction summary). Within-cohort outlier detection there is a possible next step.
- **No gene symbols** in the committed outputs; see "Genes".
