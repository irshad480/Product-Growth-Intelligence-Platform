<p align="center">
  <img src="Images/banner.png" alt="Product Growth Intelligence Platform" width="100%">
</p>

<h1 align="center">📈 Product Growth Intelligence Platform</h1>

<p align="center">
  <strong>End-to-End Product, Customer & Growth Analytics with Power BI</strong>
</p>

<p align="center">

  <img src="https://img.shields.io/badge/Python-Data%20Processing-3776AB?style=for-the-badge&logo=python&logoColor=white">

  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white">

  <img src="https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql&logoColor=white">

  <img src="https://img.shields.io/badge/SQL-Analytics-025E8C?style=for-the-badge">

  <img src="https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge">

  <img src="https://img.shields.io/badge/Power%20BI-Dashboards-F2C811?style=for-the-badge&logo=powerbi&logoColor=black">

  <img src="https://img.shields.io/badge/DAX-Analytics-4A90E2?style=for-the-badge">

  <img src="https://img.shields.io/badge/Data%20Modeling-Power%20BI-7B61FF?style=for-the-badge">

</p>

---

## 📌 Project Overview

The **Product Growth Intelligence Platform (PGIP)** is an end-to-end business intelligence and product analytics portfolio project built with Python, PostgreSQL, SQL and Microsoft Power BI.

It brings together commercial performance, acquisition efficiency, customer behavior, product profitability and retention in a decision-oriented report using synthetic e-commerce data for FY2024–2025.

**Measure → Diagnose → Act**

- **Measure:** Track business KPIs and year-over-year performance.
- **Diagnose:** Investigate drivers, risks and opportunities across channels, products and customer segments.
- **Act:** Translate analytical findings into recommended actions and monitoring priorities.

[Power BI report (.pbix)](Power%20BI/PGIP.pbix) · [PDF report](Power%20BI/Product_Growth_Intelligence.pdf)

## 🎯 Business Objectives

- Understand revenue growth, profitability and order completion.
- Identify high-performing acquisition channels and conversion gaps.
- Compare customer segments, observed value and repeat purchase behavior.
- Evaluate category concentration, product margins and order outcomes.
- Identify retention and reactivation opportunities using cohort analysis.

## 📊 Dashboard Overview

The report consists of **six main analytical pages and four drillthrough pages**, with a consistent executive design and interactive navigation. Main-page previews show FY2025 across all markets and segments.

### 1. Executive Overview

Tracks completed revenue, profit, margin, orders and purchasing customers. Includes year-over-year trends, category growth contribution and a reconciliation of placed, cancelled, returned and completed order value.

![Executive Overview](Images/pgip-overview.png)

### 2. Growth & Acquisition

Analyzes traffic quality, completed-order session purchase rates, revenue per session and channel differences. Separately reconciles purchase events, conversion flags and sessions matched to completed orders.

![Growth and Acquisition](Images/marketing-analytics.png)

### 3. Customer Economics

Compares first-observed and returning purchasers, repeat purchase rates, observed revenue per buyer and customer segment performance.

![Customer Economics](Images/customer-analytics.png)

### 4. Product Profitability

Evaluates revenue concentration, category margins, product-group rankings and noncompletion rates against the selected performance benchmark.

![Product Profitability](Images/product-analytics.png)

### 5. Retention & Cohorts

Uses first-purchase cohorts, monthly repeat-purchase retention and 90-day inactivity among eligible buyers to identify reactivation opportunities. Unobserved cohort periods remain blank.

![Retention and Cohorts](Images/pgip-retention.png)

### 6. Action Center

Consolidates evidence, suggested priorities, recommended actions, business owners and KPIs to monitor across commercial, operations, marketing, CRM and category teams.

![Action Center](Images/pgip-insights.png)

## 🔍 Drillthrough Analysis

Four detail pages allow users to move from aggregate KPIs to underlying records while retaining the source filter context. Reset and back-navigation controls support further exploration. These previews show the reset, all-period context.

### Channel Drillthrough

Device-level sessions, purchase rates, revenue per session and tracking diagnostics.

![Channel Drillthrough](Images/pgip-channel-drillthrough.png)

### Category Drillthrough

SKU-level revenue, profit, margin, completed orders and noncompleted order value.

![Category Drillthrough](Images/pgip-category-drillthrough.png)

### Customer Segment Drillthrough

