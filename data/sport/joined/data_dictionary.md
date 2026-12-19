# WADA Testing Figures – Sport Report (ASOIF and AIOWF/WOF sports): data dictionary

Source: WADA *Anti-Doping Testing Figures* annual reports 2013–2024, Sport Report section. **Scope: only the tables for ASOIF (summer Olympic) and AIOWF/WOF (winter
Olympic) sports.** The other sport groups in the Sport Report (ARISF, AIMS, Paralympic, other, military,
university) are not extracted. 

## Conventions (all files)

| Rule | Meaning |
|---|---|
| `year` | Report year. |
| `group` | `ASOIF` (summer) or `AIOWF` (winter; called WOF in 2024). 2013 has one combined "Olympic Sport/Disciplines" table per test: each 2013 sport is assigned to its group by federation. |
| `table_no`, `page` | Table number in that year's Sport Report and page in the **original** PDF. Lettered tables (2021+) keep their letter (`35a`). |
| `row_type` | `discipline` = one printed discipline row; `sport` = WADA's printed per-sport cells (Total Samples, Total AAFs, % AAF); `total` = the printed Totals row. **Sum `discipline` rows**; the other two are kept for checking. |
| Counts | A printed `-` or a blank cell means **0**. |
| Percentages | Numbers in percent units (`0.7` = 0.7 %). A printed `-`, blank or `n/a` means **empty**. WADA sometimes truncates rather than rounds. |
| Empty cell in a joined file | The column **did not exist that year** (e.g. DBS before 2021, Total AAFs per sport in the 2013 Total Samples table). Not the same as 0. |
| `sport` / `sport_std` | `sport` is the printed label; `sport_std` the standardised sport. Where an override corrects a shifted label (see below), only `sport_std` changes. |
| `discipline` / `discipline_std` | Printed label (footnote marks removed) and standardised spelling. `-` = sport printed without disciplines. A discipline named like the sport (e.g. "Athletics") means **not specified** in ADAMS. |
| `retired_discipline` | `yes` where WADA marks the discipline "(R)" or "*": discontinued in ADAMS at the request of the IF. |
| `discipline_group`, `discipline_family` | Harmonised groups for **Athletics and Cycling**, because the printed disciplines change over the years. Empty for other sports (use `discipline_std`). |
| `matrix` | `urine`, `blood`, `dbs` (dried blood spots, 2021+); test tables also `all` where a table mixes them. |
| `competition` | `ic` (in-competition), `ooc` (out-of-competition), `total`. |
| `metric` | `samples`, `atf`, `aaf`, `inconclusive` (GC/C/IRMS 2016–17), `pct_aaf`. |
| `derived` | Sub Total was printed `-` (single-discipline sports) or blank, and was filled with the sum of the sample columns. |
| `corrected` | `yes` where a manual correction (listed on the Method page) was applied. |

## Files (`data/sport/joined/`)

| File | Grain | Notes |
|---|---|---|
| `sport_samples_wide.csv` / `_long` | year × group × sport × discipline | Total Samples tables: samples, ATF, AAF by urine/blood/DBS × IC/OOC, Sub Total; sport and Totals rows in the wide file. |
| `sport_tests_wide.csv` / `_long` | year × test × (target) × matrix × sport × discipline | Special analyses: tests and AAFs by IC/OOC (plus inconclusive/ATF for GC/C/IRMS 2016–17). `target` names the substance of the GC/C/IRMS "other targets" sub-tables (19-norandrosterone, boldenone, formestane, prednisone/prednisolone). |
| `sport_all_long.csv` | one value per row | Both long files stacked, `dataset` names the source. |
| `sport_totals_by_year.csv` | year × group × sport | Summary summed from discipline rows: samples, urine/blood/DBS and IC/OOC samples, AAF (IC/OOC), ATF, % AAF, % OOC, % blood (incl. DBS), special analyses (all test tables summed), number of disciplines. |
| `sport_discipline_groups_by_year.csv` | year × group × sport × discipline group | The same measures per harmonised discipline group (Athletics, Cycling) or per discipline (other sports); `printed_disciplines` lists the labels behind each group. |
| `sport_tests_by_year.csv` | year × group × sport × test × target × matrix | Tests, IC/OOC tests and AAFs per sport and test. |

### Samples in the summary files
Per-sport and per-group samples are the **sum of the printed sample columns** of each discipline row; the
printed Sub Total is used only where a row prints no sample columns. Where the two disagree, WADA's own
per-sport and Totals cells follow the columns (2021 AIOWF Skating, 2022 insulins blood, 2017 ESA AIOWF urine).
With this rule the ASOIF + AIOWF sums reproduce the printed Totals rows in every year.

### Special analyses per year
| Test (`test`) | Years |
|---|---|
| GC/C/IRMS all targets (`test_irms_all`) | 2013–2017 |
| GC/C/IRMS 19-norandrosterone, boldenone | 2016–2017 |
| GC/C/IRMS steroid profile markers / other targets | 2018–2024 |
| ESA/ERA urine | 2013–2024; blood 2014–2024 |
| hGH isoforms | 2013–2024; hGH biomarkers 2015–2024 |
| HBOC, HBT | 2013–2024 |
| GHRF (GHRH), GHRF (GHS/GHRP), GnRH, Insulins, IGF-I | 2015–2024 |
| DBS, steroid esters (blood) | 2021–2024 |
| Blood steroidal markers, endocrine profile | 2023–2024 |

"Special analyses" in the summaries is the sum of all these tables, so it grows partly because WADA added
tables, not only because testing increased.

