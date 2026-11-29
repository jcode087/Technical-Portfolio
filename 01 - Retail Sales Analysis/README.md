# UK Retail Sales Performance Analysis

## Project Status
In Progress

## Project Overview
This project analyses historical transactional data from a UK-based online retailer to evaluate sales performance, customer purchasing behaviour, product demand and international market performance.

## Business Objective
To identify commercial opportunities and provide data-driven recommendations that support business decision-making.

## Tools and Technologies
- Microsoft Excel — Data exploration, cleaning and analysis
- MySQL — SQL queries and KPI calculations
- Tableau — Interactive dashboard and data visualisation
- GitHub — Project documentation and version control

## Data Source
UCI Machine Learning Repository — Online Retail Dataset

https://archive.ics.uci.edu/dataset/352/online+retail

- Records: 541,909
- Period: December 2010 – December 2011
- Licence: CC BY 4.0

## Project Methodology
1. Ask
2. Prepare
3. Process
4. Analyze
5. Share
6. Act

## Key Performance Indicators
- Total revenue
- Total orders
- Average order value
- Monthly sales growth
- Product performance
- Customer performance
- Order cancellation rate

## Project Deliverables
- Data dictionary
- Cleaned dataset
- Data cleaning documentation
- Excel analysis workbook
- SQL scripts
- Interactive Tableau dashboard
- Business recommendations

## Findings
To be completed following analysis.

## Limitations
The dataset contains historical transaction records and does not include product costs, profit margins or detailed UK regional information.

## Initial Data Exploration and Quality Assessment

An initial assessment was conducted using Microsoft Excel to evaluate the completeness, validity and timeliness of 541,909 historical retail transaction records.

### Key Findings

- 24.93% of transaction records contain missing customer identifiers.
- 0.27% of records contain missing product descriptions.
- 1.96% of transaction records contain negative quantities, subject to validation of the count.
- 2,515 records contain zero unit prices.
- Two records contain negative unit prices.
- 9,288 transaction lines were identified as cancellations.
- No zero-quantity records were identified.
- The transaction period matches the published data source.

### Proposed Data Cleaning Strategy

Transactions with missing customer identifiers will be retained for general sales analysis but excluded from customer-specific analysis. Missing product descriptions will be investigated using product identifiers.

Negative quantities, cancellation records and pricing anomalies will be classified before determining their treatment in revenue calculations.

The original dataset will remain unchanged to preserve data integrity and reproducibility.
