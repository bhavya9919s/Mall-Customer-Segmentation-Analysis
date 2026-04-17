# Mall Customer Segmentation & Retention Analysis

## 📌 Project Overview
This project implements an end-to-end data science pipeline to analyze retail customer behavior. Using **Unsupervised Machine Learning (K-Means Clustering)**, we segment customers into distinct groups based on their annual income and spending habits. 

Furthermore, we apply business logic to identify high-value customers at risk of churn based on their visit frequency (**Recency**), turning raw data into an actionable marketing strategy.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn
- **Environment:** PyCharm / Jupyter Notebook

## 🚀 Key Features
- **Data Cleaning:** Automated removal of invalid entries (e.g., age errors) and high-income outliers to ensure model stability.
- **K-Means Clustering:** Applied the **Elbow Method (WCSS)** to mathematically determine the optimal number of clusters (K=5).
- **Behavioral Mapping:** Identified 5 distinct customer archetypes:
  1. *High Income, High Spending (VIPs)*
  2. *High Income, Low Spending (Target Opportunity)*
  3. *Average Income, Average Spending (Steady)*
  4. *Low Income, High Spending (Sensationalists)*
  5. *Low Income, Low Spending (Budget Conscious)*
- **Retention Analytics:** Engineered a 'Recency' feature to calculate days since the last visit.
- **Actionable Output:** Generates a prioritized `High_Priority_Retention_List.csv` for targeted VIP retention campaigns.

## 📊 Visualizations
The analysis includes:
- **The Elbow Curve:** Visual proof of optimal clustering.
- **2D Cluster Plot:** A clear map of customer segments.
- **Recency Distribution:** Highlighting customers who haven't visited in 30+ days.

## 📂 File Structure
- `segmentation_analysis.ipynb`: The main notebook containing analysis and AI logic.
- `Mall_Customers.csv`: The raw input dataset.
- `High_Priority_Retention_List.csv`: The final prioritized customer list for business use.

## 💡 Business Impact
This model allows a retail business to stop "guessing" and start using data-driven personalization. By identifying exactly which high-spenders are drifting away, the business can send automated, high-value incentives to prevent immediate revenue loss.
