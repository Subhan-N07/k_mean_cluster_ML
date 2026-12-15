# Unsupervised Clustering: K-Means vs. DBSCAN

This project demonstrates and compares two popular unsupervised machine learning clustering algorithms—**K-Means** and **DBSCAN**—using synthetic datasets generated with `scikit-learn`. It highlights how K-Means performs on spherical clusters (with Elbow Method optimization) versus how density-based clustering (DBSCAN) handles non-linear, crescent-shaped data.

## 📋 Table of Contents
- [Overview](#overview)
- [Features & Workflow](#features--workflow)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Key Takeaways](#key-takeaways)

## 🔍 Overview
Clustering algorithms group similar data points together without labeled outcomes. However, different algorithms make different geometric assumptions about the data:
1. **Blobs Dataset (`make_blobs`)**: Tests **K-Means** on well-separated, isotropic Gaussian blobs and determines the optimal cluster count ($k$) using the **Elbow Method**.
2. **Moons Dataset (`make_moons`)**: Compares **K-Means** against **DBSCAN** on two interleaving half-circles to demonstrate the limitations of centroid-based clustering on complex, non-convex shapes.

## ✨ Features & Workflow
- **Data Generation**: Uses `make_blobs` (500 samples, 3 centers) and `make_moons` (500 samples, noise = `0.05`) with `random_state=42` for reproducibility.
- **Feature Scaling**: Standardizes features using `StandardScaler` prior to distance-based clustering.
- **Elbow Method Optimization**: Evaluates K-Means inertia across $k \in [1, 10]$ and plots the curve to identify the optimal elbow point ($k=3$).
- **Algorithm Comparison**: Fits both `KMeans(n_clusters=2)` and `DBSCAN(eps=0.3, min_samples=5)` on the scaled moons dataset.
- **Visualizations**: Generates scatter plots using `seaborn` and `matplotlib` to visually inspect cluster assignments.

## 🛠️ Technologies Used
- **Python 3.x**
- **Pandas** – Data manipulation and structuring
- **Scikit-Learn** – Synthetic dataset generation, preprocessing (`StandardScaler`), and clustering models (`KMeans`, `DBSCAN`)
- **Matplotlib & Seaborn** – Data visualization and inertia/cluster plotting


