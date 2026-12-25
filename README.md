# GSE62699 heatmap: alcohol use disorder vs. control

R script that draws clustered heatmaps of gene expression in post-mortem nucleus accumbens tissue from people with alcohol use disorder (AUD, listed as alcohol dependence in the dataset) and matched controls.

## Data

[GEO GSE62699](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE62699): Affymetrix microarray data. The script uses the 36 mRNA samples (18 AUD, 18 control).

The data files are not included. Put these two in the working directory:

- `GSE62699_series_matrix.txt`: the series matrix file for the mRNA samples, from the GEO page
- `GSE62699.top.table.tsv`: the results table from a GEO2R comparison of the two groups

## What the script does

1. Plots a quick summary and boxplot of the first sample
2. Selects the AUD and control samples
3. Takes the first 250 rows of the GEO2R table
4. Draws a row-scaled heatmap with `pheatmap`, then a second one annotated by group

## Run

```
Rscript Heatmapcode
```

It installs `pheatmap` from CRAN when run. In a non-interactive session, set a CRAN mirror first, or run it line by line in RStudio.
