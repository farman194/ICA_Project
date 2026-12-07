# Weekly Progress Log

**Project:** Occupation, Gender and Economic Inequality in Pakistan, 2024–25  
**Course:** Introduction to Computer Applications (ICA)  
**Research question:** How do occupation types and gender differ across economic quintiles in Pakistan, and what does this reveal about employment inequality in 2024–25?  

This log organizes the supplied project evidence into the three-week ICA schedule. Completed items refer to work evidenced by the provided files or calculations prepared for this report. The actual meeting dates, attendance, durations.

## Week 1 — Know your data
- **Meeting date:** 2nd Decmember 2026
- **Attendees:** All Present
- **Duration:** 1 Hour

### Completed since project start
- Identified the research question on occupation, gender and economic quintiles in Pakistan, 2024–25.
- Identified the original PBS Table 08 and its national, provincial and rural/urban breakdowns.
- Inspected the raw table structure as recorded in the cleaning notebook: 564 rows and eight columns in the notebook's source CSV, including headers and blank rows/columns.
- Identified the occupation groups, sex categories, quintile columns and regional labels needed for analysis.
- Prepared the project charter, supporting questions and story direction.

### Decisions / working approach
- Kept the given research question unchanged.
- Focueds on occupational composition and gender representation among employed people, not unemployment or participation rates.
- Use Q1 and Q5 as the main contrast while retaining all five quintiles to show the full pattern.
- Use Pakistan-level results first and regional comparisons as additional context.

### Tasks
| Define question, objectives and scope | Group Lead / Story Lead | End of Week 1 | Draft prepared |
| Inspect source table and identify fields | Data Lead | End of Week 1 | Evidenced by notebook |
| Identify questions for descriptive and diagnostic analysis | Analysis Lead / Story Lead | End of Week 1 | Prepared |
| Confirm charter and member names | Group Lead | End of Week 1 | Group confirmation pending |

### Blockers / help needed
The source is an aggregate percentage table, not person-level data. The cleaned file does not define the underlying economic quintile measure.

### Next meeting
Week 2 review — 4th December 2026. Planned output: validated CSV and initial comparison tables.

## Week 2 — Find answers
- **Meeting date:** 4th December 2026
- **Attendees:** All were present
- **Duration:** 1 hour

### Completed since Week 1 (documented evidence)
- The supplied cleaning notebook removes empty columns and rows, standardizes province and area labels, identifies sex and occupation groups, and reshapes Q1–Q5 into long format.
- The notebook creates the project-defined occupational categories and calculates `Pct_within_group` from the occupation percentage and corresponding sex/quintile total.
- Validated `occupation_clean.csv`: 2,250 rows, nine columns, no missing values, no exact duplicates and no repeated region/area/sex/occupation/quintile keys.
- Confirmed that the 225 sets of occupation shares within geographic/sex/quintile groups each sum to approximately 100%, allowing for rounding.
- Calculated national results: elementary occupations account for 48.23% of employed people in Q1 and 10.24% in Q5. High-skill occupations account for 3.50% in Q1 and 34.46% in Q5.
- Calculated gender results: among employed women in Q5, 50.52% are in the high-skill category, compared with 31.51% of employed men in Q5. Women represent only 20.13% of all employed persons nationally in the source distribution.
- Compared urban, rural and provincial occupational shares.
- Reviewed `data_analysed (1).ipynb`: national pivot table, ten-occupation heatmap and Q5-minus-Q1 gaps, gender and urban/rural charts, provincial chart and high-skill boxplot, correlation matrix and regression plots are present as saved outputs.
- Confirmed the notebook’s 800 non-overlapping occupation cells and 80 high-skill subgroup observations. Pearson correlation between quintile rank and high-skill share is 0.711928, reproduced from `occupation_clean.csv`.
- Identified chart issues: the default Seaborn line estimator averages the three high-skill occupations instead of summing them in the gender and area plots; the provincial bar chart sums each province’s independently normalized percentages to approximately 100%, not its share of national employment. The report gives corrected calculations and replacement code.

