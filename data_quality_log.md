# Data Quality Log

## File inspected
`clean_data.csv` — 1,500 rows and 7 columns (`Province`, `Area`, `Sex`, `Income_Quintile`, `Quintile_Number`, `Occupation`, `Pct_within_group`).

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row and column count | Inspect `df.shape` | 1,500 rows, 7 columns | Recorded |
| Missing values | Count nulls via `df.isnull().sum()` | 0 in every column | No imputation needed |
| Duplicate records | Check duplicate rows via `df.duplicated().sum()` | 0 duplicate rows | No rows removed |
| Hierarchical rows | Check unique values in `Province`, `Area`, `Sex` | Includes national (`Pakistan`) and `Total` roll-up rows alongside subgroup rows | Filter into `nat_total` (50 rows) and `sub_df` (800 leaf rows) before aggregating |
| Data types | Inspect `df.dtypes` | `Quintile_Number` (`int64`), `Pct_within_group` (`float64`), text dimensions (`object`) | Accepted |
| Plausible ranges | `Quintile_Number` in 1–5; `Pct_within_group` in 0–100 | All values fall within valid bounds and sum to ~100% per demographic group | Accepted |
| Units and categories | Confirm column meanings and occupation labels | Percentages represent within-group shares across 10 standardized ISCO occupation groups | Recorded; mapped into 3 skill tiers (`Occupation_Category`) |

## Cleaning decisions
No raw records were changed or removed, as `clean_data.csv` was already standardized with zero missing or duplicate rows. For analysis, the dataset was split into `nat_total` (national totals) and `sub_df` (excluding `'Pakistan'` and `'Total'` roll-ups) to prevent double-counting, and `Occupation_Category` was engineered to group the 10 occupations into three skill tiers.

## Remaining concerns
Because `Pct_within_group` contains pre-aggregated percentage shares rather than raw population counts, unweighted averages across subgroups in `sub_df` should not be interpreted as population-weighted national averages.