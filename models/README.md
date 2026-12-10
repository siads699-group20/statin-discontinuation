# Models

The saved `.joblib` files in this folder are from **Phase 1 (prediction)** and are exploratory.

The **final model is the Phase 2 survey-weighted inference model** (`weighted_23`). It is fitted in `notebooks/p2_03_inference_model.ipynb`, and its results are in `results/inference/`:

- `inference_odds_ratios.csv`: adjusted odds ratios, 95% confidence intervals, and p-values
- `inference_odds_ratios_unweighted.csv`: the unweighted comparison model

The inference model is not saved as a file because its purpose is to estimate associations, not to make predictions.
