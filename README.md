# HIV_assembloids_metabolomics

Code for the metabolomics analysis of **"Cortico-vascular assembloids support persistent microglia HIV-1 infection of microglia-like cells and a dose-dependent type I interferon response"**
(Mohana-Borges *et al.*; Muotri and Dorrestein labs).

Mock- and HIV-1-infected cortico-vascular assembloids (CVAs) were analysed by untargeted LC-MS/MS (Q-Exactive, positive mode) at 30 and 60 days post-infection (dpi), with batch-matched mock/HIV pairs. Features come from MZmine 4 and a Feature-Based Molecular Networking (FBMN) job in GNPS2.

- Raw data: MassIVE [MSV000102734](https://massive.ucsd.edu/ProteoSAFe/dataset.jsp?accession=MSV000102734)
- FBMN job: [GNPS2 task b74d8ece1f3d4f8388b52f9993e31dd6](https://gnps2.org/status?task=b74d8ece1f3d4f8388b52f9993e31dd6)

---

## Repository Contents

### `Code`
`Stats_FBMN_manuscript.ipynb` runs the whole analysis and produces every figure and table below: robust CLR (RCLR) transformation, culture-medium and LC-MS blank filtering, contaminant removal, PCA and PERMANOVA, paired (multilevel) PLS-DA at 30 and 60 dpi with MOCK 30 vs 60 dpi as an aging control, paired univariate tests (BH-FDR), VIP and volcano plots, and class-level scores (lysophosphatidylcholines, sphingomyelin, glutathione).

The feature table and library matches are downloaded from GNPS2 when the notebook runs (internet needed). New outputs go to `Results/` (not tracked).

### `Data_processing_MZmine`
MZmine 4.10.6 batch file and exports used as input for the FBMN job in GNPS2.

| File | Description |
|---|---|
| `organoids_hiv_test1.mzbatch` | MZmine batch file with all processing steps and parameters (mass detection to gap filling and duplicate merging) |
| `organoids_HIV_test1_quant.csv` | Feature table with the peak area of every feature in every mzML file (GNPS/FBMN export) |
| `organoids_HIV_test1_iimn.mgf` | MS/MS spectra of the features, with ion identity molecular networking (IIMN) information (GNPS/FBMN export) |

The batch file points to the mzML files of MSV000102734 by the path on the local drive; edit the file paths before re-running it.

### `Feature_table_filtered`
`feature_table_filtered.tsv`: the final feature table used in all analyses (617 features, after the LC-MS blank filter, removal of the internal standard and contaminants, the detection filter, and the culture-medium blank filter). Rows are features (row ID of the GNPS2 job, m/z, retention time, GNPS2 library annotation) and columns are the raw peak areas in the 36 organoid samples analysed (excluded injections removed). It is written by the notebook as `Results/feature_table_filtered.tsv`.

### `Figures`
`Figure_7/` is the main metabolomics figure of the manuscript.

| Item | Content |
|---|---|
| `Figure_7/Figure_7.pdf` | Final figure as submitted |
| `Figure_7/Panels/` | One file per panel, named with the letters of the manuscript figure (PDF and PNG): `Fig7A_PCA`; `Fig7B_PLSDA_30dpi`, `Fig7C_PLSDA_60dpi` (paired PLS-DA); `Fig7D_PLSDA_MOCK_30_vs_60dpi` (aging control); `Fig7E_VIP_top20_annotated_30dpi`, `Fig7F_VIP_top20_annotated_60dpi`; `Fig7G_volcano_30dpi`, `Fig7H_volcano_60dpi`; `Fig7I_class_scores` |
| `Figure_7/Source_data/` | Tables behind the panels: PCA loadings, PERMANOVA, PLS-DA summary, VIP > 1 lists, paired univariate tests, class-level tests |

### `Supplementary_Figures`
Quality control: variation of the internal standard across the run (`Fig_QC1_internal_standard`) and PCA of all sample types, used to identify outliers (`Fig_QC2_PCA_all_sample_types`).

### `Supplementary_Tables`
- `Supplementary_Tables_metabolomics_simplified.xlsx`: supplementary tables of the metabolomics analysis (lipid names simplified to LIPID MAPS shorthand)
- `feature_filtering_steps.csv`, `removed_contaminants.csv`: number of features kept at each filter and the features removed as contaminants

### `Input_data`
Small tables read by the notebook so that it runs without the raw files: `metadata_from_GNPS2.tsv` (sample metadata of the GNPS2 job) and `run_order.csv` (injection order from the mzML acquisition time stamps), and `VIP_top20_annotated_simplified_names.tsv` (curated LIPID MAPS names used to label the top-20 VIP plots).

### `Results`
Empty folder that receives the notebook outputs.

---

## Running the notebook

```bash
pip install -r requirements.txt
cd Code
jupyter notebook Stats_FBMN_manuscript.ipynb
```

The notebook uses the GNPS2 task IDs set in its settings cell. The `/Volumes/...` paths in the import cell point to the raw metadata and mzML files on a local drive; if they are not found, the notebook falls back to `Input_data/`.

---

## Citation

Mohana-Borges R, Savo C, Taufer NP, Mannochio-Russo H, LaMontagne E, Snipas J, Castillon G, Sanchez-Sanchez S, Tenreiro MF, Queralt AA, Bassets IG, Martins A, Dorrestein PC, Muotri AR. Cortico-vascular assembloids support persistent microglia HIV-1 infection of microglia-like cells and a dose-dependent type I interferon response. *Manuscript in preparation.*

---

## Contact

For questions about the metabolomics analysis, please reach out to hmannochiorusso@health.ucsd.edu
