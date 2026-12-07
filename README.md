
# US Candy Distributor Product Performance and Profitability Analysis

## Project Overview

An interactive Excel-based business analysis of a US candy distributor, examining product performance, sales trends, and profitability across four years, from 2021 to 2024.

The project explores how sales and gross profit are distributed across products and divisions, identifies leading product contributors, evaluates profitability efficiency, and translates the findings into actionable business recommendations.

The analysis was developed using Microsoft Excel, Power Query, Power Pivot, DAX, and PivotTables.

## Project Files

**[Download the Completed Excel Workbook](US%20Candy%20Distributor.xlsm)**

The workbook contains the complete analysis, interactive dashboards, data model, supporting calculations, and project documentation.

## Business Objectives

The project aims to:

- Evaluate overall sales and gross profit performance.
- Identify products and divisions contributing most to revenue and gross profit.
- Examine monthly sales trends and variations.
- Compare product profitability using gross profit margins.
- Assess product performance using a composite analytical metric.
- Generate insights and recommendations to support business decision-making.

## Tools and Techniques

**Tools**
- Microsoft Excel
- Power Query
- Power Pivot
- DAX
- PivotTables and PivotCharts

**Techniques**
- Data cleaning and transformation
- Data modelling and relationship management
- DAX measure development
- KPI development
- Sales and profitability analysis
- Product performance evaluation
- Interactive dashboard development
- Business insights and data storytelling

## Project Screenshots and Dashboard Overview

### 1. Product Performance and Profitability Dashboard

![US Candy Distributor Dashboard 1](Dashboard_Screenshots/US_CD_Dashboard_1.png)

Provides an overview of sales performance and product-level contribution.

Key analytical areas:
- Total Sales
- Total Gross Profit
- Profit Margin
- Average Order Value (AOV)
- Total Orders
- Sales by product and division
- Monthly sales trends
- Composite Product Performance Score (CPPS)

### 2. Product Profitability Dashboard

![US Candy Distributor Dashboard 2](Dashboard_Screenshots/US_CD_Dashboard_2.png)

Focuses on gross profit generation and profitability efficiency across products and divisions.

Key analytical areas:
- Gross profit by product
- Gross profit by division
- Product-level gross profit margins
- Profitability comparisons

### 3. Data Model

![US Candy Distributor Data Model](Dashboard_Screenshots/US_CD_Data_Model.png)

Illustrates the relationships established between the five source tables: Sales, Products, Targets, Factories, and US_Zips.

### 4. Executive Summary

![US Candy Distributor Executive Summary](Dashboard_Screenshots/US_CD_Executive_Summary.png)

Provides an overview of the project, dashboard structure, key performance metrics, CPPS methodology, and dashboard filters.

### 5. Insights and Recommendations

![US Candy Distributor Insights and Recommendations](Dashboard_Screenshots/US_CD_Insights_and_Recommendations.png)

Presents the major findings from the analysis and corresponding recommendations for business consideration.

### 6. KPI Sheet

![US Candy Distributor KPI Sheet](Dashboard_Screenshots/US_CD_KPI_Sheet.png)

Showcases the KPI calculations and supporting metrics used to evaluate business performance across the reporting period.

### 7. Pivot Tables

![US Candy Distributor Pivot Tables](Dashboard_Screenshots/US_CD_Pivot_Tables.png)

Displays the supporting PivotTables used for the analysis and interactive dashboard development.

## Key Analytical Metric: Composite Product Performance Score (CPPS)

The Composite Product Performance Score (CPPS) is a custom metric developed for this project to evaluate product performance using two dimensions:

**1. Profit Margin:** The percentage of sales retained as gross profit.

**2. Profit Contribution:** The percentage of total gross profit contributed by an individual product.

The formula:

**CPPS = (Profit Margin (%) + Profit Contribution (%)) / 2**

Both components are assigned equal weight.

CPPS provides a combined basis for comparing products. However, it should not be interpreted in isolation, as the individual components provide important context about each product's performance.

## Key Findings

- **Chocolate dominates sales:** The Chocolate division generated approximately $131.7K, representing 92.9% of total sales of $141.8K.
- **Sales concentration among leading products:** The five highest-selling products are all Wonka Bar products. Wonka Bar - Triple Dazzle Caramel led sales with approximately $28.5K.
- **December recorded the highest monthly sales:** Sales reached approximately $21.2K, compared with approximately $3.9K in February.
- **Sales leadership differs from combined performance leadership:** Triple Dazzle Caramel led total sales, while Scrumdiddlyumptious recorded the highest CPPS at 45.08%.
- **Chocolate dominates gross profit generation:** The division contributed approximately $88.8K, representing 95.1% of total gross profit.
- **Profit margin and gross profit tell different stories:** Sugar recorded the highest division-level gross profit margin at 68.10%, while Chocolate generated the highest absolute gross profit.

## Recommendations

Based on the analysis, the following areas warrant management attention:

1. **Diversify sales contribution:** Maintain the strong performance of the Chocolate division while exploring opportunities to strengthen the contribution of the Other and Sugar divisions.
2. **Prioritise high-performing products:** Maintain the availability and visibility of leading Wonka Bar products through effective inventory and sales planning.
3. **Account for seasonal demand:** Align inventory and sales planning with the observed increase in sales towards the final months of the year.
4. **Evaluate products using multiple metrics:** Consider both profit margin and profit contribution when assessing product performance, rather than relying on CPPS alone.
5. **Protect gross profit contribution:** Sustain the Chocolate division's contribution through effective stock management and cost monitoring.
6. **Review low-margin products:** Examine the pricing and cost structures of products with comparatively low gross profit margins.

## Interactive Features

The dashboards include interactive year filters covering 2021 to 2024, allowing users to explore performance across different reporting periods.

The workbook also uses consistent KPI colour indicators to distinguish the four years in the displayed performance comparisons.

## Dataset Acknowledgement

**Source:** Maven Analytics, US Candy Distributor dataset.

The repository contains the completed Excel project workbook and project screenshots, not the raw dataset.

All monetary values are presented in US dollars (USD).
