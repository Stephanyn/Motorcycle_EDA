# Description
  HI, this project is a bit of a passion project fueled by my own interests and curiosity. I am a motorcycle lover 
(even though I don't ride myself), and have noticed a seeming increase of motorcycles on the highways over this past year. 
So this brought up the question of:
  - Has there actually been an increase in Motorcycle registrations? If so, do traffic volume and gas prices play a role? And what
  other factors have brought forth this change?

## Guiding Questions
 
1. **Are my assumptions true? Has there actually been an increase in motorcycle registrations?**
2. **If so, do traffic volume (Vehicle Miles Traveled - VMT) and gas prices play a role?**
3. **What other factors have contributed to this change?**
This analysis is split into two parts:
 
1. **[National Trends](#part-1-national-trends)** — the evolution of motorcycle ownership over
   time, and its correlation with traffic volume and gas prices.
2. **[State-Level Snapshot Comparison, 2018 & 2024](#part-2-state-level-snapshot-comparison-2018&2024)**
   — how per-capita ownership compares across all 50 states & DC and how that adds to, or
   complicates, the national picture.
## Table of Contents
 
- [Guiding Questions](#guiding-questions)
- [Data Sources](#data-sources)
- [Methodology & Data Quality](#methodology--data-quality)
- [Part 1: National Trends](#part-1-national-trends)
- [Part 2: State-Level Snapshot Comparison, 2018–2024](#part-2-state-level-snapshot-comparison-2018–2024)
- [Limitations](#limitations)
- [Answering the Guiding Questions](#answering-the-guiding-questions)
## Data Sources
 
| Dataset | Coverage | Source file |
|---|---|---|
| National annual motorcycle registrations | 1994–2023 | `Vehicle_Regis_1900_2023.csv` |
| National annual VMT (vehicle miles traveled) | 1990–2025 | `VMT Traveled-Table 1.csv` |
| National annual gasoline prices | 1994–2023 | EIA retail gasoline price series |
| State-level 2018 vehicle registrations | 2018 | `2018mv.csv` (FHWA Table MV-1) |
| State-level 2024 vehicle registrations | 2024 | `mv1.csv` (FHWA Table MV-1) |
| State-level 2018 VMT | 2018 | `2018vm3.csv` |
| State-level 2024 VMT | 2024 | `2024vm3.csv` |
| State-level 2018 population | 2018 | `2010-2020pop-est.csv` (U.S. Census Bureau) |
| State-level 2024 population | 2024 | `popData.csv` (U.S. Census Bureau) |
 
> **Note on our Datasets:** Part 1 uses a national annual series that runs through from the mid **1990s to 2023**;
> Part 2 uses **2018 and 2024** state-level snapshots from separate FHWA tables that provide state wide VMT estimates .
> The datasets used in part 1 and 2 and are not points on one continuous timeline — treat them
> as complementary, independently sourced observations rather than a single trend line. The
> gasoline price series also doesn't begin until 1994, four years after the registration/VMT
> series (1990). Therefore Part 1 time-series analysis uses the 1994–2023 overlap window.
 
## Methodology & Data Quality
 
Government tabular data (FHWA registration tables, Census population files) uses inconsistent
header/footer layouts year to year, and several parsing issues were caught and corrected during
this analysis:
 
| Issue | Effect | Fix |
|---|---|---|
| Header-row miscount in `2018mv.csv` | Silently dropped West Virginia, Wisconsin, Wyoming | Corrected row-skip count, validated against source |
| Truncated slice in `2010-2020pop-est.csv` parsing | Silently dropped Virginia, Washington, West Virginia, Wisconsin, Wyoming | Corrected slice range (`iloc[8:59]`) |
| Unstripped footnote markers (e.g. `"Ohio (2)"`) | Silently dropped Massachusetts, Ohio, Tennessee on merge | Strip footnote markers before merging |
| Unnormalized column dtypes (strings from CSV text cleanup) | Arithmetic on VMT/population columns risked crashing or silently miscomputing | Explicit `pd.to_numeric(..., errors='coerce')` on all numeric columns before any calculation |
| Erroneous unit conversion on VMT-per-capita, 2024 | Values ~1,000x too large | Removed extra `*1000` scaling factor |
| Missing unit conversion on VMT-per-capita, 2018 | Values ~1,000,000x too small | Added the `*1,000,000` conversion (millions → actual miles) that 2024 already had |
| List/Series index misalignment in a comparison table | Made ownership appear to *decline* when it rose | Derived labels from column names directly |
| Single-state outlier (Montana) in per-capita figures | Inflated national averages/correlations | Reported with **and** without Montana; without-Montana used as primary |
 
All state-level tables are validated to contain exactly **51 rows** (50 states + D.C.) after
every merge, and every correlation in Part 2 was cross-checked with and without Montana to confirm
which patterns are broad-based versus outlier-driven.
 
---
 
## Part 1: National Trends
 
*Evolution of motorcycle ownership over time, and its correlation with economic factors.*
 
Motorcycle registrations grew steadily from **3.76 million in 1994** to a peak in the late 2000s,
broadly tracking the era's economic expansion. Registrations then **plateaued for roughly a
decade** (2011–2019, holding in the 8.4–8.7 million range) even as vehicle miles traveled
continued climbing — evidence that motorcycle ownership decoupled from general driving activity
after the financial crisis. Registrations then **jumped to approximately 9.4 million in 2021** and
remained elevated through 2023.
 
**So: yes — there has been visible increase.** The national spike in motorcycle registration beginning in 2020-2021
is the clearest and most durable evidence, breaking the plateau that had held the
prior decade.
 
**Do traffic volume and gas prices explain this?** Not conclusively. The Five-year rolling
correlations between gas prices, VMT,  and motorcycle registrations, **fluctuate
between strong positive and strong negative** across the time series rather than maintaining
a consistent correlation on either extremes. This instability pushes against the narrative that
gas prices or driving volume have a steady causal relationship to motorcycle purchases. Whatever caused the
2020–2021 jump was an external factor either economic, cultural, etc and not heavily reliant on VMT or gas prices.
 
**Other Notes** Timing may also play a role in this shift, 2020–2021 were the latter years of the
covid19 pandemic. Although I can speculate on the economic and cultural changes that occurred, due to the pandemic,
and its potential relationship, it wouldn't be more that speculative conjecture that the data at hand could not support.
However, it is a great avenue of thought that could be investigated further.
 
---
 
## Part 2: State-Level Snapshot Comparison, 2018 & 2024
 
This part asks a narrower version of the same question: **did the national-level increase show up
broadly across all states, and does it confirm our findings in part 1?**
The answer leans towards a yes, however it still carries some nuance.
 
Across all 51 states/D.C., average motorcycle registrations per capita rose from **36.66 to 39.47
per 1,000 residents (+7.66%)** — but this figure simply confirms the increase in registrations,
which is **not representative of a broad-based trend** across all states.
 
**Montana**, for example, is an outlier, showing an increase from 275 to 394 registrations 
per 1,000 residents. Implying that nearly 40% of the state's population holds a registered 
motorcycle, an implausible figure for genuine resident ownership. Montana alone accounts 
for **82.8% of the total national swing** in this metric, very likely explained Montana's lack of 
state sales tax and permissive LLC-registration rules making it a popular jurisdiction for out-of-state 
residents to register vehicles — including motorcycles, RVs, and high-value cars — to avoid sales tax at home.
 
**Excluding Montana**, the more representative figures are:
 
| Metric | 2018 | 2024 | Change |
|---|---|---|---|
| Motorcycle registrations per 1,000 residents | 31.89 | 32.38 | **+1.55%** |
| Total vehicle registrations per 1,000 residents | 900.45 | 912.23 | **+1.31%** |
 
With Montana excluded, motorcycle ownership grew only marginally faster (1.18x) than overall
vehicle ownership. The **median** state's change in motorcycle registrations per capita was
**negative** (−1.18), meaning more than half of all states saw per-capita motorcycle ownership
*decline* when comparing 2018 to 2024, even as the Montana-skewed national average rose.
 
### Correlations (2018 vs. 2024, Montana excluded)
 
| Relationship | 2018 | 2024 | Change |
|---|---|---|---|
| Motorcycle reg. ↔ Total vehicle reg. (per capita) | 0.76 | 0.68 | −0.08 (weakened) |
| Total vehicle reg. ↔ VMT (driving volume, per capita) | 0.53 | 0.49 | −0.04 (weakened) |
| Motorcycle reg. ↔ VMT (driving volume, per capita) | 0.21 | 0.19 | −0.02 (weakened) |
| Population ↔ Motorcycle reg. (per capita) | −0.30 | −0.25 | +0.04 (weakened) |
| Population ↔ VMT (per capita) | −0.23 | −0.22 | +0.01 (~stable) |
| Population ↔ Total vehicle reg. (per capita) | −0.37 | −0.19 | +0.18 (weakened substantially) |
 
The strongest relationship by a wide margin is between motorcycle ownership and **overall vehicle
ownership**, not driving volume — confirming the finding in Part 1: VMT doesn't explain motorcycle
trends well. This relationship also **weakened from 2018 to 2024** (0.76 → 0.68) when looking at the
data without Montana. The inclusion of Montana masks this decline, since its own registration rate grew
so extreme that it artificially increases the correlation (0.80 → 0.81), projecting the opposite
direction of the true trend.
 
**A broader pattern worth flagging:** every one of these six relationships weakened in magnitude
from 2018 to 2024 except Population↔VMT, which stayed essentially flat. State-level per-capita
registration and driving patterns appear to have become somewhat less tightly coupled to each
other across the board over this six-year window.
 
### Open items for this section
 
- [ ] Confirm whether the modest (+1.55%) state-level increase represents a lasting shift or the
      tail end of the 2020–2021 spike identified in Part 1 receding back toward baseline.
- [ ] Investigate whether South Dakota (a smaller, similar outlier to Montana) warrants the same
      exclusion treatment.
- [ ] Identify which specific states are driving the Population↔Total_Reg relationship's sharp
      weakening (−0.37 → −0.19) — is it concentrated or broadly-based?
---
 
## Limitations
 
- **Two data sources, two time windows.** Part 1's national trend data ends in 2023; Part 2 uses
  2024 figures from a different source table. They are not points on one continuous timeline.
- **Non-resident registration effects.** Montana's outlier status is very likely explained by
  non-resident LLC vehicle registration; South Dakota shows a similar, smaller pattern. Per-capita
  figures for these states measure *registration activity*, not necessarily *resident ownership*.
  Therefor not accounting state residents with out of state car ownership.
- **Correlational, not causal.** All relationships reported are cross-sectional or time-series
  correlations. Nothing supports causal claims about what drives motorcycle ownership.
- **Only two state-level snapshot years.** With just 2018 and 2024, Part 2 can't distinguish a
  steady trend from the tail end of a temporary spike. It was made to identify state trends, and quantify
  the increase in registrations between a plateau year (2018) and a year where there was an increase (2024),
  while providing more granular details.
  
## Answering the Guiding Questions
 
1. **Has there actually been an increase in motorcycle registrations?** Yes. Nationally — a there is a clear,
   increase but in 2020–2021 there is a sharp increase that broke a decade-long plateau.
   At the state level, however, the picture is more nuanced: once the outlier state (Montana) is corrected for,
   the 2018–2024 increase is small (+1.55%), and more than half of individual states saw a decline.
3. **Do traffic volume and gas prices play a role?** Not in a definitive way. Rolling
   correlations between both factors and registrations oscillate between a strong positive and
   strong negative throughout the study. However, it is not to say that VMT or gas prices did not influence
   motorcycle registration during any given economical or cultural period they just weren't the main contributors.
   At the state level, motorcycle ownership correlates far more with a state's overall vehicle ownership (r ≈ 0.68–0.76)
   than with its driving volume (r ≈ 0.19–0.21). Once again gas prices and VMT are not the primary contributors.
5. **What other factors have contributed to this change?** The timing of national registration trends line
   up with well-documented economic eras, with motorcycle registrations plateauing during the 2008 recession and
   the recovery period afterwards, as well as a boom in registrations in the post covid era. However this analysis cannot
   directly test that explanation with the data available. What the data does show is that motorcycle ownership
   follows a state's general vehicle culture more than any single economic factor. A relationship that weakened slightly
   between 2018 and 2024.
    
