![Product Growth Intelligence Platform](Images/banner.png)

# Product Growth Intelligence Platform (PGIP)

> Part of my data analytics portfolio: [irshad480.github.io](https://irshad480.github.io/)

---

## 📌 Project Overview

PGIP is a six-page **Power BI** report that brings business performance, customer behavior, product performance, marketing conversion, and retention into one decision-support view.

It is built on a **synthetic e-commerce dataset generated in Python**, prepared with PostgreSQL, SQL, and Power Query, modeled in Power BI, and analyzed with DAX.

> **Note:** The dataset is synthetic, so the findings show how the analysis works, not real company results.

**Interactive filters:** Date, Country, Customer Segment, Device Type

---

## 🎯 Business Problem

Product and growth teams need visibility beyond revenue and profit. Customer behavior, product performance, marketing effectiveness, conversion, and retention all influence growth, and analyzing them separately makes it hard to see what is driving performance.

PGIP puts these views in one report and ends with an Insights page that turns the numbers into risks, opportunities, and recommended actions.

---

## 📊 Dashboard Pages

| # | Page | Business question |
|---|---|---|
| 01 | **Executive Overview** | How are revenue, profit, orders, and customers performing overall? |
| 02 | **Customer Analytics** | How is the customer base growing, and how do customers behave? |
| 03 | **Product Analytics** | Which products and categories drive revenue and profit? |
| 04 | **Marketing Analytics** | How do sessions and channels convert, and where do visitors drop off? |
| 05 | **Customer Retention** | How are churn, repeat purchases, and cohorts changing? |
| 06 | **Insights** | Where are the biggest risks, opportunities, and priority actions? |

---

## 🖥️ Dashboard Preview

### 01 — Executive Overview
Revenue, profit, orders, customers, AOV, trends, category and country performance.

![PGIP Executive Overview](Images/executive-overview.png)

### 02 — Customer Analytics
Customer growth, new vs returning customers, lifetime value, acquisition channels, and device usage.

![PGIP Customer Analytics](Images/customer-analytics.png)

### 03 — Product Analytics
Top products, category revenue, revenue vs profitability, pricing, margins, and ratings.

![PGIP Product Analytics](Images/product-analytics.png)

### 04 — Marketing Analytics
Sessions, conversion rate, cart abandonment, revenue per session, channels, and funnel performance.

![PGIP Marketing Analytics](Images/marketing-analytics.png)

### 05 — Customer Retention
Churn, retained customers, repeat rate, retention cohorts, purchase frequency, and customer lifecycle.

![PGIP Customer Retention](Images/customer-retention.png)

### 06 — Insights
Business health, revenue and profit achievement, biggest risk, growth opportunity, priority actions, and outlook.

![PGIP Insights](Images/insights.png)

---

## 🐍 Synthetic Data

Python was used to generate a multi-domain dataset that simulates a digital product and e-commerce environment:

- Customers and user attributes
- Products and categories
- Orders, revenue, profit, and quantity
- Sessions, visitors, and engagement
- User events and behavior

---

## 🗂️ Data Model

The model has **3 fact tables and 3 dimension tables**, plus helper tables for specific analyses.

| Table | Type | Purpose |
|---|---|---|
| `dim_date` | Dimension | Date and time-intelligence analysis |
| `dim_users` | Dimension | Customer and user attributes |
| `dim_products` | Dimension | Product and category attributes |
| `fact_orders` | Fact | Orders, revenue, profit, and quantity |
| `fact_sessions` | Fact | Sessions, visitors, and conversion activity |
| `fact_events` | Fact | User events and behavior |

**Helper tables:**
- `Helper_Cohort` — cohort and retention analysis
- `Helper_Churn_Risk` — churn-risk analysis
- `Helper_Purchase_Frequency` — purchase-frequency analysis
- `Helper_Customer_Lifecycle` — lifecycle classification
- `Helper_Marketing_Funnel` — funnel analysis

![PGIP Power BI Data Model](Images/data-model.png)

---

## 🧮 DAX & KPIs

All measures are stored in a central `📊 Measures` table and organized into display folders: Insights, Customer, Executive, Funnel, KPIs, Marketing, Products, Rankings, and Time Intelligence.

| Area | Key Metrics |
|---|---|
| **Business** | Revenue, Profit, Orders, Customers, AOV, Profit Margin % |
| **Customer** | Customer Growth %, New and Returning Customers, Lifetime Value |
| **Product** | Product Revenue, Profit, Margin, Price, Rating |
| **Marketing** | Sessions, Events, Conversion %, Cart Abandonment %, Revenue per Session |
| **Funnel** | Visitors, Purchasers, Visitor Conversion %, Checkout Success % |
| **Retention** | Churn, Retention, Purchase Frequency, Lifecycle, Cohorts |
| **Time Intelligence** | YTD, Previous Period, Previous Year, Growth %, Running Revenue |

DAX measures also drive the Insights page: Business Health, Executive Status, Revenue and Profit Achievement, Biggest Risk, Growth Opportunity, Priority Actions, Business Outlook, and Executive Summary.

---

## 🔎 Key Insights

> These results come from synthetic data and demonstrate the analysis approach.

- **Electronics** is the top revenue category in the displayed analysis.
- Revenue and profit both increased compared with the previous period.
- Customer acquisition shows positive growth.
- Flagged opportunities: **Sports category optimization** and **Electronics inventory expansion**.

---

## 💡 Recommendations

| Area | Recommended Action |
|---|---|
| **Customer** | Prioritize retention and win-back strategies for customers with declining engagement |
| **Product** | Scale strong-performing categories while monitoring profitability and margins |
| **Marketing** | Investigate funnel drop-offs and improve conversion efficiency |
| **Retention** | Monitor churn, lifecycle changes, loyalty, and high-value customer behavior |
| **Executive** | Track revenue and profit achievement and prioritize emerging risks and opportunities |

---

## 🛠️ Technology Stack

- **Python** — Synthetic data generation and preparation
- **Pandas** — Data manipulation and analytical processing
- **PostgreSQL** — Data storage
- **SQL** — Data querying and preparation
- **Power Query** — Data transformation
- **Power BI** — Dashboards and reporting
- **DAX** — KPIs, time intelligence, rankings, and executive insights
- **Data Modeling** — Fact and dimension tables, relationships, helper tables
- **GitHub** — Documentation and version control

---

## 🚀 Project Workflow

```text
Python (synthetic data generation)
        ↓
Data inspection & cleaning
        ↓
PostgreSQL / SQL analysis
        ↓
Power Query
        ↓
Power BI data model
        ↓
DAX & KPI development
        ↓
Interactive dashboards
        ↓
Executive insights & recommendations
```

---

## 📁 Project Structure

```text
Product-Growth-Intelligence-Platform/
│
├── README.md
├── Images/
│   ├── banner.png
│   ├── executive-overview.png
│   ├── customer-analytics.png
│   ├── product-analytics.png
│   ├── marketing-analytics.png
│   ├── customer-retention.png
│   ├── insights.png
│   └── data-model.png
│
├── Data/
├── SQL/
└── Power BI/
    ├── PGIP.pbix
    └── Product_Growth_Intelligence.pdf
```

---

## 📈 Future Enhancements

- Scheduled data refresh through Power BI Service
- Row-level security for different business teams
- Automated KPI threshold alerts
- Predictive churn modeling
- Customer lifetime value and revenue forecasting
- Advanced marketing attribution

> These are proposed enhancements and are not part of the completed project.

---

## 👤 Author

**Muhammed Irshad M K**

Junior Data Analyst | Power BI | SQL | Python

**Project Focus:** Product Analytics · Customer Retention · Marketing Funnel · Executive Reporting · Business Intelligence

- 🌐 Portfolio: [irshad480.github.io](https://irshad480.github.io/)
- 💼 LinkedIn: [Muhammed Irshad M K](https://www.linkedin.com/in/muhammed-irshad-b21523360)
- 🐙 GitHub: [irshad480](https://github.com/irshad480)
- ✉️ Email: [muhd.irshad.mk@gmail.com](mailto:muhd.irshad.mk@gmail.com)
