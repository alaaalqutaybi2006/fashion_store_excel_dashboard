# Fashion Store Sales & Profitability Dashboard (Microsoft Excel)

<img src="Dashboard_preview.png" alt="Dashboard Preview" width="100%">

## Project Overview
An interactive **Microsoft Excel** business intelligence dashboard built to analyze Q1 2026 sales performance, profitability, regional demand, product mix, and payment preferences for a women's fashion retail store operating across five Yemeni cities (currency: Yemeni Rial — **YER**).

The dashboard features fully dynamic KPI cards, Pivot Charts, and locked interactive slicers (**City** & **Month**) designed with an Arabic RTL layout and a cohesive brand color palette.

## Key Performance Indicators (Q1 2026)

| Metric | Value |
| :--- | :--- |
| **Total Sales** | 6,970,000 YER |
| **Total Cost** | 4,416,900 YER |
| **Total Profit** | 2,553,100 YER |
| **Profit Margin** | 36.6% |
| **Total Orders** | 194 |
| **Average Order Value (AOV)** | 35,928 YER |

## Tools & Techniques Used
- **Microsoft Excel**: Pivot Tables, Pivot Charts, Interactive Slicers (`Report Connections`), Dynamic KPI Cards, Excel Tables, Custom Number Formatting, and Formula-Driven Month Mapping (`CHOOSE` & `MONTH`).
- **Data Cleaning & Auditing**: Deduplication, label standardization, zero-quantity filtering, outlier detection, and cross-table financial reconciliation.

## Data Cleaning & Quality Assurance
Before building the final visuals, the raw dataset (`203` rows) underwent a structured audit and cleanup:
1. **Deduplication & Formatting**: Removed duplicate records and standardized inconsistent date formats and city names.
2. **Payment Method Reconciliation**: Merged an inconsistent label (`تحويل بنكي`) into `تحويل`, recovering **72,000 YER** that had been excluded from the payment breakdown and ensuring 100% reconciliation with total sales (`6,970,000 YER`).
3. **Zero-Quantity Order Removal**: Filtered out Order `#1143` (`Quantity = 0`, `Sales = 0`) so order count (`194`) and AOV (`35,928 YER`) reflect actual completed transactions.
4. **Dynamic KPI Binding**: Replaced static KPI values with live cell references tied to Slicer-connected Pivot Tables so all headline metrics update dynamically when filtering.
5. **Anomaly Documentation**: Flagged one bulk/outlier transaction (Order `#1177`: 25 units of Women's Shoes totaling **450,000 YER**) and a unit-cost variance on Order `#1072` for transparent inventory and margin reporting.

## Key Business Insights
1. **Strong, Consistent Q1 Revenue Growth (+45.7%)**: Monthly sales grew steadily from **1,885,000 YER** in January to **2,339,000 YER** in February (+24.1% MoM) and **2,746,000 YER** in March (+17.4% MoM), while maintaining a healthy **36.6%** overall profit margin.
2. **Dresses Drive Revenue (40.2%), Accessories Lead Margin (42.1%)**: Dresses generated **2,799,000 YER** (40.2% of revenue), led by Evening Dresses (`1,184,000 YER`) and Soft Dresses (`1,175,000 YER`). Accessories accounted for only **10.7%** of revenue but delivered the highest profit margin (**42.1%**).
3. **High Regional Concentration (74.1%) & Aden's Leading Basket Size**: Sana'a (**28.7%**), Taiz (**23.5%**), and Aden (**21.9%**) generated nearly three-quarters of total revenue. While Sana'a led in total sales (`2,002,000 YER`), **Aden** achieved the highest Average Order Value (**42,306 YER/order**), whereas **Ibb** trailed in both revenue (`811,000 YER`) and AOV (`27,966 YER/order`).
4. **Clear Shift Toward Digital Payments (69.8%)**: Card (**37.8%** — `2,632,000 YER`) and Bank Transfer (**32.0%** — `2,231,000 YER`) combined for nearly 70% of total sales, outpacing Cash (**30.2%** — `2,107,000 YER`).
5. **Top 3 Products Account for Nearly Half of Sales (48.8%)**: Evening Dresses, Soft Dresses, and Women's Shoes generated **48.8%** of total store revenue. Notably, **43%** of Women's Shoes revenue came from a single bulk order (`#1177`), which should be separated from regular retail demand when forecasting stock.

## Strategic Recommendations
- **Bundle High-Margin Accessories with Dresses**: Introduce cross-sell bundles (e.g., handbags or belts with Evening/Soft Dresses) to lift both AOV and overall net margin.
- **Targeted Growth Campaigns in Underperforming Cities**: Launch localized promotions and free-shipping thresholds in **Ibb** and **Hadhramaut** to boost order frequency and basket size.
- **Optimize Digital Checkout**: Prioritize seamless card and bank-transfer workflows, as digital channels already drive nearly 70% of revenue.
- **Separate Wholesale vs. Retail Inventory Planning**: Track bulk orders (such as Order `#1177`) under a dedicated customer segment to prevent overstocking in regular retail forecasting.

## Files Included
- `Fashion_Store_Sales_Dashboard.xlsx` — Complete Excel workbook containing Raw Data, Cleaned Data, Pivot Tables, and the interactive Dashboard.
- `dashboard_preview.png` — High-resolution preview of the final dashboard.
