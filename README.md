
# Retail Sales Analysis

### Microsoft Excel | Power Query | Power Pivot | DAX

## 1. Project Overview

This project analyzes retail sales, profitability, store performance, product returns, and customer purchasing behavior across 24 stores in the USA, Mexico, and Canada during 1997–1998.

The analysis combines eight CSV files into a relational data model and three interactive Excel dashboards to evaluate business performance and identify opportunities for improvement.

## 2. Dashboard Preview

### Executive Overview

![Executive Overview](images/01_executive_overview.jpg)

An overview of sales, profitability, monthly trends, store productivity, and sales growth.

### Products & Returns

![Products and Returns](images/02_products_returns.jpg)

An analysis of brand profitability, product price bands, sales performance, and return rates.

### Customers

![Customers](images/03_customers.jpg)

An analysis of customer purchasing frequency, spending, membership groups, and retention.

## 3. Business Objectives

The analysis addresses the following business questions:

- How did sales and profitability change between 1997 and 1998?
- How does performance vary across countries and store types?
- Which brands contribute the most to gross profit?
- How do sales and profitability vary across product price bands?
- How do return rates differ across store types?
- Which customer segments contribute the most to spending?
- What proportion of customers continued purchasing across both years?

## 4. Dataset Overview

| Attribute | Description |
|---|---|
| Source files | 8 CSV files |
| Analysis period | 1997–1998 |
| Countries | USA, Mexico, Canada |
| Stores | 24 |
| Brands | 111 |
| Data model tables | 7 |
| Table relationships | 7 |
| Data source | Route IT Training Center – Data Analysis Diploma |

### Source Data

| Dataset | Records |
|---|---:|
| Sales | 269,720 |
| Returns | 7,087 |
| Customers | 10,281 |
| Products | 1,560 |
| Stores | 24 |
| Region | 109 |
| Calendar | 730 |

Sales records were provided in two separate CSV files.

[View the Dataset](data/)

The published customer dataset contains only the fields required for the analysis. Unnecessary personal information has been excluded.

## 5. Tools & Skills

| Tool | Application |
|---|---|
| Microsoft Excel | Data analysis, reporting, and dashboard development |
| Power Query | Data profiling, cleaning, transformation, merging, and appending |
| Power Pivot | Data modeling and table relationships |
| DAX | Business metrics and analytical calculations |
| PivotTables | Data summarization and detailed analysis |
| PivotCharts | Interactive data visualization |
| GETPIVOTDATA | Dynamic KPI cards |
| Slicers | Interactive dashboard filtering |

## 6. Analysis Methodology

### 6.1 Data Preparation

- Imported and combined sales data from multiple CSV files.
- Reviewed data types, missing values, duplicate records, and data consistency.
- Merged regional information with store data.
- Validated relationships between source tables.
- Evaluated differences in sales and return data coverage.
- Retained potential duplicate records because transaction-level identifiers were unavailable to confirm whether they represented errors.

### 6.2 Data Modeling

The data model includes:

- **Fact tables:** Sales and Returns.
- **Dimension tables:** Customers, Products, Stores, and Calendar.
- **Supporting table:** Frequency Segments.

Sales and Returns were modeled separately using shared product, store, and calendar dimensions.

The Customers table is connected to Sales, while the Frequency Segments table supports dynamic customer classification based on estimated purchasing frequency.

### 6.3 Business Analysis

The analysis included:

- Sales and profitability analysis.
- Year-over-year and comparable store growth.
- Monthly sales trends.
- Brand profitability and Pareto analysis.
- Product price band analysis.
- Store productivity analysis.
- Product return analysis.
- Customer frequency, spending, and retention.

### 6.4 Dashboard Development

Three interactive dashboards were developed using PivotTables, PivotCharts, DAX measures, dynamic KPI cards, and shared slicers.

The workbook also includes dedicated Analysis and Insights worksheets.

## 7. Key Performance Indicators (KPIs)

| KPI | Result | Definition |
|---|---:|---|
| Net Sales | $1.75M | Estimated gross sales minus estimated return value |
| Gross Profit | $1.04M | Net sales minus estimated cost of goods sold |
| Gross Margin | 59.3% | Gross profit divided by net sales |
| Units Sold | 833,489 | Total recorded units sold before returns |
| Unit Return Rate | 0.99% | Recorded units returned divided by units sold |
| Active Stores | 24 | Stores with recorded sales |
| Purchasing Customers | 8,842 | Distinct customers with recorded purchases |
| Estimated Customer Visits | 58,381 | Distinct customer, store, and date combinations |
| Comparable Store Sales Growth | 8.4% | Net sales growth across stores with sales data in both years |
| Customer Retention | 86.0% | Percentage of 1997 purchasing customers who also purchased in 1998 across comparable USA stores |

