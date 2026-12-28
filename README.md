# Differential Gene Expression Analysis — Chronic Roundup Exposure (GSE66058)

A Python bioinformatics pipeline to analyze microarray gene expression data from rat liver tissue chronically exposed to the herbicide Roundup, using publicly available data from the NCBI Gene Expression Omnibus (**GEO: GSE66058**).

## Project Overview

This project investigates which genes show statistically significant changes in expression following chronic exposure compared to control samples. The workflow covers data ingestion, quality filtering, statistical classification, biological ID annotation via REST API, and publication-ready visualization.

## Visualizations

### Volcano Plot

Highlights differentially expressed probes (`adj.P.Val < 0.05` and `|logFC| >= 0.58`), labeling the top annotated genes without text overlap.

![Volcano Plot](volcano_plot.png)

### Top Annotated Differentially Expressed Genes

Displays the 14 mapped genes with official symbols ordered by their log2 Fold Change (`logFC`).

![Top Annotated Genes](top_genes.png)

## Key Results

* **Total probes loaded:** 36,685
* **Valid probes analyzed (after filtering missing values and control probes such as `--normgene->intron`):** 29,437
* **Differentially Expressed Genes (DEGs):** 175 (`adj.P.Val < 0.05`, `|logFC| >= 0.58`)
  * **Downregulated (`logFC <= -0.58`):** 128 probes
  * **Upregulated (`logFC >= 0.58`):** 47 probes
* **Officially annotated DEGs (via MyGene.info / Ensembl):** 14 unique genes (5 upregulated, 9 downregulated)

## Methodology & Tools

1. **Data Source:** Differential expression table exported from **NCBI GEO2R** (`GSE66058.top.table.tsv`).
2. **Preprocessing (`pandas`, `numpy`):** Removed missing statistical entries and internal array control probes.
3. **Classification:** Applied significance (`adj.P.Val < 0.05`) and effect-size (`|logFC| >= 0.58`, \~1.5x fold change) thresholds.
4. **Gene Annotation (`mygene`):** Queried Ensembl transcript IDs (`ENSRNOT...`) against the MyGene.info API (species: *Rattus norvegicus*) to retrieve official gene symbols.
5. **Visualization (`matplotlib`, `seaborn`, `adjustText`):** Generated high-resolution (300 DPI) Volcano and horizontal bar plots.
6. **Export:** Saved mapped gene lists (`upregulated_genes.txt`, `downregulated_genes.txt`) ready for downstream enrichment analysis (e.g., Enrichr).

## Repository Contents

* `analysis_gse66058.py` — Complete Python analysis script
* `volcano_plot.png` — Volcano plot of all analyzed probes
* `top_genes.png` — Bar plot of the 14 annotated DEGs
* `upregulated_genes.txt` — List of mapped upregulated gene symbols
* `downregulated_genes.txt` — List of mapped downregulated gene symbols
* `README.md` — Project documentation

## Notes & Limitations

* **Legacy Transcript IDs:** Only a subset of Ensembl transcript IDs (`ENSRNOT...`) in this microarray platform currently map to active official gene symbols in MyGene.info, which limits the number of annotated genes in the bar plot and `.txt` outputs.
* **Contrast Direction:** Always verify the group assignment order in GEO2R (`Treatment vs. Control`) to confirm the biological direction of positive and negative `logFC` values.

## How to Run

1. Open [Google Colab](https://colab.research.google.com/) and upload `GSE66058.top.table.tsv` (exported from GEO2R for dataset **GSE66058**).
2. Run `analysis_gse66058.py`. The script automatically installs `mygene` and `adjustText`, generates the plots, and exports the gene lists.
