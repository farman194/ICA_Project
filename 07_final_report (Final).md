# Final Report: Occupation, Gender and Economic Inequality in Pakistan, 2024–25

**Team:** Taha Ahmed Vahidy, Azriel, Ali Farman, Saad
**Course:** Introduction to Computer Applications (ICA)  
**Dataset:** Pakistan Bureau of Statistics (PBS), Table 08, percentage distribution of employed persons by major occupation groups, sex and quintiles, 2024–25  
**Role:** Story Lead  
**Status:** Report prepared from the supplied data, cleaning notebook and analysis notebook.

## Executive summary
In the project, the relation of occupation with gender and economic quintiles has been explored in the context of Pakistan during the period 2024–25. As the data was cleaned and aggregated by thePBS, we used a dataset consisting of 2,250 observations. We find evidence of a marked association between economic quintiles and their composition across various occupation classifications. The findings indicate that the least affluent economic quintile (Q1) is made of the largest share of those who occupy the lowest rung of employment ladder, which is equal to 48.23% or nearly half of all employed persons. Conversely, we observe that the highest share of highly skilled and well-educated workers belongs to the richest quintile. The gender analysis reveals that 20.13% of employed persons are female on national average. The share of high-skill employment for women in the highest quintile (Q5) is much higher than that of their male counterparts and is 50.52 and 31.51%. The gender and location (urban/rural and provinces) analysis reveals an occupational differential in economic inequality between locations. They do not demonstrate causality nor provide a measure of unemployment, wage disparity or labor force participation. These results confirm the need for skills development, employment assistance

## Research question
> How do occupation types and gender differ across economic quintiles in Pakistan, and what does this reveal about employment inequality in 2024–25?

### Why this question matters
Employment quality and access to different types of work matter for economic opportunity. Examining how occupational groups are distributed across economic quintiles can reveal which groups are concentrated in particular kinds of work. A gender and regional breakdown can help identify where further investigation and support may be useful. The data measure occupation composition, not job quality directly; differences in earnings, job security and working conditions are not observed.

## Data and method

### Data source and structure
The project uses the provided PBS spreadsheet , its cleaning notebook, the resulting file, and the supplied analysis notebook. We used the ICA project guide which specifies descriptive, diagnostic, predictive (where suitable) and prescriptive analytics.

| Feature | Details |
|---|---|
| Reference period | 2024–25 |
| Cleaned dataset dimensions | 2,250 rows × 9 columns |
| Geographic coverage | Pakistan, Punjab, Sindh, Khyber Pakhtunkhwa and Balochistan |
| Area | Total, Rural, Urban |
| Sex | Both, Male, Female |
| Economic quintiles | Q1 (poorest) through Q5 (richest) |
| Occupation groups | 10 |
| Project occupation categories | High-skill, Medium-skill, Low-skill, Armed Forces |
| Unit of observation | One aggregated occupation percentage for a particular geographic area, sex and quintile |

The 2,250 rows equal 5 geographic labels × 3 areas × 3 sex categories × 10 occupations × 5 quintiles. They are not 2,250 surveyed people. Q1–Q5 represent ordered economic groups; the exact welfare measure used to form the quintiles is not specified in the cleaned CSV.

### Variables
| Variable | Meaning |
|---|---|
| `Province` | Pakistan national total or one of the four provinces. |
| `Area` | Total, Rural or Urban. |
| `Sex` | Both, Male or Female. |
| `Occupation` | Major occupation group. |
| `Occupation_Category` | Broad skill category assigned in the cleaning notebook. |
| `Quintile` | Label for the economic quintile. |
| `Pct_of_all_employed` | Percentage of all employed persons in the selected geographic/area population represented by the occupation, sex and quintile combination. |
| `Pct_within_group` | Occupation share among employed people in the specified province/area/sex/quintile group. |
| `Quintile_Number` | Numeric ordering of the quintile, 1–5. |

The notebook groups legislators/senior officials, professionals and technical/associate professionals into **High-skill**; clerks, service/shop market sales workers, skilled agricultural/fishery workers, craft/trade workers and plant/machine operators into **Medium-skill**; elementary occupations into **Low-skill**; and Armed Forces into its own category. These are project-defined analytical groupings, not a measured skill level for each individual or an independently verified official PBS skill classification.

### Cleaning and validation
The provided notebook imports the raw table's CSV representation, removes blank columns and rows, separates geographic headings and sex totals from occupation rows, standardizes province names, corrects the spelling of elementary occupations, converts percentages to numeric values, reshapes the five quintile columns into rows, merges quintile totals and calculates within-group shares. It then exports the cleaned CSV.

