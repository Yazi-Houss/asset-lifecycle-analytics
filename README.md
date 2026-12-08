<h1 align="center">Group Operational Asset Lifecycle Analytics</h1>

<p align="center">
Power BI semantic model and report on the health, replacement priorities and register quality of the energy assets of a multi-OpCo telecom infrastructure group.
</p>

<p align="center">
<img src="https://img.shields.io/badge/Power%20BI-Report-0F766E" alt="Power BI">
<img src="https://img.shields.io/badge/DAX-214%20measures-0F766E" alt="DAX">
<img src="https://img.shields.io/badge/Power%20Query-M-0F766E" alt="Power Query">
<img src="https://img.shields.io/badge/Data-100%25%20synthetic-E8590C" alt="Synthetic data">
</p>

> **All data in this repository is synthetic.** It was generated to look like the real operations of a multi-country operator, with realistic problems built in (untested batteries, missing dates, duplicate serial numbers, undocumented changes). No real company data is used.

**[Watch the 1-minute report demo](video/report_demo.mp4)** (the four pages, with filters and tooltips).

![Overview page](images/page1_overview.png)

---

## Project Background

The Group is a fictional operator of telecom sites in five countries (OpCo A to E), modelled on a sample of 600 sites. Each site is powered by a -48 V DC system: rectifiers, batteries, sometimes a generator or solar, housed in a shelter. Over 2,200 of these assets are in service, and the Group Head of Operations needs to answer three questions:

- Which assets are getting old or weak, and where?
- Which batteries should be replaced first, and what does it cost to wait?
- Can the asset register be trusted to answer the first two?

The project covers the period January 2022 to November 2026, with a snapshot date of 30 November 2026. Report pages show the **last 12 months** against the 12 months before.

Key insights and recommendations focus on the following areas:

- **Asset health:** battery state of health (SoH), failures, assets near the end of their design life, and the battery models that fail most.
- **CAPEX prioritisation:** a transparent condition score that ranks batteries, an action that combines it with site criticality, the budget it needs, and the cost of waiting for a failure.
- **Governance:** asset changes without an approval record, approval delays, register completeness and duplicate serial numbers.
- **Failure analysis:** the cause of each failure, the share that planned work could prevent, and the real cost of failures (SLA penalties, emergency call-outs and repairs) by cause, equipment type and OpCo.

---

## Executive Summary

| | |
|---|---|
| **Scope** | 5 OpCos, 600 sites, 2,895 assets (2,276 in service) |
| **Batteries tested in the last 12 months** | 335 of 778 in service (43%). 443 have no recent test: 249 were tested more than a year ago and 194 have never been tested |
| **Batteries below 80% SoH** | 87 (26% of those tested), down from 94 last year |
| **Priority batteries (condition score 65 or more)** | 45, about **$145k** to replace, 22% of the 2026 CAPEX budget. 8 are at critical (class A) sites |
| **Cost of waiting** | $7,206 per reactive replacement against $4,154 planned, **+73%** |
| **Undocumented asset changes** | 25 of 168 in the last 12 months (15%) |
| **Real cost of failures** | $737k for 164 failures. 57% have a preventable cause. A preventable failure costs $5,800 on average, against $2,736 for the others |

**Four findings stand out.**

1. **The risk is not spread evenly.** In OpCo D, 43% of the tested batteries are weak, against 20% in OpCo A. Battery model VC-48-200 fails far more than the others (39 failures per 100 installed).
2. **Waiting costs more than replacing.** Replacing the 45 priority batteries on plan costs about $145k. If they all failed first, it would cost about $251k, because a replacement after a failure costs 73% more (an illustrative estimate: the 73% is applied to the $145k, it is not a sum of unit costs). The $145k is calculated from battery size, while $4.2k and $7.2k are group averages for all equipment, so they are compared as a percentage and not multiplied.
3. **More than half of the failure cost can be prevented.** 57% of the 164 failures last year came from causes that planned work can avoid, such as old batteries, clogged filters or worn parts. They cost $5,800 each, twice as much as the other failures.
4. **The asset register has gaps.** 57% of batteries have no test in the last 12 months (194 have never been tested at all), 306 assets have no start date, and 41 serial numbers are shared by 82 assets. Any plan built on this register is partly blind.

**In plain words**

