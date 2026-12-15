# *K. pneumoniae* body-site prediction from AMR gene content

Predicting the infection body site of *Klebsiella pneumoniae* isolates from targeted accessory-genome markers — AMR gene content, extended with Kleborate virulence and capsule calls — rather than a full accessory-genome (pangenome) matrix, using public data from the EBI AMR Portal and Zenodo.

Repository: https://github.com/[your-username]/[repo-name]

## How to run

Open `Klebsiella_body_site_prediction_clean.ipynb` in Jupyter or Google Colab and run the cells from top to bottom. The full run takes roughly 10 minutes, mostly the permutation-importance step and the Kleborate download.

## Dependencies / install

```
pip install polars pyarrow scikit-learn openpyxl pandas numpy matplotlib
```

Google Colab already has most of these; `openpyxl` and `polars` may need installing. The notebook's first cell (`!pip -q install polars pyarrow scikit-learn openpyxl`) handles this.

## Data

All input data is pulled from public URLs at runtime, so there are no local data files to place and the code is fully portable (relative paths only):

- **EBI AMR Portal, release 2026-07**: phenotype and genotype parquet files, read directly over HTTPS from https://ftp.ebi.ac.uk/pub/databases/amr_portal/ (only the *K. pneumoniae* rows and the columns used are transferred).
- **Kleborate Data S6, Zenodo** (DOI: 10.5281/zenodo.19536827): downloaded on first run as a ~150 MB file to the working directory as `DataS6_kleborate.xlsx`. If the file is already there, the download is skipped.
