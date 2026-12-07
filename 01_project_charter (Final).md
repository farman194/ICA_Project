# Project Charter

## Team and project
- **Project title:** Occupation, Gender and Economic Inequality in Pakistan, 2024–25
- **Team members:** Group Lead, Data Lead, Analysis Lead and Story Lead (Ali Farman, Saad, Azriel, Taha Ahmed Vahidy)
- **Course:** Introduction to Computer Applications (ICA) 
- **Data source:** Pakistan Bureau of Statistics (PBS), Table 08, percentage distribution of employed persons by major occupation groups, sex and quintiles, 2024–25
- **Status:** Research scope, cleaning and exploratory analysis documented; group approval, chart corrections and final submission to be confirmed.

## Problem and research question
Employment is an important part of economic well-being, but employed people do not necessarily have the same access to different kinds of occupations. Workers from poorer economic groups may be concentrated in elementary or agricultural work, while richer groups may have greater representation in professional and technical occupations. Gender and place of residence may also be linked to these differences. This project uses PBS data to examine these patterns rather than assuming that everyone has the same employment opportunities.

> **How do occupation types and gender differ across economic quintiles in Pakistan, and what does this reveal about employment inequality in 2024–25?**

Supporting questions:
1. Which occupations are most common among employed people in the poorest and richest quintiles?
2. How does the occupational distribution of employed men compare with that of employed women across the five quintiles?
3. How do these patterns differ between provinces and between rural and urban areas?

## Objectives
1. Load, inspect and validate the supplied dataset using Python and pandas.
2. Prepare a tidy dataset with consistent occupation, province, area, sex and quintile labels; document all cleaning decisions.
3. Use descriptive analytics to identify the most common occupations and compare the shares of high-, medium- and low-skill occupations across Q1–Q5.
4. Use diagnostic analytics to compare male and female occupational profiles and regional differences, calculating percentage-point gaps where appropriate.
5. Examine the relationship between quintile rank and high-skill occupational share using the Analysis Lead’s correlation matrix and exploratory linear regression plots; explain why these are not validated predictions or forecasts.
6. Use prescriptive analytics to suggest evidence-linked actions that could improve access to occupational opportunities and define indicators for monitoring progress.
7. Communicate the main findings through an accessible final report, clearly labeled charts, a poster and a short group presentation.

## Scope
**Included:** PBS employment distribution for 2024–25; Pakistan and the four provinces (Punjab, Sindh, Khyber Pakhtunkhwa and Balochistan); Total, Rural and Urban areas; Male, Female and Both sex groups; five economic quintiles (Q1 poorest to Q5 richest); ten major occupations and four project-defined occupational categories. The cleaned CSV contains 2,250 aggregate rows and nine columns.

**Excluded:** Individual-level analysis, unemployment or labour-force participation rates, salary and wage comparisons, causal inference, and forecasts of future employment. The dataset does not contain person-level records, raw employment counts, wage information or multiple years. The exact economic measure underlying the quintiles was not stated in the cleaned file; project will refer to economic quintiles rather than assume wage quintiles.

**Analysis approach:** Use `Pct_within_group` for comparisons of occupation composition within a specific province, area, sex and quintile. Use `Pct_of_all_employed` to calculate shares of all employed persons within the selected geographic area; the denominator is separately normalized for each geography/area. For subgroup correlation, use only the four provinces, Rural/Urban and Male/Female rows (800 occupation cells), and sum high-skill shares into 80 subgroup observations. Avoid combining overlapping national, provincial, rural/urban and Both/Male/Female totals.

## Deliverables
- Project charter, weekly progress log and final report in Markdown.
- Original PBS spreadsheet, cleaning notebook and cleaned CSV.
- Analysis notebook, descriptive pivot tables, grouped bar chart, occupation heatmap, gender and area comparisons, provincial boxplot, correlation matrix and exploratory regression plots. Correct aggregation and misleading chart labels before poster use.
- Reproducible Python analysis and a short list of key findings.
- Final poster and short group presentation
- Source notes, data limitations and a transparent GenAI-use note.

## Team responsibilities
| Role | Responsibility | Owner |
| Group Lead | Organize tasks and meetings, track the three-week schedule, coordinate final review and submission. | Ali Farman |
| Data Lead | Inspect the PBS table, clean and reshape it, validate labels and percentage denominators, maintain the cleaned CSV and notebook. | Saad |
| Analysis Lead | Produce descriptive pivot tables, gender and regional comparisons, charts, subgroup correlation and exploratory regression; verify denominators and model limitations. | Azriel |
| Story Lead | Maintain project documentation; turn checked findings into a clear narrative; explain charts, write recommendations and limitations, prepare the poster story and coordinate presentation wording. | Story Lead (Taha Ahmed Vahidy) |

All members review the evidence, understand the findings and contribute to the final talk.

## Milestones
| Week | Milestone | Completion evidence / expected output |
| 1 — Know your data | Confirm research question and scope; inspect source data, fields and quality. | Project charter, source notes, initial data inspection; output: data ready. |
| 2 — Find answers | Clean data; calculate national, gender and regional comparisons; check results and assess whether a model is suitable. | Clean CSV, cleaning and analysis notebooks, summary tables, eight chart outputs and correlation result; chart corrections identified; output: results ready for verification. |
| 3 — Tell the story | Select key findings; explain inequality patterns and limits; link recommendations to results; prepare poster and talk. | Final report, weekly log, poster, GenAI note and presentation; output: poster ready after group review. |

## Success criteria
- All reported figures can be reproduced from the supplied cleaned CSV and traced to the PBS table and cleaning workflow.
- Charts have readable titles, labels, percentage units and clear denominators.
- Comparisons answer the research question and distinguish percentage shares from employment rates and percentage-point gaps.
- Interpretations do not treat association as causation or aggregate rows as individual people.
- Recommendations identify the action, responsible stakeholder, target group and indicator of progress.
- The report explains the exploratory regression and its limitations, distinguishes correlation from causation, and does not present an untested model or illustrative target as a forecast. Gender and area high-skill charts must sum the three occupations; provincial shares must not be interpreted as national shares.
- The final poster communicates one coherent data story.

## Sources and GenAI
ChatGPT assisted with checking the cleaned CSV, checking the analysis notebook’s outputs, identifying chart aggregation issues, computing descriptive comparisons, drafting the documentation and suggesting interpretation and recommendations.Used for Poster

## Analysis-to-story plan
The supplied analysis notebook establishes the national skill-tier distribution and the ten-occupation heatmap, examines gender and geography, and reports a positive subgroup correlation (r = 0.711928). The provincial bar chart is not evidence of each province’s contribution to national employment, and the high-skill line charts require summed category values.