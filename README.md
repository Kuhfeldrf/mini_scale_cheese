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
| `notebooks/` | Analysis notebooks (open from this folder in Jupyter so the working directory is `notebooks/`; file paths in code use `../data/processed` and `../publication/figures_and_tables`). |
| `notebooks/bitter_peptide_dendrogram_heatmap_CEP_status.ipynb` | Hierarchical clustering heatmap for bitter peptides by CEP status (Z-score normalized). |
| `notebooks/peptidomic_tables_bitter_peptide_CEP_supplemental_correlations.ipynb` | Merged abundance table processing, bitter-peptide / CEP workflows, and import of Peptiline Pearson correlation exports for supplemental tables. |
| `data/processed/` | Processed CSV tables, strain metadata, and reference FASTA used in the notebooks. |
| `peptiline_config/` | `ATCC.json`, `user_group_definition.json`, and `user_group_definition_no_CEP.json` (no spaces; copy of the “NO CEP” definition). |
| `publication/figures_and_tables/` | Figures, HTML summaries, and related exports for the publication. |

**Optional:** Place Peptiline-exported correlation workbooks (e.g. `group_correlations_pearson_log10_*.xlsx`) in `data/processed/` before running the supplemental import cells in the second notebook.

Local drafts, duplicates, and one-off files are kept under `archive/` and are **not** tracked by git (see `.gitignore`).

## Notebooks (legacy filenames)

The original notebooks `denogram.ipynb` and `denogram just denogram.ipynb` referred to the same dendrogram workflow; renamed copies live under `notebooks/` with titles that match their role in the analysis.
