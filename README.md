[Uploading README.md…]()

# Airline Passenger Segmentation Using Clustering

## Project Overview

This project demonstrates airline passenger segmentation using two unsupervised machine learning algorithms: **Agglomerative Hierarchical Clustering** and **K-Means Clustering**.

A sample dataset of 200 passengers is generated in the notebook. Passengers are grouped using their **Age** and **AnnualSpending** values. The notebook visualizes the hierarchical clustering structure with a dendrogram, compares the two clustering results, and calculates silhouette scores.

## Dataset

The notebook creates a synthetic dataset containing 200 passenger records with the following columns:

| Column | Description |
|---|---|
| `PassengerID` | Unique passenger number |
| `TravelClass` | Economy, Business, or First Class |
| `Age` | Passenger age |
| `TravelFrequency` | Low, Medium, or High |
| `AnnualSpending` | Annual spending value |

**Clustering features:** `Age` and `AnnualSpending`.

> Note: The dataset is generated within the notebook using random values. It is not an imported real-world airline dataset.

## Algorithms Used

- **Agglomerative Hierarchical Clustering** — uses Ward linkage to group passengers hierarchically.
- **K-Means Clustering** — partitions passengers into five clusters.

Both algorithms are configured to produce **5 clusters**.

## Workflow

1. Import the required Python libraries.
2. Generate the sample passenger dataset.
3. Select `Age` and `AnnualSpending` as clustering features.
4. Standardize the selected features using `StandardScaler`.
5. Create a dendrogram using Ward linkage.
6. Apply Agglomerative Hierarchical Clustering.
7. Apply K-Means Clustering.
8. Visualize and compare the cluster assignments using scatter plots.
9. Calculate silhouette scores and display a cross-tabulation of the two algorithms' cluster assignments.

## Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## How to Run

1. Clone or download this repository.
2. Open `Aglomerative_project (1)(1).ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
3. Run the notebook cells from top to bottom.
4. Review the dendrogram, cluster visualizations, silhouette scores, and comparison table.

Install the required libraries if they are not already available:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

## Project Objective

The objective is to explore how clustering algorithms can group passengers according to age and annual spending, and to compare the resulting cluster patterns using visualizations and silhouette scores.

## Output

The notebook produces:

- A dendrogram showing hierarchical merging.
- A scatter plot of Agglomerative Clustering results.
- A scatter plot of K-Means results.
- Silhouette scores for both clustering results.
- A cross-tabulation comparing the two cluster assignments.

## Author

Add your name here.
