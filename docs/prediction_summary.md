# Prediction Summary: 3-year overall survival

## Task

Predict **death from any cause within 3 years (36 months)** of diagnosis. Train on **GSE39582**, test once on the independent cohort **GSE17536**.

## Setup

- **Label:** 1 = observed death at or before 36 months; 0 = follow-up of at least 36 months without death in that period (deaths after 36 months count as 0). Patients censored before 36 months are excluded because their 3-year outcome is unknown.

| Cohort | Role | Died ≤ 36 mo | Survived ≥ 36 mo | Excluded (censored or missing) |
|---|---|---:|---:|---:|
| GSE39582 | Training | 115 (24%) | 367 | 84 |
| GSE17536 | Test | 51 (33%) | 103 | 23 |

- **Clinical features:** stage (1–4; the 4 stage-0 patients merged into stage 1), age, sex. These are the only clinical variables recorded in both cohorts. One missing age was filled with the training-cohort median.
- **Gene features:** the 1,500 most variable probes from preprocessing.
- **Scaling:** genes are z-scored **within each cohort**, because the two series are on different scales (a technical batch effect from separate processing). Clinical features are scaled inside each cross-validation fold.
- **Feature sets:** clinical only, genes only, clinical + genes.
- **Algorithms:** logistic regression (L1/lasso when genes are included, with the penalty tuned by inner CV), random forest (500 trees, `min_samples_leaf = 5`), RBF SVM (`C` tuned over 0.1, 1, 10). All use `class_weight = "balanced"`.
- **Validation:** 5-fold stratified CV on GSE39582 (nested for tuned models). Each model's decision cutoff is chosen on GSE39582 out-of-fold predictions (Youden's J), then applied unchanged to GSE17536.
- **Model choice is by CV AUC.** GSE17536 is used only for the final, one-time evaluation.

## Results

| Model | Features | CV AUC (± sd) | Test AUC | Accuracy | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|---:|
| Logistic regression | Clinical | 0.702 ± 0.059 | **0.784** | 0.760 | 0.646 | 0.608 | 0.626 |
| LASSO logistic | Genes | 0.604 ± 0.062 | 0.659 | 0.675 | 0.508 | 0.647 | 0.569 |
| LASSO logistic | Clinical + genes | 0.677 ± 0.060 | **0.789** | 0.695 | 0.529 | 0.725 | 0.612 |
| Random forest | Clinical | **0.710 ± 0.060** | 0.775 | 0.760 | 0.635 | 0.647 | 0.641 |
| Random forest | Genes | 0.652 ± 0.022 | 0.616 | 0.630 | 0.452 | 0.549 | 0.496 |
| Random forest | Clinical + genes | 0.674 ± 0.027 | 0.664 | 0.662 | 0.490 | 0.490 | 0.490 |
| SVM (RBF) | Clinical | 0.702 ± 0.043 | 0.763 | 0.773 | 0.660 | 0.647 | 0.653 |
| SVM (RBF) | Genes | 0.647 ± 0.053 | 0.566 | 0.604 | 0.375 | 0.294 | 0.330 |
| SVM (RBF) | Clinical + genes | 0.655 ± 0.055 | 0.587 | 0.578 | 0.387 | 0.471 | 0.425 |

Accuracy, precision, recall and F1 are on GSE17536 at the cutoff chosen on GSE39582.

**Do genes add to clinical features?** For logistic regression, bootstrap over the 154 test patients (2,000 resamples):

| | Test AUC | 95% CI |
|---|---:|---|
| Clinical only | 0.784 | 0.695–0.859 |
| Clinical + genes (LASSO) | 0.789 | 0.707–0.859 |
| Gain from genes | +0.006 | −0.062 to +0.076 |

**Over- and underfitting.** Training AUC (model fit on all of GSE39582 and scored on the same patients) against CV and test AUC:

| Model | Features | Training AUC | CV AUC | Test AUC | Training − CV |
|---|---|---:|---:|---:|---:|
| Logistic regression | Clinical | 0.710 | 0.702 | 0.784 | 0.009 |
| LASSO logistic | Genes | 0.826 | 0.604 | 0.659 | 0.222 |
| LASSO logistic | Clinical + genes | 0.835 | 0.677 | 0.789 | 0.158 |
| Random forest | Clinical | 0.854 | 0.710 | 0.775 | 0.144 |
| Random forest | Genes | 1.000 | 0.652 | 0.616 | 0.348 |
| Random forest | Clinical + genes | 1.000 | 0.674 | 0.664 | 0.326 |
| SVM (RBF) | Clinical | 0.746 | 0.702 | 0.763 | 0.043 |
| SVM (RBF) | Genes | 1.000 | 0.647 | 0.566 | 0.353 |
| SVM (RBF) | Clinical + genes | 0.999 | 0.655 | 0.587 | 0.344 |

**Final model: confusion matrix.** Logistic regression on clinical features, GSE17536, cutoff from GSE39582 (0.617):

| | Predicted died | Predicted survived |
|---|---:|---:|
| **Died ≤ 36 mo** | 31 (TP) | 20 (FN) |
| **Survived ≥ 36 mo** | 17 (FP) | 86 (TN) |

Recall 0.608, specificity 0.835, precision 0.646, accuracy 0.760.

**Where the final model struggles.** Final model on GSE17536 by subgroup:

