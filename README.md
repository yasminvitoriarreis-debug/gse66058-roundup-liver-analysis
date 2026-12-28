# Differential Gene Expression Analysis — GSE66058

This project analyzes gene expression data from rat liver tissue after chronic exposure to the herbicide Roundup. I used a public dataset from NCBI GEO (**GSE66058**) and wrote a Python script to clean the data, identify differentially expressed genes, map gene symbols, and generate the plots.

## What I Did

Using the differential expression table exported from **GEO2R**, the script:

1. Cleans the dataset by removing missing values and internal control probes (like `--normgene->intron`).
2. Filters significant genes using `adj.P.Val < 0.05` and `|logFC| >= 0.58` (\~1.5x fold change).
3. Maps Ensembl transcript IDs (`ENSRNOT...`) to official *Rattus norvegicus* gene symbols through the **MyGene.info** API (`mygene`).
4. Generates a Volcano Plot and a bar chart of the mapped genes.
5. Exports the upregulated and downregulated gene lists (`.txt`) for pathway lookup in **Enrichr**.

## Plots

### Volcano Plot

Shows all analyzed probes, highlighting the ones that passed both the statistical and fold-change cutoffs. Labels are shown for the top mapped genes.

![Volcano Plot](volcano_plot.png?v=2)

### Mapped Differentially Expressed Genes

The 14 significant genes that mapped to official symbols, ordered by their `logFC`.

![Top Annotated Genes](top_genes.png?v=2)

## Main Results

* **Total probes in table:** 36,685
* **Probes kept after filtering:** 29,437
* **Significant probes (`adj.P.Val < 0.05`, `|logFC| >= 0.58`):** 175
  * Downregulated (`logFC <= -0.58`): 128
  * Upregulated (`logFC >= 0.58`): 47
* **Unique genes with official symbols:** 14 (5 upregulated, 9 downregulated)

## Enrichr Check (Exploratory)

I ran both `upregulated_genes.txt` and `downregulated_genes.txt` through [Enrichr](https://maayanlab.cloud/Enrichr/) checking **Reactome Pathways 2024** and **KEGG 2026**.

* **Upregulated (5 genes):**

  * In *Reactome 2024*, the top pathways had `adj. p = 0.03838`: *Recycling of eIF2 GDP* (`EIF2S1`), *Cellular Response to Mitochondrial Stress* (`EIF2S1`), and *Reversible Hydration of Carbon Dioxide* (`CA3`).
  * In *KEGG 2026*, terms like *Nitrogen Metabolism*, *Mitophagy*, *Apoptosis*, and *Non-alcoholic Fatty Liver Disease* showed up, but none passed `adj. p < 0.05` (all were `adj. p = 0.07244`).

* **Downregulated (9 genes):**

  * In *Reactome 2024*, nothing passed `adj. p < 0.05`. The top nominal terms (*Synthesis of PIPs at the Plasma Membrane* and *PI Metabolism*, `adj. p = 0.1487`; *Clathrin-mediated Endocytosis*, `adj. p = 0.1691`) were all linked only to `SYNJ2`.
  * In *KEGG 2026*, two pathways passed `adj. p < 0.05` (*Inositol Phosphate Metabolism* and *Phosphatidylinositol Signaling System*, both `adj. p = 0.04325`), again driven only by `SYNJ2`.

Because both lists are small (5 and 9 genes), every enriched term here comes from a **single gene**. So I am treating these results only as exploratory context, not as confirmed pathway-level changes.

## Files

* `analysis_gse66058.py` — Python script used for filtering, ID mapping, plotting, and exporting gene lists.
* `volcano_plot.png` — Volcano plot.
* `top_genes.png` — Bar plot of the 14 mapped genes.
* `upregulated_genes.txt` — Mapped upregulated gene symbols.
* `downregulated_genes.txt` — Mapped downregulated gene symbols.
* `README.md` — This file.

## Tools & Libraries

Python (`pandas`, `numpy`, `mygene`, `matplotlib`, `seaborn`, `adjustText`), NCBI GEO2R, and Enrichr.

## Notes

* Only a small subset of the legacy Ensembl transcript IDs (`ENSRNOT...`) in this microarray platform still map to official symbols in MyGene.info, which limits the number of genes in the bar plot and in Enrichr.
* When exporting from GEO2R, it is important to double-check the group order (`Treatment vs. Control`) to be sure which direction positive and negative `logFC` values represent.

## How to Run

1. Export `GSE66058.top.table.tsv` from GEO2R for dataset **GSE66058**.
2. Open [Google Colab](https://colab.research.google.com/), upload the `.tsv` file, and run `analysis_gse66058.py` (the script installs `mygene` and `adjustText` automatically).
