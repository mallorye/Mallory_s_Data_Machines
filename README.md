
## COMP 4433 Final Project
### **AI & the Labor Market: An Interactive Occupation Exposure Dashboard**
#### Mallory Berg



This dashboard aims to allow users to explore how AI is currently impacting occupations across the U.S. economy.
It combines real-world AI usage data from the [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex) 
with occupational task definitions from O\*NET and industry employment data from the 
[BLS Occupational Employment and Wage Statistics (OES)](https://www.bls.gov/oes/).

It was inspired by the data exploration in a recent article from Anthropic
["Labor market impacts of AI: A new measure and early evidence"](https://www.anthropic.com/research/labor-market-impacts).
However I depart from their approach because I am curious to see how this is currently manifesting 
not only within a job role but also potentially across different industries. I want to create a tool that will allow the user to ask questions and self-service answers specific to their roles, job title and industry. (unfortunately industry information didn't pan out the way I wanted - but does provide context)

---
### Data Preparation

The cells in the Appendix load seven source files, join them, and produce two analytical CSVs:
- **`occupation_table.csv`** — One row per occupation (756 rows). Contains exposure scores, wages, job forecasts, theoretical automation probability, and occupational group.
- **`task_table.csv`** — One row per task × occupation (19,537 rows). Contains task descriptions, AI penetration, speedup metrics, autonomy scores, and the parent occupation's exposure score.

These CSVs are included with this submission and are sufficient to run the script for the dashboard. To run from the original data, run the code in the Appendix which draws from the folders economic_index and oesm24in4

#### Data Sources

**From the Anthropic Economic Index** ([Hugging Face repo](https://huggingface.co/datasets/Anthropic/EconomicIndex), CC-BY license):

1. **AEI Claude.ai Usage Data** (Jan 2026 release) — ~459K rows in long format covering 3,170 tasks with 
   metrics for AI autonomy, time savings, collaboration patterns (automated vs. augmented), and education level.
2. **Job Exposure** (labor market impacts release) — Observed AI exposure score for 756 occupations, 
   the headline metric from the Anthropic labor market paper.
3. **Task Penetration** (labor market impacts release) — Per-task AI penetration for ~18K O\*NET tasks.
4. **O\*NET Task Statements** (Feb 2025 release) — Maps 19,530 task descriptions to 974 occupations via SOC codes.
5. **SOC Structure** (Feb 2025 release) — Standard Occupational Classification hierarchy.
6. **Wage Data** (Feb 2025 release) — Salary, job forecast, and theoretical automation probability per occupation.

**From the Bureau of Labor Statistics:**

7. **OES National by Sector** (May 2024) — Employment counts and wages crossing occupations with NAICS industry sectors.


Just a note: my zip was too big to upload so I just uploaded this file individually - you can remove the file name before it.
oes = pd.read_excel("oesm24in4/natsector_M2024_dl.xlsx")



### Data Dictionary

#### `occupation_table` — 756 rows, one per occupation

| Column | Type | Description |
|--------|------|-------------|
| `occ_code` | string | 6-digit SOC occupation code (e.g., `13-2051`). Primary key. |
| `title` | string | Occupation title (e.g., "Financial Analysts"). |
| `observed_exposure` | float | Share of this occupation's tasks where AI usage has been observed (0–1 scale). The headline metric from Anthropic's labor market impacts paper. Higher = more of the job is already being done by AI. |
| `JobFamily` | string | SOC major group name from O\*NET (e.g., "Business and Financial Operations"). Similar to `major_group_title` but sourced from wage data. |
| `MedianSalary` | float | Median annual salary in USD. Values under ~100 indicate hourly rate. Null for unmatched occupations. |
| `JobForecast` | float | BLS projected total employment for this occupation. |
| `ChanceAuto` | float | Frey & Osborne (2013) theoretical probability of automation (0–100 scale). -1 indicates no data available. |
| `JobZone` | int | O\*NET job complexity zone (1–5). 1 = little or no preparation needed, 5 = extensive preparation needed. -1 indicates no data. |
| `isBright` | bool | BLS "Bright Outlook" flag — occupation is projected to grow rapidly, have large numbers of openings, or is new and emerging. |
| `major_group_title` | string | SOC major group name derived from the SOC Structure hierarchy (e.g., "Management Occupations"). Null for ~86 occupations whose SOC codes don't map to the O\*NET statements file. |

---

#### `task_table` — 19,537 rows, one per task × occupation combination

| Column | Type | Description |
|--------|------|-------------|
| `soc_6` | string | 6-digit SOC occupation code. Join key to `occupation_table.occ_code` and `oes.OCC_CODE`. |
| `Title` | string | Occupation title this task belongs to. |
| `Task` | string | Full O\*NET task description (original case). |
| `task_lower` | string | Lowercase version of Task, used for joins across datasets. |
| `Task Type` | string | `Core` (primary duties of the occupation) or `Supplemental` (occasional or secondary duties). |
| `major_group` | string | SOC major group code (e.g., `13-0000`). |
| `major_group_title` | string | SOC major group name (e.g., "Business and Financial Operations Occupations"). |
| `penetration` | float | Task-level AI penetration from the labor market impacts paper. 0 = no observed AI usage for this task; positive values indicate the degree to which AI is performing this task. Null if the task was not in the penetration dataset. |
| `observed_exposure` | float | Occupation-level exposure score (same value for all tasks within an occupation). Included here for convenience so task-level views can reference the parent occupation's overall exposure. |
| `ai_autonomy` | float | Mean AI autonomy score (1–5 scale). How independently AI handles this task: 1 = AI provides minimal assistance, 5 = AI operates nearly independently. Null for tasks with no observed Claude usage (~80% of rows). |
| `human_only_time_minutes` | float | Estimated time in minutes for a human to complete this task without AI assistance. Derived from AEI classifier estimates. Null for tasks with no observed Claude usage. |
| `human_with_ai_time_minutes` | float | Estimated time in minutes for a human to complete this task with AI assistance. Derived from AEI classifier estimates. Null for tasks with no observed Claude usage. |
| `speedup` | float | Time multiplier: `human_only_time_minutes / human_with_ai_time_minutes`. A value of 12 means AI makes this task 12x faster. Null for tasks with no observed Claude usage. |

---

#### `oes` (BLS OES) — 16,434 rows, one per occupation × industry sector

Loaded separately because it is at a different grain. Filter to `O_GROUP == 'detailed'` for actual occupations.

| Column | Type | Description |
|--------|------|-------------|
| `OCC_CODE` | string | 6-digit SOC occupation code. Join key to `occupation_table.occ_code`. |
| `OCC_TITLE` | string | Occupation title. |
| `NAICS` | string | 2-digit NAICS industry sector code. |
| `NAICS_TITLE` | string | Industry sector name (e.g., "Finance and Insurance", "Health Care and Social Assistance"). |
| `O_GROUP` | string | Hierarchy level: `total`, `major`, `minor`, `broad`, or `detailed`. Use `detailed` for actual occupations. |
| `TOT_EMP` | string | Total employment count in this sector for this occupation. May contain non-numeric values for suppressed data. |
| `A_MEAN` | string | Mean annual wage. `#` indicates data suppressed for confidentiality. |
| `A_MEDIAN` | string | Median annual wage. `#` indicates data suppressed for confidentiality. |
| `H_MEAN` | string | Mean hourly wage. `#` indicates data suppressed for confidentiality. |
| `H_MEDIAN` | string | Median hourly wage. `#` indicates data suppressed for confidentiality. |
| `PCT_TOTAL` | string | Percent of industry's total employment in this occupation. |
| `LOC_QUOTIENT` | string | Location quotient — how concentrated this occupation is in this sector relative to the national average. Values above 1 mean this sector employs more of this occupation than average. |