The analysis notebook uses pandas, NumPy, Matplotlib and Seaborn. Its saved inspection output reports 2,250 rows, nine columns and no missing values. It also checks that the national Both-sex within-quintile shares sum to approximately 100%.

Independent checks of the supplied cleaned CSV produced the following results:

| Quality check | Result |
|---|---|
| Missing values | 0 |
| Exact duplicate rows | 0 |
| Duplicate province/area/sex/occupation/quintile combinations | 0 |
| Within-group occupation percentage range | 0.00%–76.99% |
| Groups with ten occupation rows | 225 of 225 |
| Sum of occupation shares per group | 99.999921%–100.000078% (approximately 100%) |
| Rows with zero occupation share | 163; retained as reported |

The notebook's displayed source-table national totals and occupation values were cross-checked against the cleaned CSV; for example, the national Both-sex Q1 total is 19.479036% and Q1 elementary occupations account for 9.395631% of all employed persons.

### Analysis approach and denominators
National analyses filter `Province = Pakistan` and `Area = Total`. Both-sex rows are used to describe all employed people; Male and Female rows are compared separately when studying gender. Provincial and rural/urban comparisons use their corresponding non-overlapping filters rather than summing them with national totals.

- **Occupational composition:** divide the occupation's original percentage by the matching quintile/sex total and multiply by 100. This is the existing `Pct_within_group` field. Sum relevant occupation shares to obtain each project skill category.
- **Gender representation:** divide the sum of Female `Pct_of_all_employed` values by the equivalent Both-sex sum, multiplied by 100. This gives women's share of employed people, not women's employment rate.
- **Percentage-point difference:** subtract one percentage share from another using the same measure and comparable denominators.
- For the notebook’s subgroup analysis, exclude Pakistan, Total and Both rows. This leaves 800 cells (4 provinces × 2 areas × 2 sexes × 5 quintiles × 10 occupations). Aggregating the three high-skill occupations yields 80 subgroup observations for the correlation, boxplot and exploratory regression. These observations are equally weighted, not weighted by employment population.
- Raw counts are not available; the project reports percentage shares rather than inventing counts or multiplying percentages by the number of CSV rows.

## Findings

### 1. Descriptive analytics — What does the data show?

#### National occupation composition by quintile

| Occupation category | Q1 | Q2 | Q3 | Q4 | Q5 |
| --- | --- | --- | --- | --- | --- |
| High-skill | 3.50% | 6.43% | 9.95% | 16.44% | 34.46% |
| Medium-skill | 48.08% | 58.26% | 62.68% | 62.97% | 54.87% |
| Low-skill | 48.23% | 35.10% | 26.97% | 20.14% | 10.24% |
| Armed Forces | 0.19% | 0.22% | 0.40% | 0.45% | 0.44% |

The national pattern is clear. Elementary occupations become less common within employed groups as quintiles rise, while high-skill occupations become more common. The high-skill share rises by 30.96 percentage points from Q1 to Q5. The elementary-occupation share falls by 38.00 percentage points. Medium-skill occupations remain important across all quintiles and have their highest share in Q4 (62.97%).

**Notebook Figure 1 — Employment Share by Skill Tier Across Income Quintiles (Pakistan):** The saved grouped bar chart uses the sum of occupation shares for each skill category.

#### Detailed occupation groups

| Occupation | Q1 | Q2 | Q3 | Q4 | Q5 |
| --- | --- | --- | --- | --- | --- |
| Legislators, Senior Officials etc | 0.97% | 1.41% | 2.54% | 4.26% | 10.10% |
| Professionals | 1.40% | 2.70% | 4.30% | 6.94% | 15.43% |
| Technical & Associate Professionals | 1.13% | 2.32% | 3.11% | 5.24% | 8.92% |
| Clerks | 0.56% | 0.67% | 1.57% | 2.31% | 3.30% |
| Service & Shop Market Sale Worker | 12.87% | 16.16% | 19.11% | 20.83% | 21.33% |
| Skilled Agricultural & Fishery Workers | 17.20% | 18.30% | 18.07% | 17.33% | 15.35% |
| Craft & Related Trade Workers | 11.89% | 15.48% | 15.25% | 14.42% | 8.83% |
| Plant & Machine Operator Assembler | 5.56% | 7.65% | 8.69% | 8.08% | 6.07% |
| Elementary Occupations | 48.23% | 35.10% | 26.97% | 20.14% | 10.24% |
| Armed Forces | 0.19% | 0.22% | 0.40% | 0.45% | 0.44% |

