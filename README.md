# Dissertation_Suddhasvatta-Das

Combined repository for all works in the dissertation.

---

## Running Notebooks (Online & Offline)

All `.ipynb` notebooks in this repository work on both **Google Colab** and **local Jupyter** without any code changes. Every notebook starts with two standard setup cells:

| Cell | Purpose |
|------|---------|
| **Cell 1 — Install Dependencies** | Installs required packages via `subprocess` (works everywhere) |
| **Cell 2 — Platform Detection** | Detects Colab vs local, mounts Google Drive if online, creates a `RESULTS/` output folder, defines `pick_file()` |

### How file selection works

| Environment | Behaviour |
|-------------|-----------|
| **Google Colab** | A file-upload widget appears — click it to upload your file |
| **Local Jupyter** | A prompt asks you to paste the full path to the file, e.g. `/Users/you/project/Datasets/mapped-dataset-36-20.xlsx` |

### Where outputs are saved

All generated Excel reports, CSVs, and plots are written to a `RESULTS/` folder:

| Environment | `RESULTS/` location |
|-------------|---------------------|
| **Google Colab** | `MyDrive/RESULTS/` on your Google Drive |
| **Local Jupyter** | One level above the notebook's directory |

---

## Repository Structure

```
Dissertation_Suddhasvatta-Das/
├── Datasets/                          # Input datasets (3 sizes)
├── Common Metrics/
│   ├── Baseline/                      # BCPSO baseline results
│   │   ├── Value Driven Selector/
│   │   └── Value and Requirement Coverage Driven Selector/
│   └── Random/                        # Random selection baseline results
│       ├── Value Driven Selector/
│       └── Value and Requirement Coverage Driven Selector/
└── Sections/
    ├── CUMULATIVE REGRESSION TESTING IN AGILE/
    ├── Value Driven Selector/
    ├── Value and Requirement Coverage Driven Selector/
    ├── Avoiding Starvation in Agile Regression Testing/
    └── Efficient Value and Requirement Coverage Driven Selector/
```

### Dataset Size Convention

Result subfolders named `{N}-{M}` correspond to datasets with **N test cases** and **M requirements**. The dataset names **D1**, **D2**, and **D3** are used interchangeably with their folder names throughout this repository:

| Alias | Folder  | Dataset file                    |
|-------|---------|---------------------------------|
| **D2** | `36-20`   | `Datasets/mapped-dataset-36-20.xlsx`   |
| **D3** | `124-40`  | `Datasets/mapped-dataset-124-40.xlsx`  |
| **D1** | `248-80`  | `Datasets/mapped-dataset-248-80.xlsx`  |

---

## Execution Instructions

### 1. Datasets

No execution required. The `.xlsx` files in `Datasets/` are used directly as inputs by the notebooks and scripts in each section.

---

### 2. Common Metrics

#### Baseline — Value Driven Selector

```
Common Metrics/Baseline/Value Driven Selector/
├── Pipeline/
│   └── BCPSO Code.ipynb       ← run this
└── Results/
    ├── 36-20/
    ├── 124-40/
    └── 248-80/
```

Open and run `Pipeline/BCPSO Code.ipynb`. When prompted, select the relevant `mapped-dataset-{size}.xlsx` from `Datasets/`. The report (`BCPSO_Statistical_Analysis_Report.xlsx`) is written to `RESULTS/`.

#### Baseline — Value and Requirement Coverage Driven Selector

```
Common Metrics/Baseline/Value and Requirement Coverage Driven Selector/
├── Pipeline/
│   └── BCPSO Code.ipynb       ← run this
└── Results/
    ├── 36-20/
    ├── 124-40/
    └── 248-80/
```

Same as above — open and run `Pipeline/BCPSO Code.ipynb`.

#### Random — Value Driven Selector

```
Common Metrics/Random/Value Driven Selector/
├── Random Selecton Code.ipynb  ← run this
└── 36-20/ | 124-40/ | 248-80/
```

