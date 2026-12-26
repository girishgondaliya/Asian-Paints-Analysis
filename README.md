<div align="center">

# -- ! Asian Paints Executive Performance Dashboard ! --
### *A 5-Page Power BI Report on Revenue, Regions, Products, Dealers, and Forecasting*

[![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measures-E8272A?style=for-the-badge&logo=microsoft&logoColor=white)](https://dax.guide/)
[![PowerQuery](https://img.shields.io/badge/Power%20Query-ETL-0078D4?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![Star Schema](https://img.shields.io/badge/Data%20Model-Star%20Schema-0A2472?style=for-the-badge&logo=databricks&logoColor=white)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

<br/>

> *"Every great color starts with a blend — and every great decision starts with the right data."*

</div>

---

## 📋 Table of Contents

- [🖼️ Dashboard Preview](#️-dashboard-preview)
- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [🗃️ Part A — Data Model](#️-part-a--data-model)
- [📊 Part B — Dashboard Pages](#-part-b--dashboard-pages)
- [📁 Part C — Dataset Reference](#-part-c--dataset-reference)
- [🛠️ Tech Stack](#️-tech-stack)
- [⚙️ How to Run](#️-how-to-run)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 🖼️ Dashboard Preview

<div align="center">

**1. Executive Overview**

<img src="Outputs/1_Executive_page.png" alt="Executive Overview Page" width="90%"/>

**2. Regional Performance**

<img src="Outputs/2_Regional_Performance.png" alt="Regional Performance Page" width="90%"/>

**3. Product Analytics**

<img src="Outputs/3_Product_Analytics.png" alt="Product Analytics Page" width="90%"/>

**4. Dealer Performance**

<img src="Outputs/4_Dealer_Performance.png" alt="Dealer Performance Page" width="90%"/>

**5. Trends & Executive Summary**

<img src="Outputs/5_Trends_Executive_Summary.png" alt="Trends and Executive Summary Page" width="90%"/>

</div>

---

## 📌 Overview

The **Asian Paints Executive Performance Dashboard** is an interactive Power BI report that gives leadership a complete view of a paint and coatings business: revenue, profit, regions, products, dealers, and the outlook ahead. It is built on a **star-schema data model** with **300,000 sales invoices**, **5,000 dealers**, and **500 products** across **150 regions** and **28 states**.

The report has **five pages** with a shared sidebar and page-specific filters, covering:

- Headline revenue, profit, margin, and order KPIs with prior-year comparison
- Revenue against target by month, category, and region
- Product, category, and inventory performance
- Dealer ranking, satisfaction, visits, and geography
- Monthly trends, cumulative revenue, and a six-month forecast

> **Data range:** 1 Jan 2022 to 31 Dec 2025

---

## 🎯 Problem Statement

> **Objective:** Give executives one place to track business performance against targets and find which regions, products, and dealers drive growth.

| 📂 Business Question | 📄 Answered On | 🔍 Key Measures |
|---------------------|----------------|-----------------|
| How is the business doing overall? | Executive Overview | Revenue, Profit, Margin %, Orders, Target Achievement % |
| Which regions and states lead? | Regional Performance | Revenue by Region/State, Contribution %, Margin Heatmap |
| Which products and categories win? | Product Analytics | Top Products, Revenue by Category, Inventory Turnover |
| Which dealers deliver the most? | Dealer Performance | Revenue per Dealer, Satisfaction, Visits, Dealer Type |
| Where are we heading? | Trends & Executive Summary | YoY Growth %, YTD Cumulative, Revenue Forecast |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📑 **5 Report Pages** | Overview, Regional, Product, Dealer, and Trends & Forecasting |
| 🎛️ **Rich Filters** | Date, Region, Zone, State, City, Category, Sub-Category, Product, Price Tier, Dealer Type, Hierarchy Level |
| 📐 **KPI Cards** | Value, prior-year value, and change on every card |
| 🎯 **Target Tracking** | Monthly and regional revenue vs target with achievement % |
| 🗺️ **Maps** | Bubble and filled maps for revenue and dealer locations |
| 🌡️ **Heatmap** | State by region profit margin matrix |
| 🔮 **Forecast** | Six-month revenue forecast with YoY growth trend |
| 🧾 **Executive Summary Strip** | Short written takeaways on growth, profit, targets, and outlook |
| 🗃️ **Star Schema** | Dimension and fact tables for flexible slicing |

---

## 🏗️ Project Structure

```
📦 asian-paints-dashboard/
│
├── 📊 Asian_Paints.pbix                  ← Power BI report file
│
├── 📂 data/
│   ├── DimDate_b9578b.csv                ← Date dimension (1,461 days)
│   ├── DimProduct_9daf13.csv             ← Product dimension (500 products)
│   ├── DimRegion.csv                     ← Region dimension (150 locations)
│   ├── DimDealer.csv                     ← Dealer dimension (5,000 dealers)
│   ├── DimCustomer_1.csv                 ← Customer dimension (100,000 customers)
│   ├── ProductCostMaster.csv             ← Product cost components (500)
│   ├── FactSales.csv                     ← Sales invoices (300,000)
│   ├── FactTargets.csv                   ← Revenue and profit targets (30,000)
│   ├── FactInventory.csv                 ← Stock snapshots (100,000)
│   ├── FactDealerVisits.csv              ← Dealer visits (100,000)
│   └── MarketingCampaigns.csv            ← Campaign budget and spend (1,000)
│
├── 🖼️ Outputs/
│   ├── 1_Executive_page.png
│   ├── 2_Regional_Performance.png
│   ├── 3_Product_Analytics.png
│   ├── 4_Dealer_Performance.png
│   └── 5_Trends_Executive_Summary.png
│
└── 📄 README.md                          ← Project documentation
```

---

## 🔄 Project Workflow

```
Raw CSV Files
      │
      ▼
┌──────────────────────────────────┐
│  Power Query: Import & Clean     │  ← Data types, naming, checks
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  Star-Schema Data Model          │  ← Dims + Facts, relationships
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  DAX Measures                    │  ← Revenue, Profit, Margin, YoY, Achievement %
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│  5-Page Interactive Dashboard    │  ← KPIs, charts, maps, filters
└────────────────┬─────────────────┘
                 │
                 ▼
   Executive Insights & Forecast ✅
```

---

## 🗃️ Part A — Data Model

### 🧩 1. Tables

| Table | Type | Rows | Grain |
|-------|------|------|-------|
| `FactSales` | Fact | 300,000 | One row per invoice |
| `FactTargets` | Fact | 30,000 | Date × Region × Product |
| `FactInventory` | Fact | 100,000 | Date × Product × Region |
| `FactDealerVisits` | Fact | 100,000 | One row per dealer visit |
| `DimDate` | Dimension | 1,461 | One row per day (2022–2025) |
| `DimProduct` | Dimension | 500 | One row per product |
| `DimRegion` | Dimension | 150 | One row per region location |
| `DimDealer` | Dimension | 5,000 | One row per dealer |
| `DimCustomer` | Dimension | 100,000 | One row per customer |
| `ProductCostMaster` | Lookup | 500 | Manufacturing, packaging, and transport cost per product |
| `MarketingCampaigns` | Standalone | 1,000 | One row per campaign |

### 🔗 2. Relationships

```
DimDate ──────────┬──< FactSales >──┬────────── DimProduct ──── ProductCostMaster
                  │       │         │
                  │       │         └────────── DimDealer ──< FactDealerVisits
                  │       │
                  │       ├────────────────────── DimCustomer
                  │       └────────────────────── DimRegion
                  │
                  ├──< FactTargets >── DimRegion / DimProduct
                  └──< FactInventory >─ DimRegion / DimProduct
```

| From | To | Cardinality |
|------|----|-------------|
| `DimDate[DateKey]` | `FactSales[DateKey]` | One-to-Many |
| `DimDate[DateKey]` | `FactTargets[DateKey]` | One-to-Many |
| `DimDate[DateKey]` | `FactInventory[DateKey]` | One-to-Many |
| `DimDate[DateKey]` | `FactDealerVisits[DateKey]` | One-to-Many |
| `DimProduct[ProductID]` | `FactSales[ProductID]` | One-to-Many |
| `DimProduct[ProductID]` | `FactTargets[ProductID]` | One-to-Many |
| `DimProduct[ProductID]` | `FactInventory[ProductID]` | One-to-Many |
| `DimProduct[ProductID]` | `ProductCostMaster[ProductID]` | One-to-One |
| `DimRegion[RegionID]` | `FactSales[RegionID]` | One-to-Many |
| `DimRegion[RegionID]` | `FactTargets[RegionID]` | One-to-Many |
| `DimRegion[RegionID]` | `FactInventory[RegionID]` | One-to-Many |
| `DimDealer[DealerID]` | `FactSales[DealerID]` | One-to-Many |
| `DimDealer[DealerID]` | `FactDealerVisits[DealerID]` | One-to-Many |
| `DimCustomer[CustomerID]` | `FactSales[CustomerID]` | One-to-Many |

> Relationships are inferred from the shared key columns in the CSV files.

---

## 📊 Part B — Dashboard Pages

### 🏠 Page 1 — Executive Overview

High-level business health against targets.

| KPI | Value | Previous Year | Change |
|-----|-------|---------------|--------|
| 💰 Total Revenue | ₹7,017M | ₹5,255M | ▲ 33.5% |
| 📈 Total Profit | ₹2,280M | ₹1,708M | ▲ 33.5% |
| 📊 Profit Margin % | 32.50% | 32.50% | ▼ 0.01% |
| 🛒 Total Orders | 300K | 225K | ▲ 33.5% |
| 🎯 Target Achievement % | 9.29% | 9.22% | ▲ 0.07% |

**Filters:** Date · Region · Product Category · Dealer Type · State · Zone

**Visuals:** Revenue Trend (Monthly) · Revenue vs Target (Monthly) · Revenue by Category (treemap) · Revenue by Region (map) · Executive Scorecard (vs Target)

| Category | Revenue |
|----------|---------|
| Putty | ₹1,154.52M |
| Interior Emulsion | ₹1,138.31M |
| Wood Finish | ₹1,021.56M |
| Industrial Coating | ₹1,020.38M |
| Primer | ₹989.56M |
| Exterior Emulsion | ₹891.07M |
| Waterproofing | ₹801.2M |

> **Insight:** Revenue and profit are both up about **33.5%** year over year, with margin steady near **32.5%**. Putty and Interior Emulsion are the two largest categories.

---

### 🌍 Page 2 — Regional Performance

Performance across Region → Zone → State → City.

| KPI | Value |
|-----|-------|
| 💰 Total Revenue | ₹7,017M |
| 📈 Total Profit | ₹2,280M |
| 🎯 Target Achievement % | 9.29% |
| 🛒 Total Orders | 300K |
| 📊 Profit Margin % | 32.50% |

**Filters:** Date · Hierarchy Level · Product Category · Dealer Type · State · Zone

**Visuals:** Revenue by Region (filled map) · Top Revenue by Region (table) · Top 10 Revenue by State (table) · Revenue vs Target by Region (column and line) · Profit Margin Heatmap (State × Region)

| Region | Revenue Contribution |
|--------|---------------------|
| West | 25% |
| Central | 19% |
| East | 19% |
| North | 19% |
| South | 18% |

> **Insight:** **West** is the top region with about a quarter of revenue, while the other four regions are close together at 18% to 19%. Margins in the heatmap stay tightly between **32% and 33%** across states.

---

### 🎨 Page 3 — Product Analytics

Insights across Category → Sub-Category → Product.

| KPI | Value |
|-----|-------|
| 💰 Total Revenue | ₹7,017M |
| 📈 Total Profit | ₹2,280M |
| 📊 Profit Margin % | 32.50% |
| 📦 Total Products | 500 |
| 🔄 Avg Inventory | 3% (previous year 3.30%) |

**Filters:** Date · Hierarchy Level · Category · Sub-Category · Product · Price Tier

**Visuals:** Top 10 Product Revenue · Top 10 Product Profit · Revenue by Category (donut) · Inventory Turnover (column) · Top Products by Revenue (table) · Revenue vs Profit Scatter Analysis

| Top Products by Revenue | Revenue | Profit |
|-------------------------|---------|--------|
| Asian Paint Product 399 | ₹16.7M | ₹5.4M |
| Asian Paint Product 200 | ₹16.0M | ₹5.3M |
| Asian Paint Product 222 | ₹15.8M | ₹5.1M |

> **Insight:** The same products lead both revenue and profit (399, 200, 222, 162), so high-revenue items are also high-profit. The scatter view points to expanding high-margin products and improving margin on high-revenue, low-margin ones.

---

### 🤝 Page 4 — Dealer Performance

Dealer ranking, satisfaction, visits, and locations.

| KPI | Value | Previous Year | Change |
|-----|-------|---------------|--------|
| 💰 Total Revenue | ₹7,017M | ₹5,255M | ▲ 33.5% |
| 📈 Total Profit | ₹2,280M | ₹1,708M | ▲ 33.5% |
| 🏪 Total Dealers | 5,000 | 5,000 | ▲ 0.0% |
| 🛒 Total Orders | 300K | 225K | ▲ 33.5% |
| 💵 Avg Revenue per Dealer | ₹1,403K | ₹1,051K | ▲ 33.5% |
| ⭐ Avg Dealer Satisfaction | 4.17 | 4.17 | ▲ 0.00 |

**Filters:** Date · Hierarchy Level · Dealer Type · Region · Zone · State · City

**Visuals:** Top 10 Dealers by Revenue · Revenue per Dealer (Distribution) · Dealer Visits Trend (Monthly) · Dealer Satisfaction Rating (donut) · Revenue by Dealer Type · Dealer Location Map · Top 5 City by Dealer Revenue

| Top Dealer | Revenue |
|------------|---------|
| Dewan Inc | ₹7.4M |
| Kala and S… | ₹6.0M |
| Baral Ltd | ₹5.5M |
| Dora Group | ₹5.1M |
| Kala LLC | ₹5.0M |

> **Insight:** The five dealer types (Distributor, Retail, Silver, Premium, Gold) each bring in ₹441M to ₹467M at margins near **32.5%**, so no single type dominates. Monthly dealer visits stay steady around 6K, and **Jamnagar** leads the cities by dealer revenue.

---

### 📈 Page 5 — Trends & Executive Summary

Performance trends, growth, and outlook.

| KPI | Value | Previous Year |
|-----|-------|---------------|
| 💰 YTD Revenue | ₹7,017M | ₹5,255M |
| 📈 YTD Profit | ₹2,280M | ₹1,708M |
| 📊 Profit Margin % | 32.50% | 32.50% |
| 📈 Revenue YoY % | 33.53% | 50.27% |
| 📈 Profit YoY % | 33.51% | 50.31% |
| 🛒 Total Orders | 300K | 225K |

**Filters:** Date · Hierarchy Level · Region · Zone · Category · Dealer Type

**Visuals:** Revenue Trend (Monthly vs previous year) · Profit Trend (Monthly vs previous year) · YTD Revenue (Cumulative) · Revenue Forecast · Executive Scorecard (vs Target) · YoY Growth Trend (%) · Executive Summary strip

> **Insight:** Monthly revenue holds between about **₹571M and ₹605M**, and cumulative revenue climbs steadily through the year. The forecast projects revenue to stay in the same range over the next six months.

---

## 📁 Part C — Dataset Reference

| File | Columns |
|------|---------|
| `DimDate_b9578b.csv` | `DateKey`, `Date`, `Year`, `Quarter`, `Month`, `MonthName` |
| `DimProduct_9daf13.csv` | `ProductID`, `ProductName`, `Category`, `SubCategory` |
| `DimRegion.csv` | `RegionID`, `Region`, `Zone`, `State`, `City` |
| `DimDealer.csv` | `DealerID`, `DealerName`, `DealerType`, `City`, `State` |
| `DimCustomer_1.csv` | `CustomerID`, `CustomerName`, `CustomerType` |
| `ProductCostMaster.csv` | `ProductID`, `ManufacturingCost`, `PackagingCost`, `TransportationCost` |
| `FactSales.csv` | `InvoiceID`, `DateKey`, `ProductID`, `DealerID`, `CustomerID`, `RegionID`, `Quantity`, `SalesAmount`, `DiscountAmount`, `NetSales`, `CostAmount`, `ProfitAmount` |
| `FactTargets.csv` | `DateKey`, `RegionID`, `ProductID`, `RevenueTarget`, `ProfitTarget` |
| `FactInventory.csv` | `InventoryID`, `DateKey`, `ProductID`, `RegionID`, `OpeningStock`, `ClosingStock` |
| `FactDealerVisits.csv` | `VisitID`, `DateKey`, `DealerID`, `SalesRepID`, `VisitType`, `RevenueGenerated` |
| `MarketingCampaigns.csv` | `CampaignID`, `CampaignName`, `Budget`, `Spend` |

**Reference values**

| Field | Values |
|-------|--------|
| Categories (7) | Putty, Interior Emulsion, Wood Finish, Industrial Coating, Primer, Exterior Emulsion, Waterproofing |
| Regions (5) | West, Central, East, North, South |
| Dealer Types | Distributor, Retail, Silver, Premium, Gold |
| Coverage | 28 states, 119 cities |

> ⚠️ **Data note:** This is a sample dataset created for analytics practice. Asian Paints and its logo are trademarks of their owner, and the figures here are not real company data.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 📊 **Power BI Desktop** | Report building, visuals, and navigation |
| 🔄 **Power Query (M)** | Data import and cleaning |
| 📐 **DAX** | Measures for revenue, profit, margin, YoY growth, and target achievement |
| 🗃️ **Star Schema Modeling** | Dimension and fact table design |
| 📄 **CSV** | Source data format |

---

## ⚙️ How to Run

**Step 1 — Download the project**
```
Download or clone the repository, including the data folder and Asian_Paints.pbix
```

**Step 2 — Open the report**
```
Open Asian_Paints.pbix in Microsoft Power BI Desktop
```

**Step 3 — Point the data source to your folder**
```
Home → Transform Data → Data source settings → Change Source
Update the path to the folder where the CSV files are stored
```

**Step 4 — Refresh**
```
Click Refresh, then use the sidebar to switch pages and the filters to slice the data
```

---

## 📈 Results & Insights

- ✅ **Strong growth** — ₹7,017M revenue and ₹2,280M profit, both up about 33.5% year over year
- 📊 **Steady margin** — 32.50%, unchanged from the previous year
- 🛒 **Order volume** — 300K orders, up from 225K
- 🎨 **Category leaders** — Putty (₹1,154.52M) and Interior Emulsion (₹1,138.31M)
- 🌍 **Top region** — West contributes about 25% of revenue
- 🤝 **Dealer network** — 5,000 dealers averaging ₹1,403K revenue, with a 4.17 satisfaction score
- 🔮 **Outlook** — Forecast keeps monthly revenue in the ₹570M to ₹605M range

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🗃️ **Scalable Model** | Star schema handles 300K invoices and 100K+ row fact tables smoothly |
| 🎛️ **Interactive** | Filters on every page, including geography, product, and dealer dimensions |
| 📊 **Complete View** | Revenue, products, regions, dealers, and forecast in one report |
| 🎯 **Target Aware** | Targets built into the overview, regional, and scorecard views |
| 🧾 **Executive Ready** | KPI cards, written summaries, and a one-line takeaway per page |
| 🔄 **Refreshable** | Replace the CSVs and refresh to update every page |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

> *This is an educational analytics project. Asian Paints is a trademark of its respective owner and is used here for demonstration only. This project is not affiliated with or endorsed by Asian Paints.*

---

## 👤 Author

<div align="center">

### Girish Gondaliya

[![GitHub](https://img.shields.io/badge/GitHub-girishgondaliya-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/girishgondaliya/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/girishgondaliya/)

> *"Data tells you what happened — good dashboards tell you what to do next."*

**🎓 Role:** Data Analyst | Power BI Developer \
**📍 Location:** India\
**🛠️ Skills:** Power BI · DAX · Power Query · Data Modeling · Data Visualization

</div>

---

## 🙏 Acknowledgements

- 📚 [Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/) — Official Power BI learning resources
- 🔢 [DAX Guide](https://dax.guide/) — DAX function reference
- 🔄 [Power Query Documentation](https://learn.microsoft.com/en-us/power-query/) — M language and data transformation
- 🌟 [Star Schema Guidance](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema) — Data modeling best practices
- 💬 [Power BI Community](https://community.powerbi.com/) — Dashboard design help and inspiration

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 26 December, 2026*

</div>
