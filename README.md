# Machine Learning Workflows for NHAB Acrylamide-Tolerance Engineering

Source code accompanying the study **"Machine Learning-Guided Combinatorial Engineering of Nitrile Hydratase for Enhanced Acrylamide Tolerance and High-Titer Production"**.

This repository provides the Python implementation of the two-stage machine learning workflows used to engineer nitrile hydratase **NHAB** (thermostabilized *Bordetella petrii* DSM 12804 NHase variant A6M/B4M) for enhanced acrylamide tolerance.

## Repository Structure

```text
NHAB/
├── README.md
├── requirements.txt
├── ML_Single_mutant/
│   ├── README.md
│   ├── FFT.py
│   ├── aaindex_plsr_selection.py
│   ├── esm_plsr_selection.py
│   ├── aaindex_ESM_pls.py
│   └── prediction.py
└── ML_Combinatorial_mutant/
    ├── README.md
    ├── FFT.py
    ├── AAindex_model_screening.py
    ├── AAindex_esm_screening.py
    └── prediction.py
```

## Overview of Workflows

### 1. Single-Mutant Modeling and Screening (`ML_Single_mutant/`)
- **`FFT.py`**: Encodes amino acid sequences using AAindex1 physicochemical indices and Fast Fourier Transform (FFT) magnitude spectra.
- **`aaindex_plsr_selection.py`**: Performs five-fold cross-validated greedy forward selection of FFT-encoded AAindex descriptors (1–20 descriptors) with partial least squares regression (PLSR).
- **`esm_plsr_selection.py`**: Performs standalone greedy forward selection across 16 pretrained ESM zero-shot fitness scores using PLSR.
- **`aaindex_ESM_pls.py`**: Integrates selected FFT-AAindex descriptors with greedy-selected ESM zero-shot scores in a hybrid PLSR framework.
- **`prediction.py`**: Applies a trained hybrid PLSR model (e.g., `MONM990101` + selected ESM scores) to predict relative residual activity (RRA) for uncharacterized single-point variants.

See [`ML_Single_mutant/README.md`](ML_Single_mutant/README.md) for script details and usage.

### 2. Combinatorial-Mutant Modeling and Virtual Screening (`ML_Combinatorial_mutant/`)
- **`FFT.py`**: Shared FFT-based AAindex sequence encoder.
- **`AAindex_model_screening.py`**: Benchmarks 14 scikit-learn regression algorithms with model-specific five-fold cross-validated greedy selection of 1–8 FFT-AAindex descriptors (selecting the three-descriptor Gradient Boosting Regressor using `TANS770107`, `GEIM800111`, and `PALJ810105`).
- **`AAindex_esm_screening.py`**: Evaluates sequential addition of 1–16 sequence-level ESM zero-shot scores on top of each fixed AAindex subset across all 14 regressors.
- **`prediction.py`**: Performs memory-efficient batch inference over large combinatorial sequence spaces (global screening and scaffold-focused screening) using a trained model.

See [`ML_Combinatorial_mutant/README.md`](ML_Combinatorial_mutant/README.md) for script details and usage.

## Installation

Python 3.9+ is recommended. Install dependencies via:

```bash
pip install -r requirements.txt
```

## Modeling Note

All regression models are fitted in `log1p`-transformed response space (`y = ln(1 + f)`) and transformed back to the original RRA scale via `expm1` for evaluation and variant ranking.
