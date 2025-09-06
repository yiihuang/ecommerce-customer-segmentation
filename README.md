# E-Commerce Customer Segmentation

## Overview

E-commerce businesses face the challenge of effectively marketing to a diverse customer base with varying preferences, behaviors, and value to the business. Treating all customers with the same marketing approach results in inefficient resource allocation, reduced customer satisfaction, and missed revenue opportunities.

This project implements an unsupervised machine learning pipeline to segment e-commerce customers based on their purchasing behavior (RFM analysis - Recency, Frequency, Monetary value), enabling businesses to:

1. **Identify high-value customer segments** that contribute disproportionately to revenue
2. **Understand customer behavior patterns** across different segments
3. **Develop targeted marketing strategies** tailored to each segment's characteristics
4. **Optimize resource allocation** by focusing efforts on the most promising customer groups
5. **Improve customer retention** through personalized engagement strategies

## 📁 Project Structure

```
E-Commerce-Customer-Segmentation/
│
├── data/                                # Data storage directory
│   └── raw/                             # Raw, unprocessed data files
│       └── online_retail.xlsx           # Online retail transaction dataset
│
├── src/                                 # Source code modules
│   ├── __init__.py                      # Package initialization
│   ├── clustering.py                    # Customer clustering algorithms and methods
│   ├── config.py                        # Configuration management for the pipeline
│   ├── dashboard.py                     # Interactive dashboard for visualizing segments
│   ├── data_preprocessing.py            # Data cleaning and feature engineering
│   ├── dimensionality_reduction.py      # Dimensionality reduction techniques
│   ├── evaluation.py                    # Cluster evaluation metrics and analysis
│   ├── run_dashboard.py                 # Script to launch the interactive dashboard
│   └── visualization.py                 # Data and cluster visualization utilities
│
├── requirements.txt                     # Project dependencies
└── README.md                            # Project documentation
```

---

## 🔧 Setup and Installation Instructions

### 1. Install openpyxl global

```bash
pip install openpyxl
```

### 2. Create a virtual environment and activate it

```bash
python3.10 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```
---

## 🛠️ Step-by-Step Guide

### Step 1: Run the customer segmentation pipeline

```bash
streamlit run src/run_dashboard.py
```


> **Note:**  
> If you encounter issues with `openpyxl` (such as import errors or unexpected behavior), close the Streamlit application and reinstall `openpyxl`. Sometimes, even if `openpyxl` is present in the environment, errors may still occur. Reinstallation often resolves these issues.


This command will:
1. Load and preprocess the online retail data
2. Apply dimensionality reduction techniques
3. Perform customer clustering
4. Launch an interactive dashboard to visualize and analyze the customer segments

### Step 2: Explore the interactive dashboard

Once the dashboard is running, open your web browser and navigate to:

```
http://localhost:8050
```

The dashboard allows you to:
- View customer clusters in 2D/3D space
- Analyze segment characteristics
- Compare different clustering methods
- Explore segment profiles and behaviors


### 📚 Module Descriptions

### 🔄 `data_preprocessing.py`

This module handles data loading, cleaning, and feature engineering for customer segmentation:
- Loads the Online Retail dataset from Excel/CSV files
- Performs RFM (Recency, Frequency, Monetary) analysis on customer transactions
- Handles missing values, outliers, and data normalization
- Creates customer-level features for segmentation analysis

### 🧮 `dimensionality_reduction.py`

Reduces the dimensionality of customer features to facilitate visualization and improve clustering:
- Implements PCA (Principal Component Analysis) for linear dimensionality reduction
- Provides Kernel PCA for non-linear dimensionality reduction
- Includes MDS (Multidimensional Scaling) for distance-based dimensionality reduction
- Offers UMAP for preserving both local and global structure in lower dimensions

### 🔍 `clustering.py`

Implements various clustering algorithms to segment customers:
- K-means clustering for centroid-based segmentation
- DBSCAN for density-based clustering to identify segments of varying shapes
- Agglomerative clustering for hierarchical customer segmentation
- Includes methods to find optimal cluster numbers (elbow method, silhouette analysis)

### 📊 `visualization.py`

Provides visualization functions for exploring customer segments:
- 2D and 3D scatter plots of customer clusters
- Cluster profile visualization to understand segment characteristics
- Interactive plots for exploring segment differences
- Visualization of evaluation metrics for different clustering approaches

### 📈 `evaluation.py`

Contains methods to evaluate clustering quality and analyze segment characteristics:
- Calculates internal validation metrics (silhouette score, Davies-Bouldin index)
- Analyzes cluster profiles to understand segment behaviors
- Generates descriptive labels for each customer segment
- Compares different clustering approaches

### ⚙️ `config.py`

Manages configuration settings for the segmentation pipeline:
- Defines default parameters for data preprocessing, dimensionality reduction, and clustering
- Parses command-line arguments to customize the pipeline
- Provides a unified configuration interface for all modules

### 🖥️ `dashboard.py` and `run_dashboard.py`

Implements an interactive dashboard for exploring customer segments:
- Built with Plotly Dash for interactive visualizations
- Allows dynamic exploration of customer segments
- Provides insights into segment characteristics and behaviors
- `run_dashboard.py` serves as the entry point to launch the dashboard

---

## 📊 Results

The dimensionality reduction techniques, PCA and UMAP, effectively revealed underlying patterns in customer behavior by simplifying the dataset while preserving its structure. Clustering algorithms identified five meaningful customer segments, each characterized by distinct RFM (Recency, Frequency, Monetary) profiles. High-value loyal customers stood out as key revenue drivers, suggesting strong potential for loyalty programs and premium offerings. The analysis also uncovered at-risk and new high-potential customers, presenting opportunities for re-engagement and early-stage nurturing strategies. Overall, the segmentation was validated by strong internal evaluation metrics, confirming the robustness and business value of the identified customer groups.
