# NHAB Single-Mutant Feature Selection and Screening

PLSR-based feature selection and inference pipeline for NHAB single-mutant acrylamide-tolerance prediction using **FFT-encoded AAindex physicochemical descriptors** and **ESM-derived zero-shot fitness scores**.

## Overview

This workflow integrates two complementary sequence representations under limited-data conditions:

- **AAindex physicochemical features**: Amino acid sequences encoded using AAindex1 descriptors and transformed via Fast Fourier Transform (FFT).
- **ESM-derived zero-shot fitness scores**: Evolutionary likelihood scores extracted from 16 pretrained ESM models (ESM-1, ESM-1b, ESM-1v, and ESM-2; wt-marginal scoring).
- **Hybrid AAindex + ESM representations**: Concatenation of selected FFT-AAindex blocks with greedy-selected ESM scores.
- **PLSR modeling**: Partial least squares regression trained in `log1p`-transformed response space and inverted via `expm1` for evaluation and variant ranking.

## Scripts

| File | Description |
| --- | --- |
| `FFT.py` | Encodes protein sequences using AAindex1 physicochemical properties and Fast Fourier Transform (FFT). |
| `aaindex_plsr_selection.py` | Greedy forward selection of 1–20 FFT-AAindex descriptors via five-fold CV PLSR. |
| `esm_plsr_selection.py` | Standalone greedy forward selection of 1–16 ESM zero-shot scores via five-fold CV PLSR. |
| `aaindex_ESM_pls.py` | Greedy ESM feature selection appended to each fixed AAindex subset from stage 1. |
| `prediction.py` | Inference on novel single-mutant sequences using a saved feature list and trained PLSR model. |

## Usage

Run scripts from inside `ML_Single_mutant/`:

```bash
# 1. Greedy FFT-AAindex feature selection
python aaindex_plsr_selection.py

# 2. Standalone greedy ESM feature selection baseline
python esm_plsr_selection.py

# 3. Hybrid AAindex + ESM feature selection
python aaindex_ESM_pls.py

# 4. Predict RRA for uncharacterized single-point variants
python prediction.py
```

The feature-selection scripts support CLI arguments (`--train_csv`, `--test_csv`, `--output_dir`, `--cv_splits`, etc.); run `python <script>.py --help` to view all options.

## Requirements

Install dependencies from the repository root:

```bash
pip install -r ../requirements.txt
```
