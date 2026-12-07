
# BaTiO₃ nanoneedles: XRD, SEM and batch Bayesian optimization dataset
 
> *Open dataset and code for batch Bayesian optimization of the aspect ratio of hydrothermally synthesized BaTiO₃ nanoneedles: XRD/Rietveld (GSAS-II), SEM images, ImageJ measurements and GP surrogate notebooks.*
 
![License: data CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-blue)
![License: code MIT](https://img.shields.io/badge/code-MIT-green)
 
**Contents:** [1 Overview](#1-overview) · [2 Quick start](#2-quick-start) · [3 Repository layout](#3-repository-layout) · [4 How the data link together](#4-how-the-data-link-together) · [5 Data description](#5-data-description) · [6 Notebooks](#6-notebooks) · [7 Methods and provenance](#7-methods-and-provenance) · [8 FAIR statement](#8-fair-statement) · [9 Known issues and limitations](#9-known-issues-and-limitations) · [10 Citation, license, contact](#10-citation-license-contact)
 
---
 
## 1. Overview
 
**Goal.** Maximize the **aspect ratio (AR)** of BaTiO₃ nanoneedles while keeping phase purity acceptable (≥ 95 %), using batch Bayesian optimization (BO) with a Gaussian-process (GP) surrogate.
 
**Decision variables** (the only inputs the model optimizes):
 
| Variable | Column | Unit | Design range |
|---|---|---|---|
| Reaction time | `time_h` | h | 6 – 24 |
| Ba(OH)₂ mass | `baoh_mass_g` | g | 0.77 – 1.80 |
| Initial water volume | `water_initial_ml` | mL | 30 – 55 |
 
**Objective.** `avg_Ln_AR`: the mean of the natural logarithm of the aspect ratio of the individual needles measured in one SEM sample. Maximizing it maximizes the *geometric-mean* AR. It is **not** `ln(mean AR)` and **not** the median of ln(AR). Purity is an acceptance criterion only (>95%), never an optimization target.
 
**What is in this repository**
 
1. **XRD data** and **GSAS-II projects** with Rietveld refinement for every synthesis run.
2. **SEM images** of every run.
3. **ImageJ/Fiji ROI sets** and **measurement results** from which AR is computed.
4. **Run-level tables (CSV)** that join synthesis conditions, purity and AR.
5. **Notebooks**: (a) ImageJ measurement processing, b) Automated Rietveld refinement (c) the overall BO notebook (surrogate selection, batch proposal, Round-2 evaluation, replicate/variance/Delta GP analysis),.
 
**Experimental campaign.** Round 1: 18 runs = 9 recipes × 2 replicates in 6 oven runs (`B_01`–`B_06`). Round 2: 3 new runs, 3 new recipes, 1 new oven run (`B_07`), proposed by joint q-NEI (q = 3) and measured afterwards. 
 
---
 
## 2. Quick start
 
```bash
git clone https://github.com/<TODO-user>/<TODO-repo>.git
cd <TODO-repo>
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt                          # or: conda env create -f environment.yml
mkdir -p "Report figures"                                # the notebook saves PDFs here
jupyter lab notebooks/
```
 
**To reproduce the Round-1 BO analysis**
 
1. Open `notebooks/BaTiO3_batch_BO_FINAL_full.ipynb`. Keep the CSVs it reads in the same folder (or edit the paths in *Step 1*).
2. In *Step 1* check `ACTIVE_DATASET` (`"sonicated"` is the default, `"original"` is the alternative, see [5.2](#52-run-level-tables-csv)), `SEED = 42`, `Q = 3`.
3. *Run all* (top to bottom). Every variable is created before it is used. The nested-CV step (*Step 4*) is the slowest. **[TODO: typical runtime and machine.]**
 
**To reproduce the Round-2 evaluation.** Keep `CSV_PATH` pointing to the **Round-1** file, set `ROUND2_CSV_PATH` in *Step 17b*, and run on. The notebook stops with an error if the Round-2 rows are already in the active dataset, because the "prior" model would then have seen them.
 
**To run Round 3.** Set `CSV_PATH` in *Step 1* to `Experiment_Results_Rd1_Rd2_combined.csv` and re-run from the top in a fresh kernel.
 
**To check the ImageJ → mean ln(AR) step** Open `notebooks/<ImageJ_processing_pipeline>.ipynb` and point it to all the individual run results csvs. (ex. Results_B1S1_full) `data/sem/imagej_results/` (see [6.1](#61-imagej-measurement-processing-notebook)). 
 
---
 
## 3. Repository layout
 
 
```
.
├── README.md                    this file
├── LICENSE                      code license (MIT)
├── LICENSE-DATA                 data license (CC BY 4.0)
├── CITATION.cff                 machine-readable citation
├── environment.yml / requirements.txt
│
├── data/
│   ├── tables/                  run-level CSVs (the model inputs), see 5.2
│   ├── xrd/
│   │   ├── raw/                 instrument files + open-format .csv/.xy per run
|   |   ├── cifs/                phase data per analyzed phase
│   │   └── gsas2/               .gpx projects, exports (.cif, .csv, .lst), per run or per batch
│   ├── sem/
│   │   ├── images/              original SEM images (+ scale-bar metadata)
│   │   ├── roisets/             ImageJ RoiSet .zip, one per image
│   │   └── imagej_results/      ImageJ "Results" .csv, one per synthesis run
│   └── protocols/               synthesis general protocol (PDF/MD)
|   
│
├── notebooks/
│   ├── <ImageJ_processing_pipeline (1)>.ipynb
|   ├── Rietveld_refinement_v2.ipynb
│   └── BaTiO3_batch_BO_FINAL_full.ipynb
|   

```
 
---
 
## 4. How the data link together in summary (DescriptiveStats[...]) csvs
 
Everything is joined by three identifiers. **Never rebuild them from floating-point masses.**
 
| ID | Meaning | Example | Use |
|---|---|---|---|
| `run_id` | One synthesis + characterization (one sample) | `1` … `21` | **Primary key.** Links the CSV row to its XRD pattern, GSAS-II project, SEM images, ROI set and ImageJ results. |
| `recipe_id` | A unique set of (`time_h`, `baoh_mass_g`, `water_initial_ml`). Replicates share it | `1` … `12` | Grouping for cross-validation: replicates are never split between train and test. |
| `batch_id` | One oven firing (oven run) | `B_01` … `B_07` | Shared oven-run offset in the GP. `B_07` and `B7` are the same oven run. |
 
**File-naming convention (recommended, [TODO] confirm/rename).** Name every raw and derived file with its run: `run{run_id:02d}_<recipe>_<batch>_<kind>.<ext>`, e.g. `run07_R4_B_03_xrd.csv`, `run07_R4_B_03_sem_img01.tif`, `run07_R4_B_03_img01_RoiSet.zip`. Then a file can be matched to a table row without opening it.
 
```
run_id ──► table row (conditions, purity, avg_Ln_AR)
   ├──► XRD pattern ──► GSAS-II .gpx ──► purity_pct (phase fraction)
   └──► SEM image(s) ──► RoiSet.zip ──► ImageJ Results.csv ──► ln(AR) per needle ──► avg_Ln_AR
```
 
---
 
## 5. Data description
 
### 5.1 Synthesis (what the numbers mean)
 
BaTiO₃ nanoneedles are synthesized hydrothermally from **HTO = H2TI3O7** and Ba(OH)₂ in water. The following are held constant across runs: `temperature_c` = **210 °C**, `water_rinse_ml` = **10 mL**. `hto_mass_g` is essentially constant (≈ **0.14** g; one run deviates by more than 5 %, flagged in the notebook, *Step 3*). **Full general protocol in `data/protocols/`, vessel, autoclave fill, heating/cooling, rinsing, drying, sonication step.]**
 
### 5.2 Run-level tables (CSV)
 
| File | Content |
|---|---|
| `DescriptiveStats_BaTiO3_Rd1.csv` | Round 1, **original** SEM analysis (18 runs). |
| `DescriptiveStats_BaTiO3_Rd1_Final.csv` | Round 1, **updated (sonicated) SEM analysis** (18 runs). **Default for the BO notebook.** |
| `DescriptiveStats_BaTiO3_Rd2_Final.csv` | Round 2 SEM export. It is **cumulative**: the 18 Round-1 rows are repeated, and the notebook ignores rows identical to Round 1. |

 
The original and sonicated files describe the **same 18 runs and identical synthesis conditions** (checked in code). They differ only in the SEM-derived target values. According to the notebook output, 9 of 18 runs have a changed `avg_Ln_AR` (mean paired change −0.50 log-AR). **The sonicated dataset corresponds to one where the samples were sonicated prior to SEM imaging, and all measurements were carried out by the same individual (ABH).**
 
**Data dictionary** (column names after the notebook's harmonization; raw-export spellings in the last column).
 
| Column | Type | Unit | Description | Raw-export name |
|---|---|---|---|---|
| `run_id` | int | – | Unique run identifier (primary key) | `Run_id` |
| `recipe_id` | int | – | Identifier of the parameter set | `Recipe_id` |
| `batch_id` | str | – | Oven-run label | `Batch_id` |
| `temperature_c` | float | °C | Reaction temperature (constant) | `temperature` |
| `time_h` | float | h | Reaction time (**decision variable**) | |
| `hto_mass_g` | float | g | Titanium precursor mass (≈ constant) | |
| `baoh_mass_g` | float | g | Ba(OH)₂ mass (**decision variable**) | |
| `water_initial_ml` | float | mL | Initial water volume (**decision variable**) | `water_initial_mL` |
| `water_rinse_ml` | float | mL | Rinse volume (constant) | |
| `avg_Ln_AR` | float | ln(–) | **Target.** Mean of ln(AR) over measured needles in the sample | |
| `
| `aspect_ratio` | float | – | Arithmetic mean AR (descriptive only, **not** the target) | `aspect_ratio (mean)` |
| `purity_pct` | float | % | **Total BaTiO₃ phase fraction from Rietveld** Acceptance criterion ≥ 95 | `Purity` |
| `notes` | str | – | Free text | `Notes` |
| *[TODO: other columns of the SEM export, e.g. number of needles, SD, median AR (`Ln_median_AR`)]* | | | | |
 
**Derived columns created by the notebook** (not stored in the raw CSVs unless exported): `geometric_mean_AR = exp(avg_Ln_AR)`, `feasible = purity_pct ≥ 95`, `round` (1 or 2), `dataset` (`original`/`sonicated`).
 
**Missing values.** Missing target or parameters are not allowed. The notebook stops if a run has no measured value, and it refuses columns that look like predictions (`pred`, `mu_`, `sd_`, `fantasy`). Spreadsheet junk rows without a `run_id` are dropped on load.
 
### 5.3 XRD and Rietveld refinement (GSAS-II)
 
| Item | Value |
|---|---|
| Instrument / geometry | **Malvern Panalytical Aeris, Bragg Brentano geometry** |
| Radiation, wavelength | ** Cu Kα, 1.5406 Å** |
| Scan range, step | **15-80, 0.01°, ** |
| Raw file format(s) | **.csv/.xy export** |
| GSAS-II version | **v.5.8.4** |
| Phases refined | **BaTiO₃ (cubic), BaTiO3 P4mm.  impurity phases: H2Ti3O7 (precursor), BaCO3, TiO2 (anatase and Rutile), Ba2TiO4 (Barium rich Phase), BaTi2O5 ** |
| Phase data sources | Respective experimental registers in Materials Project Database
| Instrument parameter file | **`inst_default.instprm`,** |
| Refined parameters / background / profile | **Zero, ** |
| Fit quality | `Rwp`, `GOF` per run in `data/xrd/gsas2/refinement_summary.csv` **Rwp was main used metric** |
| How purity is derived | **[Absolute phase fraction from GSAS-II, phase fractions below 1% were considered negligible]** |
 
**Files per run:** the GSAS-II project (`.gpx`), the refined structure(s) as **CIF**, and observed/calculated/difference curves as **CSV**. These are open formats, so the results can be read without GSAS-II. **To open a project:** GSAS-II → *File → Open project* → select the `.gpx`. If the data path is not found, re-point the powder histogram (*Data → Edit data → Set data file*).
 
### 5.4 SEM images, ImageJ ROI sets and measurements
 
| Item | Value |
|---|---|
| SEM instrument, detector | **Zeiss Ultra Plus, SE detector** |
| Accelerating voltage, magnification | ** 2-20kV, 2kX-5kX mag.** |
| Coating / sample preparation | NO COATING. Samples dispersed in ethanol, sonicated, placed over carbon tape |
| Image format, bit depth | **TIFF**. Scale information is stored in **burned-in scale bar**. |
| Images per run | **3-6** |
| ImageJ / Fiji version | **8.0_345** |
| Calibration | Set scale from the scale bar: **pixels per µm, depending on image-specific scale** |
| What is measured | Length and width of each needle with the **straight-line tool**; AR = length / width |
| Needles per sample | **Count: 85-100, fully visible needle ends, exclusions (bundles, covered endpoints)]** |
| ROI sets | `*_RoiSet.zip`: re-open in ImageJ via *Analyze → Tools → ROI Manager → Open* on the matching image to see exactly what was measured; there is 1 RoiSet per synthesis run and 4 sites per run. The first entry in the RoiSet belonging to a specific site is named BXSY_sZ, Where X is batch number, Y is sample # in that batch, and Z is the site number|
| Results | `*_Results.csv`: ImageJ *Measure* export, columns **Label, Angle, Length** |
| Aggregation | ln(AR) per needle → mean per sample = `avg_Ln_AR`. The processing notebook ([6.1](#61-imagej-measurement-processing-notebook)) does this. |
 
 
### 5.5 Notebook outputs
 
| File | Produced by | Content |
|---|---|---|
| `proposed_batch_next_round.csv` | BO notebook, *Step 11* | Proposed batch (q = 3) to synthesize next. The filled-in version (measured AR, purity) is the Round-2 input. |
| `proposed_batch_heteroscedastic_qnei.csv` | BO notebook, heteroscedastic section | q-NEI batch under the heteroscedastic GP (comparison only). |
| `round2_prospective_per_run.csv` | *Step 17l* | Per-run prediction vs. measurement for the frozen Round-1 model. |
| `round2_prospective_summary.csv` | *Step 17l* | RMSE, MAE, bias, calibration, vs. mean baseline. |
| `round2_kernel_comparison_prospective.csv` | *Step 17l* | Same test for Matérn-3/2, Matérn-5/2, RBF. |
| `round2_hyperparameters_before_after.csv` | *Step 17l* | GP hyperparameters before/after retraining on Rounds 1 + 2. |
| `round2_leaderboard_after_retrain.csv` | *Step 17l* | Nested-CV leaderboard after retraining. |
| `Report figures/*.pdf` | various `savefig` cells | Publication figures (mapping in [6.2](#62-overall-bo-notebook)). |
 
---
 
## 6. Notebooks
 
### 6.1 ImageJ measurement processing notebook
 
**File:** `notebooks/ImageJ_processing_pipeline (1).ipynb`
**Purpose:** convert ImageJ `Results` files into per-sample statistics and the run-level CSV columns.
**Inputs:** All `Results_BXSY_full.csv` files. 
**Outputs:** per-sample `avg_Ln_AR`, `aspect_ratio` (mean), `Ln_median_AR`, N, SD, written to `data/tables/DescriptiveStats_*.csv`. 
**Run:** For single run + combined run data analysis run starting from cell "Iterative Processing Pipeline for Multiple Samples"
 
### 6.2 Overall BO notebook
 
**File:** `notebooks/BaTiO3_batch_BO_FINAL_reorganized.ipynb`. Each cell is preceded by a *what/why* note.
 
| Part | Steps | What it does |
|---|---|---|
| Setup | 1, 1b | All user settings (variables, bounds, seeds, CV, GP structure grid, priors), imports. |
| Data | 2, 2b, 3, 3b | Load/validate the two SEM datasets, original-vs-sonicated comparison, replicate and oven-run checks, **shared nested-CV scaffold** (3 outer × 3 inner folds, grouped by recipe). |
| Surrogate | 4 – 4e | Mean baseline, Random Forest, Matérn-3/2, Matérn-5/2 and RBF GPs under identical folds. GP structure (ARD, oven offset, prior, HTO input) is tuned by CV. Metrics: RMSE/MAE, Spearman, LML, NLPD. Null model, XGBoost benchmark. |
| Batch optimizer | 5 – 10c | Candidate pool, acquisition functions (EI, UCB, PI, NEI), three batch strategies (min-distance, sequential fantasies, joint q-EI/q-NEI), max-entropy benchmark, replay on the shared folds, seed stability. |
| Replicate analysis | 10d – 10f | **Variance GP** and **Delta GP** on the replicate statistics, constant-variance/constant-delta tests, lengthscale profiles, **heteroscedastic mean GP**, **de-biased (A)** and **batch-aware (B)** GPs. |
| Lab loop | 11 – 19 | Chosen batch, data append, **prospective Round-2 evaluation** of the frozen Round-1 model, retraining on Rounds 1 + 2, before/after comparison, validation of the best recipe. |
 
**Model.** `y = f(x) + b_oven + ε`: smooth recipe effect `f` (Matérn/RBF, ARD), shared oven-run offset `b_oven` (variance `sb2`, optional), noise `ε` (variance `sn2`). Targets are standardized with training rows only. Inputs are scaled to [0, 1] with fixed design ranges (no data leakage). Hyperparameters maximize the log marginal likelihood with random restarts (`CV_RESTARTS = 6`, `FINAL_RESTARTS = 40`, `SEED = 42`).
 
**Figure → output file** (written to `Report figures/`)
 
| Figure | File |
|---|---|
| Heteroscedastic vs. homoscedastic time slices | `gp_homoscedastic_vs_heteroscedastic_slices.pdf` |
| Retrained slices (Rounds 1 + 2) | `retrained_gp_homoscedastic_vs_heteroscedastic_slices.pdf` |
| Mean / variance / Delta GP surfaces | `auxiliary_gp_surfaces_time_baoh.pdf`, `…_time_water.pdf`, `…_baoh_water.pdf` |
| Retrained 2D landscapes | `retrained_gp_2d_landscapes.pdf` |
| Other PDFs (parity plots, leaderboards, replay, space-filling) | see the `Export … as high quality PDF` cells |
 
**Reproducibility notes.** Fixed seeds (`SEED = 42`; replay partitions are seeded). Optimizer restarts make results stable to ~3 decimals, not bit-identical across platforms/library versions. Pin your versions (below).
 
**Software environment.** Python **3.14**; numpy, pandas, scipy, scikit-learn, matplotlib, plotly, xgboost, jupyter . Export with `pip freeze > requirements.txt` or `conda env export --no-builds > environment.yml`.
 
---

 ### 6.3 Automated Rietveld Refinment Notebook
 
**File:** `notebooks/Rietveld_refinement_pipeline.ipynb`
**Purpose:** Carry out Rietveld Refinement on raw powder data `BT N BXSY.xy` to obtain Phase purity and composition
**Required libraries** pandas, openpyxl, pymatgen, mp-api, python-dotenv, and GSAS-II (must download externally)
**Inputs:** All `BT N BXSY.xy` files, the `inst_default.instprm` instrument parameter file, All `Phase_name.cif` CIFs for analyzed phases.
**Outputs:** per-sample `avg_Ln_AR`, `aspect_ratio` (mean), `Ln_median_AR`, N, SD, written to `data/tables/DescriptiveStats_*.csv`. 

 
## 7. Methods and provenance
 
- **Provenance chain:** synthesis () → XRD → GSAS-II → purity; SEM → ImageJ → ImageJ notebook-> `avg_Ln_AR` + Descriptive statistics → CSV → BO notebook → proposed batch → new synthesis. Round-2 conditions were proposed by the Round-1 model (joint q-NEI, q = 3) and measured **after** the proposal, so the Round-2 test is prospective.
- **Dates:** Round 1 **Oct-Nov-2026**, Round 2 **Dec-2026**. 
- **Who did what:** **[Synthesis - Klara Nybo Fischer (KNybF), ABH, EP.  XRD - Klara Nybo Fischer, ABH  Rietveld - ABH, SEM - KNyF, ABH, EP, ImageJ - ABH, BO-Modelling - ABH,EP, KE]**. Use [CRediT](https://credit.niso.org/) roles.
- **Instrument and software versions:** see 5.3, 5.4, 6.2.
- **Quality control:** run/recipe/batch IDs are checked for uniqueness; synthesis conditions agree between the original and sonicated datasets (asserted in code); oven-run labels cannot be reused across rounds (asserted in code).
 
---
 
## 8. FAIR statement
 
| Principle | How this repository addresses it |
|---|---|
| **F1** Persistent identifier | Each release is archived on Zenodo with a **DOI** **[TODO: add after first release]**. Cite the DOI, not the GitHub URL. |
| **F2** Rich metadata | This README, `CITATION.cff`, `.zenodo.json`/`codemeta.json` (title, authors with **ORCID**, description, keywords, licenses, funding, related publication). Variable-level metadata: [5.2](#52-run-level-tables-csv). |
| **F3** Metadata names the data | The README maps every file type to its folder, and `run_id` appears in every file name. |
| **F4** Indexed/searchable | Zenodo record + GitHub topics **[TODO: e.g. `bayesian-optimization`, `gaussian-process`, `barium-titanate`, `nanowires`, `xrd`, `rietveld`, `gsas-ii`, `sem`, `imagej`, `materials-informatics`, `fair-data`]**. |
| **A1** Retrievable by standard protocol | HTTPS (GitHub, Zenodo) with no login. |
| **A1.2** Authentication where needed | Not needed; all data are open. |
| **A2** Metadata persist | The Zenodo record keeps the metadata even if the GitHub repo is removed. |
| **I1** Formal, shared representation | Tables in **CSV (UTF-8, comma, header row, ISO units in column names)**; XRD as `.xy/.csv`; structures as **CIF**; ROIs as ImageJ `.zip`/`.roi` (documented open format); notebooks as `.ipynb`. |
| **I2** FAIR vocabularies | Compounds and methods are named with community identifiers: BaTiO₃ (ChEBI/PubChem/COD), Ba(OH)₂, X-ray diffraction, Rietveld refinement, scanning electron microscopy. Units follow SI/common practice (h, g, mL, °C, %). |
| **I3** Qualified references | Files are linked by `run_id`/`recipe_id`/`batch_id` ([4](#4-how-the-data-link-together)); related works linked via DOI in `CITATION.cff` (`references`).  |
| **R1** Richly described, accurate attributes | Data dictionary (5.2), instrument and software parameters (5.3–5.4), protocols in `data/protocols/`. |
| **R1.1** Clear license | **Data: CC BY 4.0** (`LICENSE-DATA`). **Code: MIT** (`LICENSE`). **[TODO: confirm]** |
| **R1.2** Detailed provenance | Section 7. |
| **R1.3** Community standards | Rietveld per GSAS-II practice; CIF for structures; CRediT roles; semantic-versioned releases. |
 
---
 
## 9. Known issues and limitations
 
- **Small sample.** 9 recipes in Round 1 (12 after Round 2). Replicate scatter is comparable to the effect size. Treat model comparisons as descriptive, not as definitive tests.
- **Oven runs are confounded with reaction time.** Each time level appears in only two oven runs, so time-dependent effects and oven-run offsets cannot be fully separated.
- **Variance and Delta GPs** are fitted to 9 recipe-level variances/shifts with one degree of freedom each, so there is no statistical support for recipe-dependent noise; they are a sensitivity analysis.
- **Original vs. sonicated** SEM analyses differ for several runs, so always state which one you use. Sonicated is recommended
- **Spreadsheet artefacts.** The original CSV has trailing rows without `run_id`, which the loader removes. Do not use the raw files without that filter.
- **Language/encoding.** A few notebook cells have Spanish markdown/comments. All CSVs are **UTF-8**.
- **`Report figures/` must exist** before the export cells run.
- **Run_id**
 
---
 
## 10. Citation, license, contact
 
**Please cite**
 
> **Bribiesca, A. ,  Pang, E. , Edelborg, K.** *Focused-optimization_BaTiO3_Needle-BO*. Zenodo - Github, **2026**. https://doi.org/10.5281/zenodo.24957810**
 
and the related article **[TODO: AI4Mat workshop paper / journal DOI]**. GitHub's "Cite this repository" button reads `CITATION.cff`.
 
**Licenses.** Data (`data/`, `outputs/`): **CC BY 4.0**. Code (`notebooks/`, scripts): **MIT**. **[TODO: confirm with co-authors/institution]**
 
**Funding / acknowledgements.** **We are grateful to faculty members and teaching assistants affiliated with AI4Materials discovery course that have guided us throughout the development of this project.**
 
**Contact.** **Arturo Bribiesca Hernández, arturobribieshdz@gmail.com, https://orcid.org/0009-0006-5923-441X, Danmarks Tekniske Universitet & Tec de Monterrey, EIC. 
 
**Contributing.** Corrections to data or metadata are welcome via pull request; please describe the source of the correction.
