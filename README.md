# 🛍️ Customer Segmentation Using K-Means Clustering

## 📌 Project Overview

This project uses Machine Learning to segment retail store customers based on their annual income and spending behaviour using the K-Means Clustering algorithm.

## 🎯 Objective

To group customers into different segments based on their purchasing behaviour and help businesses understand their customers better.

## 📂 Dataset

Mall Customer Dataset from Kaggle.

Dataset contains:
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 🤖 Algorithm Used

K-Means Clustering (Unsupervised Machine Learning).

## ⚙️ Project Workflow

1. Import required libraries.
2. Load the Mall Customer dataset.
3. Explore the dataset.
4. Select Annual Income and Spending Score.
5. Standardize the features using StandardScaler.
6. Apply the Elbow Method.
7. Select 5 clusters.
8. Train the K-Means model.
9. Visualize customer segments.
10. Analyze the customer groups.

## 📊 Customer Segmentation Results

The K-Means algorithm grouped customers into five clusters:

| Cluster | Customer Segment |
|---|---|
| 0 | Average income and average spending |
| 1 | High income and high spending |
| 2 | Low income and high spending |
| 3 | High income and low spending |
| 4 | Low income and low spending |

## 📈 Visualizations

- Elbow Method graph
- Customer Segmentation scatter plot
- Number of Customers in Each Cluster bar chart

## 📁 Project Structure

```text
Task-02-Customer-Segmentation/
│
├── Task_02_Customer_Segmentation.ipynb
│
└── README.md
```

## 📚 Learning Outcomes

- Understanding Unsupervised Machine Learning.
- Data preprocessing and feature scaling.
- Implementing K-Means Clustering.
- Finding optimal clusters using the Elbow Method.
- Visualizing and analyzing customer segments.