Open and run `Random Selecton Code.ipynb`. When prompted, select the relevant `mapped-dataset-{size}.xlsx`. The report is written to `RESULTS/`.

#### Random — Value and Requirement Coverage Driven Selector

```
Common Metrics/Random/Value and Requirement Coverage Driven Selector/
├── Results/
│   └── Random Selecton Code.ipynb  ← run this
└── Pipeline/
    ├── 36-20/
    ├── 124-40/
    └── 248-80/
```

Open and run `Results/Random Selecton Code.ipynb`. Same file-selection flow as above.

---

### 3. Sections

#### 3.1 CUMULATIVE REGRESSION TESTING IN AGILE

```
Sections/CUMULATIVE REGRESSION TESTING IN AGILE/
├── Pipeline/
│   ├── Pipeline.ipynb          ← main entry point
│   ├── Pipeline_AG.ipynb       ← aging variant entry point
│   ├── DRR.ipynb
│   └── MemLess.ipynb
├── Codes/                      ← individual algorithm implementations
│   ├── Aging.ipynb
│   ├── DRR.ipynb
│   ├── MemLess.ipynb
│   ├── Pipeline.ipynb
│   ├── RR.ipynb
│   └── WRR.ipynb
└── Results/
    ├── Results_D1.xlsx
    ├── Results_D2.xlsx
    ├── Results_D3.xlsx
    ├── Results_D1_Analysis.xlsx
    ├── Results_D2_Analysis.xlsx
    ├── Results_D3_Analysis_.xlsx
    └── RTW_Analysis.ipynb      ← run for analysis/visualisation
```

**To run the full pipeline:** Open `Pipeline/Pipeline.ipynb` (or `Pipeline_AG.ipynb` for the aging variant) and execute all cells. When prompted, select the relevant `mapped-dataset-{size}.xlsx`. The Excel report and `analysis.png` are written to `RESULTS/`.

**To run individual algorithms:** Open any notebook under `Codes/` independently. Each prompts for the dataset file on its own.

**To reproduce analysis:** Open `Results/RTW_Analysis.ipynb` after results files are populated. When prompted, select the `Results_Dx.xlsx` file to analyse. The analysis workbook is written to `RESULTS/`.

---

#### 3.2 Value Driven Selector

```
Sections/Value Driven Selector/
├── RTSGA/
│   ├── RTSGA Code.ipynb        ← run this
│   ├── 36-20/
│   ├── 124-40/
│   └── 248-80/
└── RTSGA-HC/
    ├── RTSGA-HC Code.ipynb     ← run this
    ├── 36-20/
    ├── 124-40/
    └── 248-80/
```

**RTSGA:** Open and run `RTSGA/RTSGA Code.ipynb`. When prompted, select the `mapped-dataset-{size}.xlsx`. If a `BCPSO_Statistical_Analysis_Report.xlsx` is found in `RESULTS/` it is loaded automatically for comparison; otherwise you will be prompted to select it. Reports are written to `RESULTS/`.

**RTSGA-HC:** Open and run `RTSGA-HC/RTSGA-HC Code.ipynb`. Same flow as RTSGA above.

---

#### 3.3 Value and Requirement Coverage Driven Selector

```
Sections/Value and Requirement Coverage Driven Selector/
└── Value and Requirement Coverage Driven Selector/
    ├── Pipelines/
    │   ├── NSGA-II 40-124 implementation.ipynb   ← for 124-40 dataset
    │   ├── NSGA-II 80-248 implementation.ipynb   ← for 248-80 dataset
    │   └── NSGA-II Results Comparison.ipynb      ← cross-dataset comparison
    └── Results/
        ├── 36-20/
        ├── 124-40/
        ├── 248-80/
        ├── Combined Results Comparison.ipynb     ← run for combined view
        └── combined_comparison_visualization.png
```