**Notebook Figure 2 — Occupation Distribution (%) Across Income Quintiles (Pakistan):** The saved annotated heatmap displays the ten occupations across five quintiles and orders occupations by their Q5-minus-Q1 gap. The largest positive change is for professionals (+14.04 percentage points), followed by legislators/senior officials (+9.13), service and sales workers (+8.45), technical professionals (+7.79) and clerks (+2.74). Elementary occupations have the largest negative change (−38.00 percentage points). This provides the occupation-level explanation behind the skill-tier pattern.

Across all quintiles combined, elementary occupations make up 27.96% of employed people nationally, followed by service/shop market sales work (18.11%) and skilled agricultural/fishery work (17.25%). Comparing Q1 and Q5, professionals increase from 1.40% to 15.43%, clerks from 0.56% to 3.30%, and technical/associate professionals from 1.13% to 8.92%. Elementary occupations decline from 48.23% to 10.24%. These patterns show that economic groups differ substantially in the types of work represented within their employed population.

### 2. Diagnostic analytics — Where are the gaps and links?

#### Gender and economic quintiles

| Quintile | Male high-skill | Female high-skill | Male elementary | Female elementary | Women’s share of all employed in quintile |
| --- | --- | --- | --- | --- | --- |
| Q1 | 3.84% | 2.56% | 47.16% | 51.17% | 26.80% |
| Q2 | 6.46% | 6.30% | 35.27% | 34.51% | 22.57% |
| Q3 | 9.57% | 11.52% | 26.79% | 27.70% | 19.36% |
| Q4 | 15.22% | 22.54% | 20.48% | 18.48% | 16.70% |
| Q5 | 31.51% | 50.52% | 10.58% | 8.39% | 15.51% |

Women and men both exhibit an increasing high-skill occupational share across the quintiles. In Q1, the high-skill shares are 2.56% for employed women and 3.84% for employed men. In Q5, they are 50.52% and 31.51%, respectively. The female high-skill share in Q5 exceeds the male share by 19.02 percentage points (calculated before rounding). Within Q1, elementary occupations account for 51.17% of employed women and 47.16% of employed men.

However, occupational composition is not the same as representation in employment. The national percentage distribution indicates that women account for 20.13% of all employed persons and men account for 79.87%. Within Q1, women account for 26.80% of employed people; this falls to 15.51% in Q5. Thus, the high share of professional/high-skill occupations among employed women in Q5 does not mean that women have higher overall employment or equal access to jobs. It describes the composition of a smaller employed female group.

**Notebook Figure 3 — High-Skill Employment Share by Gender Across Income Quintiles:** The saved plot shows rising values for both sexes. However, the code passes three separate high-skill occupation rows to `sns.lineplot`, whose default estimator is the mean. Its plotted values therefore equal one-third of the correct combined high-skill shares. Aggregate by sex and quintile using `sum()` first, then plot the values in the table above. The corrected figure illustrates the changing gender gap across economic quintiles, not an employment rate.

**Optional additional figure (not in the supplied analysis notebook):** A bar chart of women's share of all employed persons in each quintile. Caption: “Women's representation in employment falls across the economic quintiles, despite the rising high-skill share within employed women.”

#### Rural–urban differences

| Area | Q1 high-skill | Q5 high-skill | Q1 elementary | Q5 elementary |
| --- | --- | --- | --- | --- |
| Rural | 3.10% | 23.40% | 50.38% | 14.22% |
| Urban | 5.29% | 41.92% | 38.58% | 7.55% |

Urban employed people have a greater high-skill share than rural employed people in both Q1 and Q5. In Q5, the difference is 18.52 percentage points (41.92% urban versus 23.40% rural). Rural Q1 has a particularly high elementary-occupation share of 50.38%, compared with 38.58% for urban Q1. This pattern suggests that geographic differences in occupational opportunities deserve attention. It does not identify whether education, infrastructure, local industries or other factors explain the gap.

**Notebook Figure 4 — Urban vs Rural skill shares:** The saved two-panel chart compares high- and low-skill occupation shares. The high-skill panel has the same mean-versus-sum issue as the gender chart; aggregate the three high-skill occupations first. The low-skill category contains only elementary occupations, so its plotted shares are already correct. The corrected high-skill panel and existing low-skill panel communicate the rural–urban gap.

#### Provincial differences

