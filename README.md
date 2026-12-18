# Country Clustering with K-Means

Which countries need aid the most? This exercise groups 167 countries by socio-economic and health indicators with K-Means, as a basis for deciding where an NGO (HELP International) should focus its funding.

## Tools

Python · pandas · scikit-learn (StandardScaler, PCA, KMeans, silhouette / Calinski-Harabasz / Davies-Bouldin) · matplotlib · seaborn · plotly

## Data

[Unsupervised Learning on Country Data – Kaggle](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data/data) (`Country-data.csv`): 167 countries, 9 numeric features (child mortality, exports, health spending, imports, income, inflation, life expectancy, fertility, GDP per capita). No missing values, no duplicates. The data is not stored in this repo: download it into `data/` to run the notebook.

## Approach

1. Checked missing values, duplicates and outliers (boxplots). Extreme values were kept, because they are real countries and part of the signal.
2. Standardized all features and reduced them to 3 principal components (73.34% of the variance).
3. Compared k = 2–10 with silhouette, Calinski-Harabasz, Davies-Bouldin and the elbow method (K-Means with `n_init=50`, `random_state=42`).
4. Fitted K-Means with k = 2, profiled each cluster with the median of the original features, and mapped the clusters on a world choropleth.

## Results

| Metric (k = 2) | Value |
|---|---|
| Silhouette | ≈ 0.36 (highest of k = 2–10) |
| Calinski-Harabasz | ≈ 124 (highest of k = 2–10) |
| Davies-Bouldin | ≈ 1.07 |

Values are read from the metric plots in the notebook.

| Median per cluster | Cluster 0: needs aid (71 countries) | Cluster 1 (96 countries) |
|---|---|---|
| Child mortality (per 1,000) | 62.6 | 10.2 |
| Life expectancy (years) | 63.8 | 76.4 |
| Fertility (children per woman) | 4.4 | 1.9 |
| Income (USD) | 2,690 | 17,250 |
| GDP per capita (USD) | 1,200 | 5,645 |
| Inflation (%) | 6.8 | 3.2 |
| Health spending (% of GDP) | 5.2 | 7.1 |

**Main finding:** Cluster 0 (71 countries) is worse on every health and economic indicator: about six times the child mortality and one sixth of the income of Cluster 1. These are the priority countries for aid.

## Known limitations

- The cluster structure is weak (best silhouette ≈ 0.36). Countries form a continuous spectrum rather than clearly separated groups.
- k = 2 only separates "needs aid" from "does not". Cluster 1 mixes middle- and high-income countries.
- 71 priority countries are too many for one aid programme. A next step is to rank countries within Cluster 0 (e.g. by child mortality).
- Extreme values were kept but not transformed. K-Means is sensitive to them; a log transform of skewed features (income, GDP per capita) is worth testing.
- The choropleth map is a Plotly figure and does not render on GitHub.

## Project structure

```
country-clustering-kmeans/
├── README.md
├── .gitignore
└── notebooks/
    └── country_clustering_kmeans.ipynb
```

## Course info

Data Mining Project, Universitas Airlangga. Individual exercise.