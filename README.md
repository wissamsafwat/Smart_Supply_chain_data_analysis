# DataCo Smart Supply Chain Analytics & Executive Insights

**Group Code:** `YAT792A_CAI5_DAT1_S2` | **Team 3**

An end-to-end Power BI and SQL Server Business Intelligence solution analyzing global retail supply chain operations across executive performance, customer profitability, order fulfillment, product catalogs, and shipping logistics.

This project transforms over 180K+ raw operational order rows (2015–2018 across 5 global markets) into actionable business intelligence through Excel and Power Query ETL cleaning, SQL Server relational modeling, star-schema architecture, dynamic DAX measures, and bookmark-driven interactive reporting.

The solution consists of five analytical report pages supported by a dedicated Landing Page navigation hub, embedded Key Insights, and strategic recommendations. Throughout development, this repository served as our central collaborative workspace for sharing datasets, SQL scripts, and individual dashboard modules before consolidating everything into the final deliverable.

---

## Project Roadmap

![Project Roadmap](Images/Project%20Roadmap.jpg)

---

## Executive Data Story: Growth, Bottlenecks & Margin Protection

Across all five analytical modules, DataCo's operational data tells a unified story: **rapid top-line expansion and 100% product availability are being held back by unrealistic express shipping promises, deep discounting, and payment fraud leakage.**

1. **Strong Revenue Growth Masked by a Fulfillment Bottleneck *(Executive Summary)*:**
   DataCo achieved strong expansion with sales rising **+29.6% YoY** (**$30.82M** overall across **57K** orders and **172K** items sold) and a **13.59%** period profit margin (**11.97%** overall), anchored by **LATAM** and **Europe**, **Consumer** buyers (**52.9%** of revenue), and **Fan Shop** (approx. 50% of department revenue). However, **only 40.83% of orders ship on time or in advance**, with **First Class** and **Second Class** express shipments experiencing severe delivery delays.
2. **Delivery Friction & Unchecked Discounts Are Eroding Loyalty *(Customer Operations)*:**
   Persistent delivery delays are taking a measurable toll on retention—**Repeat Customer Rate fell from 60.97% (2015) and 60.80% (2016) down to 49.70% in 2017**, while average orders per customer dropped from **2.06 to 1.75**. Furthermore, high revenue does not guarantee profit: several high-spending accounts generate **negative profit margins** (such as Mary Smith at **-9.18%**) due to aggressive discounting and shipping costs, whereas **Corporate** accounts reach a **12.45% margin** in 2017 and **California** anchors US performance (**$4.98M** sales, **$594.1K** profit, **11.94%** margin).
3. **The Discount Sweet Spot & `TRANSFER` Fraud Concentration *(Orders & Fulfillment)*:**
   Even when 2017 order volumes dipped in countries like the USA, China, and India, **Average Order Value (AOV) still rose +5% over 2016**, led by **Fan Shop** (38–39% of items) and **Apparel** (27%). Margin analysis reveals that **1–5% discounts maximize average order profit at $34.4** (outperforming even 0% discounts by lifting basket size) and **6–10% holds strong at $31.2**, whereas steep **21–25% discounts slash order profit to $20.4**. Meanwhile, while cancellations edged down (**2.11% in 2015 → 2.05% in 2017**), virtually all **2.5K canceled and suspected-fraud orders** are concentrated in **`TRANSFER`** payments, whereas **`CASH`** payments consistently post the highest margins (**12.58%–12.83%**).
4. **High-Margin Catalog Winners Held Back by SKU Delivery Drag *(Product, Category & Department)*:**
   Across **100 YTD tracked products** (**118** full catalog) with **100% availability** and **$114.17K** average sales per SKU, revenue is concentrated—the top product and leading category each represent **20%** of YTD share, led by **Perfect Fitness Perfect Rip Deck** (approx. $1.43M sales, approx. $0.19M profit), **Diamondback Women's Serene Classic Comfort Bi** (approx. $1.37M sales, approx. $0.14M profit), and **Nike Men's Free 5.0+ Running Shoe** (approx. $1.20M sales, approx. $0.15M profit). While **Fan Shop** (approx. 11.87% margin) and **Apparel** lead volume, **Golf (approx. 12.28%)** and **Footwear (approx. 12.01%)** deliver stronger department margins, and high-benefit categories like **Cleats** (**13.09%** margin, approx. $282K benefit), **Men's Footwear** (**12.69%** margin, approx. $141K benefit), **Fishing** (**12.41%** margin), and **Electronics** (**12.80%** margin) outperform lagging lines like **Kids' Golf Clubs** (**10.01%** margin).
