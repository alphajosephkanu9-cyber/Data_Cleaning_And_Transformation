# Data Cleaning & Transformation

## Project Overview
This project focuses on preparing, cleaning, and analyzing retail sales data using SQL. Its primary goal is to improve the quality and reliability of raw datasets through a structured data preparation workflow before conducting business analysis.

The workflow starts by inspecting original datasets to uncover data quality issues, followed by systematic cleaning and validation steps that produce consistent, analysis-ready tables. Once a dependable data foundation is in place, the project moves into business-focused SQL analysis covering overall performance, sales trends, product performance, customer behavior, store performance, discounts, profitability, and payment methods—demonstrating how disciplined data preparation supports reliable business insights.

## Tools & Technologies
* **MySQL:** Database creation, data inspection, cleaning, transformation, and business analysis.
* **MySQL Workbench:** Writing, executing, organizing, and managing SQL scripts and queries.

## Project Workflow

### Data Preparation & Quality Assurance

#### 01. Data Quality Assessment & Initial Inspection
Examines raw datasets prior to modification to understand their structure, organization, and quality before making changes that could alter or lose information. Key checks include:
* **Dataset Structure:** Reviewing available tables, columns, and relationships to understand how the data is organized.
* **Column Identification:** Inspecting column names for unclear, inconsistent, or misimported fields.
* **Data Types:** Verifying appropriate types across dates, numeric fields, and text columns.
* **Duplicate Records:** Checking for repeated rows that could distort aggregations and metrics.
* **Missing Information:** Identifying incomplete records and locating columns with missing values.
* **Value Consistency:** Reviewing numeric and text fields for unusual, inconsistent, or invalid values.
* **Date Formats:** Checking date columns for formatting differences that could affect time-based calculations.

#### 02. Data Cleaning & Transformation
Resolves the data quality issues identified during initial inspection using staging/working tables so original source tables remain intact for reference and comparison:
* **A. Creating Working Copies of Original Tables:** Duplicates source tables into working tables to create a safe, auditable environment for transformations and side-by-side comparisons.
* **B. Identifying and Handling Duplicate Records:** Flags repeated rows, distinguishes true duplicates from legitimate repeat transactions, and removes confirmed unnecessary duplicates without losing valid sales records.
* **C. Identifying and Handling Missing Values:** Locates `NULL` and incomplete values across key columns, evaluates how each field affects analysis, and preserves valid records rather than making unnecessary removals or replacements.
* **D. Standardizing Date Formats:** Inspects raw date representations, converts inconsistent dates into standard SQL date formats, and verifies valid dates for accurate time-series analysis.
* **E. Identifying Invalid and Unusual Numerical Values:** Checks quantities, amounts, and other numeric fields for unexpected negative or extreme values, separating valid business adjustments from invalid entries.
* **F. Correcting Column Names and Unnecessary Fields:** Drops irrelevant imported columns, standardizes unclear or inconsistent column names, and organizes schemas for readable, maintainable SQL queries.
* **G. Reviewing Data Types and Consistency:** Audits final working table schemas and column types across dates, numbers, and text so filtering, grouping, comparisons, and calculations run cleanly.

#### 03. Data Validation & Final Quality Checks
Re-inspects working tables after cleaning to confirm accuracy and completeness before analysis begins:
* Re-checking duplicate records after deduplication.
* Reviewing remaining missing values in critical fields.
* Verifying standardized date formats and conversions.
* Checking numeric columns for lingering anomalies.
* Confirming final table structures and column names.
* Comparing cleaned working tables against raw source data to ensure valid records were preserved.

---

### Business Analysis

* **04. Category Analysis:** Compares sales across product categories to measure revenue contribution, identify top categories, and highlight areas needing attention.
* **05. Overall KPIs:** Computes core summary metrics to establish a high-level baseline of retail business health before diving into granular segments.
* **06. Sales Trends:** Tracks performance over time to uncover recurring patterns, period shifts, and opportunities for planning and forecasting.
* **07. Product Analysis:** Evaluates individual product performance to separate top sellers from underperformers and guide merchandising and inventory decisions.
* **08. Store Analysis:** Compares performance across store locations to identify high-performing sites, spot regional differences, and highlight operational opportunities.
* **09. Customer Analysis:** Examines purchasing behavior, activity, and revenue contribution to identify high-value customers and support retention strategies.
* **10. Discount Analysis:** Evaluates how discounts relate to sales volume and buyer activity to weigh promotional demand against revenue protection.
* **11. Profitability Analysis:** Reviews profit-related metrics across products and sales activity to see how effectively revenue converts into profit and support commercial decisions.
* **12. Payment Analysis:** Analyzes transaction distribution and buyer preferences across payment methods and channels.

## Project Objectives
* Identify and resolve data quality issues in raw retail datasets.
* Build a structured, repeatable data cleaning and validation workflow.
* Standardize data formats and schemas for reliable querying.
* Evaluate overall business performance through core KPIs.
* Analyze sales trends across categories, products, and store locations.
* Explore customer purchasing behavior, discount impact, profitability, and payment preferences.

## Project Outcome
This project highlights data preparation as the foundation of reliable analytics. By inspecting raw data, cleaning within separate working tables, validating results, and executing
