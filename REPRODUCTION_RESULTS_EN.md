# Actual-data reproduction results

Both models were retrained from the recovered research dataset. The saved outputs are newly calculated results, not copied paper scores.

| Model | Test n | MAE (mg/L) | RMSE (mg/L) | R² |
|---|---:|---:|---:|---:|
| XGBoost | 244 | 0.926035 | 1.227933 | 0.471521 |
| CNN1D | 244 | 1.004541 | 1.345232 | 0.365732 |

**All six test metrics match the paper when rounded to three decimal places.**

- XGBoost: 5,000 rounds actually trained; validation selected the first 1,914 trees.
- CNN1D: 1,000 epochs actually trained; validation selected epoch 49.
- Windows: 1,538 training, 249 validation, 244 test; 23 separate future forecasts.
- Data: 2,301 records, 23 stations; original CSV SHA-256 verified.

Original data SHA-256: `388a521d2153b8f037f29e5822953a3be6acc7194ac399763725b1163139237b`

See `results_water_quality/paper_reproduction_comparison.csv` for full-precision comparison with the recovered original execution. The notebooks contain the genuine cell outputs and plots from the new execution.

The recovered source code standardizes the four measurement channels only. It leaves missingness indicators and month sine/cosine unchanged; this implementation detail is explained alongside the manuscript's broader wording.