5. **The Root Cause Is an SLA Design Flaw, Not Seasonal Chaos *(Shipment Performance)*:**
   The actual order cycle stays flat at **3.50 days** across all years (against **2.93 scheduled days**), and the annual late-delivery rate remains locked between **54.5% and 55.2%** (**54.8%** overall)—proving lateness is structural rather than seasonal. **Standard Class** handles **59.8%** of shipments with the lowest late rate (**38.1%**), whereas **First Class** suffers a **95.3%** late rate simply because it is promised in **1 day** but consistently takes **2 days** to deliver.

---

## Dashboard Overview & Page-Level Insights

The solution includes a dedicated Landing Page and five analytical report pages, each equipped with a collapsible bookmark-driven Filter Drawer (`Filters`), conditional KPI reference labels, and embedded Key Insights & Recommendations:

### 1. Executive Summary
- **Purpose:** Monitor overall business performance, regional concentration, and high-level operational health.
- **Key Insights:**
  - **Strong Revenue & Margin Growth:** Sales rose **+29.6% YoY** (**$30.82M** overall, **57K** orders, **172K** items sold) with a **13.59%** period profit margin (**11.97%** overall), demonstrating healthy top-line expansion.
  - **Regional & Department Concentration:** **LATAM** ($9.2M) and **Europe** ($8.7M) lead global revenue, while **Fan Shop** dominates department sales (approx. 50% of total revenue), creating heavy reliance on a single category.
  - **Consumer Segment Dominance:** **Consumer** accounts for over half of total revenue (**52.9%**), followed by **Corporate** (**33.55%**) and **Home Office** (**13.56%**).
  - **Fulfillment Bottleneck:** Only **40.83%** of orders ship on time or in advance, with **First Class** and **Second Class** shipments experiencing disproportionately high late-delivery rates.
- **Page Recommendations:**
  - Audit carrier schedules and warehouse dispatch times for **First Class** and **Second Class** orders to raise the **40.83%** on-time delivery rate.
  - Replicate **Fan Shop** promotional strategies across **Apparel**, **Golf**, and **Footwear**, while expanding targeted campaigns in **Pacific Asia** and **USCA**.
  - Maintain acquisition momentum in **Consumer** while offering tailored bulk contracts and tighter discount controls to grow **Corporate** profitability.

### 2. Customer Operations Performance Analysis
- **Purpose:** Evaluate customer retention, account profitability, and segment contribution.
- **Key Insights:**
  - **Declining Customer Retention:** Repeat Customer Rate dropped from **60.97%** (2015) and **60.80%** (2016) to **49.70%** in 2017, while average orders per customer declined from **2.06** to **1.75** (alongside lower average sales and profit per customer).
  - **Segment & Geographic Performance:** **Consumer** leads overall sales and profit, while **Corporate** achieves stronger profit margins (**12.45%** in 2017). **California** anchors US performance with **$4.98M** in sales and **$594.1K** in profit (**11.94%** margin).
  - **Revenue vs. Profitability Gap:** High-spending buyers can still generate negative profit margins (e.g., Mary Smith at **-9.18%**) due to excessive discounts, shipping costs, or low-margin product mixes.
  - **Shipping & Category Preferences:** **Standard Class** is the preferred shipping method across all segments, while **Fan Shop** and **Apparel** lead customer-driven department revenue.
- **Page Recommendations:**
  - Launch personalized loyalty programs and recency/frequency win-back campaigns to reverse the **49.70%** repeat-rate decline and lift customer lifetime value (CLV).
  - Audit high-spending accounts with negative profit margins to curb excessive discounting and unprofitable order mixes.
  - Retain high-margin **Corporate** accounts with tailored offers while expanding geographic acquisition beyond core hubs like **California**.

