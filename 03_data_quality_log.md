# Data Quality Log

## File inspected
`sample_synthetic_electricity_data.csv` — 12 rows and 6 columns.

## Checks and results
| Check | Method / rule | Example result | Decision |
|---|---|---|---|
| Row and column count | Inspect shape | 12 rows, 6 columns | Recorded |
| Missing values | Count nulls by column | 0 in every column | No imputation needed |
| Duplicate records | Check duplicate rows | 0 duplicate rows | No rows removed |
| Duplicate IDs | Check `household_id` uniqueness | 12 unique IDs | Accepted |
| Data types | Inspect and convert as needed | IDs/categories text; measures numeric | Accepted |
| Plausible ranges | Values must be positive; occupants must be whole numbers | All values meet the example rules | Accepted |
| Units | Confirm column meanings | kWh and PKR stated in dictionary | Recorded |

## Cleaning decisions
No records were changed or removed. This is a clean synthetic teaching file. For real data, document each change, the reason, and the number of affected rows.

## Remaining concerns
The sample is tiny, fictional, and not representative. Its values must not be used to estimate actual household electricity use or bills.
