# WADA Testing Figures – Laboratory Report: data dictionary

Source: WADA *Anti-Doping Testing Figures* annual reports 2013–2024, Laboratory Report section. 

## Conventions (all files)

| Rule | Meaning |
|---|---|
| `year` | Report year (= year the samples were analysed). `olympic_nonolympic_2009_2015.csv` also has `data_year`. |
| `table_no`, `page` | Table number in that year's Lab Report and page in the **original** PDF, so every row can be traced. |
| `row_type` | `lab` = one laboratory; `total` = the printed Totals row (kept for checking; exclude it when summing labs). Substances: `substance` / `total`. |
| Counts | A printed `-` or a blank cell means **0**. |
| Percentages | Stored as numbers in percent units (`0.78` = 0.78 %). A printed `-` or blank means **empty** (not applicable, e.g. 0 samples). |
| Empty count cell in a joined file | The column **did not exist that year** (e.g. `dbs_samples` before 2021). This is not the same as 0. |
| `lab` | Canonical name `City, Country`; footnote markers removed. `lab_label_raw` keeps the printed label, and `footnotes` keeps the stripped markers (accreditation status notes in the PDF). |
| `matrix` | `urine`, `blood`, `dbs` (dried blood spots), `abp` / `abp_blood` (Athlete Biological Passport blood). |
| `competition` | `ic` (in-competition), `ooc` (out-of-competition), `total`. |
| `metric` | `samples`, `atf` (atypical findings), `aaf` (adverse analytical findings), `pct_aaf`, `inconclusive`. |
| `corrected` | `yes` where a manual correction (listed on the Method page) was applied. |

## Files

| File | Grain | Years | Notes |
|---|---|---|---|
| `samples_per_lab_wide.csv` / `_long` | year × lab | 2013–2024 | Samples, ATF, AAF by urine/blood (DBS from 2021), ABP samples, total and % AAF. ADAMS-reported samples only. |
| `samples_per_lab_not_adams_wide.csv` / `_long` | year × lab | 2013–2018 | Samples not reported in ADAMS (mainly North American professional leagues). The table was discontinued after 2018. |
| `ic_ooc_per_lab_wide.csv` / `_long` | year × lab | 2013–2024 | The same samples split into IC/OOC × urine/blood/DBS × samples/ATF/AAF. |
| `ic_ooc_per_lab_not_adams_wide.csv` / `_long` | year × lab | 2013–2018 | IC/OOC split of the non-ADAMS samples. |
| `samples_olympic_nonolympic_per_lab_2013_wide.csv` | year × sport group × lab | 2013 | 2013-only split into Olympic and non-Olympic sports. |
| `tests_per_lab_wide.csv` / `_long` | year × test × matrix × lab | see below | Special analyses: samples tested, AAFs (ATFs and inconclusive results where printed), IC/OOC split, % AAF. |
| `lab_findings_by_class_long.csv` | year × lab × substance class | 2013–2024 | Findings per laboratory by prohibited-list class. `finding` = `AAF`, or `AAF+ATF` in 2013, which reports them combined. |
| `class_summary_long.csv` | year × finding × class | 2013–2024 | Occurrences per class and % of all findings. Separate AAF and ATF tables from 2014. |
| `substances_long.csv` | year × finding × class × substance | 2013–2024 | Occurrences of each substance with % within class. Counts occurrences, not samples or athletes (one sample can contain several substances). `substance` is the printed text; `substance_std` the standardised name (see below). |
| `summary_total_samples_2013_2015.csv` | year × category | 2013–2015 | Summary table found only in the early reports. |
| `total_samples_all_sports_2013_2015.csv` | year × category | 2013–2015 | Totals over all sports including non-ADAMS samples, with % AAF/ATF. |
| `olympic_nonolympic_2009_2015.csv` | report year × data year × group | data 2009–2015 | Comparison tables of the 2013–2015 reports. Overlapping years agree across reports; the latest report wins. |
| `lab_all_long.csv` | one value per row | 2013–2024 | All per-lab count tables (samples, IC/OOC, tests) stacked, with `dataset` naming the source file. |

### Special analyses (`test` column)

| `test` | Matrix | Years | Notes |
|---|---|---|---|
| `test_irms_all` | urine | 2013–2015 | GC/C/IRMS reported as a single test. |
| `test_irms_steroid_profile`, `test_irms_19na`, `test_irms_boldenone` | urine | 2016–2024 | GC/C/IRMS split by target from 2016. |
| `test_irms_formestane` | urine | 2017–2024 | |
| `test_irms_prednisolone` | urine | 2017–2019 | Prednisone/prednisolone; discontinued. |
| `test_era_urine`, `test_era_blood` | urine / blood | 2013–2024 / 2014–2024 | ESA (EPO) analyses. Printed as "ESA" in older reports and "ERA" later; one series here. In 2013–2015 they came from combined "GC/C/IRMS and EPO" tables. |
| `test_hgh_isoforms` | blood | 2013–2024 | In 2013–2014 the single "hGH" test is mapped here (the biomarkers test was reported separately from 2015). |
| `test_hgh_biomarkers` | blood | 2015–2024 | |
| `test_ghrf_ghs`, `test_ghrf_ghrh`, `test_gnrh` | urine | 2015–2024 | |
| `test_insulins`, `test_igf1` | urine and blood | 2015–2024 | |
| `test_hboc` | blood | 2013–2024 | 2022 also has an ABP-blood block (`matrix = abp_blood`). |
| `test_hbt` | blood | 2013–2024 | Homologous blood transfusion. |
| `test_dbs` | dbs | 2021, 2023, 2024 | The 2022 report has no DBS table. |
| `test_steroid_esters` | blood | 2021–2024 | |
| `test_blood_steroid_markers`, `test_endocrine_profile` | blood | 2023–2024 | |

