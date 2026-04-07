# F1 Driver Performance Analysis

A multi-question predictive analytics project on Formula 1 race data, built as a team project. Uses clustering, logistic regression, and classification models to answer four distinct business questions about driver performance.

## Research Questions

1. **What factors group drivers into similar seasonal performances?** (K-Means Clustering)
2. **Which factors influence a driver's chances of beating their teammate?** (Logistic Regression)
3. **What features influence the likelihood of a DNF?** (Classification)
4. **What factors affect a driver's likelihood of finishing top 10 after a sprint race?** (Classification)

## My Contribution — Question 1: Driver Seasonal Clustering

Merged six F1 datasets to build a per-driver, per-season feature set, then applied K-Means clustering to segment drivers into performance tiers.

**Features engineered:**
- Total season points and wins
- Race count, average finishing position
- DNF count
- Average qualifying position
- Average sprint race position

**Process:**
- Merged `driver_standings`, `races`, `results`, `drivers`, `qualifying`, and `sprint_results` CSVs
- Evaluated k=2 through k=6 using Silhouette Score — optimal at **k=5**
- Visualized cluster distributions via box plots across all key metrics

**Key findings:**
- Cluster 2 = elite performers: high wins, strong qualifying, low DNFs
- Clusters 3 & 4 = underperformers: high DNF rates, weak qualifying averages
- Strong qualifying and sprint performance are the clearest predictors of high seasonal rank

## Tech Stack

- Python, Pandas, NumPy
- Scikit-learn (KMeans, StandardScaler, silhouette_score)
- Matplotlib, Seaborn

## Files

| File | Description |
|---|---|
| `F1_Driver_Analysis.ipynb` | Full notebook: data merging, feature engineering, clustering, and visualization |
| `F1_Analysis_Presentation.pptx` | Team presentation covering all four research questions |

## Setup

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook F1_Driver_Analysis.ipynb
```

> **Note:** Requires the following CSV datasets in the same directory (available from the [Ergast F1 Dataset on Kaggle](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020)):
> `driver_standings.csv`, `races.csv`, `results.csv`, `drivers.csv`, `qualifying.csv`, `sprint_results.csv`, `status.csv`

## Team

Jack Bland, Riya Mathur, Sharon Olortegui, Harini Vujjini — IS-665, NJIT
