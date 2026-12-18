# Asian Paints Executive BI Dashboard

An interactive Power BI dashboard for analysing Asian Paints sales performance across revenue and profit, regions, products, dealers and time trends.

**Author:** Dev Patel

## Demo Video

[Watch the dashboard walkthrough](https://drive.google.com/drive/folders/1Zi9tu5NMK7q9juDCkbT6pHYMvl0NSIba)

## Project Objective
To bring sales, profit, regional, product and dealer data into one report, so users can track performance against targets and spot areas that need attention.

## Business Questions Answered
- How much revenue and profit is generated, and how close is it to target?
- Which zones, regions, states and cities contribute the most revenue?
- Which products and categories lead in revenue and profit?
- How does inventory turnover differ across categories?
- Which dealers and dealer types perform best?
- How do dealer visits compare with the revenue generated from them?
- How is revenue changing month to month and year over year?

## Dashboard Pages

### 1. Overview
- **KPIs:** Total Revenue, Total Profit, Profit Margin, Total Orders, Target Achievement %
- **Visuals:** Revenue Trend with forecast, Revenue vs Target, Revenue by Category, Revenue by City map, Executive Scorecard
- **Filters:** Zone, State, Product Category, Dealer Type

### 2. Regional Performance
- **KPIs:** Top Region Revenue, Best State Revenue, Regional Profit Margin %, Total Cities Covered
- **Visuals:** Revenue by Region and State, Revenue vs Target by Region, Zone-Wise Revenue Contribution, Profit Margin % heatmap, State Wise Performance table
- **Filters:** Zone, Region, State, City

### 3. Product Analytics
- **KPIs:** Total Products, Total Quantity (volume in KL), Best Product Revenue
- **Visuals:** Top Products by Revenue, Product Profit (Top 10), Category Contribution, Inventory Turnover by Category, Revenue vs Profit by Product, product table
- **Filters:** Category, Subcategory, Product

### 4. Dealer Performance
- **KPIs:** Total Dealers, Dealer Visits, Revenue from Visits, Visits per Dealer, Revenue per Dealer
- **Visuals:** Top 10 Dealers, Top 5 Cities, Dealer Type Mix, Revenue by Dealer Type, Dealer Visits and Revenue Trend, dealer table
- **Filters:** Zone, Region, State, City, Dealer Type

### 5. Trends & Forecasting
- **KPIs:** YTD Revenue, YTD Profit, Previous Year Revenue, Previous Year Profit, YoY Revenue Growth
- **Visuals:** Monthly Revenue Trend, YTD Revenue, Revenue Growth % trend, revenue gauge against target, yearly category scorecard
- **Filters:** Zone, Region, Category, Dealer Type

## Output

### Overview
![Overview](images/overview.png)

A summary of overall performance: headline KPIs, revenue trend with forecast, target comparison, category and city breakdowns, and the executive scorecard.

### Regional Performance
![Regional Performance](images/regional-performance.png)

Compares zones, regions and states on revenue, profit margin and target, with a heatmap to highlight stronger and weaker margins.

### Product Analytics
![Product Analytics](images/product-analytics.png)

Shows the leading products by revenue and profit, each category's contribution and inventory turnover.

### Dealer Performance
![Dealer Performance](images/dealer-performance.png)

Ranks dealers and cities by revenue, shows the dealer type mix and tracks visits against revenue.

### Trends & Forecasting
![Trends & Forecasting](images/trends-forecasting.png)

Follows year-to-date and previous-year figures, monthly revenue and revenue growth.

## Features
- Page navigation buttons
- Collapsible filter panel using bookmarks
- Interactive slicers and cross-filtering
- DAX measures for KPIs, targets and time-based analysis

## Data Model
Tables used in the report include:
- **Fact tables:** FactSales, FactTargets, FactDealerVisits
- **Dimension tables:** DimDate, DimProduct, DimRegion, DimDealer
- **Measures:** Measures_Table

## Tools Used
- Power BI Desktop
- DAX

## How to Use
1. Download `assian_paints_executive_bi_dashboard.pbix`.
2. Open it in Power BI Desktop.
3. Use the navigation buttons to move between pages and the filters to explore the data.