| Term | Meaning |
|---|---|
| OpCo | One country company of the Group (A to E) |
| Site, asset | A telecom tower site, and the equipment on it (battery, rectifier, generator, solar, shelter) |
| Battery health (SoH) | How much of its original capacity a battery still holds. Below 80% it is considered weak |
| Condition score | A mark from 0 to 100 for a battery. The higher, the worse. 65 or more means replace soon |
| Site class A, B, C | How important a site is. A is the most important |
| CAPEX | The yearly budget for buying equipment |
| Planned or reactive | A replacement done on purpose, or after the equipment failed |
| SLA penalty | Money paid to the tenants when a site is down for too long |
| Real cost of a failure | Penalty + emergency visit + repair or replacement |
| Preventable failure | A failure that planned maintenance or replacement could have avoided |

![CAPEX page](images/page2_capex.png)

![Governance page](images/page3_governance.png)

![Failure analysis page](images/page4_failures.png)

---

## Dataset Structure and ERD

The database consists of nine source tables, with a total of about 11,000 records, plus a calendar table and a derived risk table built in Power Query.

| Table | Rows | Content |
|---|---:|---|
| `opco` | 5 | Operating companies |
| `sites` | 600 | Region, site type, criticality (A, B, C), load in kW, grid quality |
| `assets` | 2,895 | Every asset with model, serial, commissioning date, design life, status |
| `battery_tests` | 2,324 | Capacity tests: measured capacity, SoH, backup time |
| `failures` | 744 | Failures with duration, downtime, cause, SLA penalty, emergency cost |
| `interventions` | 4,461 | Preventive and corrective maintenance with cost |
| `asset_changes` | 694 | Removals, transfers, modifications with approval level, date and delay |
| `capex_budget` | 25 | Yearly budget and spend per OpCo |
| `cost_reference` | 8 | Unit replacement costs and design life per category |

![ERD](images/erd.png)

**Modelling notes**

- **Constellation of star schemas.** Four shared (conformed) dimensions (OpCo, site, asset, date) and seven fact tables. Every fact carries its own keys and relates directly to the dimensions it needs. Dimensions are never related to each other.
- `Fact_Capex` is yearly, so it links to `Dim_OpCo` and carries a `year` column instead of a link to `Dim_Date`. Budget and spend are compared with the CAPEX year of the snapshot date.
- `Fact_AssetRegister` holds one row per asset, so assets can be counted by OpCo, site or category (register completeness, duplicate serial numbers, assets without a start date). Descriptive columns (category, model, in-service status) stay in `Dim_Asset`.
- `Fact_BatteryRisk` is built in Power Query: latest test per battery within 12 months, joined to site criticality, with the condition score, the action and the replacement cost.
- `Fact_Failure` carries the cause of each failure, its three cost components and a `preventable` column derived in Power Query from the cause, which feeds the failure analysis page.
- `Dim_Date` drives the "last 12 months" window and the comparison with the previous year. All time logic is relative to a `SnapshotDate` parameter.
- All 214 measures live in one `Metrics` table, organised in display folders per page. Colour, text and SVG data-bar measures are used so the visuals stay light.
- Raw data is deliberately messy (model names such as `VC48200`, `vc-48-200` and `VC 48 200`). Cleaning is done in Power Query, not in the source files.

---

## From Raw Data to Semantic Model

The model is a **constellation of star schemas** (also called a fact constellation or galaxy schema), as built in a data warehouse. Several fact tables share the same dimensions, and each fact forms a star with the dimensions it uses. Dimensions describe things (OpCos, sites, assets, dates). Facts record events and measurements (tests, failures, interventions, changes, budget, the asset register). Each fact table carries the keys of the dimensions it needs, relationships are one-to-many and filter from dimension to fact in a single direction, and dimensions are never related to each other.

| Table | Role | Grain (one row per...) | Key |
|---|---|---|---|
| `Dim_OpCo` | Dimension | OpCo | `opco_id` |
| `Dim_Site` | Dimension | Site | `site_id` |
| `Dim_Asset` | Dimension | Asset (in service or retired) | `asset_id` |
| `Dim_Date` | Dimension | Day | `Date` |
| `Dim_CostReference` | Reference | Asset category | `category` |
| `Fact_AssetRegister` | Fact | Asset | `asset_id` |
| `Fact_BatteryTest` | Fact | Capacity test | `test_id` |
| `Fact_Failure` | Fact | Failure event | `failure_id` |
| `Fact_Intervention` | Fact | Maintenance or replacement action | `intervention_id` |
| `Fact_AssetChange` | Fact | Change record (removal, transfer, modification) | `change_id` |
| `Fact_Capex` | Fact | OpCo and year | `opco_id` + `year` |
| `Fact_BatteryRisk` | Derived fact | Tested battery (latest test in the last 12 months) | `asset_id` |