**Per dataset:**
- `124-40` dataset → run `Pipelines/NSGA-II 40-124 implementation.ipynb`. When prompted, select `mapped-dataset-124-40.xlsx`. Results and checkpoints are written to `RESULTS/`.
- `248-80` dataset → run `Pipelines/NSGA-II 80-248 implementation.ipynb`. When prompted, select `mapped-dataset-248-80.xlsx`.

**Cross-dataset comparison:** Run `Pipelines/NSGA-II Results Comparison.ipynb` or `Results/Combined Results Comparison.ipynb` after the per-dataset notebooks have completed. You will be prompted to select each of the 6 result files (BCPSO, NSGA-II, and Random Selection for both dataset sizes). Combined output is written to `RESULTS/`.

---

#### 3.4 Avoiding Starvation in Agile Regression Testing

```
Sections/Avoiding Starvation in Agile Regression Testing/
├── Pipelines/
│   ├── RTSGA/
│   │   ├── RTSGA Code.ipynb             ← run this
│   │   └── Summary_Statistics_RTSGA.ipynb
│   └── Hist-RTSGA/
│       ├── Hist_RTSGA.ipynb             ← run this
│       └── New_Reqs_Per_Cycle.ipynb
└── Results/
    ├── 36-20_SelectionHistory.xlsx
    ├── 124-40_SelectionHistory.xlsx
    ├── 248-80_SelectionHistory.xlsx
    └── BV,Req,Test Cov-{size}.pdf       ← generated output plots
```

**RTSGA variant:** Open and run `Pipelines/RTSGA/RTSGA Code.ipynb`. The dataset path is resolved automatically from the project folder structure (no manual file selection needed for this section). Then run `Summary_Statistics_RTSGA.ipynb` for summary statistics.

**Hist-RTSGA variant:** Open and run `Pipelines/Hist-RTSGA/Hist_RTSGA.ipynb`. Run `New_Reqs_Per_Cycle.ipynb` to compute new-requirement-per-cycle statistics.

Results (selection history `.xlsx` and coverage `.pdf` files) are written to `Results/`.

> **Note:** The `.pdf` output files in `Results/` contain the combined results for **RTSGA**, **History-aware RTSGA**, and **Random Selection** — all three are consolidated into a single PDF per dataset size.

---

#### 3.5 Efficient Value and Requirement Coverage Driven Selector

```
Sections/Efficient Value and Requirement Coverage Driven Selector/
├── Source Codes/
│   ├── NSGA-II-1.py
│   ├── NSGA-II-2.py
│   └── NSGA-II-3.py
├── Pipeline/
│   ├── pipeline_runner.py              ← main entry point
│   ├── result_accumulate.py
│   ├── generate_boxplots.py
│   ├── generate_descriptive_statistics.py
│   └── plot_results.py
└── Results/
    ├── experiment_results/
    │   ├── 36-20/
    │   ├── 124-40/
    │   └── 248-80/
    └── descriptive_statistics/
        ├── D1/
        └── D2/
```

**To run the full pipeline:**

```bash
cd "Sections/Efficient Value and Requirement Coverage Driven Selector/Pipeline"
python pipeline_runner.py
```

**To regenerate plots and statistics after results exist:**

```bash
python result_accumulate.py
python generate_boxplots.py
python generate_descriptive_statistics.py
python plot_results.py
```

Output is written to `Results/experiment_results/{size}/` (box plots and comparison plots) and `Results/descriptive_statistics/{D1|D2}/`.

---

## General Prerequisites

- Python 3.x
- Jupyter Notebook / JupyterLab (for `.ipynb` files)

Dependencies are installed automatically by Cell 1 of each notebook. To install manually:

```bash
pip install numpy pandas matplotlib seaborn scipy openpyxl jupyter
```

For the `Efficient Value and Requirement Coverage Driven Selector` Python scripts only:

```bash
pip install numpy pandas matplotlib seaborn scipy openpyxl
```
