# Credit Card Customer Segmentation
### Comparative Analysis of K-Means and Hierarchical Clustering

## 1. Project Overview

This project focuses on identifying different groups of credit card customers based on their spending patterns, account balances, purchase frequency and payment behaviour.

Two unsupervised machine learning algorithms, K-Means Clustering and Hierarchical Clustering, are implemented and compared.

The main objective is to understand customer behaviour and identify groups with similar financial activities.

## 2. Dataset Information

**Dataset Name:** Credit Card Dataset for Clustering

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/arjunbhasin2013/ccdata

Dataset details:
- Total Records: 8,950
- Total Columns: 18
- Numerical Features Used: 17
- Customer ID Column: CUST_ID

The CUST_ID column was removed before clustering because it does not provide useful information about customer spending behaviour.

## 3. Algorithms Used

The following algorithms were implemented:

**1. K-Means Clustering**
- Number of clusters: 3
- Random state: 42
- Number of initialisations: 10

**2. Hierarchical Clustering**
- Algorithm: Agglomerative Clustering
- Number of clusters: 3
- Linkage method: Ward

No other clustering algorithms were used in this project.

## 4. Software and Libraries Required

**Software:**
- Python 3
- Google Colab or Jupyter Notebook
- Web browser
- Internet connection for downloading the dataset and accessing Google Colab

**Python Libraries:**
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

These libraries are used for data handling, numerical operations, visualisation, clustering and model evaluation.

## 5. Project Workflow

The project follows these steps:

1. Loading and understanding the dataset.
2. Performing Exploratory Data Analysis (EDA).
3. Removing the customer ID column.
4. Handling missing values using median imputation.
5. Scaling numerical features using StandardScaler.
6. Applying K-Means Clustering.
7. Applying Hierarchical Clustering.
8. Selecting the number of clusters using the Elbow Method and Silhouette Score.
9. Evaluating the models using clustering evaluation metrics.
10. Visualising and interpreting the customer groups.

PCA was used only to visualise the clusters in two dimensions. The actual clustering models used all 17 scaled numerical features.

## 6. How to Run the Project

Follow these steps to execute the project:

1. Download the dataset from the Kaggle link provided above.
2. Download the project Jupyter Notebook (.ipynb) file.
3. Open Google Colab: https://colab.research.google.com/
4. Upload the notebook file.
5. Upload the downloaded `CC GENERAL.csv` dataset when requested by the notebook.
6. Make sure the dataset file name and notebook file path match.
7. Run the notebook cells sequentially from beginning to end.
8. Wait for the outputs, graphs and clustering results to appear.

The notebook contains the code, explanations, visualisations and outputs for both clustering algorithms.

## 7. Model Evaluation

The models were evaluated using the following metrics:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Index

K-Means performed better than Hierarchical Clustering across all three evaluation metrics on the selected dataset.

## 8. Random Seed and Sampling Decisions

- K-Means was configured with `random_state=42` to make its results reproducible.
- K-Means used `n_init=10` for multiple initialisations.
- The complete dataset of 8,950 records was used for the final clustering models.
- The dendrogram was generated using the first 100 records from the scaled dataset to make the hierarchical structure easier to visualise.
- PCA was used only for visualisation and not for training the clustering models.

## 9. Project Files

The project folder contains the following files:

- `Credit_Card_Customer_Segmentation.ipynb` – Main Jupyter Notebook containing code, explanations and outputs.
- `CC GENERAL.csv` – Dataset used for the project.
- `README.md` – Project description and execution instructions.
- `Project_Report.pdf` – Project report.
- `Project_Presentation.pptx` – Project presentation.

File names may be changed according to the final submitted files.

## 10. Conclusion

This project demonstrates how clustering techniques can be used to understand credit card customer behaviour.

Both algorithms identified three broad customer groups. Based on the evaluation metrics, K-Means performed better than Hierarchical Clustering on this dataset.

The project provided practical experience in data preprocessing, exploratory data analysis, unsupervised machine learning, visualisation and model evaluation.
