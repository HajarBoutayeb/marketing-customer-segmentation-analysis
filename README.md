# 📊 Customer Analytics Segmentation Project

## 🧠 Overview

This project focuses on **customer segmentation** using data analysis and machine learning techniques.
The goal is to group customers into meaningful segments based on behavior and characteristics.

---

## 🎯 Objectives

* Perform Exploratory Data Analysis (EDA)
* Preprocess and transform data
* Apply clustering algorithms
* Extract actionable business insights

---

## 📁 Dataset

Includes:

* Minutes watched
* Customer Lifetime Value (CLV)
* Acquisition channel
* Region

---

## ⚙️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* SciPy

---

## 🔍 Project Workflow

### 1. Exploratory Data Analysis

* Missing values handling
* Correlation analysis
* Data visualization

📌 Correlation Heatmap:
![Correlation Heatmap](visuals/corr.png)

📌 Scatter Plot:
![Scatter Plot](visuals/scatter.png)

---

### 2. Feature Engineering

* One-hot encoding of categorical variables (`channel`, `region`)
* Feature renaming for clarity

---

### 3. Data Preprocessing

* Standardization using `StandardScaler`

---

### 4. Clustering

#### 🔹 Hierarchical Clustering

* Ward method
* Dendrogram visualization

📌 Dendrogram:
![Hierarchical Clustering](visuals/hierarchical.png)

---

#### 🔹 K-Means Clustering

* Elbow Method used to find optimal clusters

📌 Elbow Method:
![Elbow Method](visuals/line_chart.png)

---

## Clustering Methods
- Hierarchical Clustering (Ward method)
- K-Means Clustering
- Principal Component Analysis (PCA)
- Gaussian Mixture Model (GMM) with 4 components

The final customer segmentation was generated using GMM on PCA-transformed features and exported to CSV for further analysis in Power BI.

## 📊 Results

* Customers segmented into groups
* Segment profiles created
* Distribution analysis performed
* Final segmentation: 3,834 customers; GMM segment sizes: 1,979, 902, 548 and 405.

---

## 🚀 Key Insights

* Customer behavior varies significantly by channel
* High-value segments identified
* Regional differences impact engagement

---

## 💡 Future Improvements

* Build dashboard (Power BI / Streamlit)

---

## 👩‍💻 Author

**Hajar Boutayeb**
Junior Data Scientist / AI Engineer — Master's in Data Science & Big Data (FSBM, Casablanca)

---

## ⭐ If you like this project, don’t forget to star the repo!