| Province | Q1 high-skill | Q5 high-skill | Q1 elementary | Q5 elementary |
| --- | --- | --- | --- | --- |
| Punjab | 4.16% | 31.86% | 50.23% | 11.14% |
| Sindh | 1.92% | 39.13% | 53.86% | 9.75% |
| Khyber Pakhtunkhwa | 5.11% | 36.12% | 31.41% | 6.01% |
| Balochistan | 4.41% | 44.11% | 34.13% | 6.97% |

All four provinces exhibit a higher high-skill occupational share in Q5 than in Q1. Sindh has the highest Q1 elementary-occupation share among the four provinces (53.86%), while Balochistan has the highest Q5 high-skill share (44.11%). These comparisons describe the occupation mix of employed people in each province and quintile, rather than the total number of jobs or workers in that province.

**Notebook Figure 5 — Total Employment Share by Province (%):** The notebook prints Balochistan 100.000001%, Khyber Pakhtunkhwa 100.000002%, Sindh 99.999999% and Punjab 99.999998%. These are each province’s own complete occupation distribution, not its share of Pakistan’s workforce. The chart should be excluded from the poster or replaced with a comparison of provincial high-skill shares.

**Notebook Figure 6 — Distribution of High-Skill Employment (%) Across Provinces:** The boxplot is based on the 80 aggregated high-skill subgroup shares, with 20 observations per province. Recalculation from the CSV gives median subgroup shares of 9.38% for Balochistan, 15.24% for Khyber Pakhtunkhwa, 12.22% for Punjab and 7.92% for Sindh. The boxplot describes variation across equally weighted area/sex/quintile groups, not the distribution of individual workers. It adds context to the provincial total comparisons above.

### 3. Predictive analytics — What can we estimate?

#### Exploratory correlation and regression from the analysis notebook
The Analysis Lead used the 80 non-overlapping provincial/area/sex/quintile high-skill subgroup shares to calculate a Pearson correlation between `Quintile_Number` and `Pct_within_group`. The notebook reports the following matrix, reproduced from the supplied CSV:

| Variable | Quintile number | High-skill share |
|---|---:|---:|
| Quintile number | 1.000000 | 0.711928 |
| High-skill share | 0.711928 | 1.000000 |

The positive correlation (approximately 0.712) indicates that richer economic quintiles generally have higher high-skill shares within these aggregate subgroups. It is not a probability, an accuracy score or evidence of causation. The quintile rank is ordinal, and Pearson correlation treats the ranks as equally spaced for this exploratory calculation.

**Notebook Figure 7 — Regression Trend: Income Quintile vs High-Skill Employment (%):** The `sns.regplot` output fits a simple linear trend through the 80 subgroup points. The upward slope supports the correlation result. A separate reproducibility check on the CSV gives the fitted descriptive equation `high-skill share (%) = -10.689 + 9.705 × quintile number`. The slope describes an average fitted increase of approximately 9.70 percentage points per quintile rank. The fit even produces a negative Q1 estimate (about −0.98%), illustrating why it should not be used as a literal prediction of employment shares.

**Notebook Figure 8 — Linear Trend by Area: Urban vs Rural High-Skill Employment:** The `sns.lmplot` output fits separate trends by area across provincial and sex subgroups. Recalculation gives approximate slopes of +13.05 percentage points per quintile for urban subgroups and +6.36 for rural subgroups. The steeper urban trend indicates that the observed economic gradient is stronger in these equally weighted urban subgroup observations. This does not prove that urban residence causes access to high-skill work.

#### Model limitations
The notebook uses the full set of subgroup observations for exploratory fitting and does not report a held-out test set, prediction-error measures or validated model performance. The data cover only one period, have no person-level outcomes and provide no independent survey weights. Therefore the regression is a descriptive association, not a validated predictive model or time forecast. 

A possible future state can still be presented as an **illustrative target**, not a prediction. For example, stakeholders could aim to increase the national high-skill occupational share among Q1 employed people from its observed baseline of 3.50% to 5.00% in a future comparable PBS survey. This is an illustrative increase of 1.50 percentage points, not a statistically forecast value or official policy target. Future assessments should use consistent definitions and investigate whether any change reflects genuine access to opportunities.

### 4. Prescriptive analytics — What should be done?

