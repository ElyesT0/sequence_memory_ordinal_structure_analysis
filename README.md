# Sequence Memory and Ordinal Structure Analysis

Analysis code accompanying the manuscript:

> **An ordinal Language of Thought supports human memory for regular sequences**  
> Elyès Tabbane, Santiago Figueira, Lucas Benjamin, Stanislas Dehaene, Fosca Al Roumi

This repository contains all code necessary to reproduce the statistical analyses and figures reported in the paper. The study investigates how the ordinal structure of sequences affects their encoding in short-term memory, across two behavioral experiments and using multiple sequence complexity measures.

---

## Repository structure

```
.
├── modules/                        # Python library (imported by notebooks)
│   ├── params.py                   # Constants, complexity dictionaries, sequence lists
│   ├── functions.py                # Core analysis and plotting functions
│   ├── complexity_measures.py      # Complexity measure implementations
│   ├── stats.py                    # Statistical test wrappers
│   ├── models.py                   # Model fitting utilities
│   ├── pre_processing.py           # Preprocessing pipeline — Experiment 2
│   ├── exp1_pre_processing.py      # Preprocessing pipeline — Experiment 1
│   └── two_experiments_preprocessing.py  # Merges both experiments into joint dataset
│
├── notebooks/
│   ├── main_analyses.ipynb         # Main statistical analyses and figures (Experiments 1 & 2)
│   ├── Sequence_learning_article_figures.ipynb  # Behavioral analyses and figure generation
│   └── memocrush_last_revision.ipynb            # Supplementary analyses
│
└── R_code/
    ├── model_comparison_error_bars.R         # Mixed-effects model comparison with bootstrap CIs
    ├── model_comparison_exp2_only_withBIC.R  # AIC/BIC model comparison (Experiment 2)
    └── model_comparison_exp2_only.R          # AIC model comparison (Experiment 2)
```

---

## Requirements

### Python

Python **3.9** is required (versions 3.10+ may cause parser errors with some data files).

Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn statsmodels pytz ipython jupyter
```

Or with conda:

```bash
conda create -n memocrush python=3.9
conda activate memocrush
pip install numpy pandas matplotlib seaborn scipy scikit-learn statsmodels pytz ipython jupyter
```

### R

R **≥ 4.0** is required. Install the following packages:

```r
install.packages(c("lme4", "MuMIn", "dplyr", "purrr", "tibble", "stringr", "ggplot2", "readr"))
```

---

## Data setup

Raw and processed data are not included in this repository. To reproduce the analyses, place your processed data files in a `data/` directory at the root of the repository, following this structure:

```
data/
├── raw/
│   ├── experiment-1/
│   │   └── 10h05_31032023_data.csv
│   └── experiment-2/
│       └── 20240416_15h50_memocrush_extension_pilote2_data.csv
└── processed/
    ├── experiment-1/
    ├── experiment-2/
    └── both/
        ├── 2024-08_22_complexity_dataset_BASE_only.csv
        └── 2024-08_22_complexity_dataset_EXT_only_REP.csv
```

Alternatively, set the `MEMOCRUSH_DATA_ROOT` environment variable to an existing data directory:

```bash
export MEMOCRUSH_DATA_ROOT=/path/to/your/data   # Python scripts
```

```r
Sys.setenv(MEMOCRUSH_DATA_ROOT = "/path/to/your/data")  # R scripts
```

Figures will be saved to a `figures/` directory relative to the notebook location. Create it before running:

```bash
mkdir -p notebooks/figures/supplementary_figures/heatmap/cropped
```

---

## Reproducing the analyses

### Step 1 — Preprocessing (optional)

If starting from raw data, run the preprocessing scripts in order:

```bash
# Experiment 1
python modules/exp1_pre_processing.py

# Experiment 2
python modules/pre_processing.py

# Merge both experiments
python modules/two_experiments_preprocessing.py
```

The preprocessing scripts apply exclusion criteria (token errors on every trial, experiment duration > threshold), compute Damerau-Levenshtein distances, assign Language of Thought complexity values, and save cleaned CSV files to `data/processed/`.

### Step 2 — Main analyses and figures (Python)

Open and run the notebooks in the following order:

| Notebook                                  | Contents                                                                                                           |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `main_analyses.ipynb`                     | Error rates, DL distances, pairwise Wilcoxon tests, interclick intervals, model comparison (AIC), all main figures |
| `Sequence_learning_article_figures.ipynb` | Behavioral analyses: chunking, response distributions, heatmaps, supplementary figures                             |
| `memocrush_last_revision.ipynb`           | Additional statistical analyses                                                                                    |

From the `notebooks/` directory:

```bash
jupyter notebook
```

### Step 3 — Mixed-effects model comparison (R)

Run from the repository root or `R_code/` directory:

```r
source("R_code/model_comparison_error_bars.R")       # Model comparison with bootstrap CIs
source("R_code/model_comparison_exp2_only_withBIC.R") # AIC/BIC comparison
```

---

## Complexity measures

The following sequence complexity measures are compared across all model comparison analyses:

| Measure                   | Description                                                   |
| ------------------------- | ------------------------------------------------------------- |
| LoT Complexity            | Language of Thought complexity (primary measure)              |
| Subjective Complexity     | Mean complexity ratings from an independent online experiment |
| Shannon Entropy           | Token-level entropy                                           |
| Shannon Entropy Bigram    | Bigram-level entropy                                          |
| Lempel-Ziv                | Lempel-Ziv compression complexity                             |
| Change Complexity         | Count of local transitions                                    |
| Algorithmic Complexity    | Approximation via compression                                 |
| Subsymmetries             | Count of symmetrical sub-patterns                             |
| Chunk Complexity (Local)  | Chunk-based complexity, local variant                         |
| Chunk Complexity (Global) | Chunk-based complexity, global variant                        |

---

## Contact

For questions about the code or data, please open an issue on this repository or contact the corresponding author.
