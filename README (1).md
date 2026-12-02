# ML Capstone Project - US State House Values (ZHVI)

End-to-end machine learning project on the Zillow Home Value Index (ZHVI):
regression, classification and clustering.

## Project Goal
- **Regression:** predict California's monthly ZHVI from its past values (lags).
- **Classification:** predict whether a state's price is in its "High" range (top third) or not.
- **Clustering:** group all US states by their average price level and price volatility (K-Means).

## Data
- **Source:** Zillow Research - ZHVI, state level, monthly (<link to the exact page/file>).
- **Accessed:** <date>
- **Size:** ~320 monthly observations x 51 states (District of Columbia included).
- **Cleaning:** renamed date column, inner-gap interpolation per state, wide -> long (`melt`), removed duplicates, added `Year` and `Month`.
- **Clean data:** `data/zhvi_clean_long.csv` and `data/zhvi_clean_wide.csv`.

## Repository Structure
```
ML-Capstone-Project/
├── data/           # raw + cleaned data
├── notebooks/      # Colab/Jupyter notebook
├── results/        # figures (EDA, regression, confusion matrix, clustering)
├── README.md
└── project_report.pdf
```

## How to Run
1. Open the notebook in Google Colab: <Colab link, sharing = anyone with the link can view>.
2. Upload `ZHVI.csv` to `/content/` (or place it in `data/` and adjust the path).
3. Run all cells in order. Figures are saved to `results/`.

Local setup:
```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## Methodology Notes
- Time-based 80/20 split everywhere (no random split, since this is time-series data).
- Scaling is fit on training data only.
- Classification boundaries ("High" threshold per state) are computed from training data only.

## Results (fill after running)
| Task | Model | Key metrics |
|------|-------|-------------|
| Regression (California) | Linear Regression | RMSE = ..., R2 = ..., Naive RMSE = ... |
| Classification (all states) | Decision Tree | Accuracy = ..., Precision = ..., Recall = ... |
| Clustering (all states) | K-Means (k = ...) | Silhouette = ... |

## Report
See [`project_report.pdf`](project_report.pdf).