### 3. Orders & Fulfillment Performance Analysis
- **Purpose:** Analyze order volume stability, discount tier profitability, and payment risk.
- **Key Insights:**
  - **Resilient AOV Despite Regional Order Dips:** While 2017 saw order drops in countries such as the USA, China, and India, **Average Order Value (AOV) rose +5% over 2016** (with a flat **3.50-day** order cycle across all years).
  - **1–10% Discounts Maximize Order Profit:** Average order profit peaks in the **1–5%** discount tier (**$34.4**, higher than even 0% discounts) and **6–10%** (**$31.2**) before eroding to **$20.4** in the **21–25%** tier.
  - **Fraud Concentration in `TRANSFER` Payments:** Overall cancellation rates improved slightly (**2.11%** in 2015 → **2.07%** in 2016 → **2.05%** in 2017), but all **2.5K canceled and suspected-fraud orders** (approx. 0.9K in 2015, approx. 0.9K in 2016, approx. 0.7K in 2017) concentrate in **`TRANSFER`** transactions.
  - **Category & Payment Stability:** **Fan Shop** (38–39% of items) and **Apparel** (27%) lead annual volume, while **`CASH`** consistently delivers the highest profit margin (**12.83%** in 2015, **12.62%** in 2016, **12.58%** in 2017).
- **Page Recommendations:**
  - Implement pre-fulfillment verification and risk scoring for **`TRANSFER`** orders before moving them to `PROCESSING`, and audit high-value or heavily discounted transfers.
  - Keep promotional discounts within the **1–10% sweet spot** to lift basket size without eroding order profit, and introduce exclusive perks for high-margin **`CASH`** payments.

### 4. Product, Category & Department Performance Analysis
- **Purpose:** Evaluate catalog concentration, category margins, and product-level fulfillment delays.
- **Key Insights:**
  - **Catalog Breadth & Top-SKU Concentration:** Tracks **100 YTD products** (**118** full catalog) with a **100% availability rate** and **$114.17K** average sales per product. Top product and leading category contributions each stand at **20%** YTD, led by **Perfect Fitness Perfect Rip Deck** (approx. $1.43M sales, approx. $0.19M profit), **Diamondback Women's Serene Classic Comfort Bi** (approx. $1.37M sales, approx. $0.14M profit), and **Nike Men's Free 5.0+ Running Shoe** (approx. $1.20M sales, approx. $0.15M profit).
  - **Department Sales vs. Margin Trade-Off:** **Fan Shop** (approx. 11.87% margin) and **Apparel** lead overall sales volume, whereas **Golf (approx. 12.28% margin)** and **Footwear (approx. 12.01% margin)** post stronger profitability than **Fan Shop** and **Fitness (approx. 11.94% margin)**.
  - **Category Dispersion & Benefit Spread:** **Fishing** ($2,270.76K sales, $281.89K profit, 5,531 orders, **12.41%** margin) and **Cleats** ($1,437.51K sales, $188.11K profit, 7,344 orders, **13.09%** margin, approx. $282K total benefit) lead core revenue, alongside **Men's Footwear** (**12.69%** margin, 6,855 orders, approx. $141K benefit) and **Electronics** (**12.80%** margin, 705 orders). Lower-volume lines like **Kids' Golf Clubs** ($88.99K sales, 372 orders, **10.01%** margin) trail in both scale and margin.
