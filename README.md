# Diabetes Disparities Among Younger Medicare Beneficiaries in California

## Overview

This project analyzes diabetes prevalence among Medicare beneficiaries **under age 65** in California counties, broken down by sex and race/ethnicity. It compares each group's diabetes rate with its county's overall rate to find where gaps exist, and presents the results as Python charts and an interactive Tableau dashboard.

**Tools:** Python (pandas, matplotlib), Jupyter, Tableau Public.

*Developed with AI assistance (Claude) for coding and documentation; all analysis decisions and figures were reviewed and verified by me.*

**[Interactive Tableau dashboard](https://public.tableau.com/app/profile/dhivya.rajagopal/viz/CaliforniaMedicareDiabetesPrevalenceUnder65/Dashboard1)**

### Key findings at a glance

- White beneficiaries under 65 have a diabetes rate of about 20%, compared with 26–33% for every other race and sex group.
- Compared with their own county's overall rate, most non-White groups are 5–7 percentage points higher; Black men are about at their county's rate, while Black women are 5 points above.
- County rates range from 13% to 41% (median 24%), highest in Imperial County (41%).
- Treating CMS's 0% privacy placeholders as blanks rather than real zeros (13 rows) changed the results for the smallest groups: for example, American Indian/Alaska Native men's average gap rose from +1.8 to +5.7 points.

## Data Source

- **Source:** CMS Office of Minority Health, [Mapping Medicare Disparities (MMD) Tool](https://data.cms.gov/tools/mapping-medicare-disparities-by-population), Population View
- **Methodology:** [MMD Tool Technical Documentation (PDF)](https://edit.cms.gov/About-CMS/Agency-Information/OMH/Downloads/Mapping-Technical-Documentation.pdf)
- **Year:** 2023
- **Population:** Medicare Fee-for-Service (traditional Medicare) beneficiaries
- **Measure:** Prevalence rate
- **Condition:** Diabetes
- **Geography:** County level (downloaded nationally, then filtered to California)

### Files

| File(s) | Contents |
|---|---|
| `data/mmd/All_All_under65.csv` | Overall diabetes prevalence for all beneficiaries under 65, by county (benchmark) |
| `data/mmd/` (10 other files) | Diabetes prevalence under 65, for each combination of sex (Female, Male) and race/ethnicity (American Indian/Alaska Native, Asian/Pacific Islander, Black, Hispanic, White) |
| `data/output/ca_diabetes_groups.csv` | Cleaned California group data with county rate, gap, and data status (used in Tableau) |
| `data/output/ca_diabetes_overall.csv` | Cleaned California overall rates by county (used in Tableau) |
| `01_ca_medicare_diabetes_analysis.ipynb` | Analysis notebook: loading, cleaning, merging, summary, charts |
| `Tableau/` | Tableau workbook (built with Tableau Desktop Public Edition) |
| `docs/` | Supporting notes, e.g. before/after comparison for the suppression fix |
| `images/` | Chart images used in this README |
| `requirements.txt` | Python libraries used, for recreating the environment |

Raw CMS downloads (`data/mmd/`) are kept separate from files the notebook creates (`data/output/`), so outputs are never read back in as inputs. (An earlier version loaded every CSV in the project folder, which caused the notebook's own exports to be re-read as input files and broke the merge; separating the folders fixed this.)

### How to run

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook 01_ca_medicare_diabetes_analysis.ipynb
```

Run all cells from the top. The notebook reads the raw CMS files in `data/mmd/` and writes the cleaned files to `data/output/`.

## Who Is in This Data

People under 65 qualify for Medicare because of a **long-term disability** or **end-stage renal disease (ESRD)**. This is a different population from typical Medicare beneficiaries (65+), and many are also eligible for Medicaid.

## Key Definitions

- **Prevalence rate (`analysis_value`):** the percentage of beneficiaries in a group who have a diabetes diagnosis on their Medicare claims during the reference period. For example, 35 means 35% of beneficiaries in that group were diagnosed with diabetes. Values are reported as whole numbers.
- **County rate (`county_rate`):** the prevalence rate for all beneficiaries under 65 in the county (all races and sexes combined).
- **Gap (`gap`):** group rate minus county rate, in **percentage points**. A positive gap means the group's rate is above its county's overall rate; a negative gap means below.
- **`primary_denominator`:** the size of the group, reported only as a range (11–499; 500–999; 1,000–4,999; 5,000–9,999; 10,000+) to protect privacy. Exact counts are not available, so totals cannot be calculated.
- **`fips`:** the standard 5-digit county code (2-digit state + 3-digit county; California = 06). Used to join county data across sources.
- **`data_status`:** "Reported" for normal rows; "Suppressed (1-2 cases)" for rows where CMS hid the rate (see Data Quality Notes).

## Method

1. **Load** the 10 group files and stack them into one table; load the overall ("All") file separately.
2. **Filter** both tables to California and store FIPS codes as 5-digit text.
3. **Flag suppressed values:** rows with a 0% rate are labeled "Suppressed (1-2 cases)" in a new `data_status` column, and their rate is set to blank (NaN). The rows stay in the data (see Data Quality Notes).
4. **Merge** the group data with each county's overall rate on `fips` (left join), and calculate the **gap** = group rate − county rate.
5. **Summarize** by race and sex: number of counties with data, average rate, and average gap across counties.

**Why compare each group to its own county?** Comparing within the same county controls for where people live, so the gap shows how a group differs from its neighbors rather than reflecting regional differences.

**Why keep the overall file separate?** It is the benchmark (a total), not another group. Stacking it with the group rows would double-count people.

**Caveat:** averages across counties treat every county equally (a small county counts as much as Los Angeles). Population weighting is not possible because CMS reports group sizes only as ranges.

## Findings

*Each finding is tagged (F1, F2, …) and reproduced in the "README checks" section at the end of the notebook.*

### Diabetes rate by race and sex

![Diabetes prevalence by race and sex](images/diabetes_by_race_sex_2023.png)

- **White beneficiaries have much lower rates** (about 20–21%) than every other group (about 26–33%). **(F1)**
- **Asian/Pacific Islander men (32.8%), Hispanic men (32.0%), and Hispanic and Asian/Pacific Islander women (31.9%)** have the highest average rates. **(F2)**
- **Black women (30.3%) have a notably higher rate than Black men (25.6%).** For other groups, differences between women and men are about 1 point or less. **(F3)**

### Gap from county average

![Gap from county average by race and sex](images/diabetes_avg_gap_by_race_sex_2023.png)

- **All non-White groups except Black men are on average 5–7 percentage points above their county's overall rate**, led by Asian/Pacific Islander men (+7.4), Hispanic men (+6.8), and Hispanic women (+6.7). **(F4)**
- **White beneficiaries are 4–5 points below** their county's overall rate **(F5)**. Because White beneficiaries are present in every county and are often the largest group, they pull the county average toward their own rate, which is part of why other groups appear above average.
- **Black men are about at their county's average** (−0.2), while Black women are 5.1 points above. **(F6)**

### By county (overall rate)

- Among Medicare beneficiaries under 65, diabetes prevalence ranges from **13% to 41%** across California's 57 reported counties, with a **median of 24%** (middle half of counties: 20%–28%). **(F7)**
- **Highest:** Imperial County (41%), followed by Colusa, Kings, Fresno, and Glenn counties (35%). **(F8)**
- **Lowest:** Mono County (13%), El Dorado County (16%), and Plumas, Nevada, and Marin counties (17%). **(F9)**

These are differences between groups and areas, not causes.

**Data coverage:** White beneficiaries have data in all 57 counties and Hispanic beneficiaries in 52–53; other groups have data in only 31–39 counties, so their averages reflect fewer counties. **(F10)**

## Tableau Dashboard

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/dhivya.rajagopal/viz/CaliforniaMedicareDiabetesPrevalenceUnder65/Dashboard1)**

![Tableau dashboard: diabetes prevalence and group gaps by California county](images/dashboard.png)

- **Overall rate map:** diabetes prevalence by county (purple scale, 13%–41%)
- **Group gap map:** for a selected race and sex group, each county's gap between the group's rate and the county's overall rate (orange = above, blue = below, fixed scale ±20 points), with tooltips showing the group rate, county rate, and gap
- **County profile:** gaps for every race and sex group in one county, shown as vertical bars
- **Interaction:** clicking a county on either map filters the county profile to that county (dashboard filter actions matched on FIPS code across the two data sources); the county profile's title updates with the county name

## Data Limitations

1. **Diagnosed diabetes only.** Rates come from claims, so people with undiagnosed diabetes, or who did not see a provider, are not counted. Rates may partly reflect access to care.
2. **Traditional Medicare only.** Medicare Advantage enrollees are excluded because their claims are not in this data. In California, a large share of beneficiaries are in Medicare Advantage.
3. **Privacy rules (two kinds of missing data).**
   - **Not reported:** groups with fewer than 11 beneficiaries are left out entirely (the row is missing, not blank).
   - **Suppressed:** if only 1 or 2 people in a group have the condition, the row is kept but the rate is set to 0. These rates are set to blank (NaN) in this analysis, so they are excluded from averages (see Data Quality Notes).
4. **Small groups are less stable.** For small groups (as few as 11 people), a handful of people can move the rate a lot, producing large gaps in some counties.
5. **Single-year snapshot.** The current analysis uses 2023 only; trends are not yet included.

## Data Quality Notes

- **Downloads are national.** The state selection in the tool does not filter the download; all US counties are included. Data was filtered to California in Python (`state == "CALIFORNIA"`).
- **Alpine County is excluded.** It has too few beneficiaries under 65 to report, so the analysis covers **57 of California's 58 counties**. **(F11)**
- **Missing group-county combinations.** The 10 group files contain 447 California rows instead of a possible 570 (57 counties × 10 groups). The missing 123 combinations were not reported by CMS because the group had fewer than 11 beneficiaries in that county, so they have no row in the data. (These are different from the 13 "Suppressed (1-2 cases)" rows below, which are in the data but have their rate hidden.) **(F12)**
- **File encoding.** Some CMS files are not UTF-8 and require `encoding="latin-1"` when loading with pandas.
- **0% rates are suppression placeholders, not real zeros.** CMS sets a rate to 0% when only 1–2 people in a group have the condition (Technical Documentation, Section 9). 13 of 447 group rows had a 0% rate **(F13)**. These were flagged in a new `data_status` column ("Suppressed (1-2 cases)") and their rates set to blank (NaN), so they are excluded from averages and gap calculations but not removed from the data. I noticed the issue while building the Tableau map, where some groups showed a 0% rate, which is not realistic.

### Impact of treating 0% rates as suppressed

Treating these values as suppressed rather than real zeros changed the results for smaller groups **(F14)**:

| Group | Counties (before → after) | Avg gap vs. county (before → after) |
|---|---|---|
| American Indian/Alaska Native, Male | 36 → 31 | +1.8 → +5.7 |
| American Indian/Alaska Native, Female | 34 → 32 | +4.6 → +6.1 |
| Asian/Pacific Islander, Female | 39 → 37 | +5.3 → +6.6 |
| Hispanic, Female | 54 → 52 | +5.7 → +6.7 |
| Asian/Pacific Islander, Male | 38 → 37 | +6.7 → +7.4 |
| Black, Male | 40 → 39 | −0.6 → −0.2 |

Black women, Hispanic men, and White beneficiaries had no suppressed values and did not change.

- American Indian/Alaska Native men were the most affected: their average gap more than tripled.
- An apparent difference between American Indian/Alaska Native women and men (29.7% vs. 26.2%) largely disappeared after the fix (31.6% vs. 30.4%), showing it was mostly caused by the placeholder zeros.
- The difference between Black women and men (30.3% vs. 25.6%) holds after the fix.

The full before and after summary tables are in [docs/suppression_fix_comparison.md](docs/suppression_fix_comparison.md).

### Tableau-specific notes

- **FIPS leading zeros were dropped on import.** CSV files don't store data types, so Tableau guessed FIPS was a number and turned `06019` into `6019`. Changing the type to string afterward couldn't recover the zero, since it was lost on import. Fixed with a calculated field, `RIGHT("0" + STR([Fips]), 5)`, assigned the County geographic role. (Pandas does the same when reading CSVs; in the notebook, FIPS is converted back to 5-digit text with `.astype(str).str.zfill(5)`.)
- **County names aren't unique across states** (e.g., Orange County exists in several states), so mapping by name alone placed points outside California. Mapping by FIPS code avoids this.
- **AVG instead of SUM for rates.** Tableau defaults to SUM for measures, but adding rates is meaningless. With one row per county the result is the same, but AVG is the safe choice for rates.
- **% added as text, not with Tableau's Percentage format.** Tableau's Percentage format assumes fractions (0.30) and multiplies by 100, but CMS stores rates as whole numbers (30), which would display as 3000%. Rates are formatted as whole numbers with "%" typed in the tooltip.
- **Fixed gap color scale (±20 points).** The diverging color scale on the Group Gap Map and County Profile is fixed at −20 to +20, centered at 0, so colors mean the same thing across views and counties. Larger gaps show in the darkest color.
- **Two kinds of missing counties on the Group Gap Map.** A county with a suppressed rate (1–2 cases) still has a row, so it is drawn in **gray**, and its tooltip shows the county rate and "Data status: Suppressed (1-2 cases)". A county where the group has fewer than 11 beneficiaries has no row at all, so it is not drawn and shows no tooltip. Tooltip lines for the group rate and gap are calculated fields that appear only for reported rows, so suppressed counties don't show empty values.
- **"All" removed from the race/sex filters.** With "All" selected, Tableau would average the gaps of every group in a county, which is not a meaningful number. Filters are single-select.