| Finding | What action is suggested? | Who and where? | How will progress be checked? |
|---|---|---|---|
| Q1 high-skill share is 3.50% versus 34.46% in Q5. | Expand affordable vocational training, scholarships and entry pathways into technical and professional work. | Education and vocational-training authorities, employers; prioritize economically disadvantaged groups. | Training completion, job placement, and Q1 high-skill share in future comparable data. |
| Women represent 20.13% of all employed persons nationally. | Investigate employment-access barriers and support job matching, safe transport, flexible work and childcare where needs assessments justify them. | Employers, labour departments and relevant support organizations; focus on underserved women. | Women's share of employed persons, placement outcomes and separately sourced participation measures. |
| Q5 high-skill share is 41.92% urban and 23.40% rural. | Improve access to technical education, career guidance, apprenticeships and employment services in rural areas. | Provincial governments, training institutions and employers; rural communities. | Rural high-skill share, placement outcomes and urban–rural percentage-point gap. |
| Sindh Q1 elementary-occupation share is 53.86%. | Assess local training needs and support upskilling and progression pathways for elementary workers. | Sindh labour and training authorities, local employers. | Training access, employment progression and subsequent Q1 occupational distribution. |

The recommendations prioritize expanding choices and opportunities, rather than assuming elementary or agricultural work is inherently undesirable. Improvements in safety, pay and working conditions would also matter.

## Interpretation
The findings reveal unequal occupational composition across economic quintiles. Richer employed groups have greater representation in the project's high-skill category, whereas poorer employed groups have much higher representation in elementary occupations. The pattern is consistent with unequal access to different occupational opportunities, but the dataset cannot determine whether occupational differences contribute to economic status, economic circumstances affect occupational opportunities, or other variables influence both.

Gender differences add an important qualification: a relatively high professional or high-skill share within employed women in the richest quintile can coexist with women's low representation in overall employment. This is why the report uses two distinct percentages and explains their denominators. Regional comparisons show a further dimension of inequality, particularly the rural–urban high-skill gap. Possible explanations such as education, training access, household responsibilities and labour-market structure remain hypotheses because they are not directly measured.

## Limitations
1. The data are published aggregate percentages, not individual employment records or survey microdata. The CSV row count is not a population or sample count.
2. The dataset covers one period (2024–25); changes over time and forecasts cannot be estimated reliably.
3. Employment counts, sampling weights, standard errors and confidence intervals are not supplied in the cleaned file; statistical significance is not established.
4. Only employed persons are represented. The table cannot directly measure unemployment, labour-force participation or employment-to-population rates.
5. It contains no earnings, hours, job security, education, age or household-responsibility variables. The exact underlying quintile construction is not provided in the cleaned file.
6. The skill categories are constructed for this project, and occupations may vary in skill requirements, income and quality within each category.
7. National and provincial totals, Total/Rural/Urban rows, and Both/Male/Female rows overlap; combining them indiscriminately would double count the underlying distributions.
8. The study identifies descriptive differences and associations, not causal effects or proof of discrimination.
9. The exploratory correlation and regression use equally weighted aggregate groups, not independent individual observations; no held-out prediction evaluation was performed. Quintile ranks are ordinal.

## Conclusion
The analysis answers the research question by showing strong differences in occupational composition across economic quintiles and meaningful variation by gender and location. In Pakistan in 2024–25, the poorest employed quintile has a substantially larger elementary-occupation share, while the richest employed quintile has a much larger high-skill share. Women are underrepresented in the overall employed population relative to men, even though employed women in Q5 have a comparatively high high-skill share. Rural–urban and provincial results provide further context for these patterns. The data support targeted investigation and action on access to training and employment opportunities, but do not establish why the gaps exist. The key learning outcome was to turn a verified set of percentages into a clear, useful and appropriately limited data story.

## Team contribution statement
- **Group Lead:** Coordinate group work, maintain the schedule and organize final review.
- **Data Lead:** Prepare and validate the source data and cleaning notebook; the supplied cleaned CSV documents the output of this workflow.
- **Analysis Lead:** Produce occupation, quintile, gender and geographic comparisons, saved chart outputs and exploratory correlation/regression in the supplied analysis notebook; verify the corrected chart aggregation before submission.
- **Story Lead:** Prepare the project charter, weekly progress log and final report; organize the main findings, interpretation, limitations, recommendations and poster narrative.

## Sources and GenAI disclosure
- Pakistan Bureau of Statistics (PBS), Table 08, percentage distribution of employed persons by major occupation groups, sex and quintiles, 2024–25.
- project cleaning notebook
- cleaned dataset.
- analysis notebook. 
- ICA Student Project Guide.

ChatGPT was used to inspect the supplied cleaned CSV, check notebook chart aggregation and denominators, suggest corrected code.Used for Poster