Financial figures are estimated using listed product prices and costs. The currency is not independently verified.

Gross profit is calculated under a conservative assumption that the cost of returned products is not recovered.

## 8. Key Insights

### 1. Sales Growth and Data Coverage

Recorded net sales increased by approximately 112% between 1997 and 1998.

However, the number of stores with available sales data increased from 13 to 24. Sales growth across the 13 comparable stores was 8.4%, providing a more consistent year-over-year comparison.

### 2. Brand Profitability

46 out of 111 brands generated approximately 80% of gross profit, highlighting the concentration of profitability across the brand portfolio.

### 3. Product Price Bands

Higher-priced products generated the largest share of net sales, while gross margins remained relatively similar across price bands.

### 4. Customer Purchasing Frequency

In 1998, frequent customers with 10 or more estimated visits represented approximately 12% of purchasing customers and contributed 46% of gross spending.

### 5. Customer Membership

Golden membership customers recorded the highest average gross spending per customer.

This is an observed association and does not establish that membership status caused higher spending.

### 6. Customer Retention

Approximately 86% of customers who purchased from comparable USA stores in 1997 also purchased from those stores in 1998.

### 7. Product Returns

The overall recorded unit return rate was approximately 0.99%.

However, Small Grocery stores had no recorded returns, and the completeness of their return data could not be confirmed.

## 9. Business Recommendations

- Use comparable store growth when evaluating year-over-year performance.
- Review product availability and inventory priorities for high-contributing brands.
- Investigate differences in sales productivity across store types.
- Test targeted offers and retention strategies for frequent customers.
- Explore spending differences across membership groups before introducing changes to membership programs.
- Verify return data coverage before evaluating store return performance.

## 10. Interactive Dashboard Features

The workbook includes:

- Three interactive dashboards.
- Dynamic KPI cards.
- Twelve analytical charts.
- Shared slicers for year, country, and store type.
- Navigation between dashboard pages.
- Detailed analysis and business insights worksheets.

### Filtered Dashboard Example

The following example shows the Executive Overview filtered to Mexico.

![Executive Overview — Mexico](images/04_overview_mexico_filter.jpg)

Growth and retention metrics display N/A when the required comparison data is unavailable.

Mexico and Canada have recorded sales data for 1998 only. Missing historical data is not treated as zero sales, and growth is not calculated when a valid comparison is unavailable.

### Dashboard Demonstration

[Watch the Interactive Dashboard Demo](demo/dashboard_demo.mp4)

The demonstration shows how the dashboards respond to selected filters and how users can explore different areas of business performance.

## 11. Data Limitations

- The dataset covers historical retail activity from 1997–1998 and does not represent current market conditions.
- Actual transaction prices, discounts, and refund amounts are unavailable.
- Financial figures depend on listed product prices, costs, and assumptions about return cost recovery.
- Historical sales coverage differs between countries and years.
- The completeness of return records for Small Grocery stores is unconfirmed.
- Customer visits are estimated using unique customer, store, and date combinations rather than transaction identifiers.
- Customer-level return records are unavailable, so customer spending is calculated before returns.
- Store productivity is calculated using total store area rather than verified selling area.
- Observed purchasing patterns do not establish causal relationships.

## 12. Excel Workbook & Refresh Instructions

[Download the Excel Workbook](Retail_Analysis.xlsx)

For the full interactive experience, use Microsoft Excel for Windows with Power Pivot support.

The workbook can be explored without refreshing the source data.

To refresh the data:

1. Download the workbook and the `data` folder.
2. Open Power Query Editor.
3. Update the `RawFolderPath` parameter to your local data folder.
4. Apply the changes and select **Refresh All**.

## 13. Repository Structure

```text
retail-sales-analysis/
│
├── README.md
├── Retail_Analysis.xlsx
│
├── data/
│   └── 8 CSV files
│
├── images/
│   ├── 01_executive_overview.jpg
│   ├── 02_products_returns.jpg
│   ├── 03_customers.jpg
│   └── 04_overview_mexico_filter.jpg
│
└── demo/
    └── dashboard_demo.mp4
```

## 14. Acknowledgments & Data Source

The dataset was provided as part of the Data Analysis Diploma at Route IT Training Center.

This project was developed for educational and portfolio purposes.

The original dataset provenance and redistribution license have not been independently verified.

## Author

**Noor Ali Helmy**

[LinkedIn](https://www.linkedin.com/in/noor-ali-helmy/)
