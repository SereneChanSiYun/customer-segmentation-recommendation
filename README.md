# Customer Segmentation & Recommendation Engine
This capstone project aims to develop an AI predictive recommendation engine using customer segmentation insights for a European fashion eCommerce, Tiva, to drive higher customer engagement, click-through rates and business revenue growth. 

There are 2 main objectives to this project:<br>

**• Customer Segmentation**: Identify meaningful customer segments to inform stakeholders on who to target. <br>

**• Recommendation Engine Development**: Build a predictive model using final clustering model selected, to provide targeted product recommendations.

This repository contains all documents of my Capstone Project, including:
- [Jupyter Notebook](notebook/Jupyter_Notebook_vFinal.ipynb) with data cleaning, feature engineering, modeling and evaluation
- [Tableau Dashboard](dashboard/Tableau_Dashboard_vFinal.twbx) for visualisation
- [Project Report](reports/Capstone_Report_vFinal.pdf) (PDF)
- [Presentation Deck](reports/Capstone_Presentation_Deck_vFinal.pdf) (PDF)
- [Datasets](./datasets)

## 🗂️ Datasets
Four datasets are used in this project: <br>

**1) dataset_fashion_store_products <br>**
*(product dataset containing 500 unique product ids and attributes)* <br>
**2) dataset_fashion_store_sales <br>**
*(sales dataset containing 905 unique sale ids)* <br>
**3) dataset_fashion_store_salesitems <br>**
*(breakdown of each sales; contains 2253 unique line item ids, and the sale/product level details per line item)* <br>
**4) merged_final_customers <br>**
*(customers dataset containing 1000 unique customer ids)*

These multi-table datasets are completely fictitious yet reflects the real challenges faced by data professionals in digital eCommerce. Source of data is from Kaggle (https://www.kaggle.com/datasets/joycemara/european-fashion-store-multitable-dataset/data).


## 📓 Project Framework

### 1) Data Preprocessing
Data cleaning was done to remove duplicates, correct misspellings and trailing/leading spaces, standardise data types and address missing values. 

After cleaning, all datasets were merged into a single consolidated dataset.

### 2) Exploratory Data Analysis (EDA) & Feature Engineering

 As part of RFM analysis, new features such as monetary value, frequency, recency_days are created. Other features such as transaction_flag and sale_month are also created before EDA.

EDA was done for 16 numerical and 15 categorical features. Approach as follows:

#### **Numerical features:**
- Summary Statistics
- Histograms and boxplots
- Variance analysis
- Pairplots 
- Correlation heatmap

#### **Categorical features:**
- Frequency distribution (%)
- Variance analysis via One-Hot Encoding
- Correlation analysis with RFM numerical features 
<br>

Ultimately, 6 numerical and 5 categorical features were selected. 

### 3) Customer Segmentation
2 models (v1 and v2) were created for both K-means clustering and GMM. v1 has 5 categorical features while v2 only has 1 categorical feature - country.

#### **K-Means Clustering**
![alt text](<images/K-means cluster results.png>)
K-Means v2 model was selected.

![alt text](<images/K-means cluster v2.png>)
![alt text](<images/K-means cluster v2 insights.png>)
- Cluster 0 = Loyal big spenders
- Cluster 1 = Dormant affluent spenders
- Cluster 2 = New high-value spenders

#### **GMM**
![alt text](<images/GMM cluster results.png>)
GMM v2 model was selected.

![alt text](<images/GMM cluster v2.png>)
![alt text](<images/GMM cluster v2 insights.png>)
- Cluster 0 = Loyal big spenders
- Cluster 1 = Active mid spenders
- Cluster 2 = Occasional shoppers
- Cluster 3 = New value seekers

### 4) Recommendation Engine Development

![alt text](images/approach_ai_recommendation.png)
![alt text](images/approach_ai_recommendation_2.png)

To develop the recommendation system, four different scores were computed to capture multiple dimensions of customer-product relationships.

Both K-Means v2 and GMM v2 models were used to compute 2 different cluster score, to see which clustering model is the best in improving recommendation quality.

All four scores were combined into a weighted, final recommendation score for each customer-item pair.

## 📊 Tableau Dashboard

### Customer clusters dashboard (for marketing team)
![alt text](<images/Cust Seg Dashboard_1.png>)
![alt text](<images/Cust Seg Dashboard_2.png>)

### Products dashboard (for product & eCommerce teams)
![alt text](<images/Products Dashboard_1.png>)
![alt text](<images/Products Dashboard_2.png>)

### Overall recommendation dashboard (for all stakeholders & management)
![alt text](<images/Overall Recommendation Dashboard .png>)

## 📄 Conclusion & Insights

![alt text](images/results_ai_recommendation_2.png)

gmm_v2 with the finetuned weightages have the best Precision@5 and Recall@5 scores of 23.93% and 87.46% respectively. Soft clustering (GMM) outperforms hard clustering (K-Means) for Tiva, the fashion eCommerce store even though silhouette score for K-Means is much higher.

Customer segmentation analysis highlights the inherent overlap between clusters in a fashion eCommerce. As customer behaviour is driven by a combination of demographics, transactional history, and product preferences, it is highly heterogeneous and fluid. While metrics such as silhouette scores provide an indication of cluster separation, they should not be the sole criterion for evaluation. Practical business insights and alignment with the business objectives of targeted marketing and personalized recommendations are equally important.

*Note: Please find cluster insights and recommendations within the Project Report*