- **Page Recommendations:**
  - Prioritize inventory depth and promotional visibility for high-margin, high-benefit winners (**Cleats**, **Men's Footwear**, and top running/fitness SKUs) while maintaining **100%** availability.
  - Review pricing, supplier costs, and assortment breadth for lower-margin, slower-moving lines (**Kids' Golf Clubs** and **Shop By Sport**).
  - Track delivery status mix (`Advance shipping`, `Late delivery`, `Shipping canceled`, `Shipping on time`) at the SKU level so top-selling products do not suffer late or canceled shipments.

### 5. Shipment Performance Analysis
- **Purpose:** Diagnose delivery delays, evaluate shipping mode SLAs, and track seasonal reliability.
- **Key Insights:**
  - **High Overall Lateness:** **54.8%** of shipments arrive late (**3.50 days** actual vs. **2.93 days** scheduled), alongside **4.3%** canceled shipments.
  - **Shipping Mode SLA Gap:** **Standard Class** carries **59.8%** of shipment volume with the lowest late rate (**38.1%**), whereas **First Class** suffers a **95.3%** late rate because it is promised in **1 day** but consistently delivered in **2 days** (and **Second Class** averages 4 days against a 2-day promise).
  - **Structural Bottleneck (Non-Seasonal):** Annual late-delivery rates remain flat every year (**54.5%–55.2%**), confirming that delays stem from systemic SLA miscalibration rather than seasonal demand spikes.
- **Page Recommendations:**
  - Reset express delivery promises—moving **First Class** from 1 day to **2 days** and **Second Class** from 2 days to **4 days**—and set an operational target to keep the monthly late-delivery rate **below 50%**.
  - Steer greater order volume toward **Standard Class**, the most reliable fulfillment mode, and investigate root causes behind the **4.3%** canceled shipments.

---

## Consolidated Strategic Recommendations

| Priority Area | Actionable Initiative | Target Business Impact |
| :--- | :--- | :--- |
| **1. Recalibrate Express Shipping SLAs** | Reset **First Class** promises to **2 days** and **Second Class** to **4 days**, steer volume toward **Standard Class** (59.8% share, 38.1% late rate), and audit the **4.3%** canceled shipments. | Reduce monthly late-delivery rate **below 50%** and protect customer retention. |
| **2. Enforce a 1–10% Discount Cap** | Eliminate deep **21–25%** discounts ($20.4 avg profit) in favor of the **1–10% sweet spot** ($31.2–$34.4 avg profit), and audit high-revenue, negative-margin accounts. | Stop order-level margin erosion and restore net profit per customer. |
| **3. Gate `TRANSFER` Orders & Promote `CASH`** | Add pre-fulfillment payment verification and fraud risk scoring on **`TRANSFER`** orders before `PROCESSING` (targeting 2.5K canceled/fraud cases), while incentivizing high-margin **`CASH`** payments (12.58%–12.83% margin). | Cut fraud/cancellation leakage and shift checkout mix toward highest-margin tenders. |
| **4. Scale High-Margin Categories & Retention** | Expand inventory depth for **Cleats** (13.09%), **Electronics** (12.80%), **Men's Footwear** (12.69%), and **Fishing** (12.41%); prune/reprice low-margin **Kids' Golf Clubs** (10.01%); launch RFM win-back campaigns and **Corporate** bulk contracts (12.45% margin). | Reverse the **49.70%** repeat-rate dip and diversify growth beyond Fan Shop. |

---

## Data Modeling & Star Schema Architecture

The data model follows a clean **Star Schema** centered on `Fact_Orders` connected via 1-to-Many single-direction relationships to six dimension tables, including a role-playing `Dim_Date` relationship (active on Order Date, inactive on Shipping Date).

### Fact Table
| Table Name | Analytical Purpose |
| :--- | :--- |
| `Fact_Orders` | Central transaction table capturing sales, profit per order, quantities, discount amounts, discount tiers, order status groups, and foreign keys. |

### Dimension Tables
| Table Name | Description |
| :--- | :--- |
| `Dim_Customer` | Customer IDs, names, segments (Consumer, Corporate, Home Office), cities, states, countries, and zip codes. |
| `Dim_Product` | Product catalog IDs, product names, unit prices, availability flags, and category mappings. |
| `Dim_Department` | Organizational department IDs and names (Fan Shop, Apparel, Golf, Footwear, Outdoors, Fitness). |
| `Dim_Location` | Global markets (LATAM, Europe, Pacific Asia, USCA, Africa), regions, countries, states, cities, and coordinates. |
| `Dim_Shipment` | Shipment IDs, shipping modes (Standard Class, Second Class, First Class, Same Day), delivery status, and scheduled vs. actual shipping days. |
| `Dim_Date` | Calendar dates, months, month-year labels, quarters, and time-intelligence attributes. |

### Model Structure Diagram
```text
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Dim_Shipment │     │ Dim_Product  │     │ Dim_Customer │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │ 1                  │ 1                  │ 1
       │                    │                    │
       └──────────────┬─────┴─────┬──────────────┘
                      │ *         │ *
                      ▼           ▼
                ┌───────────────────────┐
                │      Fact_Orders      │
                └───────────────────────┘
                      ▲           ▲
       ┌──────────────┼─────┬─────┼──────────────┐
       │ *            │ *   │ *   │ *            │ *
       │ 1            │ 1   │ 1   │ 1            │ 1
┌──────┴───────┐     ┌┴─────┴─────┴┐     ┌───────┴────────┐
│ Dim_Location │     │   Dim_Date  │     │ Dim_Department │
└──────────────┘     └─────────────┘     └────────────────┘
```

---

## Tools & Technologies
- **Excel & Power Query:** Data cleaning, standardized English country mapping, null/duplicate handling, and ETL preparation.
- **SQL Server:** Relational database storage, schema setup, and analytical querying.
- **Dimensional Data Modeling:** Star schema architecture with `Fact_Orders`, six dimension tables, and role-playing date logic.
- **DAX:** Custom measures for YoY variance, profit margins, repeat customer rates, late delivery risk, and conditional KPI reference labels.
- **Power BI:** Multi-page interactive reporting, custom dark-navy theme, and bookmark-driven collapsible filter panels.

---

## Deliverables & Links
- **Final Power BI Dashboard (`.pbix`):** [Download from Google Drive](https://drive.google.com/file/d/1j0FFgpk5jBDSVZwR07xHaxBEq8DkG8wF/view?usp=sharing) *(also stored in this repository)*
- **Project Planning & Documentation:** [View PDF](https://drive.google.com/file/d/1gehVWrU__RMc8P1y3VGpbGZvxMJL1bjT/view?usp=sharing)
- **Presentation Slides & Video Demonstration:** [Google Drive Folder](https://drive.google.com/drive/folders/1Q2OnXdihaPU0l3yRjO6elgd5W3s2Rjrt?usp=sharing)

---

## Project Structure
```text
Smart_Supply_chain_data_analysis/
│
├── README.md
├── Supply_Chain_Performance_Dashboard.pbix
├── Final_ProjectDB.sql
├── Customer Analysis.docx
│
├── cleaned data/
├── original uncleaned data/
├── Old Versions/
│
└── Images/
    ├── Project Roadmap.jpg
    ├── Landing Page.png
    ├── Executive Summary.png
    ├── Customer Analysis.png
    ├── Order Analysis.png
    ├── Product Analysis.png
    └── Shipment Tracking.png
```

---

## Dashboard Preview

### Landing Page
The main navigation hub providing direct one-click access to all five analytical report pages.
![Landing Page](Images/Landing%20Page.png)

### Executive Summary
Provides a high-level view of financial performance (+29.6% YoY sales growth, 13.59% period margin), regional market leaders, customer segments, and fulfillment bottlenecks.
![Executive Summary](Images/Executive%20Summary.png)

### Customer Operations Performance Analysis
Analyzes customer retention trends (60.97% → 49.70% repeat rate), segment profitability, California market strength, and account-level margin leakage.
![Customer Analysis](Images/Customer%20Analysis.png)

### Orders & Fulfillment Performance Analysis
Evaluates order cycles (3.50 days), payment type margins (`CASH` vs. `TRANSFER` fraud risk), and profitability across discount tiers.
![Orders Analysis](Images/Order%20Analysis.png)

### Product, Category & Department Performance Analysis
Examines catalog scale (100 YTD / 118 total products), top-performing SKUs and categories (`Fishing`, `Cleats`, `Men's Footwear`), department margins, and delivery risk.
![Product Analysis](Images/Product%20Analysis.png)

### Shipment Performance Analysis
Diagnoses the 54.8% late delivery rate across shipping modes, comparing scheduled vs. actual transit days and annual SLA performance.
![Shipment Tracking](Images/Shipment%20Tracking.png)

---

## Team Contributions (`YAT792A_CAI5_DAT1_S2` — Team 3)
- **Wissam Safwat (Team Leader):** Project management, task distribution, data cleaning, Executive Summary page, presentation, video demonstration, and README file.
- **Ganna Mohamed:** SQL Server database setup & queries, data cleaning, main dashboard layout, and Customer Analysis page.
- **Marwan Hatem:** Data cleaning, Orders Analysis page, and consolidating/linking all dashboard modules into the final Power BI file.
- **Rahma Ashraf:** Data cleaning, Shipment Tracking page, and project documentation.
- **Yasmen Yousri:** Data cleaning and Product Analysis page.
