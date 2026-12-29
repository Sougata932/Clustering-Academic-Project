# Cereal Product Segmentation for Nutritional Strategy

## Problem Statement
Breakfast cereal manufacturers need a data-driven view of how their products are positioned nutritionally. This project uses unsupervised machine learning to group 74 cereals by calories, protein, fat, sugars, and vitamins and minerals, then translates those groups into product and marketing recommendations.

## Repository Contents
| File | Description |
|---|---|
| `cereal.csv` | Original dataset |
| `01_KMeans_Clustering.ipynb` | Partitional clustering |
| `02_Hierarchical_Clustering.ipynb` | Agglomerative clustering and dendrograms |
| `03_DBSCAN_Clustering.ipynb` | Density-based clustering and outlier detection |
| `CONCLUSION.md` | Conclusions and business recommendations |

## Tools Used
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn and Jupyter Notebook.

## Methodology
1. **Data inspection:** Checked data types, missing values, duplicates and summary statistics.
2. **Data cleaning:** Treated one impossible sugar value of -1, for Quaker Oatmeal, as missing and replaced it with the median.
3. **Feature preparation:** Separated cereal name and manufacturer from the five numerical features, then standardised the features with StandardScaler.
4. **K-Means:** Evaluated k from 2 to 10 and selected k = 6 using inertia and silhouette score.
5. **Hierarchical clustering:** Computed Euclidean distances, built a Ward dendrogram and cut it at six clusters.
6. **DBSCAN:** Used a k-distance graph and parameter comparison to select eps = 1.5 and Min_Samples = 5.
7. **Visualisation and profiling:** Projected the results onto two principal components and compared cluster averages, standard deviations and manufacturer distribution.

## Additional Work Beyond the Prescribed Workflow
- **Invalid value treatment:** Identified a hidden missing value that a standard null check does not detect.
- **Extended exploratory analysis:** Added histograms, box plots and a correlation heatmap.
- **Davies-Bouldin index:** Used as a second quality measure for K-Means.
- **Medoid profiling:** Identified a real representative product for each K-Means cluster.
- **Linkage comparison:** Compared Complete linkage with Ward linkage.
- **Agreement measurement:** Quantified the similarity of K-Means and Ward results with the adjusted Rand index.
- **Sensitivity analysis:** Tested several DBSCAN parameter combinations.

## Summary of Findings
| K-Means segment | Products | Calories | Protein g | Fat g | Sugars g | Vitamins |
|---|---|---|---|---|---|---|
| High Sugar | 22 | 112 | 1.7 | 0.8 | 11.8 | 25 |
| Light, Low Fat and Low Sugar | 22 | 100 | 2.4 | 0.3 | 3.4 | 22 |
| High Protein | 8 | 95 | 4.6 | 1.3 | 4.5 | 22 |
| Highly Fortified | 6 | 117 | 2.7 | 0.8 | 6.3 | 100 |
| Very Low Calorie | 4 | 58 | 2.3 | 0.0 | 0.0 | 6 |
| Energy Dense | 12 | 122 | 2.7 | 2.5 | 8.3 | 23 |

- The silhouette score of 0.34 for K-Means shows that the segments overlap. They are useful groupings rather than sharply separated categories.
- Ward clustering scored 0.29 and showed an adjusted Rand index of 0.65 against K-Means, indicating reasonably good agreement.
- DBSCAN found one dense mainstream group of 59 products and marked 15 atypical products as noise.
- The first two principal components explain 62.7% of the variation, so the two-dimensional plots are a partial view.

## How to Run
1. Install the libraries: `pip install pandas numpy matplotlib seaborn scipy scikit-learn notebook`
2. Keep `cereal.csv` in the same folder as the notebooks.
3. Open each notebook and run all cells.

## Limitations
- The problem statement describes values per 100 g, but their magnitude suggests they are per serving. This should be verified with the data source before comparing products by weight.
- The dataset is small and excludes fibre, sodium, price and sales information.
