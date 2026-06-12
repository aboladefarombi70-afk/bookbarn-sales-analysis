# 📊 BookBarn Sales & Membership Analysis

> A Business Intelligence project transforming 20,000 rows of UK bookstore sales data into an interactive Tableau dashboard.

[![Tableau](https://img.shields.io/badge/Tableau-Public-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/abolade.farombi/viz/Bookbarn_Tableau/BookBarnDashboard)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/Status-Complete-success)

![Dashboard Preview](screenshots/11_dashboard.jpg)

## 🔗 Live Interactive Dashboard

**[View the dashboard on Tableau Public →](https://public.tableau.com/app/profile/abolade.farombi/viz/Bookbarn_Tableau/BookBarnDashboard)**

You can also see all my Tableau visualisations on my [Tableau Public profile](https://public.tableau.com/app/profile/abolade.farombi/vizzes).

---

## 📌 Project Overview

**BookBarn** is a community-based UK bookstore with branches across 15 cities. As a Data Analyst, I was given a 20,000-row dataset of sales and membership records and asked to surface actionable insights for management.

This project covers the full Business Intelligence workflow:

- 🧹 **Data preparation** and field-type validation
- 🔢 **Custom calculated fields** including REGEX-based string parsing and date arithmetic
- 📈 **Five focused analyses** answering specific business questions
- 🎯 **Interactive dashboard** with cross-chart filters and personalised branding

---

## 🎯 Key Insights

| # | Finding | Business Implication |
|---|---------|---------------------|
| 1 | **Glasgow led on total profit (£20,904)**, narrowly ahead of Cardiff (£20,587) and London (£18,731) | Geographic profit is well-distributed — no single-market dependency risk |
| 2 | **Academic and Technology categories generated near-equal sales in 2023** (£98k vs £97k) | Strong dual product-market fit; Science (£38k) presents growth opportunity |
| 3 | **Five branches consistently underperformed** with sales ranging £35k–£40k | Clear shortlist for staffing, marketing, or stock review |
| 4 | **Top 5 customers placed 68–83 orders each** vs the typical ~5 per customer | Ready-made segment for premium membership or eBook beta access |
| 5 | **All 30 branches contributed 2.6%–4.5% of total revenue** | Resilient distributed model — no single point of commercial failure |

---

## 🛠 Tools & Techniques

### Software
- **Tableau Public Desktop** for visualisation and dashboard design
- **Microsoft Word** for the accompanying analytical report

### Calculated Fields Built
| Field | Formula | Purpose |
|-------|---------|---------|
| Order Total | `[Quantity] * [Price]` | Gross sales per order |
| Order Profit | `ROUND([Order Total] * 0.20, 2)` | 20% margin applied and rounded |
| Membership Expiry Date | `DATEADD('month', 12, [Subscription Start Date])` | Annual renewal tracking |
| Street Name | `TRIM(REGEXP_REPLACE(SPLIT([Address], ",", 1), "^\d+\s+", ""))` | Address parsing using regex |

### Tableau Features Used
- Top-N filters with field-based ranking
- Quick Table Calculations (Percent of Total)
- Geographic role mapping for UK city geocoding
- Dashboard interactivity via "Apply to Worksheets → All Using This Data Source"
- Measure Names / Measure Values pattern for multi-metric tables

---

## 📁 Repository Structure

```
bookbarn-sales-analysis/
│
├── README.md                          # You are here
├── data/
│   └── BookBarn_Sales_Cleaned.csv     # Cleaned 20,000-row dataset
├── tableau/
│   └── BookBarn_Tableau.twbx          # Packaged Tableau workbook
├── screenshots/                       # Step-by-step visuals
│   ├── 01_data_source.jpg
│   ├── 02_street_name.jpg
│   ├── 03_membership_expiry.jpg
│   ├── 04_order_total.jpg
│   ├── 05_order_profit.jpg
│   ├── 06_bottom_5_branches.jpg
│   ├── 07_top_3_categories.jpg
│   ├── 08_profit_by_city.jpg
│   ├── 09_top_5_customers.jpg
│   ├── 10_branch_sales_pct.jpg
│   └── 11_dashboard.jpg
└── docs/
    └── BookBarn_Individual_Report.pdf # Full written report
```

---

## 📊 Visualisations

### Bottom 5 Branches by Total Sales
![Bottom 5 branches](screenshots/06_bottom_5_branches.jpg)

### Top 3 Product Categories — 2023
![Top 3 categories](screenshots/07_top_3_categories.jpg)

### Total Profit by City
![Profit by city](screenshots/08_profit_by_city.jpg)

### Top 5 Customers by Purchase Count
![Top 5 customers](screenshots/09_top_5_customers.jpg)

### Final Interactive Dashboard
![Dashboard](screenshots/11_dashboard.jpg)

🔗 **[Try the interactive version on Tableau Public →](https://public.tableau.com/app/profile/abolade.farombi/viz/Bookbarn_Tableau/BookBarnDashboard)**

---

## 🧠 What I Learned

- **The most valuable insight is often the one that contradicts an assumption.** I expected London to dominate profit — Glasgow and Cardiff actually led. Geographic assumptions are worth testing with data, not relying on intuition.
- **Calculated fields are where Tableau gets powerful.** Getting the formulas right at the source means every chart downstream is correct, and the same logic powers the entire dashboard.
- **A good dashboard doesn't just show numbers — it tells you which question to ask next.** The bottom-5 branches chart doesn't tell you *why* those branches underperform, but it tells you where to look first.
- **Visual variety matters.** Mixing bar charts, a pie chart, a geographic map, and a sortable table kept the dashboard scannable rather than monotonous.

---

## 📂 Dataset Notes

The dataset is **synthetic** (20,000 rows, 14 columns) covering UK sales transactions from 2022–2024. It includes:

- Order details (ID, date, quantity, price)
- Customer information (ID, name, address, demographics)
- Branch and city identifiers
- Membership tiers (Basic, Premium) and subscription dates
- Product categories (Academic, Technology, Science, Art, and others)

No real customer data is included — all names and addresses are fabricated for educational use.

---

## 📜 License

This project is open-sourced under the MIT License. Feel free to fork, adapt, or use as inspiration for your own BI portfolio work.

---

## 👤 About Me

**Abolade Farombi**
Data Analyst | Northumbria University

🔗 [Tableau Public](https://public.tableau.com/app/profile/abolade.farombi/vizzes) · [LinkedIn](#) · [Email](mailto:your.email@example.com)

*Replace the LinkedIn `#` with your profile URL and update the email when ready to make this repo public.*

---

⭐ *If you found this project useful, consider giving it a star!*
