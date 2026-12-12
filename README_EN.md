# Water-quality DO prediction: English notebook guide

`water_quality_XGBoost_CNN1D_detailed_EN.ipynb` provides English explanations and code comments for the XGBoost and CNN1D experiment. The Korean version is `water_quality_XGBoost_CNN1D_detailed.ipynb`.

The notebooks follow [the paper, Tab 4](https://docs.google.com/document/d/1MZfY9OTc3bA38tLOZPszZeF2kg5P12O3zINsayMVcfY/edit?tab=t.tj7gsee20ckd) and the recovered original experiment code. The original code and actual source data are now available; the earlier notice that they could not be located no longer applies.

## Included files and data provenance

- `data/water_quality_original.csv`: the original CSV bytes extracted from the recovered notebook, with 2,301 station–month records.
- `data/water_quality.csv`: the corresponding data with column names adapted to the annotated notebooks' input schema.
- `requirements_reproduction.txt`: packages pinned for the reproduction environment.
- `requirements.txt`: a general, unpinned dependency list.
- `results_water_quality/`: metrics, predictions, training histories, preprocessing settings, and selected model files written by execution.

Original source-data SHA-256:

```text
388a521d2153b8f037f29e5822953a3be6acc7194ac399763725b1163139237b
```

This hash identifies `water_quality_original.csv`. Column renaming changes the canonical CSV's bytes, so the same hash is not expected for `water_quality.csv`.

The recovered source notebooks are:

- `C:\Users\wndlr\Documents\Codex\2026-11-21\new-chat-5\outputs\water_quality_xgboost_DO_only_retrained.ipynb`
- `C:\Users\wndlr\Documents\Codex\2026-11-21\new-chat-5\outputs\water_quality_CNN1D_DO_only_retrained.ipynb`

The inherited data provenance attributes water-quality observations to MPCB PDF reports and monitoring web tables, and air temperature to NOAA NCEI GSOD. Recovering the source CSV does not independently audit those external source claims.

## Run the notebooks

Keep the notebook and the `data` directory together. From that folder, run:

```bash
python -m pip install -r requirements_reproduction.txt
python -m jupyter lab
```

Open the English or Korean notebook and run its cells from top to bottom. The default input is `data/water_quality.csv`. In Colab, upload the notebook and data under the same relative path; check the configuration cell before running. Different operating systems or package versions can affect exact numerical reproducibility.

The reproduction environment is Python 3.12.14, NumPy 2.5.4, pandas 3.0.1, matplotlib 3.11.2, XGBoost 3.4.1, and CPU PyTorch 2.14.1. The combined notebook uses native XGBoost and does not require scikit-learn for model training.

## Input data

One row represents one month at one station. Required canonical columns are `station_id`, `date`, `pH`, `DO`, `BOD`, and `air_temp`. DO and BOD are in mg/L; air temperature is in °C. Optional `river` and `district` columns are summary metadata rather than model inputs. `water_quality_input_template.csv` contains headers only and is not the supplied actual dataset.

The 2,301 records cover 23 stations from January 2017 to December 2025, with 107 distinct observed months. May 2020 is globally absent. The 75 source-conflict records are retained, following the original experiment's source selection. Do not remove them solely because they carry a conflict flag.

## Experiment and source-code details

Both models use the preceding 12 calendar months to predict one target: next-month DO. The 10 channels comprise pH, DO, BOD, air temperature, four original-missingness indicators, and month sine/cosine. Training target years are 2018–2023, validation is 2024, and testing is 2025. Earlier measured validation/test months can enter later input windows in rolling one-month-ahead evaluation.

To follow the recovered code precisely:

- Forward fill within each station for at most two months, then use pre-2024 medians.
- Standardize the **four measurement channels only**, using statistics from original pre-2024 observations. Missingness indicators and cyclic month encodings remain unchanged.
- Standardize the CNN's DO targets using the corresponding raw pre-2024 DO statistics.
- Use the **mean of training-window targets** for the training-mean baseline.

The paper's phrase “all inputs were standardized” is broader than the recovered implementation. The notebook distinguishes that wording from the actual four-variable transformation rather than silently treating them as identical.

XGBoost trains all 5,000 boosting rounds; CNN1D trains all 1,000 epochs. Select the number of trees and CNN checkpoint using 2024 validation RMSE, then evaluate 2025. The paper's reported 1,914 trees and epoch 49 are reference results, not forced selection values.

## Read the execution results

Inspect the notebooks' saved cell outputs and `results_water_quality/` for the actual rerun. In particular, review record/window checks, selected round and epoch, validation/test metrics, matched-baseline comparisons, and low-DO errors. The paper's reported scores are labeled separately and must not be substituted for newly computed results.

MAE and RMSE are in mg/L and lower is better; higher R² is better. Compare each baseline with both models on exactly the same available observations. Air temperature is not measured river water temperature, and TreeSHAP contributions do not establish environmental causation.
