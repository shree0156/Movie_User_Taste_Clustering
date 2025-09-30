# Movie User Taste Clustering Project
## Objective
The goal of this project is to group movie viewers into clusters based on their rating patterns.
By applying unsupervised learning (clustering), we can uncover hidden audience segments such as:

Action & Sci-Fi fans
Romance & Drama lovers
Family/Animation watchers
Niche/Genre-specific groups

This kind of clustering can be useful for:

Personalized recommendations
Targeted marketing campaigns
Content planning by movie studios or streaming platforms

## Dataset
I have used the MovieLens 1M dataset, which contains:

**6,040** users
**3,883** movies (of which 3,706 were actually rated)
**1,000,209** ratings
The dataset has 3 key files:

**ratings.dat** → user ratings for movies
**movies.dat** → movie details (title, genres)
**users.dat** → user demographics (age, gender, occupation, zip) 

## Method
Have used **Dimensionality Reduction (PCA)** and **K-Means Clustering**
But I got Cluster distribution as:
 cluster
0    6039
1       1

- This is not a meaningful segmentation — it’s basically **one big group** with an **outlier.**

Hence I tried with k=3, k=4 and got 3 and $ distinct clusters with outlier as one cluster, which I ignored.

Later I also tried with 
**Clustering with Hierarchical & DBSCAN**
1. Hierarchical Clustering (Agglomerative)
Builds a tree of clusters (dendrogram).
Does not assume equal-sized clusters.
Can reveal natural groupings in the data.

3. DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
Groups users based on density of ratings.
Labels users in low-density areas as noise (-1) instead of forcing them into a cluster.
Very useful for sparse and imbalanced data like MovieLens.

I got the following results:
1. Hierarchical Clustering distribution:

hier_cluster
1    4884
0    1155
2       1
 and
 
2. DBSCAN distribution:

dbscan_cluster
-1    5105
 0     933
 1       2

## Final Insights: User Segments
Using Hierarchical Clustering, we discovered two meaningful user groups:

**Cluster 0** (≈ 1,155 users, 19%)
Demographics: Younger (avg age ≈ 27), mostly male (~78%)
Preferences:
Likes niche categories: Film-Noir, Documentaries, War films
Less enthusiastic about Horror and Action
Interpretation: More "cinephile-style" users who enjoy unique, intellectual, or historical genres
**Cluster 1** (≈ 4,884 users, 81%)
Demographics: Older (avg age ≈ 31), still male-heavy but more balanced (~70% male, 30% female)

### Preferences:
Strong preference for **Drama** and **Romance**
Still enjoys **Film-Noir** and **War**
Overall higher ratings across genres
- Interpretation: Broader audience segment, enjoys mainstream story-driven genres like Drama & Romance

### Conclusion
Cluster 0 → Younger, niche-taste movie fans
Cluster 1 → Older, mainstream movie fans
This segmentation can help in recommendation systems:

Cluster 0: recommend documentaries, classics, niche genres
Cluster 1: recommend popular dramas, romances, and mainstream films
