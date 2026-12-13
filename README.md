# NORDEN HOME & LIVING

<p align="center">
  <img src="https://raw.githubusercontent.com/valnczit/Norden-Home-Living-Customer-Analytics/main/06_Documentation/03_Images/06_Norden_logo.png" alt = "Norden Logo" width="500">
</p>      

<h2 align="center">Customer Analytics & RFM Segmentation</h2>

<p align="center">
  <img src="https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="DAX"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

---

## 1. Project Overview

Norden Home & Living is a fictional UK-based online retailer specializing in home furnishings, decorative accessories, giftware, and lifestyle products.

This end-to-end data analytics project uses historical retail transactions to understand customer purchasing behavior, identify valuable customer groups, measure inactivity, and develop data-driven retention recommendations.

The project combines SQL Server, Python, pandas, and Power BI, from business requirements and data preparation to customer segmentation and business insights.

## 2. Business Objectives

- Identify the most valuable customers.
- Understand customer purchasing behavior.
- Analyze revenue and customer contribution by segment.
- Identify customers with no purchase activity in the trailing 90 days.
- Analyze revenue, customer, and geographic trends.
- Develop retention recommendations for each customer segment.

### Business Questions

1. Who are the most valuable customers?
2. Which segments contribute most to revenue?
3. Which customers may be at risk of becoming inactive?
4. How does customer value vary across segments?
5. How do revenue and purchasing activity change over time?
6. How does customer performance vary geographically?
7. What actions could improve customer retention?

## 3. Dataset

**Online Retail II — UCI Machine Learning Repository**

| Detail | Information |
|---|---|
| Creator | Daqing Chen |
| Period | December 2009 – December 2011 |
| Records | Approximately 1.07 million |
| Original worksheets | Year 2009-2010 and Year 2010-2011 |
| Licence | CC BY 4.0 |

**Source:** [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)  
**DOI:** [10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D)

The original worksheets were exported into two CSV files:

- `Online_Retail_2009_2010.csv`
- `Online_Retail_2010_2011.csv`

### Dataset Fields

| Field | Description |
|---|---|
| Invoice | Transaction identifier |
| StockCode | Product code |
| Description | Product description |
| Quantity | Number of units |
| InvoiceDate | Transaction date and time |
| Price | Unit price |
| Customer ID | Customer identifier |
| Country | Country associated with the transaction |

**Data note:** Norden is fictional. Online Retail II is a public historical proxy dataset and does not represent actual Norden transactions or current business performance.

## 4. Technology Stack

| Tool | Application |
|---|---|
| SQL Server 2022 / SSMS | Data storage, exploration, cleaning, and validation |
| Python | Data analysis |
| pandas | Data manipulation and RFM calculations |
| Jupyter Notebook | Exploratory analysis and segmentation |
| Power BI Desktop | Data modeling and visualization |
| DAX | Analytical measures |
| Git / GitHub | Version control and project management |

## 5. Project Workflow

The project follows an end-to-end analytical process:

<p align="center">
  <img src="https://github.com/valnczit/Norden-Home-Living-Customer-Analytics/blob/main/06_Documentation/03_Images/07_Flow_Chart.png" alt="Flow Chart">
</p>

### Main Stages

**01 — Business Requirements**

Defined the business problem, objectives, scope, questions, assumptions, and analytical requirements in the Business Requirements Document (BRD).

**02 — SQL Server**

Imported and combined both datasets, explored the data, investigated data quality issues, and prepared the transaction data.

**03 — Python**

Used pandas for exploratory analysis, revenue calculations, customer-level RFM metrics, scoring, segmentation, and inactivity classification.

**04 — Power BI**

Created the data model, DAX measures, and interactive report to communicate customer and business performance.

**05 — Business Insights**

Interpreted the results and developed customer-segment retention recommendations.

## 6. Analytical Methodology

### RFM Analysis

RFM stands for Recency, Frequency, and Monetary.

| Metric | Definition | Interpretation |
|---|---|---|
| Recency (R) | Days since the last eligible purchase | How recently a customer purchased |
| Frequency (F) | Number of distinct eligible purchase invoices | How often a customer purchased |
| Monetary (M) | Total eligible customer revenue | How much a customer spent |

Each dimension receives a score from 1 to 5.

