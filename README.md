# Mini-scale cheese peptidomics — data and analysis

Processed peptide abundance tables, normalized abundance matrices, and supplementary data files referenced in this study are available in this repository:

**https://github.com/Kuhfeldrf/mini_scale_cheese**

Peptidomic preprocessing, group definitions, and correlation analyses were performed with **Peptiline** (see manuscript reference [10]). JSON group-definition files used in Peptiline are in `peptiline_config/`.

## Statistics (manuscript)

To compare pH across different “Production Day” and “Sampling Day” with different single-strain starters, **ANOVA** followed by **Tukey’s HSD** (95% confidence interval) was performed in **JMP Pro 17.0** (SAS Institute, Cary, NC, USA), with significance assessed at **α = 0.05**.

To assess reproducibility of peptidomic abundance profiles across production days and milk batches, **Pearson correlation coefficients** were calculated on **log₁₀-normalized** abundance values using Peptiline’s Data Transformation module, for comparisons both between and within samples across production days.

Comparisons of bitter peptide abundance between **CEP+** and **CEP−** samples are reported as **exploratory** analyses given limited per-genotype sample size (**n = 6** CEP+, **n = 11** CEP−). Per-peptide differences were evaluated by **one-way ANOVA** on raw abundance values; group-level differences in mean Z-score were evaluated by **Welch’s t-test** and the **Mann–Whitney U** test. **No correction for multiple comparisons** was applied; reported *p*-values are **nominal** and should be interpreted descriptively.

## Repository layout

| Path | Contents |
|------|----------|
| `notebooks/` | Analysis notebooks. In Jupyter, open from this folder so the working directory is `notebooks/`; code uses paths relative to that (see below). |
| `notebooks/bitter_peptide_dendrogram_heatmap_CEP_status.ipynb` | Hierarchical clustering heatmap for bitter peptides by CEP status (Z-score normalized). |
| `notebooks/peptidomic_tables_bitter_peptide_CEP_supplemental_correlations.ipynb` | Merged abundance table processing, bitter-peptide / CEP workflows, and import of Peptiline Pearson correlation exports for supplemental tables. |
| `peptiline_config/` | Peptiline group definitions: `ATCC.json`, `user_group_definition.json`, `user_group_definition_no_CEP.json`, and the merged abundance table `merged_dataframe.csv` used with Peptiline / downstream steps. |
| `figures_and_tables/` | Publication figures (e.g. HTML summaries) and related exports for the manuscript. Notebook outputs that write raster/vector figures target this folder. |
| `data/processed/` | **Expected location for notebook inputs/outputs** (merged CSVs, z-score matrices, strain lists, FASTA, optional Peptiline Excel exports). Create this folder if it is missing and copy or export files here so paths in the notebooks resolve. On your machine, mirrors of these files may instead live under `archive/` (see below). |

**Peptiline Excel exports:** For the supplemental correlation import cell, place workbooks such as `group_correlations_pearson_log10_*.xlsx` in `data/processed/` (or update the path in the notebook to match where you store them).

**`archive/`** (local only): Drafts, duplicates, older dendrogram exports, and extra copies of processed tables are **not** tracked by git (see `.gitignore`). Use `archive/` for scratch work; keep files you want shared in `data/processed/`, `peptiline_config/`, or `figures_and_tables/` as appropriate.

## Notebooks (legacy filenames)

The original notebooks `denogram.ipynb` and `denogram just denogram.ipynb` referred to the same dendrogram workflow; renamed copies live under `notebooks/` with titles that match their role in the analysis.
