# Predicting cancer type from gene expression in cell lines

**Status: in progress.** Data setup and exploration are done. No models have been trained yet.

This project asks how well simple machine learning models can predict the cancer type of a cell line from its gene expression, using public data from DepMap/CCLE.

## Done so far
- Loaded expression data and cell line metadata, and kept one expression profile per cell line
- Matched the two files: 2,130 of the 2,554 cell lines in the metadata have expression data
- Plotted how many cell lines there are for each cancer type, with and without expression data

See [`notebooks/01_explore_Data.ipynb`](notebooks/01_explore_Data.ipynb).

## Next steps
- Choose which cancer types have enough cell lines to model
- Compare a simple baseline with a few scikit-learn models, using cross-validation
- Report results per cancer type, not only overall accuracy

## Data
DepMap Public 26Q3, from the [DepMap data page](https://depmap.org/portal/data_page/?tab=allData). The data is not stored in this repository. Download these files into a folder named `data/`:
- `OmicsExpressionTPMLogp1HumanProteinCodingGenes.csv` (gene expression, log2(TPM+1))
- `Model.csv` (cell line metadata)

## Setup
```
conda env create -f environment.yml
conda activate ccle-ml
jupyter lab
```

## Limitations
- Cell lines are not patient tumours, so results may not carry over to patients.
- Some cancer types have very few cell lines.

## Citation
DepMap, Broad (2026). DepMap Public 26Q3. Dataset. depmap.org
