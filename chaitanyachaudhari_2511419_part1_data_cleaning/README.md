# Business Data Cleaning, Validation & Excel Reporting

## Problem Summary

This project focuses on cleaning, validating, and preparing retail order data for business reporting. The dataset contained missing values, inconsistent text formatting, duplicate records, invalid discounts, mixed date formats, and business rule violations.

## Dataset Description

Retail order-level sales dataset containing customer, order, shipping, product, sales, cost, and profit information.

## Tools Used

- Microsoft Excel
- Pivot Tables
- Excel Functions
- GitHub

## Cleaning Steps Performed

- Standardized text fields
- Standardized date formats
- Handled missing values
- Validated discounts
- Identified duplicate records
- Applied business rules
- Created calculated columns
- Generated Pivot Tables

## Business Rules Applied

- Missing Region → Unknown
- Missing Ship Mode → Unknown
- Missing Discount → 0
- Invalid discounts flagged
- Invalid shipping dates flagged
- Cancelled and failed payment orders excluded from completed sales summaries

## Data Quality Issues Found

- Missing values
- Duplicate rows
- Duplicate Order IDs
- Invalid discounts
- Mixed date formats
- Invalid shipping records

## Pivot Reports Created

- Sales & Profit by Region
- Sales & Profit by Category and Sub-category
- Order Count by Ship Mode
- Profit Margin by Customer Segment
- Refunded/Cancelled/Failed Orders by Region
- Monthly Sales Trend

## Key Business Insights

- Regional sales performance differs significantly.
- Some categories generate higher profit margins than others.
- Shipping methods vary considerably across orders.
- Data quality issues can significantly affect business reporting.

## Assumptions

Missing discounts were treated as zero where appropriate. Duplicate records were flagged rather than deleted.

## Limitations

Some conflicting duplicate records require manual investigation.

## Screenshots Included

- Raw dataset preview
- Cleaned dataset preview
- Pivot summary 1
- Pivot summary 2