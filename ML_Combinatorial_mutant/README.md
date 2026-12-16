# NHAB Combinatorial-Mutant Model Screening and Prediction

Machine learning workflow for benchmarking 14 regression algorithms, performing model-specific FFT-AAindex and ESM feature selection, and conducting large-scale virtual screening of NHAB combinatorial variants.

## Scripts

| File | Description |
| --- | --- |
| `FFT.py` | Encodes protein sequences using AAindex1 physicochemical properties and Fast Fourier Transform (FFT). |
| `AAindex_model_screening.py` | Benchmarks 14 regression algorithms with five-fold CV greedy selection of 1–8 FFT-AAindex descriptors. |
| `AAindex_esm_screening.py` | Evaluates greedy addition of 1–16 sequence-level ESM zero-shot scores onto each cached AAindex subset. |
| `prediction.py` | Memory-efficient batch prediction and summary analysis for large combinatorial sequence spaces. |

## Models and Evaluation

- **Sequence features**: FFT-encoded AAindex1 descriptors (566 candidates) and 16 sequence-level ESM zero-shot scores.
- **Regression models (14)**: Linear Regression, Ridge, Lasso, ElasticNet, Bayesian Ridge, Huber Regressor, PLSR, SVR, KNN, Decision Tree, Random Forest, Extra Trees, AdaBoost, and Gradient Boosting Regressor (GBR).
- **Response scaling & metrics**: Trained on `log1p`-transformed RRA and evaluated on the original scale via `expm1` using R², Spearman's ρ, RMSE, and five-fold CV MSE.

## Usage

Run scripts from inside `ML_Combinatorial_mutant/`:

```bash
# 1. Model-wise FFT-AAindex greedy selection
python AAindex_model_screening.py

# 2. Nested greedy ESM augmentation on top of stage 1 AAindex subsets
python AAindex_esm_screening.py

# 3. Batch virtual screening using the selected model (default: 3-descriptor GBR)
python prediction.py
```

## Requirements

Install dependencies from the repository root:

```bash
pip install -r ../requirements.txt
```
