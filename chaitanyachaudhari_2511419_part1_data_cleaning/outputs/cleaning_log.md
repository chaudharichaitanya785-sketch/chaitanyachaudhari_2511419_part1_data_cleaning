# Data Cleaning Log

## Issues Found

- Inconsistent text formatting across multiple text fields.
- Extra spaces and inconsistent capitalization.
- Mixed date formats in order_date and ship_date.
- Missing values in Region, Ship Mode, and Discount.
- Duplicate rows detected.
- Duplicate Order IDs detected.
- Invalid discount values detected.
- Ship dates earlier than order dates detected.

## Cleaning Actions Performed

- Removed leading and trailing spaces using TRIM.
- Standardized text formatting using PROPER and Find & Replace.
- Standardized date formats.
- Filled missing Region values with "Unknown".
- Filled missing Ship Mode values with "Unknown".
- Replaced missing Discount values with 0 where applicable.
- Created calculated columns for cleaned discount, calculated sales, calculated profit, profit margin, shipping delay, order month, order year, and data quality flag.
- Flagged duplicate records for manual review.
- Flagged invalid shipping records.
- Flagged invalid discount records.

## Business Rules Applied

- Missing Region → Unknown
- Missing Ship Mode → Unknown
- Missing Discount → 0
- Negative or invalid discounts flagged.
- Cancelled orders excluded from completed sales summaries.
- Failed payments excluded from completed sales summaries.
- Refunded orders summarized separately.
- Ship dates earlier than order dates flagged as invalid.

## Assumptions

- Missing discounts were assumed to be 0 only when other sales fields were available.
- Existing sales and profit values were retained while recalculated values were generated for validation.

## Records Removed

No records were permanently deleted.

## Records Flagged

- Exact duplicate rows
- Duplicate Order IDs
- Invalid shipping records
- Invalid discounts

## Limitations

- Some conflicting duplicate records require manual business verification.
- Dataset contained mixed date formats requiring standardization.