# K-Means Clustering

This folder contains a practical implementation of **K-Means clustering** for mall customer segmentation.

The experiment groups customers according to their:

- Annual Income
- Spending Score

The main goal is to understand how K-Means forms clusters, calculates centroids, measures WCSS, and uses the Elbow Method to select a suitable number of clusters.

## Files

```text
kmeans/
│
├── README.md
├── kmeans_customer_segmentation_github.ipynb
└── Mall_Customers.csv
```

| File | Purpose |
|---|---|
| `kmeans_customer_segmentation_github.ipynb` | Complete K-Means experiment with code, outputs, graphs, and interpretation |
| `Mall_Customers.csv` | Dataset used for customer segmentation |
| `README.md` | Overview and instructions for this folder |

## Concepts Covered

- Unsupervised Machine Learning
- Clustering
- K-Means Algorithm
- Euclidean Distance
- Cluster Assignment
- Centroid Calculation
- Convergence
- WCSS / Inertia
- Elbow Method
- Customer Segmentation

## Experiment Workflow

```text
Load Dataset
      ↓
Inspect Data
      ↓
Select Features
      ↓
Visualize Original Data
      ↓
Calculate WCSS for K = 1 to 10
      ↓
Plot the Elbow Curve
      ↓
Select K = 5
      ↓
Train the Final K-Means Model
      ↓
Visualize Clusters and Centroids
      ↓
Interpret Customer Segments
```

## Dataset Features

The original dataset contains:

- Customer ID
- Gender
- Age
- Annual Income
- Spending Score

For this experiment, two numerical features are selected:

```python
X = df[
    [
        "Annual Income (k$)",
        "Spending Score (1-100)",
    ]
]
```

These features make it possible to visualize customer groups in two dimensions.

## Elbow Method

K-Means is tested for values of `K` from 1 to 10.

For each value, the model calculates WCSS:

```python
wcss = []

for k in range(1, 11):
    model = KMeans(
        n_clusters=k,
        random_state=42,
        n_init=10,
    )

    model.fit(X)
    wcss.append(model.inertia_)
```

The WCSS decreases as the number of clusters increases. The elbow in the graph appears around `K = 5`, so five clusters are used in the final model.

## Final Customer Segments

The five centroid regions can be interpreted as:

| Segment | General Interpretation |
|---|---|
| 1 | Medium-income, average-spending customers |
| 2 | High-income, high-spending customers |
| 3 | Low-income, high-spending customers |
| 4 | High-income, low-spending customers |
| 5 | Low-income, low-spending customers |

> Cluster numbers are arbitrary identifiers. Their meaning comes from the centroid coordinates and customer characteristics.

## Requirements

Install the required packages:

```bash
pip install pandas matplotlib scikit-learn jupyter
```

## How to Run

1. Keep `Mall_Customers.csv` in the same folder as the notebook.
2. Open a terminal inside this folder.
3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open:

```text
kmeans_customer_segmentation_github.ipynb
```

5. Run all cells from top to bottom.

## Key Learning

This experiment demonstrates that K-Means:

- Groups unlabeled numerical data into clusters
- Assigns each point to its nearest centroid
- Updates centroids using the mean of assigned points
- Repeats until the assignments stabilize
- Attempts to minimize WCSS
- Requires the number of clusters to be selected in advance

## Notebook

Open the complete experiment:

[`kmeans_customer_segmentation_github.ipynb`](./kmeans_customer_segmentation_github.ipynb)