- Higher Recency score = more recent purchase.
- Higher Frequency score = more frequent purchases.
- Higher Monetary score = greater spending.

### Customer Segmentation

| Segment | Description |
|---|---|
| Champions | Excellent recency, frequency, and monetary performance. |
| Loyal | Consistent purchasing and moderate-to-high value. |
| At Risk | Previously valuable customers with declining recency. |
| New | Recent first-time customers with limited purchase history. |
| Needs Attention | Recent activity but limited frequency or monetary engagement. |
| Lost | Customers with extended purchasing inactivity. |

### 90-Day Inactivity Classification

A customer is classified as inactive under the project definition when there is **no recorded purchase activity in the trailing 90 days**, measured against the selected analysis reference date.

This is a rule-based inactivity classification, not a predictive churn model.

## 7. Key Results

### Overall Performance

| KPI | Result |
|---|---:|
| Total customers | 5,881 |
| Total recorded revenue | Approximately 17.37 million |
| Inactive customers | 50.9% |
| Average customer value | Approximately 2.95K |

### Segment Performance

| Segment | Customers | Revenue | Customer Share | Revenue Share |
|---|---:|---:|---:|---:|
| Champions | 1,291 | 11,836,648 | 22.0% | 68.1% |
| Loyal | 1,416 | 2,701,267 | 24.1% | 15.5% |
| At Risk | 821 | 1,586,359 | 14.0% | 9.1% |
| Needs Attention | 387 | 204,624 | 6.6% | 1.2% |
| New | 442 | 392,022 | 7.5% | 2.3% |
| Lost | 1,524 | 653,985 | 25.9% | 3.8% |

*Revenue figures follow the reporting convention displayed in the project dashboard; no currency conversion is implied.*

### Main Findings

- **Champions:** Approximately 22% of customers contribute 68.1% of recorded revenue.
- **Lost:** Approximately 25.9% of customers contribute only 3.8% of revenue.
- **At Risk:** Customers retain relatively strong historical frequency and monetary performance but have weaker recency.
- **Seasonality:** Q4 shows the strongest reported revenue, with November as the monthly peak.
- **Inactivity:** The reported quarterly inactivity rate declines from Q1 to Q4.

### Quarterly Inactivity

| Quarter | Inactivity Rate |
|---|---:|
| Q1 | 48.0% |
| Q2 | 45.5% |
| Q3 | 38.0% |
| Q4 | 34.1% |

These are historical descriptive results, not evidence of campaign-driven improvement.

## 8. Business Recommendations

| Segment | Recommended Action |
|---|---|
| Champions | Loyalty benefits, recognition, exclusive access, and relevant complementary products. |
| Loyal | Personalized cross-selling and loyalty journeys to encourage repeat purchases. |
| At Risk | Timely re-engagement, reminders, and targeted offers. |
| New | Welcome journeys and incentives to encourage a second purchase. |
| Needs Attention | Relevant recommendations and modest incentives; monitor response. |
| Lost | Selective, low-cost reactivation tests; avoid expensive broad campaigns. |

### Measuring Future Campaigns

- Response rate.
- Repeat-purchase rate.
- Reactivation rate.
- Revenue per contacted customer.
- Campaign cost.
- Incremental revenue.

These are proposed evaluation measures, not tested campaign results.

## 9. Power BI Dashboard

The report contains three pages:

1. **Home / Navigation** — Project introduction, navigation, branding, and glossary.
2. **Business Overview** — KPIs, customer segments, revenue trends, geographic performance, and filters.
3. **RFM Analysis** — Segment performance, customer distribution, revenue contribution, RFM scores, and inactivity analysis.

### Dashboard Preview

<p align="center"><strong>Home / Navigation</strong></p>

<p align="center">
  <img src="https://github.com/valnczit/Norden-Home-Living-Customer-Analytics/blob/main/06_Documentation/03_Images/01_Home_Navigation.png" alt="Home / Navigation" width="850">
</p> 

<p align="center"><strong>Business Overview</strong></p>

<p align="center"><i>Revenue</i></p>
<p align="center">
  <img src="https://github.com/valnczit/Norden-Home-Living-Customer-Analytics/blob/main/06_Documentation/03_Images/02_Revenue.png" alt="Revenue" width="850">
</p>