## Judgement calls

- **2013** has combined Olympic tables, split into ASOIF/AIOWF by federation. Athletics and Cycling are not affected.
- **Athletics disciplines** were printed as Track / Field / Road / Walking … in 2013–2014 and as Sprint 400m or less,
  Middle Distance 800–1500m, Long Distance 3000m or greater, Jumps, Throws … from 2015. The "(not split)" groups and
  "Not specified" (discipline printed as "Athletics": 20,670 of 24,942 samples in 2013, 54 in 2024) keep this
  change visible instead of guessing a split.
  Athletics families (`discipline_family`): Sprint, Middle distance and Long distance are separate families from 2015,
  when WADA first prints them; "Track (not split)" (incl. Indoor athletics) holds the unsplit track rows, mainly
  2013–2015. Long distance also includes the road groups (Marathon and road running, Race walk). Field (Jumps,
  Throws, Field not split), Combined events, Off-road running and Not specified complete the set. The dashboard's
  family chart shows six families in colour and merges the rest with Not specified into "Other and not specified".
- **Dashboard reference line.** "All Olympic sports excl. Football" is the sum of every ASOIF and AIOWF sport except
  Football in `sport_totals_by_year.csv` (and, for special analyses, in `sport_tests_by_year.csv`); Football's large
  volume and low AAF rate would otherwise dominate the average. Football remains a sport in all files.
- **Shifted sport labels (16 overrides).** On a few pages WADA printed the Sport column out of step with the
  Discipline column (e.g. 2023 Table 33: Curling / Ice Hockey / Luge printed under Ice Hockey / Luge / Skating;
  2024 Table 17: Cycling Road printed inside the Canoe block). The discipline is the more specific label, so
  `sport_std` follows it; each case and its evidence is listed on the Method page. The printed
  per-sport cells are left as printed. One ambiguous case (2018 Table 28, "Curling / Skeleton") stays under Curling.
- **Source inconsistencies kept as printed** (89, listed on the Method page): mostly Sub Totals or Totals
  rows that differ from their own rows by 1–20; 2022 insulins blood prints IC = OOC = Sub Total (its IC/OOC split is
  unreliable); 2021 HBT and 2017 ESA AIOWF Sub Totals that do not match IC + OOC.
- **Executive Summary check.** ASOIF + AIOWF Totals equal the Executive Summary "Olympic Sports" samples in 2013,
  2015–2017, 2019 and 2021–2023, and AAFs in eight years (2014, 2016–2022); the remaining gaps are 1–16 samples or 1–2 AAFs between
  WADA publications (2014, 2018, 2020, 2024 samples; 2013, 2015, 2023, 2024 AAFs).
- **Boxing** appears in the ASOIF tables only as "AIBA Pro Boxing" (5 samples) from 2023 and not at all in 2024,
  after the IOC withdrew recognition of the IBA. **Sport Climbing, Surfing, Roller Sports** enter the ASOIF tables in 2023.
- Dropped rows: empty rows labelled 'Sports' (2017 T22, a repeated header) and 'None' (2021 T24).

**ABP modules.** The blood steroidal markers and endocrine profile test tables (2023–2024) stay in these files as printed, but the dashboard leaves them out of its special analyses: they are shown on the ABP dashboard as the BSP and END modules (see `data/abp/joined/data_dictionary.md`).

**Dashboard measures.** Since 2026-12-19 the dashboard has four sections (Summary statistics, Special analyses for all sports, Sport profile, Raw data). Its year-by-year tables show "urine special tests": special analysis tests on urine samples from `sport_tests_by_year.csv` (matrix `urine`), summed over the methods but excluding GnRH, and "per 100 urine" relates them to the urine samples of `sport_totals_by_year.csv`. Blood and DBS tests are left out because those samples are collected only for special analyses. The column `specialised_tests` keeps its original name.

**AAFs per drug class by sport**

- **Source:** the Sport Report tables "Total AAFs per Drug Class as Reported in ASOIF / AIOWF (WOF) Sports", 2014–2024. 2013 prints none.
- **Values** are findings (occurrences), not samples: a sample with two substances counts twice. Class codes are kept as printed: S1 until 2021, S1.1/S1.2 from 2022; P1 alcohol + P2 beta-blockers until 2017, P1 beta-blockers from 2018.
- **Files:**
  - `sport_aaf_by_class_long.csv`: year × group × sport × discipline × class (with `discipline_group` / `discipline_family` as in the samples tables);
  - `sport_aaf_by_class_by_sport.csv`: year × sport × class, with the sport's AAF samples from the Total Samples tables.
- **Proofreading:** 0 unexplained errors (see the Method page).
- **Corrections and judgement calls:**
  - 2017 Table 112 prints the Ice Hockey and Luge rows with swapped labels: 1 finding for "Ice Hockey" against 29 AAF samples, 34 for "Luge" against 2. The labels were swapped back by a correction listed on the Method page.
  - On the 2022–2024 continuation pages, WADA prints "S1." over the S1.1 column; it is read as S1.1.
  - Single-discipline sports print the Sub total as "-"; it is filled with the class sum.
- **Source inconsistencies, kept as printed and listed on the Method page:**
  - 2014 Weightlifting Subtotal 223 against class cells 221;
  - 2018 AIOWF Sub total column;
  - 2022 AIOWF TOTAL row missing S1.2;
  - fewer findings than AAF samples: 2016 Shooting, 2017 Luge, 2018 Ice Hockey.

