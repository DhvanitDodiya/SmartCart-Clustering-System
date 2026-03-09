# 🛒 SmartCart Customer Segmentation Analysis

## 📌 Overview
This repository contains a data-driven customer segmentation analysis for the SmartCart e-commerce platform. By applying exploratory data analysis (EDA) and K-Means clustering, this project identifies distinct customer personas based on their demographic profiles, purchasing behaviors, and platform engagement. The insights generated aim to help optimize targeted marketing strategies and personalize the customer experience.

## 📊 Dataset
The analysis is built on the `smartcart_customers.csv` dataset, which includes 2,240 customer records. The data encompasses:
* **Demographics:** Birth year, education level, marital status, and household income.
* **Spending Habits:** Amounts spent on various product categories (Wines, Fruits, Meat, Fish, Sweets, Gold).
* **Engagement Metrics:** Number of purchases made with a discount, web visits per month, and purchase channels (Web, Catalog, Store).
* **Campaign Response:** Customer responses to recent marketing campaigns and overall platform recency.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** `pandas`, `matplotlib`, `seaborn`, `scikit-learn`
* **Environment:** Jupyter Notebook

## 🚀 Key Steps & Feature Engineering
The raw dataset was rigorously cleaned and transformed to extract meaningful business features:
1. **Handling Missing Data:** Missing income values were imputed using the dataset median.
2. **Feature Creation:**
   * **`Age`**: Calculated based on the customer's birth year.
   * **`Customer_Tenure_Days`**: Derived from the customer's enrollment date to measure platform loyalty.
   * **`Total_Spending`**: An aggregate of all spending categories (wines, fruits, meat, fish, sweets, gold).
   * **`Total_Children`**: Combined from `Kidhome` and `Teenhome`.
   * **`Living_With`**: Grouped marital statuses into binary categories (`Partner` vs. `Alone`).
   * **`Education`**: Simplified educational backgrounds into `Undergraduate`, `Graduate`, and `Postgraduate`.
3. **Clustering (Machine Learning):** Unnecessary granular columns were dropped, and the engineered dataset was fed into a clustering algorithm to group the customer base into 4 distinct segments.

## 📁 Repository Structure
* `smartcart.ipynb`: The core Jupyter Notebook containing all data preprocessing, feature engineering, and cluster modeling.
* `smartcart_customers.csv`: The raw dataset.
* `SmartCart Analysis.jpg`: Visual summary of the core analytical findings and cluster distributions.

## 💡 How to Run Locally
1. Clone this repository to your local machine:
   ```bash
   git clone [https://github.com/your-username/smartcart-analysis.git](https://github.com/your-username/smartcart-analysis.git)