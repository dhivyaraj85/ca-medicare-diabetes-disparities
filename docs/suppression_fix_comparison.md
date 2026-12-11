# Effect of Treating 0% Rates as Suppressed: Before and After

Supporting reference for the README's "Impact of treating 0% rates as suppressed" section.

**What changed:** 13 of 447 California group rows had a 0% diabetes rate. CMS sets a rate to 0% when only 1–2 people in a group have the condition (MMD Technical Documentation, Section 9), so these are privacy placeholders, not real zeros. In the fix, these rows were labeled "Suppressed (1-2 cases)" in a new `data_status` column and their rate set to missing (NaN) before the merge, so their gap is also missing and they are excluded from averages.

All tables: Medicare FFS beneficiaries under 65, California counties, 2023. `counties` = number of counties with a reported rate for the group; `avg_rate` = average diabetes rate (%) across those counties; `avg_gap` = average of (group rate − county overall rate), in percentage points. Each county is weighted equally.

## 1. Summary before the fix (0% rates included)

| Race/Ethnicity | Sex | counties | avg_rate | avg_gap |
|---|---|---|---|---|
| American Indian/Alaska Native | Female | 34 | 29.735294 | 4.588235 |
| American Indian/Alaska Native | Male | 36 | 26.166667 | 1.750000 |
| Asian/Pacific Islander | Female | 39 | 30.256410 | 5.256410 |
| Asian/Pacific Islander | Male | 38 | 31.894737 | 6.684211 |
| Black | Female | 39 | 30.256410 | 5.051282 |
| Black | Male | 40 | 25.000000 | -0.550000 |
| Hispanic | Female | 54 | 30.722222 | 5.685185 |
| Hispanic | Male | 53 | 31.962264 | 6.849057 |
| White | Female | 57 | 19.736842 | -4.982456 |
| White | Male | 57 | 20.771930 | -3.947368 |
| **Total** | | **447** | | |

## 2. Summary after the fix (0% rates treated as suppressed)

| Race/Ethnicity | Sex | counties | avg_rate | avg_gap |
|---|---|---|---|---|
| American Indian/Alaska Native | Female | 32 | 31.593750 | 6.093750 |
| American Indian/Alaska Native | Male | 31 | 30.387097 | 5.709677 |
| Asian/Pacific Islander | Female | 37 | 31.891892 | 6.567568 |
| Asian/Pacific Islander | Male | 37 | 32.756757 | 7.378378 |
| Black | Female | 39 | 30.256410 | 5.051282 |
| Black | Male | 39 | 25.641026 | -0.153846 |
| Hispanic | Female | 52 | 31.903846 | 6.711538 |
| Hispanic | Male | 53 | 31.962264 | 6.849057 |
| White | Female | 57 | 19.736842 | -4.982456 |
| White | Male | 57 | 20.771930 | -3.947368 |
| **Total** | | **434** | | |

Check: 447 − 434 = 13, matching the 13 rows with a 0% rate.

## 3. Comparison (rounded to 1 decimal)

| Race/Ethnicity | Sex | Suppressed rows | Counties (before → after) | Avg rate (before → after) | Avg gap (before → after) | Gap change |
|---|---|---|---|---|---|---|
| American Indian/Alaska Native | Male | 5 | 36 → 31 | 26.2 → 30.4 | +1.8 → +5.7 | +4.0 |
| American Indian/Alaska Native | Female | 2 | 34 → 32 | 29.7 → 31.6 | +4.6 → +6.1 | +1.5 |
| Asian/Pacific Islander | Female | 2 | 39 → 37 | 30.3 → 31.9 | +5.3 → +6.6 | +1.3 |
| Hispanic | Female | 2 | 54 → 52 | 30.7 → 31.9 | +5.7 → +6.7 | +1.0 |
| Asian/Pacific Islander | Male | 1 | 38 → 37 | 31.9 → 32.8 | +6.7 → +7.4 | +0.7 |
| Black | Male | 1 | 40 → 39 | 25.0 → 25.6 | −0.6 → −0.2 | +0.4 |
| Black | Female | 0 | 39 → 39 | no change | no change | 0 |
| Hispanic | Male | 0 | 53 → 53 | no change | no change | 0 |
| White | Female | 0 | 57 → 57 | no change | no change | 0 |
| White | Male | 0 | 57 → 57 | no change | no change | 0 |
| **Total** | | **13** | **447 → 434** | | | |

## 4. Takeaways

- **Every affected group's average rate and gap went up.** The placeholder zeros were pulling the averages down, as expected, since a 0% rate in a county with a ~25–35% overall rate creates an artificial gap of about −25 to −35 points.
- **American Indian/Alaska Native men were the most affected** (5 of the 13 suppressed rows). Their average rate rose from 26.2% to 30.4%, and their average gap more than tripled (+1.8 → +5.7 points). Before the fix they looked only slightly above their county average; after it, they are in line with the other non-White groups.
- **A finding disappeared.** Before the fix, American Indian/Alaska Native women appeared about 3.5 points higher than men (29.7% vs. 26.2%). After the fix the difference is about 1 point (31.6% vs. 30.4%). The earlier "difference" was mostly an artifact of the zeros.
- **A finding held.** Black women vs. Black men (30.3% vs. 25.6%) is essentially unchanged, so that difference is not driven by suppressed values.
- **Larger groups were unaffected.** White beneficiaries (both sexes), Hispanic men, and Black women had no 0% rates.
- **Why this matters:** a small number of rows (2.9%) changed the conclusions for the smallest groups, which are exactly the groups where disparities analysis is most sensitive. Checking for suppression placeholders is a necessary step before averaging CMS rates.
