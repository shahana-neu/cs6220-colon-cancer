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

**No failed arrays:**
- **0 of the 8** samples flagged in preprocessing for a shifted median expression are outliers.
- Outlier rate does not depend on RNA extraction method (χ² p = 0.97).
- Outliers have more extreme genes than other tumors (median 43 vs. 16 genes with robust |z| > 4), but these are concentrated in coordinated blocks: several probes of the same gene rising together, and the same genes recurring across outliers. Failed arrays would instead show noise spread across all genes.

**But sample composition may explain two of them** (see "Genes"): the strongest outlier, GSM972311, carries a liver signature, and GSM972357 a normal-mucosa signature. The other outliers show tumor programs.

**Clinical differences (discovery, outliers vs. other tumors):**

| Feature | Outliers | Others | p |
|---|---:|---:|---:|
| CIT subtype C1 | 0 of 12 | 95 of 431 | subtype χ² p = 0.51 (approximate) |
| Stage IV | 33% | 12% | Fisher 0.046 (uncorrected) |
| CIMP+ | 36% | 19% | 0.24 |
| MSI (dMMR) | 17% | 15% | 0.70 |
| 3-year overall survival | 57% | 79% | log-rank 0.014 |

- **Survival after adjustment:** Cox model OS ~ outlier + stage + age gives HR 1.7 (95% CI 0.8–3.7, p = 0.18). Much of the survival gap is explained by the extra stage IV patients, and with 12 outliers the test has little power.
- **Without the two possible sample-composition cases** (GSM972311, GSM972357), the remaining 10 outliers differ more, not less: stage IV 40% vs. 12%, 3-year OS 48% vs. 79%, log-rank p = 0.004. The adjusted Cox HR is 1.8 (95% CI 0.8–4.1, p = 0.18). Removing the two from the clustering barely changes agreement with the CIT subtypes (discovery ARI 0.444 → 0.438, validation 0.370 → 0.391).

## Genes

Probe IDs were mapped to gene symbols with `mygene`. Robust z is measured against the discovery median and MAD. Counts below are out of all 13 consensus outliers (12 discovery + 1 validation).

**Shared theme: loss of intestinal identity.** The genes most often extreme across outliers are differentiation markers of normal colon epithelium, and they are *down*:

| Gene | Outliers with z < −4 |
|---|---:|
| KRT20, GUCY2C, CFTR | 7 of 13 each |
| CEACAM6 (both probes), AOC1, NR1I2 | 6 of 13 each |
| PIGR | 5 of 13 |

These are 8 probes for 7 genes. 7 of the 13 outliers have at least 4 of the 8 below z = −4. Among non-outlier discovery tumors, only 6% have even an average z below −2. These tumors have largely lost the colon-cell program. The most often *up* genes are PEG10 (an imprinted growth gene, 7 of 13), DKK1 (a Wnt pathway regulator, 5 of 13) and BCHE (5 of 13).

**Individual programs:**

| Outlier | Strongest genes | Reading |
|---|---|---|
| GSM972311 (C5, stage II) | APOA2, ORM1, BCHE, MTTP, CPS1 (z 19–24) | **Liver genes.** The patient has no distant metastasis, so either the sample includes liver tissue or the tumor has rare hepatoid features. Check before using this sample. |
| GSM972361 (C4), GSM972251 (C5) | MAGEA2, MAGEA3, MAGEA6, MAGEA12 (z 15–26) | **Cancer-testis antigens.** Normally active only in testis; reactivated in some tumors, and studied as immunotherapy targets. |
| GSM972361, GSM972314, GSM972294, GSM972039 | CALB1, both probes (z 11–29) | Calbindin, a calcium-binding protein found mostly in neurons and kidney. Two probes agreeing makes an artifact unlikely. |
| GSM972479 (validation, C4) | CLDN18, SPRR1A/B, SERPINB2 | **Stomach- and squamous-type genes.** Points to unusual, non-intestinal differentiation. |
| GSM972294, GSM972359 | SOX2 | A stem-cell and foregut transcription factor not usually active in colon tumors. |
| GSM972213, GSM972359 | DKK4, TNFRSF19 | Wnt-pathway target genes. |
| GSM972357 (C6) | CLDN8, CA1, AQP8 (z 8–13) | **Normal colon mucosa genes**, usually lost in tumors. The sample likely contains a lot of normal tissue (low tumor purity). |

These readings come from what each gene is known for. They are hypotheses to check, not conclusions.

## Effect on clustering

Notebook 01's pipeline (PCA to 80% variance → k-means, k = 6) was refit without the 12 discovery outliers:

| k-means fit on | ARI, discovery non-outliers | ARI, validation |
|---|---:|---:|
| All 443 discovery | 0.444 | 0.370 |
| Without the 12 outliers | 0.404 | 0.407 |
| Without 12 **random** tumors (50 runs) | | 0.381 ± 0.026 |

12% of the random removals do at least as well on validation, so removing the outliers does not reliably change the clustering.

## Recommendation

**Keep the outliers** in the clustering and prediction analyses: none is a failed array, and together they do not distort the clusters. Report them as a small group of atypical, higher-risk tumors, most of which have lost the normal colon-cell program.

**Flag two samples** in the report: GSM972311 (liver signature) and GSM972357 (normal-mucosa signature) may reflect what tissue was sampled rather than tumor biology. Excluding them changes none of the conclusions (see "Technical or biological?").

## Limitations

- **The outlier set is small** (12), so clinical comparisons have low power, and the stage IV result does not survive correction for the 5 tests run.
- **The definition depends on choices:** 1,500 probes preselected by variance, a 95% threshold, 3 of 4 votes. Borderline outliers change with these choices; the strongest cases do not.
- **GSE17536 was not analyzed**, because it is on a different scale (see the prediction summary). Within-cohort outlier detection there is a possible next step.
- **Gene interpretations rely on known gene functions**, not on a formal pathway enrichment test, and are hypotheses.
- **Tumor purity is not measured** in this dataset, so the normal-mucosa and liver readings cannot be confirmed from the data we have.
