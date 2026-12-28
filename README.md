# Q3 Egyptian Retail Market – Sales & Profitability Dashboard

## Project Overview
Developed an interactive Excel dashboard to analyze Q3 performance across the Egyptian market, identify sales trends, evaluate product profitability, and uncover potential loss-making products.

## Data Preparation & Modeling
- Imported and cleaned three CSV files using **Excel Power Query**.
- Integrated transactional and dimension tables into the **Excel Data Model**.
- Established table relationships and created a Calendar table.
- Developed DAX measures for Total Revenue, Total Cost, and Total Profit using `SUMX`, `RELATED`, and `CALCULATE`.

## Analysis & Dashboard Development
- Created Pivot Tables for regional, time-based, category, product, quantity, and discount analysis.
- Used regular data tables where needed to support visualizations such as Scatter and Treemap charts.
- Built a two-page interactive dashboard with sidebar navigation and slicers for Region, Category, and Month.
- Designed KPI cards displaying Revenue, Profit, Quantity Sold, Number of Stores, and Number of Governorates.
- Conducted a detailed negative-profit investigation and created a separate transaction-level Pivot Table to identify loss-making products and discount patterns.

## Key Business Insights

### Overall Performance
- Generated approximately **EGP 16.0M in Revenue** and **EGP 2.3M in Profit**.
- Sold approximately 7,000 units across 25 stores in 14 governorates.

### Category Performance
- **Electronics** led revenue generation with EGP 8.1M, followed by Home Appliances at EGP 5.4M.
- Home Appliances generated EGP 771.5K in profit.
- Apparel generated EGP 352.6K in profit despite contributing only EGP 1.0M in revenue, indicating comparatively strong profitability.

### Regional Performance
- Greater Cairo dominated the market, contributing **60.2% of total revenue**.
- Cairo alone accounted for 34.6%, followed by Giza at 25.6%.
- Alexandria & Delta contributed 20.4%, while Upper Egypt contributed 7.2%.

### Time-Based Performance
- September recorded the highest monthly revenue at EGP 6.8M.
- Friday recorded the highest total revenue by day of the week at EGP 3.3M.

### Product Performance
- Carrier Optimax Split Air Conditioner ranked first in both revenue (EGP 2.4M) and profit (EGP 304K) among the top five products.
- The top five products by revenue were also the top five by profit.

### Discount & Profitability Analysis
- Higher discount levels were associated with lower total revenue and profit across the analyzed discount groups.
- Revenue declined from EGP 8.6M at 0% discount to EGP 533.4K at 20%.
- The 20% discount group recorded a slightly negative total profit.
- Nine products were identified with negative profitability at the 20% discount level, with Samsung Galaxy S25 Ultra recording the largest reported loss (EGP 7,002).

## Tools & Technologies
**Microsoft Excel | Power Query | Power Pivot | Data Model | DAX | Pivot Tables | Interactive Dashboards**
