# 🍷 Wine K-Means Clustering

Unsupervised machine learning project that applies **K-Means Clustering** to the classic Wine dataset to discover natural groupings among wines based on their chemical properties — without using any labels.

---

## 📌 Project Overview

This project explores whether K-Means can rediscover the 3 known wine categories purely from chemical features, using:

- **Elbow Method** to determine the optimal number of clusters
- **Silhouette Score** to evaluate cluster quality
- **Pairplot Visualization** to inspect cluster separation

---

## 📊 Dataset

**Wine Dataset** — UCI Machine Learning Repository  
178 samples | 13 chemical features | 3 original classes (used only for reference)

| Feature | Description |
|---|---|
| Alcohol | Alcohol percentage |
| Malic_Acid | Malic acid content |
| Ash | Ash content |
| Alcalinity_of_Ash | Alcalinity of ash |
| Magnesium | Magnesium level |
| Total_Phenols | Total phenols |
| Flavanoids | Flavanoid content |
| Nonflavanoid_Phenols | Non-flavanoid phenols |
| Proanthocyanins | Proanthocyanins |
| Color_Intensity | Color intensity |
| Hue | Hue |
| OD280_OD315 | OD280/OD315 of diluted wines |
| Proline | Proline content |

> The `Class` column was dropped before clustering since this is unsupervised learning.

---

## 🛠️ Tech Stack

- Python 3.x
- pandas, numpy
- scikit-learn (KMeans, silhouette_score)
- matplotlib, seaborn

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/FawadAhmad-bilal/wine-kmeans-clustering.git
cd wine-kmeans-clustering

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook wine_k-means_clustring.ipynb
```

---

## 📈 Results

| Metric | Value |
|---|---|
| Optimal Clusters (K) | 3 |
| Silhouette Score | ~0.57 |

The model successfully groups wines into 3 distinct clusters, closely matching the original 3 wine classes — demonstrating that chemical composition alone is a strong discriminator.

---

## 📁 Project Structure

```
wine-kmeans-clustering/
│
├── wine_k-means_clustring.ipynb   # Main notebook
├── requirements.txt               # Dependencies
└── README.md                      # Project documentation
```

---

## 🔍 Key Concepts Demonstrated

- Unsupervised learning with K-Means
- Choosing K using the Elbow Method
- Evaluating clusters with Silhouette Score
- Feature visualization with Seaborn Pairplot

---

## 👤 Author

**Fawad Ahmad**  
BSAI Student | University of Haripur  
GitHub: [@FawadAhmad-bilal](https://github.com/FawadAhmad-bilal)



