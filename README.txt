Retail Sales Cleaning - README

Input: retail-sales-raw.csv (525 records, 8 fields)
Tool used: Microsoft Excel
Output: retail-sales-clean.csv (504 records, 9 fields)

Workflow:
1. Inspected data dictionary and made a working copy. Raw data was not changed.
2. Checked duplicate order IDs: 25 repeated IDs found, but 0 exact duplicate rows, so no rows were removed for duplication.
3. Checked dates: 12 rows had invalid-date.
4. Checked unit_price: 10 rows had missing unit_price.
5. Quarantined 21 rows in total. 1 row had both problems, so 12 + 10 - 1 = 21.
6. Standardised category in 9 rows using TRIM and PROPER, for example home to Home.
7. Calculated total_amount = quantity x unit_price for 464 clean non-returned records. Returned clean records were 40, total_amount left blank for them.

Reconciliation:
525 total = 504 clean + 21 quarantined + 0 exact duplicates removed

Validation:
3 test cases recorded in validation sheet. All passed.
Normal case, missing unit_price case, and invalid date case.

Files:
retail-sales-clean.csv - clean output
Excel workbook - working sheet, clean sheet, quality_log sheet, validation sheet

Limitation:
Repeated order IDs were kept because transactions were distinct. Invalid dates and missing prices were not guessed, those rows were quarantined.