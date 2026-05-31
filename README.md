# 🛒 Retail Sales Analysis Project
**Internship Studio — Data Analytics Internship**

## 📌 Project Overview
A complete end-to-end data analytics project using Python, SQL, and Excel to analyze retail sales data and generate meaningful business reports.

## 🗂️ Project Phases

### Phase 1 — Data Collection & Database Setup
- Loaded retail transaction and customer response data
- Created a SQLite database with proper DDL schema
- Tables: `transactions` and `customers`

### Phase 2 — Data Cleaning & Preparation
- Handled missing values and duplicates
- Fixed data types (datetime, integer)
- Detected outliers using Z-score method
- Feature engineering: year, month, quarter, day-of-week

### Phase 3 — Data Analysis
- SQL queries for revenue by country and time period
- Top customers by order count and revenue
- Time series analysis — monthly revenue trends
- RFM Customer Segmentation (Champions / Loyal / At Risk)
- Churn Analysis (active vs churned customers)
- Day-of-week sales pattern analysis

### Phase 4 — Reporting
- 6-sheet Excel dashboard with KPI overview
- Charts: bar, line, pie embedded in Excel
- Quarterly SQL report exported as CSV

## 🛠️ Tools & Technologies
| Tool | Usage |
|------|-------|
| Python (Pandas, NumPy) | Data cleaning & analysis |
| Matplotlib & Seaborn | Data visualization |
| SQLite (SQL) | Database & queries |
| Openpyxl | Excel dashboard generation |
| Jupyter Notebook | Development environment |

## 📁 Files
| File | Description |
|------|-------------|
| `Retail_Sales_Complete_Project.ipynb` | Main notebook — all 4 phases |
| `Retail_Sales_Report.xlsx` | Excel dashboard with charts |
| `Quarterly_Report.csv` | SQL quarterly summary report |

## 🚀 How to Run
1. Open `Retail_Sales_Complete_Project.ipynb` in Jupyter or Google Colab
2. Run all cells: `Runtime → Run All`
3. Output files will be saved in the `data/` folder

## 🔗 View Notebook
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anku-bit/retail-sales-analysis/blob/main/Retail_Sales_Complete_Project.ipynb)
