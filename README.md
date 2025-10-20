# 🛍️ Customer Segmentation Using K-Means

This project performs **customer segmentation** for a mall using **K-Means Clustering** in Python.  
It segments customers based on their **annual income** and **spending score**, helping businesses understand customer behavior.

---

## 📊 Project Overview

The dataset contains information about mall customers, including age, gender, annual income, and spending score.  
This project performs:
- Data exploration and preprocessing  
- Selecting relevant features for clustering  
- Determining optimal number of clusters using the elbow method  
- Training a K-Means clustering model  
- Visualizing customer segments and cluster centroids  

---

## 🧰 Tech Stack

- **Python 3**  
- **NumPy** — for numerical computations  
- **Pandas** — for data manipulation  
- **Matplotlib** — for plotting  
- **Seaborn** — for advanced visualizations  
- **Scikit-learn** — for machine learning and clustering  

---

## 📂 Dataset

- **File used:** `Mall_Customers.csv`  
- Columns include:
  - `CustomerID`: Unique customer identifier  
  - `Gender`: Male/Female  
  - `Age`: Customer age  
  - `Annual Income (k$)`: Annual income in thousand dollars  
  - `Spending Score (1-100)`: Spending score assigned by the mall  

You can find the dataset at [Mall Customers Dataset on Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

---

## 🚀 Features & Visualizations

1. **Data Exploration**  
   - View dataset head, info, statistical summary, and missing values  

2. **Feature Selection**  
   - Select `Annual Income` and `Spending Score` for clustering  

3. **Elbow Method**  
   - Determine optimal number of clusters (k) by plotting WCSS (Within-Cluster Sum of Squares)  
   📁 Output: `elbow_graph.png`

4. **K-Means Clustering**  
   - Train the model with the selected number of clusters  
   - Assign each customer to a cluster  

5. **Cluster Visualization**  
   - Scatter plot showing customer groups and centroids  
   📁 Output: `customer_groups.png`  

---

## ⚙️ How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/SNEH-17PATEL/Customer-Segmentation.git
cd Customer-Segmentation
```

### 2. Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 3. Add Dataset
Place the `Mall_Customers.csv` file in the project directory.