## Standardised substance names (`substance_std`)

Standardised with a list of spelling variants.

- **GC/C/IRMS results** are printed as free text. A row such as "boldenone (34 cases consistent with an exogenous origin)" is split into two rows: `boldenone` (total − 34) and `boldenone (IRMS)` (34). `split_from_raw = yes` marks these rows, and their `pct_within_class` is left empty. Rows that are IRMS results only become `<substance> (IRMS)` when they name a target, otherwise `GC/C/IRMS`: steroid-profile results, or inconclusive results among ATFs. `irms = yes` flags all of them.
- In 2020 the bracketed IRMS cases are also listed as rows of their own ("19-norandrosterone IRMS", "Boldenone IRMS"), and the printed class total counts every row once. So the bracketed numbers are not subtracted again in 2020.
- **19-norandrosterone is merged into nandrolone.** It is nandrolone's urinary marker, and WADA alternates between the two names across years. 19-norandrostenedione stays separate.
- Clear same-compound variants are merged, e.g. clomiphene → clomifene, GW1516 / GW501516, ostarine → enobosarm (ostarine). Class totals are unchanged: the standardised rows of each class still add up to the printed TOTAL.
- WADA publishes findings by laboratory **per class only** (AAFs), not per substance. The only exception is the per-laboratory GC/C/IRMS test tables, whose AAF totals match the `(IRMS)` counts to within a few cases.

## Method changes to keep in mind

- **ABP samples** are counted separately from urine/blood and are excluded from AAF rates on the dashboard.
- **2021 % AAF per lab**: WADA divided AAFs by all samples *including* ABP that year. The values are kept as printed; recompute `aaf / (urine+blood+dbs)` for a consistent series.
- **Headline total** (as in each Executive Summary) = ADAMS urine + blood (+ DBS) samples + samples not reported in ADAMS. This reproduces the ES totals exactly for every year except 2018 (lab tables 344,182 / 4,897 vs ES 344,177 / 4,896), which is a discrepancy in the source.
- **Prohibited-list classes** follow the Prohibited List of each year: class names change (e.g. "Glucocorticosteroids" → "Glucocorticoids"), and S1.2 is listed as its own class in some years. Within a year the classes are not nested, so the class rows sum to the printed total.
- **Laboratory set** changes over time (accreditations, suspensions, revocations: e.g. Moscow to 2015, Sochi in 2014). A lab missing in a year means no samples were reported, not zero activity.

## Corrections and proofreading

- In 2015 Table 6 (IC/OOC, p. 7) the Doha and New Delhi rows were printed with swapped labels. They are swapped back so that they match 2015 Table 5.
- The automated checks cover: column and row totals, % AAF, cross-table consistency, substance class sums, headline totals and comparison with `find_tables()`, and end with **0 unexplained errors**. 34 inconsistencies in WADA's printed tables are kept as printed and listed on the Method page.

**ABP modules.** The blood steroidal markers and endocrine profile test tables (2023–2024) stay in these files as printed, but the dashboard leaves them out of its special analyses: they are shown on the ABP dashboard as the BSP and END modules (see `data/abp/joined/data_dictionary.md`).

**Dashboards.** Since 2026-12-19 the Laboratory dashboard has four sections (Summary statistics, Special analyses, Laboratory profile, Raw data) and the prohibited substances found (`class_summary_*`, `substances_*`, `lab_findings_by_class_*`) are on their own dashboard ("WADA adverse analytical findings – what the lab data show"), which also shows the derived AAF analysis (`data/lab/derived/README.md`), the Sport Report class-by-sport tables (`data/sport/joined/sport_aaf_by_class_*.csv`) and the IF / NADO figures (`data/ta/derived/README.md`). "Special analyses" is the dashboards' name for the special analysis test tables; the column `specialised_tests` in the Sport and TA files keeps its original name.

**Urine special tests.** The dashboard's year-by-year tables (per laboratory and for all laboratories) show special analysis tests on urine samples (`tests_per_lab_wide.csv`, matrix `urine`), summed over the methods but excluding GnRH, and the rate per 100 urine samples. Blood and DBS tests are left out because those samples are collected only for special analyses, so a per-sample measure would count them twice.
**Derived AAF figures.** `data/lab/derived/` holds figures WADA does not print but that follow from these tables (special analyses vs standard screen, in-competition-only vs at-all-times classes, certain bounds and one labelled estimate); definitions and caveats are in `data/lab/derived/README.md`.
