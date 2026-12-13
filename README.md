# CSCI 3345 Final Project: Predicting Blockbusters and Testing Feature Robustness

Machine Learning, Fall 2026, Boston College.
Team: Devan Lary, Zhaoying Wu, Cherlin Polanco.

**Question.** Across feature sets, how well can a model predict whether a film is a blockbuster, and how quickly does performance degrade when features are removed or corrupted? We compare simple classifiers on a synthetic dataset (where the data-generating process is known) and a real dataset (TMDB).

A film is a *blockbuster* if `revenue > 3 x budget` **and** `revenue > $100M`.

## Data

Both datasets were downloaded from Kaggle and are included in `DATA/`.

| File | Source | Used by notebook |
|---|---|---|
| `DATA/movie_blockbusters.csv` | [What Makes a Movie a Blockbuster? 5,000 Films](https://www.kaggle.com/datasets/vedauv/what-makes-a-movie-a-blockbuster-5000-films) (synthetic) | Yes (primary dataset) |
| `DATA/tmdb_5000_movies.csv` | [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) (real) | Yes (real-data comparison) |
| `DATA/tmdb_5000_credits.csv` | same TMDB dataset | No (downloaded with the dataset, not used) |
| `DATA/readme.md`, `DATA/datasheet.md` | Kaggle documentation for the synthetic dataset | Reference only |

Preprocessing is described in the notebook (Section 1) and applied identically to both datasets. In short: TMDB is restricted to released films from 1980 onward with budget and revenue of at least $10,000 (4,803 rows down to 3,004) and mapped onto the synthetic schema. All scaling, encoding and imputation live inside scikit-learn pipelines, so they are fit on training rows only.

## How to reproduce the main results

Requirements: **Python 3.11 or newer** (`requirements.txt` asks for `pandas>=3.0`, which does not support older Python). We developed on Python 3.12.5. Run every command from the repository root, because the notebook reads and writes relative paths (`DATA/`, `results/`, `splits/`).

```bash
# 1. Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # macOS / Linux

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run all cells of the notebook (either way works)
jupyter nbconvert --to notebook --execute --inplace models.ipynb
#   or: jupyter notebook models.ipynb  ->  Kernel > Restart & Run All
```

A full run takes about 12 minutes on a 2-core machine (most of it is Experiments 2 and 3). It regenerates every file in `results/` and `splits/`. All random seeds are fixed (`SEED = 42`), so a rerun reproduces the committed results to floating-point precision.

**Test set.** The held-out test split is sealed. `RUN_TEST = False` in the first code cell, so the final cell does not touch it. For the final report, set `RUN_TEST = True` once and rerun the last cell.

Tested with: pandas 3.1.2, numpy 2.5.5, scikit-learn 1.10.0, scipy 1.18.1, matplotlib 3.11.2 (Python 3.13, clean virtual environment).

**Comparing the two datasets.** The synthetic data (13.5% blockbusters, known generating process) serves as a control for the real TMDB data (22.5% blockbusters). Because the rates differ, raw F1 is not comparable across datasets. Experiments 2 and 3 therefore also report F1 relative to the always-positive score, PR-AUC lift over chance (1.0 = chance), and a shuffled-label control that shows what "no signal" looks like for each dataset.

## Repository layout

```
DATA/            raw datasets and Kaggle documentation
splits/          saved row IDs for the fixed 60/20/20 train/val/test splits (both datasets)
results/         CSV tables and figures produced by the notebook
models.ipynb     the full pipeline: data, baselines, experiments
requirements.txt Python dependencies
report/          LaTeX source for the final report (CVPR template)
```

### Which notebook section produces which output

| Notebook section | Output in `results/` |
|---|---|
| 2. Baselines (pre-release features, validation set) | `baseline_synthetic_val.csv`, `seed_stability.csv` |
| 3. Feature-set ablation (initial) | `ablation_synthetic_val.csv`, `checkpoint_figures.png` |
| 5. Real-data comparison (TMDB, transfer, pooled) | `tmdb_val.csv` |
| 6. Preview of Experiment 2 | `exp2_preview_val.csv` |
| Experiment 1: feature-set ablation, repeated CV | `exp1_ablation_repeated_cv.csv` |
| Experiment 2: corrupted features (synthetic and TMDB; logistic regression, decision tree, random forest) | `exp2_perturbations.csv`, `exp2_noise_curve.png` |
| Control: shuffled labels (synthetic and TMDB; same three models) | `control_label_shuffle.csv` |
| Experiment 3: time shift (synthetic and TMDB; same three models) | `exp3_time_shift.csv` |
| 7. Sealed test evaluation | printed in the notebook only (not saved to a file) |

## Who is responsible for what

| Area | Files / notebook sections | Owner |
|---|---|---|
| Data loading, preprocessing, joining datasets | `DATA/`, `splits/`; Section 1, TMDB harmonization and pooled training in Section 5 | Devan Lary |
| Baselines and Experiment 1 | Sections 2 and 3; `results/baseline_*`, `results/ablation_*`, `results/exp1_*` | Cherlin Polanco |
| Failure analysis and Experiment 2 preview | Sections 4 and 6; `results/exp2_preview_val.csv` | Zhaoying Wu |
| Experiments 2 and 3 (full), sealed test run, final report | Experiment 2 and 3 sections, Section 7, `report/` | TODO: confirm assignment before submitting |
