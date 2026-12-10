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

## Sources and citations

- Marisa L, et al. Gene expression classification of colon cancer into molecular subtypes. *PLoS Medicine*, 2013.
- Smith JJ, et al. Experimentally derived metastasis gene expression profile predicts recurrence and death in patients with colon cancer. *Gastroenterology*, 2010.

Any publicly available code we use will be cited here and in the final report.
