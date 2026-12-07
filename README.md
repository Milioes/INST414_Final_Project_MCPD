# INST 414 Final Project — Crime Networks to Possible Patterns

**Examining Crime-Category Variety in Montgomery County**

Emilio Sanchez San Martin

This repository extends my Module 1 network analysis, [*Mapping Montgomery County Communities to Reported Crime Categories Using Network Analysis*](https://medium.com/inst414-data-science-tech/inst414fa26m01-mapping-montgomery-county-communities-to-reported-crime-categories-using-network-f6e8454549f8) ([original code](https://github.com/Milioes/INST414-Module1_Milioes)), from a three-week snapshot to eleven complete months of 2026 reporting, and adds a supervised regression component.

---

## Research question

1. How did reported crime-category variety differ across Montgomery County communities throughout 2026?
2. Can patterns from previous months help predict the number of distinct crime categories reported in a community the following month?

**Stakeholders:** Montgomery County Police Department (MCPD) crime analysts and public-safety planning staff. The decision supported is narrow: which community-level changes are worth a closer look during a monthly review.

**What this does not do:** it does not predict individual crimes, explain why crimes occur, or rank communities by danger. Every figure describes *reported records* in a public dataset, which reflects reporting behavior as much as underlying crime.

---

## Data

| | |
|---|---|
| Source | [Montgomery County Open Data — Crime](https://data.montgomerycountymd.gov/Public-Safety/Crime/icn6-v9z3/about_data) |
| Snapshot file | `Crime_2026_Jan_Dec.csv` (41,828 rows × 30 columns) |
| File coverage | 2026-01-01 through 2026-12-01 |
| Study period used | **2026-01-01 through 2026-11-30** (11 complete months) |
| Agency retained | MCPD (34,570 of 41,828 rows) |
| Category excluded | `All Other Offenses` (9,438 MCPD rows) |
| Qualifying offense records | **25,082** |
| Unique reports (`CR Number`) | 23,537 |
| Network | 42 communities, 47 crime categories, 89 nodes, 682 edges |
| Monthly panel | 18 communities × 11 months |
| Modeling rows | 162 (18 communities × 9 target months, Mar–Nov) |

This dataset can be revised after investigations. **The CSV snapshot is preserved in this repository** so the results are reproducible; a fresh download will not match exactly.

### Worth flagging/mentioning

**Repeated `CR Number` values are separate offenses, not duplicates.** 1,367 reports in the study period span multiple rows, each with a different `Offence Code` and `Crime Name3`. There are zero fully identical rows, and `CR Number` and `Incident ID` map one-to-one. Dropping repeated report numbers would have deleted real offenses and understated variety for exactly the multi-offense incidents. The notebook keeps all three counts distinct: offense records (25,082), unique reports (23,537), and distinct categories (47).

---

### Method 1 — Network science

A **bipartite, undirected, weighted** graph. Community nodes are standardized `City` values; crime-category nodes are `Crime Name2` values. An edge exists where that category was reported in that community; the weight is the number of qualifying offense records.

- **Degree** = distinct crime categories connected to a community (variety)
- **Weighted degree** = qualifying offense records on those connections (volume)
- **Unique incidents** = distinct `CR Number` values (reports)

Graph measures are verified against independent `groupby` aggregations.

### Method 2 — Supervised learning, regression

**Target (Y):** the number of distinct `Crime Name2` categories in a community during the target month. A count, so this is regression.

**Features (X):** 18 features, all from months strictly before the target month — lag-1 and lag-2 degree, offense records and unique incidents; 2- and 3-month rolling means of each; prior-month shares of the four broad `Crime Name1` groups; target-month calendar number; and one-hot encoded community.

**Community selection rule (fixed before any test month is touched):** a community enters the monthly panel if it has ≥1 qualifying record in **every month from January through August 2026** — exactly the window the training targets come from. This yields 18 communities covering 99.3% of study-period records. The rule never inspects September–November.

**Split:** chronological, never random. Training targets are March–August 2026 (108 rows); test targets are September–November 2026 (54 rows).

**Tuning:** expanding-window validation inside the training months only (train Mar–Apr → validate May; train Mar–May → validate Jun; and so on). No calendar target month appears on both sides of a fold.

**Models:** persistence baseline (predict last month's count), `DecisionTreeRegressor`, and `Ridge` for comparison.

**Metrics:** MAE, RMSE, R². MAE is measured in **number of distinct crime categories**, not percentages and not crime counts.

---

## Results

### Network (Jan–Nov 2026)

| Community | Degree | Weighted degree | Unique reports |
|---|---|---|---|
| Silver Spring | 43 | 10,394 | 9,723 |
| Gaithersburg | 43 | 2,055 | 1,903 |
| Germantown | 41 | 2,722 | 2,582 |
| Rockville | 41 | 2,643 | 2,454 |
| Bethesda | 41 | 2,175 | 2,041 |

Over eleven months, degree saturates: five communities sit within two categories of each other while their offense volumes differ by roughly fivefold. Gaithersburg matches Silver Spring on variety with about a fifth of the records. Variety and volume are genuinely different rankings.

### Model comparison (test = September–November 2026)

| Model | Split | MAE | RMSE | R² |
|---|---|---|---|---|
| Persistence baseline | Train (Mar–Aug) | 2.769 | 3.505 | 0.864 |
| Persistence baseline | **Test (Sep–Nov)** | **2.963** | 3.672 | 0.855 |
| Decision tree (depth=3, leaf=2) | Train (Mar–Aug) | 1.816 | 2.418 | 0.935 |
| Decision tree (depth=3, leaf=2) | **Test (Sep–Nov)** | **2.757** | 3.551 | 0.864 |
| Ridge (alpha=10.0) | Train (Mar–Aug) | 2.096 | 2.681 | 0.920 |
| Ridge (alpha=10.0) | **Test (Sep–Nov)** | **2.503** | 3.117 | 0.895 |

The decision tree improves on the baseline by **6.9%** in test MAE, Ridge by **15.5%**.

**Per-month, that advantage is not stable:**

| Target month | Baseline MAE | Decision tree MAE | Ridge MAE |
|---|---|---|---|
| 2026-09 | 3.056 | 2.256 | 2.168 |
| 2026-10 | 3.111 | **3.282** | **3.330** |
| 2026-11 | 2.722 | 2.733 | 2.013 |

Both models are worse than doing nothing in October. Neither is dependably better than persistence.

**On R²:** every model, including the do-nothing baseline, scores above 0.85. That reflects how different the communities are from each other (Silver Spring ~35 categories a month, Boyds ~5), not forecasting skill. MAE against the persistence baseline is the honest comparison.

**What the tree relies on:** permutation importance is dominated by `Degree_roll3` (+3.86 MAE if shuffled) and `Incidents_roll2` (+2.36). Most other features, including all the broad-category shares, score at or near zero. Smoothed recent history carries the signal; the extra detail is noise at this sample size.

### Conclusions

1. **Silver Spring and Gaithersburg tie for the broadest reported category variety** at 43 of 47 categories. More usefully, degree stops discriminating among large communities over a full year, so variety and volume must be read as separate questions.
2. **Regression helped modestly and unreliably.** Prior-month network measures contain some signal, but not enough for a monthly forecast an analyst should depend on. The one portable finding is that a smoothed three-month average predicted better than last month alone — a concrete thing to retest on a longer history.
3. **The monthly panel is more useful than the model.** Derwood dropping from the high teens to 11 categories for two consecutive months is exactly the kind of flag worth human review, and the panel surfaces it with no machine learning at all. In Derwood's November case the persistence baseline was exactly right while the tree was off by 6.9.

---

### Libraries

```
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
networkx>=3.0
scikit-learn>=1.2
```

---

### Generated tables

`table_01` cleaning summary · `table_02` network statistics · `table_03` community–category edges · `table_04` monthly category variety · `table_05` monthly offense records · `table_06` monthly variability · `table_07` community-month panel · `table_08` modeling dataset · `table_09` tree validation grid · `table_10` model comparison · `table_11` error by month · `table_12` permutation importance · `table_13` five largest errors · `table_14` all test predictions · `table_15` validation checks · `table_16` data snapshot

---

## Validation

The notebook runs 26 checks as executable assertions, covering: source row counts, agency filtering, category exclusion, timestamp parsing, missing communities and categories, duplicate rows, `CR Number`/`Incident ID` consistency, offense-record versus report counts, December exclusion, study-period length, graph degree against grouped counts, graph weighted degree against grouped totals, edge-weight totals, panel selection, grid completeness, missing feature values, target exclusion from features, lag alignment against actual previous-month values, train/test month separation, fold separation, baseline correctness, finite predictions, and reproducible model settings. All 26 pass.

These confirm the code does what is described. They cannot confirm the underlying records are accurate — a handful of reports should still be checked by hand against the county portal.

## Limitations

- **Reporting bias.** Every number is a *reported* record, shaped by willingness to report, police presence, and classification practice.
- **No population normalization.** `City` groups range from Silver Spring (10,394 records) to Poolesville (58). Degree is not per-capita.
- **Coarse geography.** A reported city name can cover very different neighborhoods.
- **Eleven months.** Not enough to separate seasonality from one-off change; 162 modeling rows is a small sample.
- **Revisions.** Classifications change after investigation, so a later download will not reproduce these numbers exactly.
- **Rolling-mean inconsistency.** `roll3` averages two prior months for March targets and three thereafter, since only two months of history exist in March.

## AI assistance

I used an AI assistant to help structure the notebook and review my code for data errors. Every number reported here comes from the notebook's own outputs.

## Links

- Data source: https://data.montgomerycountymd.gov/Public-Safety/Crime/icn6-v9z3/about_data
- Medium post:
