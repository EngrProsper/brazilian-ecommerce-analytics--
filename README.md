# 🛒 Brazilian E-Commerce Data Cleaning and Exploratory Analysis (Olist Dataset)

A comprehensive data science project focused on cleaning, processing, and analyzing the **Brazilian E-Commerce Public Dataset by Olist**. This project demonstrates end-to-end data pipeline development, from raw data ingestion to generating actionable business insights through exploratory data analysis (EDA) and professional reporting.

---

## 📋 Project Overview

This project analyzes real-world e-commerce data from Olist, Brazil's largest department store marketplace. The analysis uncovers key business metrics including revenue distribution across Brazilian states, product category performance, customer retention patterns, and geographic customer distribution. The project showcases professional data cleaning techniques, advanced visualization methods, and automated Excel report generation with embedded charts.

**Key Highlights:**
- Processed 70,000+ order records with multiple related datasets
- Implemented robust missing value handling strategies
- Generated automated Excel reports with embedded visualizations
- Created interactive choropleth maps for geographic insights
- Performed customer segmentation and product performance analysis

---

## 📊 Dataset Information

**Source:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset consists of multiple CSV files containing information about:
- **Orders:** Order IDs, timestamps, status, and delivery information
- **Order Items:** Product details, pricing, and shipping costs
- **Customers:** Customer IDs, location (city, state), and unique identifiers
- **Products:** Product categories, dimensions, and weights

**Dataset Size:** 100,000+ orders from 2016 to 2018 across multiple Brazilian states

**Files Used:**

- `olist_orders_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_products_dataset.csv`

---

## 🎯 Objectives

1. **Data Cleaning & Preprocessing:** Handle missing values, outliers, and inconsistencies in raw e-commerce data
2. **Data Integration:** Merge multiple datasets into a unified analytical DataFrame
3. **Revenue Analysis:** Identify top-performing states by revenue generation
4. **Product Performance:** Rank product categories using combined revenue and customer engagement metrics
5. **Customer Retention:** Analyze repeat vs. non-repeat customer behavior
6. **Geographic Distribution:** Visualize customer population across Brazilian states
7. **Automated Reporting:** Generate professional Excel reports with embedded visualizations

---

## 🔧 Key Steps Performed

### 1. **Data Loading & Sampling**
- Loaded four interconnected CSV datasets from Google Drive
- Implemented stratified sampling (70,000 orders) for efficient processing
- Maintained referential integrity across related tables

### 2. **Data Merging**

- Performed sequential left joins to create a unified dataset
- Merged order items → orders → products → customers
- Preserved all relevant attributes while avoiding data loss

### 3. **Missing Value Handling**

- Developed dynamic fill strategy using dictionary-based approach
- Applied median imputation for numerical columns (robust to outliers)
- Used mode imputation for categorical columns with 'unknown' fallback
- Logged total missing values before and after treatment

### 4. **Feature Engineering**

- Created `total_revenue` aggregation by state
- Calculated `customer_population` distribution
- Developed composite `score` metric for product ranking (combined revenue and customer count ranks)
- Implemented product categorization logic (Cash Cow, Premium, Volume Drivers, Underperformers)

### 5. **Exploratory Data Analysis**

- **Revenue Analysis:** Aggregated revenue by state, identified top performers
- **Product Performance:** Ranked categories by combined score, extracted top 7 products
- **Customer Retention:** Counted unique orders per customer, segmented repeat vs. non-repeat
- **Geographic Distribution:** Mapped customer populations across Brazilian states

### 6. **Visualization**

- Created horizontal bar charts with color gradients for revenue visualization
- Designed dual-axis grouped bar charts for product performance comparison
- Generated pie charts for customer retention and product category distribution
- Built interactive choropleth maps using Plotly and GeoJSON data

### 7. **Automated Reporting**

- Generated multi-sheet Excel workbook with openpyxl
- Implemented column auto-fitting based on content length
- Embedded high-resolution charts into worksheets
- Applied professional formatting (merged headers, bold titles, center alignment)

---

## 💻 Environment Used

**Platform:** Google Colab (Cloud-based Jupyter Notebook)

**Advantages:**
- Free GPU/TPU access (not required for this project but available)
- Pre-installed data science libraries
- Seamless Google Drive integration
- No local setup required
- Shareable and reproducible environment

---

## 🚀 How to Use This Repository

Follow these steps to reproduce the entire project in Google Colab:

### **Step 1: Download the Dataset**

1. Visit the [Olist Brazilian E-Commerce Dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
2. Click **Download** (requires free Kaggle account)
3. Extract the ZIP file to obtain individual CSV files

### **Step 2: Upload Files to Google Drive**

1. Open your Google Drive
2. Create a new folder named `olist_data` (or any preferred name)
3. Upload the following CSV files to this folder:
   - `olist_orders_dataset.csv`
   - `olist_order_items_dataset.csv`
   - `olist_customers_dataset.csv`
   - `olist_products_dataset.csv`

### **Step 3: Open Google Colab**

1. Go to [Google Colab](https://colab.research.google.com/)
2. Create a new notebook: **File → New Notebook**
3. Upload the provided `.ipynb` notebook file or copy the code cells

### **Step 4: Mount Google Drive**

Run this code in the first cell:
```python
from google.colab import drive
drive.mount('/content/drive')
```
Click the generated link and authorize access
Your Drive will be mounted at /content/drive/My Drive/

###Step 5: Update File Paths

Modify the file paths in the code to match your Google Drive structure:
orders = pd.read_csv("/content/drive/My Drive/olist_data/olist_orders_dataset.csv")
order_items = pd.read_csv("/content/drive/My Drive/olist_data/olist_order_items_dataset.csv")
customers = pd.read_csv("/content/drive/My Drive/olist_data/olist_customers_dataset.csv")
products = pd.read_csv("/content/drive/My Drive/olist_data/olist_products_dataset.csv")
###Step 6: Install Required Libraries (if needed)
Most libraries are pre-installed in Colab. If any are missing, run:
!pip install openpyxl plotly kaleido

###Step 7: Run the Notebook
Execute cells sequentially from top to bottom
Monitor console logs for progress updates
Review generated visualizations inline

###Step 8: Download Outputs

Generated files will be automatically downloaded or saved to your Google Drive:
final_merged_df.csv (cleaned dataset)
analysis_report.xlsx (Excel report with charts)
.jpg and .png chart files

##📁 Repository Structure

brazilian-ecommerce-analysis/
│
├── notebooks/
│   └── olist_data_cleaning_analysis.ipynb    # Main Jupyter notebook
│
├── data/
│   ├── raw/                                    # Original CSV files (not included, download from Kaggle)
│   └── processed/
│       └── final_merged_df.csv                 # Cleaned and merged dataset
│
├── outputs/
│   ├── analysis_report.xlsx                    # Excel report with embedded charts
│   ├── Revenue_per_state_bar_chart.jpg         # Revenue visualization
│   ├── pie_chart.png                           # Customer retention chart
│   └── Top_seven_performing_products.jpg       # Product performance charts
│
├── logs/
│   └── project_logs.log                        # Execution logs with timestamps
│
├── README.md                                   # Project documentation
└── LICENSE                                     # MIT License

##📈 Results Summary

1. Revenue Analysis by State
Top Revenue State: São Paulo (SP) generated the highest total revenue
Total Revenue: $13M+ across all Brazilian states
Insight: Revenue concentration is highly skewed toward southeastern states
2. Product Category Performance
Top 7 Products: Identified using combined revenue and customer engagement score
Product Segmentation:
Cash Cows: High revenue, high customer volume
Premium Products: High revenue, lower customer volume
Volume Drivers: Lower revenue, high customer volume
Underperformers: Low revenue and customer engagement
Most Patronized Category: Determined by customer count ranking
3. Customer Retention Analysis
Repeat Customer Rate: Calculated as percentage of customers with multiple orders
Insight: Majority of customers are one-time purchasers, indicating opportunity for retention strategies
4. Geographic Customer Distribution
Highest Population State: São Paulo leads in customer count
Total Customers: 90,000+ unique customers across dataset
Visualization: Interactive choropleth map shows concentration in coastal regions

##📸 Sample Visualizations

Revenue Distribution by State
![Revenue distribution by state chart](https://github.com/user-attachments/assets/0b286834-6977-490c-ae5a-3c614be02ab5)

Customer Retention Analysis
![customer retention analysis chart](https://github.com/user-attachments/assets/68dc22ea-2733-49be-84c4-39bd94c63416)

Product Performance Dashboard
![product performance dashboard chart](https://github.com/user-attachments/assets/13d1103d-f8ed-477b-bc8f-dc367496f358)

Geographic Customer Distribution![geographic customer distribution image](https://github.com/user-attachments/assets/611542f9-2c39-4bd5-9df6-70417be9ed12)


##📦 Final Outputs Generated

final_merged_df.csv - Cleaned and integrated dataset ready for further analysis
analysis_report.xlsx - Multi-sheet Excel workbook containing:
Revenue per State table
Geographic Customer Distribution table
Product Performance Overview (2 tables)
Repeat Customer Analysis with metrics
Sample dataset (1000 rows)
Embedded high-resolution charts
Visualization Files:
Revenue_per_state_bar_chart.jpg
pie_chart.png
Top_seven_performing_products_&_product_performance_distribution.png
project_logs.log - Detailed execution logs with timestamps
🛠️ Technologies Used
Python 3.8+ - Core programming language
Pandas - Data manipulation and analysis
NumPy - Numerical computations
Matplotlib - Static visualizations
Plotly - Interactive choropleth maps
Openpyxl - Excel file generation and manipulation
Requests - Fetching GeoJSON data for maps
Logging - Execution tracking and debugging
Google Colab - Cloud-based development environment

##🔮 Future Improvements

[ ] Implement time-series analysis for order trends and seasonality
[ ] Build predictive models for customer churn and lifetime value (CLV)
[ ] Add sentiment analysis on product reviews
[ ] Create interactive Tableau/Power BI dashboards
[ ] Perform RFM (Recency, Frequency, Monetary) segmentation
[ ] Integrate delivery time analysis to identify logistics bottlenecks
[ ] Develop recommendation system based on purchase patterns
[ ] Automate monthly report generation with scheduled scripts

##contact
prospermbape@gmail.com 


https://github.com/EngrProsper/brazilian-ecommerce-analytics--.git



##👤 Author
Prosper Omoreme Ogheneochuko 
Data Scientist | Machine Learning Enthusiast

##📄 License
This project is licensed under the MIT

Copyright (c) 2024 prosper Omoreme Ogheneochuko]



##⭐ Support This Project
If you found this project helpful, please consider giving it a ⭐ on GitHub! Your support motivates continued development and helps others discover this resource.
Feedback and contributions are always welcome!


Made with ❤️ and Python

