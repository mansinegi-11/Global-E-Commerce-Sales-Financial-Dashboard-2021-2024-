# Global-E-Commerce-Sales-Financial-Dashboard-2021-2024-
# Global E-Commerce Sales & Financial Dashboard (2021–2024)

**Elevate Labs — Task 4: Interactive Dashboard Design & Executive Summary**

An interactive two-page Power BI executive dashboard and accompanying PowerPoint summary analyzing 10,000 global e-commerce transactions from 2021 to 2024. Built to help business stakeholders track revenue, profitability, category concentration, customer segments, order fulfillment, and regional margins.

## Project Objectives
- Design an executive-ready, interactive Power BI dashboard with consistent theming and page navigation.
- Track core financial KPIs (**Total Revenue**, **Total Profit**, **Profit Margin %**, **Quantity Sold**, and **Total Orders**).
- Analyze multi-year trends (`2021–2024`), product category performance, customer segment value, and fulfillment health.
- Summarize key findings and actionable business recommendations in an executive PowerPoint deck.

## Dataset
- **Source:** [Global E-Commerce Sales Dataset | 2021–2024 (Kaggle)](https://www.kaggle.com/datasets/abdelfattahibrahim/global-e-commerce-sales-dataset-20212024)
- **Scale:** 10,000 orders across 4 global regions (`Middle East`, `North America`, `Europe`, `Asia`) and 5 product categories (`Electronics`, `Home & Kitchen`, `Clothing`, `Books & Media`, `Beauty & Health`).

## Key Metrics & Insights

| Metric | Value |
| :--- | :--- |
| **Total Revenue** | **$5.28M** |
| **Total Profit** | **$1.44M** (`27.27%` overall margin) |
| **Quantity Sold** | **27K** units |
| **Total Orders** | **10K** orders |

### 1. Executive Overview (Page 1)
- **Yearly Trend (2021–2024):** Revenue and profit grew steadily from 2021 to a peak in **2023**, followed by a pullback in **2024**.
- **Category Concentration:** **Electronics** drives **64% of total revenue** (**$3.38M** revenue, **$0.93M** profit), followed by **Home & Kitchen** (**$0.89M** revenue, **$0.23M** profit).
- **Interactivity:** Dropdown slicers for `Category`, `Region`, `Year`, and `Order_Status`, paired with a **Page Navigator** menu (`OVERVIEW` | `MARKET N CUSTOMER`).

### 2. Market & Customer Insights (Page 2)
- **Customer Segments:** **Regular** shoppers generate over half of all revenue (**$2.72M** revenue, **$0.73M** profit), ahead of **New** (**$1.02M**), **Premium** (**$0.97M**), and **VIP** (**$0.57M**).
- **Order Fulfillment:** **62.73%** (`~6K`) of orders were **Delivered**, while **18.57%** (`~2K`) were **Returned**, **9.62%** (`~1K`) are **Processing**, and **9.08%** (`~1K`) were **Cancelled**.
- **Regional Profitability (Conditional Formatting):**
  - **Middle East:** `$1,348,593` revenue | `$384,523` profit | **28.51%** margin *(highest)* | `2,458` orders
  - **North America:** `$1,331,130` revenue | `$366,717` profit | **27.55%** margin | `2,602` orders
  - **Europe:** `$1,274,658` revenue | `$335,985` profit | **26.36%** margin | `2,446` orders
  - **Asia:** `$1,330,007` revenue | `$350,413` profit | **26.35%** margin | `2,494` orders

## Business Recommendations
1. **Diagnose the 2024 Dip:** Investigate 2024 monthly Electronics volume and discounting to reverse the post-2023 decline.
2. **Reduce the 18.57% Return Rate:** Audit top returned SKUs and product quality/sizing issues to protect net margins.
3. **Convert Regulars to VIP:** Introduce targeted loyalty perks to upgrade high-frequency Regular buyers (`$2.72M`) into Premium and VIP tiers.
4. **Benchmark Regional Margins:** Apply Middle East (`28.51%`) pricing and shipping-mix practices to Asia (`26.35%`) and Europe (`26.36%`).

## Tools & Files
- **Power BI Desktop:** DAX measures (`_Measures` table), Page Navigator buttons, interactive slicers, and conditional formatting.
- **Microsoft PowerPoint:** `Global_Ecommerce_Executive_Summary.pptx` — 7-slide executive summary deck.

**Author:** Mansi Negi · [GitHub](https://github.com/mansinegi-11)
