# Student Engagement Profiles: All Clustering Families

240 synthetic student records, grouped with 8 algorithms.

## How to run
    pip install -r requirements.txt
    python algorithms/01_kmeans.py      (then 02, 03 ... 08)

Charts and labelled CSV files are saved in `results/`. Close each chart window to finish the script.

## Questions and answers
These questions are practice questions based on the slide, not the instructor's official wording.

**1. What is the goal?**
To group students with similar engagement, so that possible support needs can be explored.

**2. Which features are used, and why scale them?**
Attendance rate, assignment submission rate and platform sessions per week. They are scaled so that each has a similar influence.

**3. What are the families?**
- Centroid-based (K-Means, K-Medoids): each cluster has a center or representative point.
- Hierarchical (Agglomerative, Divisive): groups are merged step by step, or split step by step.
- Density-based (DBSCAN, HDBSCAN): clusters are dense areas; isolated points can be noise.
- Model-based (Gaussian Mixture): each point has a probability of belonging to each cluster.
- Graph-based (Spectral): similar points are connected in a graph, which is then partitioned.

**4. What were the results?**

| Algorithm | Clusters | Noise points | Silhouette |
|---|---|---|---|
| K-Means | 3 | 0 | 0.598 |
| K-Medoids | 3 | 0 | 0.598 |
| Agglomerative | 3 | 0 | 0.593 |
| Divisive | 3 | 0 | 0.597 |
| DBSCAN | 2 | 4 | 0.552 |
| HDBSCAN | 2 | 1 | 0.549 |
| Gaussian Mixture | 3 | 0 | 0.598 |
| Spectral | 3 | 0 | 0.598 |

For DBSCAN and HDBSCAN the score leaves out noise points.

**5. What are the three profiles (K-Means)?**
- Consistently engaged: high attendance (88%), submission (91%) and platform use (8.2 sessions).
- Attends but less active online: attendance 87%, but only 1.3 sessions and much lower submission (58%).
- Irregular participation: attendance 57%, submission 52%, 3.7 sessions.

**6. Why do DBSCAN and HDBSCAN differ?**
With these settings they find 2 dense areas: the consistently engaged students and, mostly, the other two profiles joined together. Different settings can give different results.

**7. Which algorithm is best here?**
K-Means is a good choice: it is simple, gives 3 clear profiles and ties for the highest score. K-Medoids, Gaussian Mixture and Spectral give the same grouping.

**8. What are the limitations?**
The data is synthetic. Clusters do not show causes or ability, and should not be used to label students.
