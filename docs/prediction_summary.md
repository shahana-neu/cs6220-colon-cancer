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
- **Scaling:** genes are z-scored **within each cohort**. The two series are on different scales: after training-cohort scaling, GSE17536 genes sit 1.27 SD away from GSE39582 on average, a technical batch effect from separate processing. Clinical features are scaled inside each cross-validation fold.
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
| Random forest | Clinical | **0.711 ± 0.060** | 0.774 | 0.760 | 0.635 | 0.647 | 0.641 |
| Random forest | Genes | 0.653 ± 0.022 | 0.614 | 0.610 | 0.431 | 0.549 | 0.483 |
| Random forest | Clinical + genes | 0.674 ± 0.026 | 0.663 | 0.662 | 0.490 | 0.490 | 0.490 |
| SVM (RBF) | Clinical | 0.703 ± 0.043 | 0.763 | 0.773 | 0.643 | 0.706 | 0.673 |
| SVM (RBF) | Genes | 0.647 ± 0.053 | 0.566 | 0.604 | 0.375 | 0.294 | 0.330 |
| SVM (RBF) | Clinical + genes | 0.655 ± 0.055 | 0.587 | 0.578 | 0.387 | 0.471 | 0.425 |
 
Accuracy, precision, recall and F1 are on GSE17536 at the cutoff chosen on GSE39582.
 
**Do genes add to clinical features?** For logistic regression, bootstrap over the 154 test patients (2,000 resamples):
 
| | Test AUC | 95% CI |
|---|---:|---|
| Clinical only | 0.784 | 0.695–0.859 |
| Clinical + genes (LASSO) | 0.789 | 0.707–0.859 |
| Gain from genes | +0.006 | −0.062 to +0.076 |
 
## Findings
 
1. **Clinical models generalize to the independent cohort.** All three algorithms reach test AUC 0.76–0.78 with stage, age and sex alone. Stage carries most of the signal (largest coefficient); older age and male sex add a little.
2. **The algorithm barely matters for clinical features.** CV AUC is 0.70–0.71 for all three. Random forest is highest by CV (0.711), but it is within noise of logistic regression, which is simpler and interpretable.
3. **Gene expression alone carries a weak but real signal.** Genes-only test AUC is 0.57–0.66. The lasso, the simplest gene model, transfers best.
4. **Genes do not improve on clinical features.** For logistic regression the gain is +0.006 (CI includes 0). For random forest and SVM, adding 1,500 genes **lowers** test AUC (0.66 and 0.59), because the flexible models fit patterns specific to GSE39582. The lasso avoids this by keeping only 30 of 1,500 genes. This matches the clustering result: clusters added little beyond stage in the Cox model (concordance 0.696 → 0.698).
5. **Test AUC is higher than CV AUC** (about 0.78 vs. 0.70) mainly because GSE17536 has more stage IV patients (22% vs. about 10%), most of whom die within 3 years. A cohort with more very-high-risk patients is easier to rank, so the higher test AUC doesn't mean the model improved.
 
## Limitations
 
- **Per-cohort normalization** assumes the two cohorts have a broadly similar patient mix, which is only partly true given the different stage distributions. As a sensitivity check, scaling GSE17536 with GSE39582's means and SDs gives a similar test AUC for the clinical + genes lasso (0.802 vs. 0.789). The shift does change predicted probabilities and therefore the cutoff-based metrics.
- **The 1,500 probes were preselected by variance**, not by association with survival. Probes with low variance but prognostic value are not considered.
- **Excluding patients censored before 36 months** (15% of training, 13% of test) may bias the sample toward patients with complete follow-up. A survival model (e.g. Cox) would use them.
- **The test set is small** (154 patients, 51 deaths), so test AUC confidence intervals are wide (about ±0.08).
- **Only three clinical variables are shared** by both cohorts. Grade (GSE17536 only), MSI status and adjuvant chemotherapy (GSE39582 only) could not be used.
- **Lasso gene selection is unstable** with correlated genes. The 30 selected genes are illustrative, not a validated signature.
- **Precision, recall and F1 depend on the cutoff** and on the death rate, which differs between cohorts (24% vs. 33%). AUC is the primary metric.