<p align="center"><i>Customer</i></p>
<p align="center">
  <img src="https://github.com/valnczit/Norden-Home-Living-Customer-Analytics/blob/main/06_Documentation/03_Images/03_Customer.png" alt="Customer" width="850">
</p>

<p align="center"><strong>RFM Analysis</strong></p>

<p align="center"><i>Segment</i></p>
<p align="center">
  <img src="https://github.com/valnczit/Norden-Home-Living-Customer-Analytics/blob/main/06_Documentation/03_Images/04_Segment.png" alt="Revenue" width="850">
</p>

<p align="center"><i>Country</i></p>
<p align="center">
  <img src="https://github.com/valnczit/Norden-Home-Living-Customer-Analytics/blob/main/06_Documentation/03_Images/05_Country.png" alt="Revenue" width="850">
</p>

**Dashboard files:**

- `05_PowerBI/Norden_Dashboard.pbix`
- `05_PowerBI/Norden_Dashboard.pdf`

## 10. Repository Structure

```text
Norden-Home-Living-Customer-Analytics/
│
├── 01_Business_Requirements/
│   ├── Norden_Customer_Analytics_BRD.docx
│   ├── Norden_Customer_Analytics_BRD.pdf
│
├── 02_Dataset/
│   ├── 01_Raw_Data/
│   │   ├── Online_Retail_2009_2010.csv
│   │   ├── Online_Retail_2010_2011.csv
│   │   └── SOURCE.md
│   │
│   ├── 02_Cleaned_Data/
│   │   └── Retail_Cleaned.zip
│   │
│   ├── 03_Processed_Data/
│   │   └── Retail_Processed.xlsx
│
├── 03_SQL/
│   ├── 01_Create_Database.sql
│   ├── 02_Validate_Raw_Data.sql
│   ├── 03_Combine_Raw_Data.sql
│   ├── 04_Check_Conversion.sql
│   ├── 05_Data_Exploration.sql
│   ├── 06_Data_Cleaning.sql
│   ├── 07_Export_Cleaned_Data.sql
│
├── 04_Python/
│   └── Norden_RFM_Segmentation.ipynb
│
├── 05_PowerBI/
│   ├── Norden_Dashboard.pbix
│   └── Norden_Dashboard.pdf
│
├── 06_Documentation/
│   ├── 01_Report/
│   │   ├── Norden_Customer_Analytics_Report.docx
│   │   └── Norden_Customer_Analytics_Report.docx
│   │
│   ├── 02_Presentation/
│   │   └── Norden_Presentation.pdf
│   │
│   ├── 03_Images/
│   │   ├── 01_Home_Navigation.png
│   │   ├── 02_Revenue.png
│   │   ├── 03_Customer.png
│   │   ├── 04_Segment.png
│   │   ├── 05_Country.png
│   │   ├── 06_Norden_Logo.png
│   │   └── 07_Flow_Chart.png
│   │
├── .gitignore
│   
└── README.md
```

## 11. Project Limitations

- Norden Home & Living is fictional; the dataset is a public historical proxy.
- The data covers December 2009 to December 2011 and does not represent current retail performance.
- Transactions without a reliable Customer ID cannot be assigned to customer-level RFM segments.
- Cancellations, returns, missing values, and unusual records require documented treatment.
- RFM results depend on the analysis reference date, scoring method, and segment thresholds.
- The 90-day inactivity rule is not predictive churn.
- Historical patterns do not prove causation or guarantee the success of future retention campaigns.

## 12. Acknowledgements and Data Attribution

**Dataset:** Chen, Daqing. *Online Retail II*. UCI Machine Learning Repository.

- [Dataset source](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
- [DOI](https://doi.org/10.24432/C5CG6D)
- [CC BY 4.0 Licence](https://creativecommons.org/licenses/by/4.0/)

This project was inspired by a data analytics project tutorial by Mansi Goel. 
The Norden concept, branding, documentation, analysis, dashboard, findings, and recommendations were independently developed and adapted.

---
<p align="center">
  <a href="https://www.linkedin.com/in/valnczit/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-D4AF37?style=for-the-badge&logo=linkedin&logoColor=111111" alt="LinkedIn"/>
  </a>
  &nbsp;
  <a href="mailto:valncz.it@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-Contact-D4AF37?style=for-the-badge&logo=gmail&logoColor=111111" alt="Gmail"/>
  </a>
</p>
