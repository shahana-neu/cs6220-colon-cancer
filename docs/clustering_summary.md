# Clustering summary: GSE39582

Full analysis: [`notebooks/01_clustering.ipynb`](../notebooks/01_clustering.ipynb).

## Setup

- **Data:** GSE39582 tumors only (the 19 non-tumoral samples are removed), using the 1500 most variable probes.
- **Fitting:** standardization, PCA and clustering are fit on the **443 discovery** samples only.
- **Validation:** the **123 validation** samples are assigned using the discovery fit (nearest centroid or `predict`).
- **PCA:** 78 PCs, 80.1% of variance.
- **Reference labels:** `cit.molecularsubtype` (C1–C6; Marisa et al., 2013).

## Method comparison (agreement with CIT subtypes)

| Method | Discovery ARI | Discovery NMI | Validation ARI | Validation NMI |
|---|---:|---:|---:|---:|
| k-means k=6 | 0.442 | 0.536 | 0.370 | 0.500 |
| Ward k=6 | 0.428 | 0.539 | 0.408 | 0.552 |
| **Ward k=7** | **0.508** | **0.573** | **0.549** | **0.617** |
| GMM k=6 (default `reg_covar`) | 0.386 | 0.521 | 0.000 | 0.000 |
| GMM k=6 (`reg_covar = 1`) | 0.386 | 0.521 | 0.291 | 0.472 |

## Why k = 6

There are six published subtypes. Silhouette peaks at k = 2 for every method, but all values are ≤ 0.14, and the k = 2 split matches the subtypes poorly (ARI 0.13). Low silhouette is expected here: distances between samples become similar in many dimensions, and the subtypes form a continuum rather than separate groups. At k = 6, five clusters each line up with one subtype; the sixth mixes C1 and C5.

## Stability

Bootstrap (100 resamples, k-means k = 6): ARI against the full-data clustering is **0.63 ± 0.13**. That is moderately stable, and the C1/C5 boundary is the likely weak point.

## GMM caveat

A full-covariance GMM at k = 6 has about 19,000 parameters for 443 samples, so it overfits.

- With default regularization it puts all 123 validation samples into one component, which is why its validation ARI is 0.
- BIC picks the largest k tried for the same reason.
- `reg_covar = 1` fixes the validation assignments without changing the discovery clusters.

## Clinical findings (discovery, k-means k = 6)

Each cluster is labeled by its dominant subtype.

- **MSI and location:** the C2 cluster is 79% MSI (dMMR) and 77% proximal (both χ² p < 1e-13).
- **Stage:** the C4 cluster has the most stage IV (26%; χ² p = 5e-4).
- **Survival:** the C4 cluster does worst. It differs significantly from all other clusters combined:

| Endpoint | Global log-rank p | C4 cluster vs. rest, p | 3-year survival, C4 cluster vs. rest |
|---|---:|---:|---:|
| OS | 0.054 | 0.005 | 63% vs. 81% |
| RFS (all stages) | 0.005 | 0.0003 | 54% vs. 73% |
| RFS (stages 0–III) | 0.047 | 0.010 | 63% vs. 76% |

- **Pairwise tests (BH-corrected):** the significant pairs all involve the C4 cluster. Against the C5 cluster it differs for OS, and against the C1, C2 and C5 clusters it differs for RFS across all stages.
- **Cox model for OS (cluster + stage + age):**
  - Cluster adds information beyond stage (likelihood-ratio p = 0.04), but concordance barely moves (0.696 → 0.698).
  - The C4 cluster (HR 2.0) and the C6 cluster (HR 2.0) carry the effect.
  - The proportional-hazards assumption fails for some cluster terms.
- **RFS caveat:** 25 stage IV patients have RFS time 0, because they were metastatic at diagnosis. That is why stages 0–III are reported separately.

## External validation on GSE17536

Full analysis: [`notebooks/04_external_validation.ipynb`](../notebooks/04_external_validation.ipynb). The 177 GSE17536 patients are assigned to the discovery clusters without refitting; each cohort is z-scored separately because of the batch effect.

- **Assignment:** GSE17536 splits into the six clusters in proportions close to discovery (p = 0.78). Two assignment methods agree for only 80% of patients.
- **C4 cluster (pre-specified test), not replicated:**
  - **OS:** no unadjusted difference. Adjusted HR 1.50 (95% CI 0.73–3.09), vs. 1.62 in discovery.
  - **Recurrence (stages I–III):** adjusted HR 1.11 (0.46–2.67).
- **Inconclusive, not negative:** GSE17536 had only 29% power for OS (18% for recurrence) to detect the discovery effect.
- **Exploratory:** clusters as a whole add to stage and age for OS (p = 0.0008), but through different clusters: the C2 cluster does worst (HR 3.0) and the C3 cluster best (HR 0.31).

## Open questions for the team

1. **k = 6 or Ward k = 7?** k = 6 matches the published subtypes, but Ward k = 7 agrees better on both cohorts. Should we report both?
2. **Which survival endpoint goes in the report?** The options are OS (matches our 3-year death prediction task), RFS on all stages (strongest signal, but stage IV patients enter with RFS time 0), or RFS on stages 0–III (cleaner, smaller n).
3. **Proportional-hazards violations:** should we fit a time-varying or stratified Cox model, or report the hazard ratios as averages over follow-up?
