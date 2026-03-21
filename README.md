# Movie User Taste Clustering — Algorithm Comparison on 1M Ratings

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Clustering-orange?style=flat-square)
![Dataset](https://img.shields.io/badge/MovieLens-1M%20Ratings-purple?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)

> Unsupervised user segmentation on the **MovieLens 1M dataset** (1,000,209 ratings from 6,040 users). K-Means failed — here's why, and what Hierarchical Clustering found instead.

---

## The Problem

Streaming platforms and cinemas need to know *who their audience actually is* — not demographics, but taste profiles. Someone who rates War films and Documentaries highly has fundamentally different content needs than someone who prefers Drama and Romance. This project segments users by their rating behaviour to surface those hidden taste groups.

---

## Dataset

| Property | Detail |
|----------|--------|
| Source | MovieLens 1M (GroupLens Research) |
| Users | 6,040 |
| Movies rated | 3,706 (of 3,883 in dataset) |
| Total ratings | 1,000,209 |
| Key files | `ratings.dat`, `movies.dat`, `users.dat` |
| Features used | User-movie rating matrix (sparse), user demographics |

---

## What I Tried — and What Failed

This is an honest account of the algorithm journey. Showing *why* K-Means failed is more valuable than hiding it.

### Attempt 1: K-Means on PCA-reduced ratings matrix

```
Result:
cluster
0    6039
1       1
```

**Why it failed:** The MovieLens rating matrix is extremely sparse — most users rated fewer than 1% of all movies. After PCA reduction, the data collapsed into one dense cloud with a single outlier. K-Means, which assumes spherical equally-sized clusters, found one mega-cluster and one noise point. Completely useless for segmentation.

### Attempt 2: K-Means with k=3, k=4

Forced 3 and 4 clusters — one cluster was always just 1–2 users (pure outlier). Still not meaningful.

### Attempt 3: Hierarchical Clustering ✓

Builds a dendrogram (tree) from bottom up — does not assume equal-sized or spherical clusters. Better suited to sparse, imbalanced data.

### Attempt 4: DBSCAN

```
Result:
dbscan_cluster
-1    5105    ← noise
 0     933
 1       2
```

DBSCAN classified 85% of users as noise — the data is too sparse for density-based clustering to work well here.

**Winner: Hierarchical Clustering** — gave two interpretable, demographically distinct segments.

---

## Final Results — Hierarchical Clustering

| Segment | Size | Avg Age | Gender | Genre Preferences |
|---------|------|---------|--------|------------------|
| **Cluster 0** — Cinephile group | 1,155 (19%) | ~27 | ~78% male | Film-Noir, Documentaries, War — avoids Horror/Action |
| **Cluster 1** — Mainstream group | 4,884 (81%) | ~31 | ~70% male, 30% female | Drama, Romance, Film-Noir, War — higher ratings overall |

**Key finding:** Younger users skew toward niche, intellectual genres. Older users prefer mainstream story-driven content. The demographic correlation with genre preference is strong enough to be actionable for content targeting.

---

## Visualisations

**Elbow method — used to evaluate K-Means k values:**

![Elbow Chart](Elbow.png)

**Dendrogram — Hierarchical Clustering tree:**

![Dendrogram](dendogram.png)

**Heatmap — genre ratings per user cluster:**

![Heatmap](heatmap%28Movie%20user%29.png)

**PCA explained variance:**

![PCA Explained Variance](PCA%20Explained%20Variance.png)

---

## Run Locally

**1. Clone the repository**
```bash
git clone https://github.com/shree0156/Movie_User_Taste_Clustering.git
cd Movie_User_Taste_Clustering
```

**2. Download the MovieLens 1M dataset**

Download from [GroupLens](https://grouplens.org/datasets/movielens/1m/) and place the `.dat` files in the project directory.

**3. Install dependencies**
```bash
pip install pandas numpy scikit-learn matplotlib seaborn scipy jupyter
```

**4. Open the notebook**
```bash
jupyter notebook Movie_user_taste.ipynb
```

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.8+ |
| Clustering | K-Means, Agglomerative Hierarchical, DBSCAN (Scikit-learn) |
| Dimensionality reduction | PCA (Scikit-learn) |
| Data handling | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn, SciPy (dendrogram) |

---

## Key Design Decisions

**Why compare 3 algorithms instead of just running one?** Real ML projects don't succeed on the first try. K-Means is the default clustering choice — but sparse, high-dimensional data violates its assumptions. The comparison documents exactly why the algorithm choice matters, not just what the final answer was.

**Why PCA before clustering?** The raw user-movie matrix has 3,706 columns (one per movie). Most values are 0. PCA reduces this to a manageable number of components while preserving variance structure — making distance calculations in clustering meaningful rather than dominated by sparse zeros.

**Why not use DBSCAN as the final method despite its noise-handling advantage?** DBSCAN requires tuning `epsilon` (neighbourhood radius) and `min_samples`. On this dataset, any `epsilon` small enough to separate clusters labelled the majority of users as noise. The data density is simply too uniform for DBSCAN to find meaningful boundaries.

---

## Business Applications

| Segment | Recommendation Strategy |
|---------|------------------------|
| Cluster 0 (Cinephiles) | Recommend documentaries, classics, Film-Noir, international cinema |
| Cluster 1 (Mainstream) | Recommend popular dramas, romance, award-winning mainstream films |
| Both | Use cluster labels as features in a collaborative filtering model for better cold-start handling |

---

## Future Improvements

- [ ] Apply NMF (Non-negative Matrix Factorisation) — better suited for sparse rating matrices than PCA
- [ ] Use user demographics as additional clustering features
- [ ] Build a recommendation engine on top of the clusters
- [ ] Visualise cluster taste profiles as radar charts per genre

---

## Author

**Shreeja Maiya**

---

*If you found this useful, consider giving it a ⭐*
