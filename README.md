# BRCA1 and BRCA2 Expression in Matched Breast Tissue

This project uses public RNA-seq data from 22 patients with ER-positive
breast cancer to compare BRCA1 and BRCA2 expression between tumor tissue
and matched adjacent normal tissue.

[View the analysis notebook](brca1_brca2_analysis.ipynb)

## Key findings

Tumor expression was higher in 17 of 22 patients for BRCA1 and in
21 of 22 patients for BRCA2. The notebook shows the changes for each
patient and reports paired Wilcoxon tests with Holm correction and
bootstrap confidence intervals.

## How to run

1. Download `GSE103001_RAW.tar` from [GEO GSE103001](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE103001).
2. Extract the 44 `.txt.gz` files into `data/raw/` next to the notebook.
   Keep the individual `.gz` files compressed.
3. Install the dependencies with `pip install jupyterlab pandas numpy matplotlib scipy`.
4. Open `brca1_brca2_analysis.ipynb` in JupyterLab and run all cells.