### Decisions / working approach
- Use `Pct_within_group` for occupational composition, and raw shares for gender representation among all employed persons.
- Analyze Both, Male and Female separately and avoid summing overlapping geography totals.
- Kept zeros as reported; do not replace them with missing values.
- Retain the notebook’s correlation and exploratory regression as evidence of an association; do not call them forecasts or validated predictions because there is only one period and no train/test evaluation.
- Prioritize the notebook’s national grouped bar and occupation heatmap, the corrected gender and urban/rural lines, and the exploratory regression plot. Use the provincial high-skill boxplot with appropriate caveats; exclude the misleading provincial employment-share bar chart.

### Tasks
| Clean and reshape data; export CSV | Data Lead | End of Week 2 | Completed in supplied notebook / CSV |
| Check data quality and denominators | Data Lead / Analysis Lead | End of Week 2 | Clean CSV checked; source workbook direct reconciliation pending; analysis denominator issues identified |
| Calculate national, gender and regional summary tables | Analysis Lead | End of Week 2 | Notebook outputs available; key results reproduced; team verification pending |
| Produce final labeled charts and add to poster | Analysis Lead | End of Week 2 / Week 3 | Eight saved notebook figures available; two high-skill panels need aggregation fixes; provincial bar needs relabeling or replacement |
| Draft interpretation and key story | Story Lead | End of Week 2 | Prepared |

### Blockers / help needed

### Next meeting
Week 3 review — 8th December 2026. Planned output: final story, poster layout, evidence-linked recommendations and presentation.

## Week 3 — Tell the story
- **Meeting date:** 8th December 2026
- **Attendees:** All Present
- **Duration:** 2 Hours

### Completed / prepared for final review
- Prepared the final report with descriptive and diagnostic findings, exploratory correlation and regression interpretation, explanation of predictive-model suitability, prescriptive recommendations, limitations and conclusion.
- Selected the main story: occupational composition differs sharply across economic quintiles, and gender representation must be distinguished from occupational composition within each sex.
- Identified a regional contrast: in Q5, high-skill occupations account for 41.92% of employed urban people and 23.40% of employed rural people nationally.
- Prepared suggested actions on skills training, access to employment for women, rural opportunities and monitoring occupational gaps.
- Prepared the poster narrative, captions tied to the notebook figures, corrected chart code and GenAI-use disclosure.

### Decisions / working approach
- Present the national Q1–Q5 occupation comparison as the opening result.
- Explain the seemingly contrasting gender findings: high-skill representation among employed women in Q5 is high, but women's overall representation among employed persons is low.
- Include the positive correlation (r = 0.712) as an exploratory association, with no claim of causation or prediction accuracy.
- Avoid stating that an occupation causes poverty, that the data prove discrimination, or that illustrative targets predict future outcomes.
- Keep recommendations connected to the measured patterns and use clear percentage labels.

### Tasks
| Complete charter, weekly log and final report | Story Lead | End of Week 3 | Documentation prepared |
| Verify final figures against notebook and original source | Data Lead / Analysis Lead | Before submission | Notebook tables and correlation reproduced from CSV; full group verification pending |
| Prepare final poster with charts, source and limits | Story Lead / Analysis Lead | End of Week 3 | Story and figure selection prepared; chart corrections and final poster pending |
| Confirm member names, attendance and contribution statement | Group Lead | Before submission | Pending group confirmation |
| Rehearse group talk and check submission checklist | All members | Before submission | Pending group review |

### Next meeting
Final group review and presentation rehearsal — 8th December 2026

## Story Lead reflection
My main contribution is to make the findings understandable to an audience that may not be familiar with data analytics. The story explains who is being compared, which percentage is being used, what the difference means, and what the data cannot establish. The most important lesson is that a higher share of high-skill work among a particular group does not necessarily mean that the group has equal access to employment overall.

## GenAI-use note
ChatGPT assisted with data checks.Used for Poster