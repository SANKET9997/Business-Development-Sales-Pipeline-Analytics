# Business Development & Sales Pipeline Analytics

## Project Overview

An end-to-end Business Intelligence portfolio project built using Microsoft Power BI. 
The project analyzes business development activities, lead generation, sales opportunities, 
revenue performance, sales team effectiveness, and marketing campaign performance.

The objective is to transform CRM-style data into actionable insights 
that help business stakeholders monitor sales performance, 
identify pipeline opportunities, and evaluate campaign effectiveness.

**Note:** This project uses synthetic portfolio data. 
It does not contain actual company or customer data from NMD Infotech Pvt Ltd.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query — data cleaning and transformation
- DAX — calculated measures and time intelligence
- DAX Studio — model performance analysis
- VertiPaq Analyzer — memory and storage analysis
- CSV — source data format
- GitHub — project version control and portfolio presentation

## Dataset Overview

The project uses eight interconnected synthetic CRM datasets covering January 2025 to October 2026,
 with monthly sales targets available through December 2026.

| Dataset | Records |
|---|---:|
| Leads | 5,000 |
| Opportunities | 2,000 |
| Customers | 1,200 |
| Sales Executives | 15 |
| Campaigns | 30 |
| Activities | 10,000 |
| Monthly Targets | 360 |
| Services | 6 |

## Dashboard Pages

### 1. Executive Overview
Provides a high-level view of business performance through:
- Total Won Revenue
- Total Opportunities
- Open Pipeline Value
- Opportunity Win Rate
- Monthly Won Revenue Trend
- Opportunity Status Distribution
- Revenue by Sales Executive

### 2. Lead & Pipeline Analysis
Analyzes lead generation, qualification, conversion, and opportunity pipeline performance.

### 3. Sales Team Performance
Evaluates sales executive performance, revenue contribution, target achievement, and sales trends.

### 4. Campaign Performance
Evaluates marketing campaign performance through campaign budgets, lead generation, channels, 
and campaign comparisons.

## Data Modeling

- Built relationships between fact-like and dimension tables.
- Created a dedicated Date table and marked it as a Date table.
- Configured active and inactive relationships where appropriate.
- Used single-direction filtering for active relationships.
- Implemented a structured model to support reporting and analysis.

## DAX & Business Metrics

Created 40+ DAX measures, including:

- Total Leads
- Qualified Leads
- Converted Leads
- Lead Conversion Rate
- Lead Qualification Rate
- Total Opportunities
- Won, Lost, and Open Opportunities
- Opportunity Win Rate
- Average Deal Size
- Average Sales Cycle
- Open Pipeline Value
- Weighted Pipeline Value
- Total Won Revenue
- Sales Target Achievement %
- Revenue per Sales Executive
- Campaign Budget per Lead
- Running Total Revenue
- YTD Revenue
- Previous Year Revenue
- Revenue Growth %

## Power BI Security

Implemented and tested Row-Level Security (RLS) in Power BI Desktop.

**Dynamic RLS**
- Used `USERPRINCIPALNAME()` to filter sales executive records by email address.
- Tested the role with multiple synthetic sales executive identities.

**Static RLS**
- Created a separate role using a SalesRepID-based filter.
- Verified the role using Power BI Desktop's View As functionality.

Power BI Service role assignment and Service-side RLS testing remain pending.

## Performance Optimization

Explored and applied Power BI optimization techniques:

- Removed unnecessary columns and redundant Power Query steps.
- Optimized data types.
- Applied filtering and transformation practices.
- Reviewed model relationships and cardinality.
- Examined DAX measure efficiency.
- Used Performance Analyzer to inspect visual timings.
- Used DAX Studio and VertiPaq Analyzer to inspect model memory and column storage.

**Model memory measurement:** 58.07 MiB at the time of analysis.

## Incremental Refresh

Configured an incremental refresh policy on the Leads table:

- Archive data: 5 years
- Incrementally refresh: 1 month
- Created and applied RangeStart and RangeEnd parameters.

The source data uses CSV files, which generally do not support query folding. 
Actual Service-side partition creation and refresh have not been verified.

## Repository Structure

```text
Business_Development_Sales_Analytics/
│
├── 01_Business_Requirements/
├── 02_Raw_Data/
├── 03_Data_Cleaning/
├── 04_Data_Model/
├── 05_DAX_Measures/
├── 06_PowerBI_Dashboard/
├── 07_Screenshots/
│
└── README.md
```

## Key Learning Outcomes

- End-to-end Power BI project development.
- CRM data cleaning and transformation using Power Query.
- Data modeling and relationship management.
- Advanced DAX calculations and time intelligence.
- Sales pipeline and marketing campaign analysis.
- Dynamic and static Row-Level Security.
- Power BI performance analysis and optimization.
- DAX Studio and VertiPaq Analyzer usage.
- Project documentation and GitHub portfolio preparation.

## Future Enhancements

- Publish the report to Power BI Service.
- Configure scheduled refresh where supported.
- Assign users to RLS roles and test security in the Service.
- Explore integration with a SQL-based data source.
- Extend reporting with additional business KPIs.

## Disclaimer

This is an independent portfolio project built using synthetic data for learning and demonstration purposes. 
All names, records, sales figures, targets, and campaign details are fictional. 


## Main Power BI Report

- File: `Business_Development_Sales_Analytics.pbix`
- Format: Power BI Desktop Report
- Dashboard Pages:
  1. Executive Overview
  2. Lead & Pipeline Analysis
  3. Sales Team Performance
  4. Campaign Performance
