# Project Notes — UK Retail Sales Performance Analysis

## 1. Project Information

- Project ID: P001
- Project Status: In Progress
- Current Stage: Day 3 — Data Cleaning and Transformation
- Last Updated: 30 November 2026
- Primary Tools: Excel, Power Query, MySQL, Tableau and GitHub
- Dataset: UCI Online Retail Dataset
- Original Records: 541,909

## 2. Project Objective

Analyse historical retail transactions to identify revenue trends, customer purchasing behaviour, product performance and international market performance.

The final objective is to develop an interactive dashboard and provide evidence-based commercial recommendations.

## 3. Project Progress

| Stage | Activity | Status |
|---|---|---|
| Day 1 | Ask and Prepare | Completed |
| Day 2 | Data Exploration and Quality Assessment | Completed |
| Day 3 | Data Cleaning and Transformation | In Progress |
| Day 4 | Excel Analysis | Pending |
| Day 5 | SQL Analysis | Pending |
| Day 6 | Tableau Dashboard | Pending |
| Day 7 | Recommendations and Publication | Pending |

## 4. Development Log

### 29 November 2026 — Project Setup and Data Exploration

- Created the Technical Portfolio GitHub repository.
- Established the project folder structure.
- Configured GitHub Desktop and .gitignore.
- Downloaded the original retail dataset.
- Created a separate Excel working copy.
- Converted the dataset into an Excel table named RetailData.
- Created a data dictionary.
- Conducted initial data quality checks.
- Calculated missing-value and anomaly percentages.
- Documented findings and committed work to GitHub.

### 30 November 2026 — Data Cleaning Investigation

- Created a Data Cleaning Log.
- Investigated exact duplicate transaction rows.
- Created Customer_Status, Transaction_Type and Price_Status columns.
- Validated customer and transaction classifications.
- Investigated negative unit prices.
- Created PivotTables for zero-price and negative adjustment records.
- Identified descriptions associated with inventory adjustments and damaged stock.
- Created an Anomaly Investigation Register.
- Documented observations, business implications and proposed cleaning decisions.

## 5. Initial Data Quality Findings

| Quality Check | Records |
|---|---:|
| Original transaction records | 541,909 |
| Potential exact duplicates | 5,268 |
| Missing customer IDs | 135,080 |
| Missing descriptions | 1,454 |
| Negative quantities | 10,624 |
| Cancellation transaction lines | 9,288 |
| Non-cancellation negative adjustments | 1,336 |
| Zero unit prices | 2,515 |
| Negative unit prices | 2 |
| Zero quantities | 0 |
| Sale candidates | 531,285 |

## 6. Key Analytical Decisions

- Preserve the original source dataset.
- Retain missing customer IDs for general sales analysis but exclude them from customer-specific analysis.
- Recover missing product descriptions only where reliable StockCode mappings exist.
- Investigate exact duplicates before removing them from the cleaned dataset.
- Retain cancellation records for separate financial analysis.
- Exclude zero-price records from paid-sales KPIs.
- Separate negative adjustments from ordinary sales and customer cancellations.
- Retain bad-debt adjustments for audit purposes while excluding them from commercial sales KPIs.

## 7. Technical Skills Practised

- Excel Tables
- Structured References
- COUNTIF and COUNTBLANK
- IF and Nested IF Statements
- LEFT Function
- Data Validation
- Duplicate Detection
- PivotTables
- Conditional Classification
- Data Quality Assessment
- Technical Documentation
- GitHub Version Control

## 8. Outstanding Tasks

- [ ] Open Power Query and import RetailData.
- [ ] Verify appropriate column data types.
- [ ] Remove verified exact duplicate rows.
- [ ] Standardise text using Trim, Clean and Uppercase.
- [ ] Create a reliable product mapping query.
- [ ] Recover missing product descriptions.
- [ ] Calculate transaction values.
- [ ] Create revenue classifications.
- [ ] Load the cleaned dataset into Excel.
- [ ] Conduct post-cleaning validation.
- [ ] Update the data dictionary and cleaning log.
- [ ] Update the project README.
- [ ] Commit and push completed transformations to GitHub.

## 9. Outstanding Validation and Limitations

- The duplicate test reported 5,268 potential duplicates. The expected remaining record count is 536,641, subject to verification.
- Identical transaction rows may not always represent accidental duplication.
- Confirm the Grand Totals of the anomaly investigation PivotTables.
- Some transaction descriptions do not provide sufficient evidence to determine their exact business purpose.
- The dataset does not contain profit margins or product costs.
- Customer-level analysis is limited by missing customer identifiers.

## 10. Continuation Checkpoint

Last completed activity: All anomaly investigation summaries entered into the Data Cleaning Log.

Next activity: Day 3, Task 6 — Introduction to Power Query and Duplicate Removal.

Starting procedure:

1. Open Retail_Sales_Working_Analysis.xlsx.
2. Navigate to the Online Retail worksheet.
3. Clear all active filters.
4. Select any cell inside RetailData.
5. Navigate to Data > From Table/Range.
6. Open Power Query Editor.
7. Verify column data types.
8. Proceed with documented duplicate removal.

## 11. Session Reflection

This stage demonstrated the importance of investigating anomalies before removing records. Operational descriptions provided evidence that some unusual transactions were associated with inventory corrections, damages and financial adjustments rather than ordinary commercial sales.

The next stage will focus on developing a reproducible data transformation workflow using Power Query.