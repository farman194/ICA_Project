# Data Source and Data Dictionary

## Dataset provenance
- **Cleaned file:** `[cleaned_data.csv]` 
- **Raw source file(s):**TABLE_08-1(raw data).csv**
- **Creator:** Pakistan Bureau of Statistics (PBS) compiled and cleaned by our project group
- **Collection / reference period:** 2024-25 (PBS Table 08: Percentage Distribution of Employed Persons by Occupation Groups, Sex and Quintiles, 2024-25)
- **Source URL:** `[https://www.pbs.gov.pk/hies/]`
- **License / permission:** Official public statistics published by the Pakistan Bureau of Statistics (PBS); used for academic coursework with attribution
- **Important:** The uploaded CSVs files are raw, unformatted table exports containing header banners, blank rows, an empty eighth column, and nested regional/sex/occupation blocks. Final analytical values and column names should be verified against the official PBS table and your cleaned output file.

## Data dictionary

### Raw File Structure (`TABLE_08-1(raw data).csv`)
| Field | Meaning | Type | Unit / allowed values |
| `TABLE: 08   PERCENTAGE DISTRIBUTION OF EMPLOYED PERSONS BY OCCUPATION GROUPS,` | First column holding title/header lines, region/area headers, sex labels (`Both Sex`, `Male`, `Female`), and 10 major occupation groups (plus numbering/blank rows) | `Text` (`object`) | Labels, region names, sex groups, and occupation names (includes trailing spaces and minor typos in raw export, e.g., `Elementary Occupations`) |
| `Unnamed: 1` | Total percentage distribution column (and header label `TOTAL` / column index `2.0`) | `Text` / `Float` | `%` (e.g., `100.0` for `Both Sex` totals; occupation shares) |
| `Unnamed: 2` | 1st quintile percentage share (and header/index rows) | `Text` / `Float` | `%` (Quintile `1st`) |
| `Unnamed: 3` | 2nd quintile percentage share (and index row `4.0`) | `Text` / `Float` | `%` (Quintile `2nd`) |
| `Unnamed: 4` | 3rd quintile percentage share (and index row `5.0`) | `Text` / `Float` | `%` (Quintile `3rd`) |
| `Unnamed: 5` | 4th quintile percentage share (and index row `6.0`) | `Text` / `Float` | `%` (Quintile `4th`) |
| `Unnamed: 6` | 5th quintile percentage share (and index row `7.0`) | `Text` / `Float` | `%` (Quintile `5th`) |
| `Unnamed: 7` | Empty trailing column in the raw export (`563` missing values out of `563` rows) | `Float` (`float64`) | All `NaN` (drop during cleaning) |

### Cleaned Dataset Schema (`[cleaned_data.csv]`)
| Field | Meaning | Type | Unit / allowed values |
| `region_area` | Geographic region and urban/rural breakdown extracted from section headers | `Text` | e.g., `PAKISTAN`, `PAKISTAN URBAN`, `PAKISTAN RURAL`, `PUNJAB`, `SINDH`, `KP`, `BALOCHISTAN` (and their Urban/Rural splits) |
| `sex` | Sex category for the employed persons block | `Text` | `Both Sex`, `Male`, `Female` |
| `occupation_group` | Major occupation group (standardized labels) | `Text` | `Legislators, Senior Officials etc`, `Professionals`, `Technical & Associate Professionals`, `Clerks`, `Service & Shop Market Sale Worker`, `Skilled Agricultural & Fishery Workers`, `Craft & Related Trade Workers`, `Plant & Machine Operator Assembler`, `Elementary Occupations`, `Armed Forces` |
| `total_pct` | Total percentage of employed persons in the category | `Float` | `%` (`0.0` to `100.0`) |
| `quintile_1_pct` | Share in the 1st quintile | `Float`|
| `quintile_2_pct` | Share in the 2nd quintile | `Float'|
| `quintile_3_pct` | Share in the 3rd quintile | `Float` |
| `quintile_4_pct` | Share in the 4th quintile | `Float` |
| `quintile_5_pct` | Share in the 5th quintile | `Float` | 

## Data handling
No personal or personally identifiable information is included. The dataset consists of official aggregate statistics from PBS. During data preparation in Python (`pandas`), blank/banner/index rows and the empty `Unnamed: 7` column are removed, regional and sex group headers are mapped to explicit columns, and percentage columns are converted to numeric values for analysis and visualization.