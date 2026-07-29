# Customer Segmentation using K-Means Clustering and Principal Component Analysis (PCA)

## Student Details

| Field | Details |
|--------|---------|
| **Author** | Megha Rajeev |
| **Registration Number** | 23MIM10047 |
| **Application Number** | IN26011193 |
| **Batch Number** | 1A |
| **Email ID** | megha.23mim10047@vitbhopal.ac.in |

---

## Objective

The objective of this project is to segment shopping mall customers into different groups based on their demographic characteristics and spending behavior using the **K-Means Clustering** algorithm. **Principal Component Analysis (PCA)** is used to reduce the dimensionality of the dataset and visualize the identified customer clusters in two dimensions for better interpretation.

---

## Dataset Link

**Mall Customer Segmentation Dataset**

https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python
> **Note:** The dataset is not included in this repository. Please download it from Kaggle using the above link.


---

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
  - LabelEncoder
  - StandardScaler
  - KMeans
  - PCA

---

## Methodology

1. Loaded the dataset using Pandas.
2. Performed data understanding and exploratory data analysis (EDA).
3. Checked for missing values and verified data quality.
4. Removed the **CustomerID** column as it does not contribute to customer segmentation.
5. Encoded the **Gender** feature using **LabelEncoder**.
6. Standardized all features using **StandardScaler**.
7. Applied the **Elbow Method** to determine the optimal number of clusters.
8. Trained the **K-Means Clustering** model using **K = 5**.
9. Assigned a cluster label to each customer.
10. Applied **Principal Component Analysis (PCA)** to reduce the dataset to two principal components.
11. Visualized the customer segments using scatter plots and PCA.

---

## Results

- The **Elbow Method** identified **K = 5** as the optimal number of customer clusters.
- Customers were successfully segmented into **five distinct groups**.
- Cluster Distribution:
  - **Cluster 0:** 39 Customers
  - **Cluster 1:** 29 Customers
  - **Cluster 2:** 43 Customers
  - **Cluster 3:** 54 Customers
  - **Cluster 4:** 35 Customers
- PCA successfully reduced the dataset to **two principal components**, making customer clusters easier to visualize.
- The generated customer segments can help businesses develop targeted marketing campaigns and personalized promotional strategies.

---

## Conclusion

This project successfully implemented **K-Means Clustering** to divide mall customers into five meaningful groups based on demographic information and spending behavior. The Elbow Method identified the optimal number of clusters, while PCA effectively reduced the dataset into two dimensions for clear visualization. These customer segments can support targeted marketing, customer profiling, and personalized promotional campaigns. One limitation of K-Means is that the number of clusters must be specified in advance and the algorithm is sensitive to outliers. An important advantage of PCA is its ability to reduce high-dimensional data while preserving most of the important information, making complex datasets easier to analyze and visualize.