| Group | Patients | Died | Death rate | AUC | Recall | Specificity | Predicted to die |
|---|---:|---:|---:|---:|---:|---:|---:|
| Stage 1 | 21 | 2 | 0.095 | 0.395 | 0.000 | 1.000 | 0.000 |
| Stage 2 | 45 | 8 | 0.178 | 0.529 | 0.000 | 1.000 | 0.000 |
| Stage 3 | 52 | 13 | 0.250 | 0.563 | 0.308 | 0.769 | 0.250 |
| Stage 4 | 36 | 28 | 0.778 | 0.612 | 0.964 | 0.000 | 0.972 |
| Female | 72 | 22 | 0.306 | 0.740 | 0.500 | 0.900 | 0.222 |
| Male | 82 | 29 | 0.354 | 0.818 | 0.690 | 0.774 | 0.390 |
| Age < 65 | 69 | 24 | 0.348 | 0.757 | 0.500 | 0.911 | 0.232 |
| Age ≥ 65 | 85 | 27 | 0.318 | 0.816 | 0.704 | 0.776 | 0.376 |

Within-stage AUCs rest on few deaths (2 in stage 1, 8 in stage 2), so they are very noisy.

**Lasso tuning (clinical + genes).** Mean 5-fold CV AUC across the 15 penalty values:

| C | 0.001–0.012 | 0.019 | 0.032 | **0.052** | 0.085 | 0.139 | 0.228 | 0.373 | 0.611 | 1.000 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| CV AUC | 0.500 | 0.664 | 0.694 | **0.700** | 0.691 | 0.670 | 0.649 | 0.635 | 0.631 | 0.630 |
| Features kept | 0 | 1 | 7 | **27** | 64 | 101 | 141 | 168 | 182 | 195 |

Features kept is the average over folds. The chosen C = 0.052 keeps 32 of 1,503 features on the full training set (stage, age and 30 genes; sex drops out).

## Findings

1. **Clinical models generalize to the independent cohort.** All three algorithms reach test AUC 0.76–0.78 with stage, age and sex alone. Stage carries most of the signal (largest coefficient); older age and male sex add a little.
2. **The algorithm barely matters for clinical features.** CV AUC is 0.70–0.71 for all three. Random forest is highest by CV (0.710), but it is within noise of logistic regression, which is simpler and interpretable.
3. **Gene expression alone carries a weak but real signal.** Genes-only test AUC is 0.57–0.66. The lasso, the simplest gene model, transfers best.
4. **Genes do not improve on clinical features.** For logistic regression the gain is +0.006 (CI includes 0). For random forest and SVM, adding 1,500 genes **lowers** test AUC (0.66 and 0.59), because the flexible models fit patterns specific to GSE39582. The lasso avoids this by keeping only 30 of 1,500 genes. This matches the clustering result: clusters added little beyond stage in the Cox model (concordance 0.696 → 0.698).
5. **Selected genes.** The strongest of the lasso's 30 genes were MUC4 (higher risk) and the immune genes GZMB and CCL11 (lower risk).
6. **Flexible gene models overfit badly; the clinical logistic model doesn't.** Random forest and SVM on genes reach training AUC ≈ 1.00 but CV AUC only 0.65–0.67 (gap ≈ 0.33–0.35), and their test AUC is lower still. Clinical logistic regression has a gap of just 0.009, so with three features it is, if anything, slightly underfit. That is acceptable here because the more flexible clinical models (RF, SVM) gain nothing in CV AUC.
7. **The final model is essentially a stage rule.** On GSE17536 it flags 97% of stage IV patients and no stage I or II patients. It catches 27 of 28 stage IV deaths but misses all 10 deaths in stages I–II and most in stage III (recall 0.31). Within each stage, ranking is close to chance (AUC 0.40–0.61), so age and sex add little once stage is known. 19 of the 20 false negatives are stage I–III patients who died. This is where better features (e.g. MSI, grade, treatment) would be most useful.
8. **Lasso tuning is well behaved.** CV AUC rises from 0.50 (everything penalized away) to a peak of 0.700 at C = 0.052 (~27 features), then declines to 0.63 as the penalty weakens and more genes enter. This mirrors the overfitting pattern above: more genes, worse generalization. The 0.700 peak is optimistic because it is picked on the same folds; the nested estimate is 0.677.
9. **Test AUC is higher than CV AUC** (about 0.78 vs. 0.70) mainly because GSE17536 has more stage IV patients (22% vs. about 10%), most of whom die within 3 years. A cohort with more very-high-risk patients is easier to rank, so the higher test AUC doesn't mean the model improved.

## Limitations

- **Per-cohort normalization** assumes the two cohorts have a broadly similar patient mix, which is only partly true given the different stage distributions.
- **The 1,500 probes were preselected by variance**, not by association with survival. Probes with low variance but prognostic value are not considered.
- **Excluding patients censored before 36 months** (15% of training, 13% of test) may bias the sample toward patients with complete follow-up. A survival model (e.g. Cox) would use them.
- **The test set is small** (154 patients, 51 deaths), so test AUC confidence intervals are wide (about ±0.08).
- **Only three clinical variables are shared** by both cohorts. Grade (GSE17536 only), MSI status and adjuvant chemotherapy (GSE39582 only) could not be used.
- **Lasso gene selection is unstable** with correlated genes. The 30 selected genes are illustrative, not a validated signature.
- **Precision, recall and F1 depend on the cutoff** and on the death rate, which differs between cohorts (24% vs. 33%). AUC is the primary metric.