Individual customer economics, repeat behavior and margin benchmarks within the selected segment.

![Customer Segment Drillthrough](Images/pgip-customer-segment-drillthrough.png)

### Customer Drillthrough

Order-level history with dates, products, order status, placed value and completed financial measures.

![Customer Order History](Images/pgip-customer-drillthrough.png)

## ⚙️ Data Architecture & Workflow

The project uses a Python-generated synthetic dataset covering **1,800 placed orders and 10,000 sessions** from FY2024–2025, along with customer, product and behavioral event data.

**Python / Pandas → PostgreSQL / SQL → Power Query → Semantic Model → DAX → Power BI → Business Insights**

The multi-fact dimensional model uses shared dimensions to support consistent filtering across analytical domains.

| Model component | Tables |
|---|---|
| Fact tables | `fact_orders`, `fact_sessions`, `fact_events` |
| Dimensions | `dim_date`, `dim_users`, `dim_products`, `dim_channel`, `dim_session_device` |
| Measures | `pgip_measures` |
| Supporting tables | `action_items`, `bridge_steps` |

![Power BI Semantic Data Model](Images/data-model.png)

## 🧮 KPI Framework & Interactive Features

- Centralized DAX measures, time intelligence and year-over-year comparisons.
- Period, market and segment slicers with reset controls.
- Dynamic KPI cards, sparklines, analytical headlines and conditional formatting.
- Product ranking selector, diagnostic tooltips, cohort heatmap and drillthrough navigation.
- Completed-order financial measures that exclude cancelled and returned orders.
- Separate measurement of purchase events, flags and matched purchasing sessions.

Revenue per purchaser represents observed period value, not forecast customer lifetime value. The 90-day inactivity measure is a retention proxy, not confirmed churn.

## 💡 Key Business Insights & Recommendations

**FY2025 | All markets and segments**

| Finding | Recommended action |
|---|---|
| Completed revenue reached **$511.8K (+21.9% YoY)** and profit **$157.3K (+26.7%)**. | Monitor growth alongside the 30.7% profit margin. |
| Electronics contributed **55.1% of revenue**. | Reduce concentration risk and investigate category declines. |
| **275 of 918 orders (30.0%)** did not complete, representing $199.1K in placed value. | Investigate cancellations and returns by category and shipping method. |
| Paid Search purchase rate was **9.6%**, versus Direct at **13.7%**. | Audit tracking and test channel landing pages. |
| Repeat purchase rate was **19.6%**; 107 purchasers were returning. | Test targeted repeat-purchase offers against a holdout group. |
| **92.9% of 787 mature purchasers** were inactive for 90+ days. | Test controlled reactivation campaigns. |
| Accessories had the lowest category margin at **27.5%**. | Investigate product costs and low-margin groups before pricing changes. |

> All results are based on synthetic data. Recommendations are proposed business actions, not measured outcomes from a live business.

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python & Pandas | Synthetic data generation and analytical preparation |
| PostgreSQL & SQL | Relational storage, querying and analysis |
| Power Query | Data extraction and transformation |
| Power BI & DAX | Semantic modeling, KPI logic, visualization and decision support |

## 📁 Project Structure & Usage

```text
Product-Growth-Intelligence-Platform/
├── README.md
├── Images/          # Banner, 6 report pages, 4 drillthroughs, data model
├── Data/            # Synthetic datasets
├── SQL/             # Database and analytical queries
└── Power BI/        # PBIX report and PDF export
```

Open the PBIX in Power BI Desktop to explore the interactive report, or view the PDF for a static overview. Review the data and SQL folders for the supporting analytical workflow.

## 🔮 Future Enhancements

Scheduled refresh and alerts, role-based security, predictive retention and customer value modeling, and marketing attribution using appropriate spend data.

## Author

**Muhammed Irshad M K**  
Data Analytics | Business Intelligence

| | Contact details |
|---|---|
| 🌐 **Portfolio** | [irshad480.github.io](https://irshad480.github.io/) |
| 💼 **LinkedIn** | [Muhammed Irshad M K](https://www.linkedin.com/in/muhammed-irshad-b21523360) |
| 🐙 **GitHub** | [irshad480](https://github.com/irshad480) |
| ✉️ **Email** | [muhd.irshad.mk@gmail.com](mailto:muhd.irshad.mk@gmail.com) |

<p align="center"><strong>Measure. Diagnose. Act.</strong></p>