**Bus matrix.** Which shared dimensions each fact table uses. The same `Dim_Asset` filters every fact in the same way, so one slicer works across tests, failures, changes and budget:

| Fact | Dim_OpCo | Dim_Site | Dim_Asset | Dim_Date |
|---|:---:|:---:|:---:|:---:|
| `Fact_AssetRegister` | x | x | x | |
| `Fact_BatteryTest` | x | x | x | x |
| `Fact_Failure` | x | x | x | x |
| `Fact_Intervention` | x | x | x | x |
| `Fact_AssetChange` | x | | x | x |
| `Fact_BatteryRisk` | x | x | x | |
| `Fact_Capex` | x | | | |

**How the model was built**

1. **Define the questions first.** Which batteries are weak, which to replace, can the register be trusted. Every table and measure exists to answer one of them.
2. **Generate the raw CSV files.** One file per source table, with realistic problems built in.
3. **Load with parameters.** Power Query reads the files from a `DataFolder` parameter. A `SnapshotDate` parameter fixes the reporting date, so the report never depends on today's date.
4. **Clean in Power Query, not in the files.** Standardise manufacturer and model names, type every column, flag duplicate serial numbers and assets without a commissioning date.
5. **Shape the tables.** Keep facts narrow and dimensions descriptive. Hide technical keys and columns that users should not drag into visuals.
6. **Add what the source lacks.** A `Dim_Date` table for time logic, and `Fact_BatteryRisk`, built in Power Query by joining the latest test of each battery to its site criticality and scoring it.
7. **Create the relationships.** Each fact links directly to the dimensions it needs, through its keys. One-to-many, from dimension to fact, single direction. Dimensions are never related to each other, so there is only one filter path from a dimension to a fact.
8. **Write the measures.** Windows are computed once as variables (last 12 months, same window last year) and reused. Measures are grouped in display folders per page.
9. **Build the report on the measures.** Tiles, narrative sentences, colours and data bars all come from measures, so the report follows the filters.
10. **Test against an independent calculation.** The measures were checked against a separate Python calculation of the same figures.

---

## Calibration and Realism

The data is synthetic, but its orders of magnitude are checked against public figures from a listed tower company.

| Indicator | Public benchmark (Helios Towers, FY2025) | This project |
|---|---|---|
| Network size | 14,746 sites in 9 countries | 600 sites in 5 OpCos (a sample) |
| Tenants per site | 2.17 | 2.2 |
| Power uptime | 99.99% | 99.991% |
| Power downtime per site | about 1 min 10 s per week | 0.9 min per week |

Notes on the comparison:

- **What is calibrated:** the public figures set the level of availability (uptime, downtime, tenants per site). They are not used for prices.
- **Downtime is slightly lower here** because the project counts only downtime caused by equipment failures (batteries, generators, rectifiers, solar, UPS, shelters), while the public figure covers every cause, including grid and fibre outages.
- **Public sources:** Helios Towers [FY2025 results](https://www.heliostowers.com/media/pk3lowr4/ht-fy-25-rns-front-half-vfinal.pdf) and [annual report 2025](https://www.heliostowers.com/media/xsah0cdh/helios-towers-annual-report-2025-interactive.pdf). Helios Towers is used only as a public reference. This project does not use its data.
- **Built-in problems:** the generator adds the issues that real registers show: batteries not tested for a long time or never, inconsistent model names, missing commissioning dates, duplicate serial numbers, changes without approval.

---

## Insights Deep-Dive

### Asset Health

![Overview KPIs](images/charts/p1_kpi_tiles.png)

![Battery testing coverage](images/charts/p1_testing_coverage.png)

- **87 of the 335 tested batteries are weak** (below 80% of their original capacity), and 29 are very weak (below 70%). A year ago it was 94 and 36, so the situation is slowly improving. 14 of the 87 are at the most important sites (class A).
- **There were 164 equipment failures in the last 12 months** (173 the year before), costing $737k. Power stayed on 99.991% of the time, about 1 minute of outage per site per week.

![Equipment failures by month](images/charts/p1_failures_by_month.png)

- **Failures rise in the hot months.** June to September have 17 to 23 failures a month, against 8 in May. Heat is hard on air conditioning, rectifiers and generators.

![OpCo exposure](images/charts/p1_opco_exposure.png)

- **OpCo D is the weakest country company:** 43% of its tested batteries are weak, against 20% in OpCo A. Only 30% of OpCo D's batteries have been tested, so the real picture could be worse.

![Assets near end of life](images/charts/p1_assets_near_end_of_life.png)

- **Many rectifiers are reaching the end of their planned life.** 49 are already past it and 122 more will be within 2 years. For batteries it is 39 past and 57 within 2 years.

![Battery models to watch](images/charts/p1_battery_models_to_watch.png)

- **One battery model fails far more than the others.** VC-48-200 has 39 failures per 100 batteries installed. Next come ES-48-150 (26), UX-48-400 (24) and PM-48-300 (23). The two lithium-ion models almost never fail (2 and 0).

### CAPEX Prioritisation

![CAPEX KPIs](images/charts/p2_kpi_tiles.png)

Each tested battery gets a **condition score from 0 to 100**. The higher the score, the worse the battery. It adds up three things (the weights below add up to 85 and are scaled to 100):

| Component | Weight | Rule |
|---|---:|---|
| Capacity (SoH) | 40 | 0 at 100% SoH, full weight at 60% or below |
| Age against design life | 25 | Age divided by design life, capped at 1 |
| Backup time | 20 | Full weight at 2 h or less, zero at 6 h or more |

The formula is: **score = (SoH points + age points + backup points) / 85 x 100**. Only batteries tested in the last 12 months get a score.

A score of **65 or more** puts a battery on the priority list. The score only describes the battery. The **action** then adds how important the site is, because a failure hurts more at an important site:

| Condition score | Site class | Action |
|---|---|---|
| 65 or more | A | Replace now |
| 65 or more | B or C | Replace at next budget |
| 50 to less than 65 | A | Monitor closely |
| 50 to less than 65 | B or C | Routine |
| Less than 50 | Any | Routine |

Three questions stay separate on purpose: how bad is the battery (condition), how much does a failure hurt (site class), and how much does a replacement cost (budget).

![Batteries to replace first](images/charts/p2_batteries_to_replace_first.png)

- **45 batteries need replacing soon** (13% of those tested). It would cost about $145k, which is 22% of this year's equipment budget ($658k). 8 of them are at the most important sites, so they come first. The other 37 can go in the next budget.
- **The most urgent one is battery B-BAT0250:** it has lost 42% of its capacity, is almost 8 years old, and would last only 2.5 hours in a power cut, at a class A site.

![Battery health bands](images/charts/p2_battery_health_bands.png)

- **Most batteries are healthy, but there is a weak tail:** 10 are below 60% health, 19 between 60 and 70%, 58 between 70 and 80%, 99 between 80 and 90%, and 149 above 90%.

![CAPEX by OpCo](images/charts/p2_capex_by_opco.png)

- **Spending is 9% over budget** ($716k spent against $658k). OpCo A is at 138% and OpCo D at 125%, while OpCo E is under budget (79%).
- **Only 54% of replacements are planned** (77 planned, 65 done after a failure), 12 points better than last year. OpCo A plans 88% of its work, OpCo E only 7%.

![Cost of waiting for a failure](images/charts/p2_cost_of_waiting.png)

- **Waiting for a failure costs 73% more.** A replacement costs $4,154 on average when planned and $7,206 after a failure (averages over the whole history). The extra $3,052 comes from a more expensive emergency purchase ($1,298), penalties paid to the tenants for the outage ($1,219) and an emergency visit to the site ($535). The higher purchase price is an assumption of the synthetic data (express delivery, no negotiated price).

### Governance

![Governance KPIs](images/charts/p3_kpi_tiles.png)

- **The asset register is 86.6% complete on commissioning dates** (about 87%): (2,276 assets in service - 306 without a date) / 2,276. This measures only that date. Serial numbers are tracked separately below. Approvals take 9.2 days on average, and 25 of the 168 changes made in the last 12 months have no approval on record.

![Asset changes by month](images/charts/p3_changes_by_month.png)

- **15% of changes were made without any approval record** (25 of 168), 4 points better than last year.

![Governance by OpCo](images/charts/p3_governance_by_opco.png)

- **OpCo B and OpCo C are the weakest on paperwork,** with 24% of changes undocumented, against 4% in OpCo A.
- **41 serial numbers are used by more than one asset (82 assets), and 34 assets have no serial number at all.** Without a unique serial number, it is hard to track warranties, transfers or theft.

![Register completeness](images/charts/p3_register_completeness.png)

- **306 assets in service have no start date.** Without it we cannot tell how old they are, so they are missing from the end-of-life view. Shelters (82% complete) and UPS units (83%) are the least complete. OpCo D is missing the date for 34% of its assets, OpCo A for 2%.

![Approval delays](images/charts/p3_approval_delays.png)

- **Group-level approvals are the slowest.** Removals approved at Group level take 16 days on average, and 15 of them took more than 14 days. Approvals made inside an OpCo take about 7 days. In total, 24 approvals took more than 14 days.

### Failure Analysis

![Failure analysis KPIs](images/charts/p4_kpi_tiles.png)

The **real cost** of a failure is everything it costs: the penalty paid to the tenants for the outage, the emergency visit to the site, and the repair or replacement. A cause is **preventable** when planned maintenance or a planned replacement could have avoided it (an old battery, worn parts, a clogged fuel filter, a broken fan). Lightning, vandalism and manufacturing defects cannot be prevented.

![Failures by month and cause](images/charts/p4_failures_by_month_and_cause.png)

- **Half of the failures happen in four months.** From June to September there were 81 of the 164 failures. These are the hottest months.
- **More than half of the failures (94 out of 164, 57%) could have been prevented,** and they cost twice as much: $5,800 each against $2,736 for the others.

![Failure causes and real cost](images/charts/p4_failure_causes_real_cost.png)

- **A battery at the end of its life is the costliest cause:** 32 failures costing $248k, a third of the total. Add batteries that age too fast (17 failures, $124k) and these two causes make up half of all failure costs.
- **Fuel and filter problems are the costliest generator cause:** 10 failures, $66k.
- **Frequent does not mean expensive.** Rectifier module failures are more frequent (14) but cost only $2.6k each, so $37k in total.

![Cost by equipment type](images/charts/p4_cost_by_equipment_type.png)

- **Batteries are 60% of the total failure cost** ($440k for 59 failures), and 83% of those could have been prevented. Generators come next ($135k, 79% preventable).
- **Solar equipment has no preventable failures.** Its faults come from software problems, power surges and vandalism, so the answer is protection and remote monitoring, not early replacement.

![Failures by OpCo](images/charts/p4_failures_by_opco.png)

- **OpCo C has the highest failure cost** ($228k for 44 failures) and OpCo A the lowest ($77k for 25). OpCo B has the largest share of preventable failures (65%).

---

## Recommendations

What the Group could do, in plain terms.

### Asset health

- **Test the batteries that have no recent test.** 443 batteries were not tested in the last 12 months, and 194 of them never were. Start with OpCo D (only 30% tested) and with the most important sites.
- **Look closely at battery model VC-48-200.** It fails far more than any other model. Check the batches and the operating conditions before buying more.
- **Spread out the rectifier replacements.** 122 rectifiers reach the end of their planned life within 2 years. Replace them in phases instead of all in one year.

### CAPEX

- **Fund the 45 priority batteries on plan,** about $145k, starting with the 8 at the most important sites.
- **Do more planned work and less emergency work.** Set a target share of planned replacements for each OpCo and review the ones below 50% (C, E and B) every quarter.
- **Check for spare batteries before buying new ones.** Healthy batteries from sites that were closed or downsized could be reused (see Roadmap).

### Failures

- **Replace old batteries before they fail.** Batteries at the end of their life are a third of the failure cost. A planned replacement costs $4,154 on average against $7,206 after a failure, so each early replacement saves about $3,000.
- **Add fuel filter and starter checks to the generator routine.** 10 fuel and filter failures cost $66k in one year.
- **Get ready for the hot season in May.** Service the cooling, fans and air conditioning before June, when failures double.
- **Protect rectifiers and solar controllers against power surges,** and monitor remotely the failures that cannot be prevented.

### Governance

- **Require approval before a change is made,** not after. Focus on OpCo B and OpCo C.
- **Set a 14 day target for Group-level approvals** and report it every month.
- **Clean up the register:** add the missing start dates for 306 assets, fix the 41 duplicate serial numbers, and refuse new assets without a serial number.

---

## Methodology and Assumptions

- **SoH threshold:** a battery is considered at end of life below 80% of rated capacity, in line with IEEE 1188 practice for lead-acid batteries.
- **Autonomy (backup time)** is measured capacity x 48 V x 0.8 (usable share) divided by the site load. Load changes autonomy, not the ageing rate, in this dataset.
- **Replacement cost:** $14 per Ah for VRLA, $32 per Ah for Li-ion (`cost_reference.csv`).
- **Cost assumptions.** All costs are illustrative assumptions, not real market prices. The point of the project is the method, not the dollar amounts. They are stored in the data files (`interventions.csv`, `failures.csv`, `cost_reference.csv`), so an organisation can replace them with its own figures and the indicators are recalculated.

  | Item | Average per replacement |
  |---|---|
  | Planned replacement | $4,154 |
  | Emergency purchase (after a failure) | +$1,298 |
  | Penalties paid to tenants for the outage | +$1,219 |
  | Emergency site visit | +$535 |
  | **Replacement after a failure** | **$7,206 (+73%)** |

- **Sensitivity of the 73%.** The extra cost after a failure comes from the three lines above. If those three extras were half as large, waiting would still cost about 37% more. Without the penalties it would be about 44% more, and with only the emergency visit about 13% more.
- **Windows:** "last 12 months" ends on the snapshot date; the comparison uses the same window one year earlier.
- **Undocumented change:** a change with no approval record. **Duplicate serial:** the same serial number on more than one asset.
- **Preventable cause:** a failure cause that planned maintenance or replacement can avoid (battery end of life, ageing, wear, fuel filters, fans, cooling, starter and battery module faults). **Real cost of a failure:** SLA penalty + emergency call-out + repair or replacement cost.
- **SLA penalty:** charged only when the site downtime exceeds a grace period set by site class (A 0.5 h, B 1 h, C 3 h), at a rate per tenant and per hour of downtime.
- **Only tested batteries are scored,** so untested batteries are excluded from the condition score and from the priority list.

**Limitations**

- Synthetic data: the patterns are realistic but the numbers say nothing about any real operator.
- The condition score weights are a documented judgement, not a fitted model. They are easy to change in `Fact_BatteryRisk` and in the measure definitions.
- The model uses region, not city, so geographic proximity between sites is approximate.
- Battery ageing in the dataset depends on age, site load and grid quality, not on temperature. Real fleets also show a strong heat effect (hotter shelters age batteries faster), so climate is deliberately left out of the analysis.
- Downtime counts equipment failures only, so uptime is slightly better than a real operator's.
- Failure causes, durations and repair costs per equipment type are simulated from plausible rates and seasonal effects (more failures in the hot months), not measured. Emergency call-out cost varies by region (distance) and equipment type.
- The replacement cost premium after a failure is an assumption, not a measured value. It depends on penalties and on how critical the site is: for a non-critical, redundant asset, running to failure can be cheaper than replacing early.

---

## Technical Implementation

| Layer | Tools |
|---|---|
| Data generation | Python (pandas, numpy), with seeded quality issues |
| Data preparation | Power Query (M), parameters `DataFolder` and `SnapshotDate` |
| Semantic model | TMDL, constellation of star schemas (4 shared dimensions, 7 fact tables), 214 DAX measures in display folders |
| Report | PBIR, four pages, custom theme, SVG data bars in tables |
| Delivery | Screenshots and a one-minute demo video; the synthetic CSV files are in the `data` folder |

---

## How to Explore

1. **Watch the report:** the [1-minute demo](video/report_demo.mp4) walks through the four pages, the filters and the tooltips. The page screenshots are in the Insights section above.
2. **Use the data:** the nine synthetic CSV files are in the [`data`](data) folder, with a description of every table and column in [`data/README.md`](data/README.md). They can be loaded in Power BI, Excel or Python.
3. **Read the method:** the data model, the condition score and the assumptions are explained above, so the numbers can be checked against the CSV files.
4. **Apply it to your own data:** the data structure is documented, so the same approach can be applied to your own asset data.
5. **Method guide (PDF):** a 4-page guide with the data model, indicator definitions, step-by-step build and common mistakes is available on request. Message me on LinkedIn.
6. **The Power BI file** is available on request.

---

## Repository Structure

```
.
├── README.md
├── images/                  Screenshots, charts and ERD
├── video/                   One-minute demo of the report
└── data/                    Nine synthetic CSV files and their description
```

---

## Roadmap

- **Transfer candidates:** suggest battery swaps between sites of the same region, matching technology and -48 V system, with a donor battery above 80% SoH and the autonomy gain.
- Clickable navigation between pages.

---

## About

Built by **Yazi**, energy engineer with 10+ years of experience across critical energy and telecom infrastructure (150+ sites), working on data analysis and decision support for maintenance and replacement planning.

[LinkedIn](https://www.linkedin.com/in/yazi-houss-56a3bb429/) · Questions and feedback are welcome through issues.
