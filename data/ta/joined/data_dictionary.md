# WADA Testing Figures – Testing Authority Report: data dictionary

Source: WADA *Anti-Doping Testing Figures* annual reports 2013–2024, Testing Authority Report
section. **Scope:**

- the category tables for **ASOIF IFs**, **AIOWF/WOF IFs** (2013: one combined "Olympic IFs" table),
  **NADOs** ("NADOs and NOCs acting as a NADO" from 2019) and **NOCs** (own table 2013–2016);
- the **per-sport tables** "Sports governed by ASOIF IFs" and "… AIOWF/WOF IFs" (2013: "Olympic Sport – …"),
  with **every** testing authority that tested the sport;
- the **"Tests conducted per testing authority"** tables (GC/C/IRMS, ERA/EPO, hGH, HBT, HBOC, GHRF, GnRH,
  insulins, IGF-1, DBS, steroid esters, blood steroidal markers, endocrine profile); extracted in full and checked
  against their Totals, but the joined files keep only ASOIF, AIOWF/WOF, NADO and NOC rows (plus the Totals rows).
- Table 1 (Summary) is extracted for checking only.

Names are standardised together with the ABP section, from the printed names and ADAMS codes of both
sections, so the two dashboards use the same names and labels (this linked the 2013 French national
federations, printed without codes in the TA Report, to their later English names).



## Conventions (all files)

| Rule | Meaning |
|---|---|
| `year`, `table_no`, `page` | Report year, table number in that year's Testing Authority Report, page in the **original** PDF. |
| `row_type` | `ta` = one testing authority; `total` = the printed Totals row (kept for checking; **sum `ta` rows**). |
| `ta_label` / `ta` | `ta_label` is the name as printed (footnote marks removed). `ta` is the standardised name: names are linked through the ADAMS code and a list of renames, and the most recent printed name is used unless a shorter display name is set. Examples: IAAF → IAAF - AIU → World Athletics (AIU); FINA → World Aquatics; FISA → World Rowing; ITU → World Triathlon; FIBT → IBSF; 2013 names without codes linked by hand (e.g. "United States Anti-Doping Agency" → "US Anti-Doping Agency"). |
| `adams_code` | ADAMS code as printed: category tables from 2014, test and sport tables from 2015. |
| `category` | `ASOIF`, `AIOWF` (WOF from 2023), `NADO`, `NOC`, or `OTHER` (IOC and major event organisers, regional ADOs, national federations, leagues, other ADOs). WADA prints the category in the per-sport and test tables only from 2019 (`ta_category_printed`: also `ARISF`, `AIMS`, `RADO`, `OTHER-CS`…, kept as printed). |
| `category_source` | How `category` was set: `printed` (2019+), `category table` (the TA appears in the same year's ASOIF / AIOWF / NADO / NOC table, matched by ADAMS code, or by name in 2013–2014) or `not in a category table` (→ `OTHER`); empty on Totals rows and in the category tables themselves. |
| Counts | A printed `-` or a blank cell means **0**. |
| Percentages | In percent units (`0.7` = 0.7 %). `-`, blank or `n/a` → **empty**. |
| Empty cell in a joined file | The column **did not exist that year** (ATF columns until 2020, DBS columns from 2021). Not the same as 0. |
| `matrix` / `competition` | `urine`, `blood`, `dbs`; `ic`, `ooc`, `total`. |

## Files

| File | Rows | Content |
|---|---|---|
| `ta_category_wide.csv` | one per TA per category table | As printed: urine/blood/DBS × IC/OOC × samples/ATF/AAF, `total_samples`, `pct_atf`, `pct_aaf`. `table_type`: `cat_if_olympic` (2013), `cat_if_asoif`, `cat_if_aiowf`, `cat_nado`, `cat_noc`. |
| `ta_sport_wide.csv` | one per TA per sport table | `group`, `sport`, `sport_label` (printed), the same count columns, `total_samples`, `pct_aaf`, and `pct_share` (2013 only: the bare "%" column, each TA's share of the sport's samples). `who`: see below. |
| `ta_tests_wide.csv` | one per TA per test table and matrix | `test` / `test_label`, `matrix`, `ic_samples`, `ic_aaf`, `ooc_samples`, `ooc_aaf`, `total_samples`, `total_aaf`, `pct_aaf`. Note that "samples" here are tests with that method. |
| `ta_*_long.csv`, `ta_all_long.csv` | one per value | Tidy form of the three wide files: `metric` (`samples`, `atf`, `aaf`, `total_samples`…), `value`. |
| `ta_by_year.csv` | one per TA (category tables) per year | `samples`, `urine_samples`, `blood_samples`, `dbs_samples`, `ic_samples`, `ooc_samples`, `aaf`, `atf`, `pct_aaf` (recomputed), `specialised_tests` (sum over the test tables). |
| `ta_sport_by_who.csv` | one per sport × tester group × year | `who`, samples by matrix and competition, `aaf`, `n_testing_authorities`. |
| `ta_names.csv` | one per standardised testing authority | `categories`, `first_year`, `last_year`, latest `adams_code`; for NADOs and NOCs also `country` (IOC code), `short_name` and `label` (e.g. `ADAK (KEN)`, as used in the dashboard charts), and `other_printed_names` with the years each other name was printed. |
| `ta_tests_by_ta.csv` | one per TA × test × matrix × year | `tests`, `ic_tests`, `ooc_tests`, `aaf` (ASOIF, AIOWF, NADO and NOC rows only). |

## Tester groups (`who`)

| `who` | Meaning |
|---|---|
| `Own IF` | The international federation that governs the sport: Athletics → World Athletics (AIU), Cycling → UCI, Aquatics → World Aquatics… |
| `Other IF` | Another ASOIF or AIOWF/WOF federation testing in the sport (e.g. ITF rows in Table Tennis 2013). |
| `NADO` | National anti-doping organisation (from 2019 including NOCs acting as a NADO). |
| `NOC` | National Olympic Committee listed in WADA's NOC table (2013–2016). |
| `Other` | Everyone else (`category` = `OTHER`, `ARISF`, `AIMS`, `RADO`…). |

## Judgement calls

- **2013 Olympic IFs** are split into ASOIF and AIOWF by federation.
- **Categories before 2019** come from the same year's category tables. A TA not listed in any of the four
  category tables counts as `OTHER`, which includes national federations and Chinese sport bodies (e.g.
  "CHN-National Federations in China") that do not appear separately from 2019. So the NADO and Other series
  have a small break between 2018 and 2019.
- **NOCs 2013–2016** stay a separate category (an editorial decision). A TA printed as NADO but listed in that
  year's NOC table is `NOC`.
- **Italy:** CONI (2013 "Comitato Olimpico Nazionale Italiano", 2014 "Italian National Olympic Committee",
  listed in the NADO tables) is linked to NADO Italia ("Italian National Anti-Doping Agency", 2015+), because it
  ran the Italian NADO until then.
- **One NADO per country**: where a country's
  anti-doping body was renamed or replaced and the bodies never appear in the same year, they are one `ta` under the
  current name, e.g. Ethiopian Anti doping Organization (2016–2021) → Ethiopian Anti-doping Authority; Estonian
  Anti-Doping Agency → Estonian Center for Integrity in Sports; ASADA → Sport Integrity Australia; Antidoping
  Switzerland → Swiss Sport Integrity; Swedish Sports Confederation → Anti-Doping Sweden; Drug Free Sport NZ →
  Integrity Sport and Recreation Commission; Indonesia (three bodies); Peru (three names); 44 groups in all. Name
  variants of the same NOC in the 2013–2016 NOC tables are merged the same way. **Kept separate** because they
  appear in the same years: Belgium (NADO Flanders, French Community, German-speaking Community, Brussels COCOM; the
  German-speaking Community's 2013 "Ministerium der Deutschsprachige Gemeinschaft Belgien" is merged into NADO-DG
  Eupen, editorial decision 2026-12-19), Mexico (CONADE and the Anti-Doping Committee, 2013–2016), Guatemala (NADO and NOC), Lebanon (2018), Mauritius
  (ministry unit and NOC, 2022–2024), Puerto Rico, Suriname, Chinese Taipei and Mongolia (NOC and NADO in the same
  year). **Morocco** is also kept apart: its National Olympic Committee (NOC table 2014–2016, NADO table 2019–2020)
  is a different body from the Morocco Anti-Doping Agency (2021+), and merging would put the agency's name on NOC rows.
  `other_printed_names` in `ta_names.csv` lists every earlier name with its years.
- **Kept apart on purpose** (`no_link`): Ironman (World Triathlon Corporation) and World Triathlon (2022 mislabel);
  US Anti-Doping Agency / IPC and Portugal / Finland (2024 steroid-ester table prints swapped codes).
- **% AAF:** in some 2021–2024 rows WADA's printed % counts urine AAFs only (QA warning "% AAF urine only");
  `ta_by_year.pct_aaf` is recomputed from all AAFs.
- **IF totals:** an IF's category-table row covers all its testing; its per-sport rows can add up to less
  (disciplines or events outside the Olympic sport tables). These are QA warnings, not errors.

## Proofreading (see the Method page)

Checks: row totals (IC + OOC + matrices = Total), % AAF and % share, column sums against each Totals row,
category Totals against Table 1 (Summary), each per-sport table's Totals against the Sport Report total for that
sport, an IF's per-sport rows against its category row, and cross-year jumps.

Result: **0 unexplained errors**. 24 source inconsistencies are kept as printed and listed on the Method page, e.g. 2014 Aquatics (UKAD and Anti-Doping Norway Totals swapped), 2022 China and
Romania off by one, 2020 Summary off by one, and six sport-years where the Testing Authority and Sport reports
differ by 2–15 samples (Athletics 2015: 30,306 vs 30,308). No overrides were needed.

**ABP modules.** The blood steroidal markers and endocrine profile test tables (2023–2024) stay in these files as printed, but the dashboard leaves them out of its special analyses: they are shown on the ABP dashboard as the BSP and END modules (see `data/abp/joined/data_dictionary.md`).

**Dashboard (2026-12-19).** Four sections: Summary statistics (who collects the samples in the focus sport, NADOs, IFs), Special analyses (one method across all testing authorities, with a year-by-year table and a heatmap), Testing authority profile (facts, special analyses by year, year-by-year table) and Raw data (rankings with their own year selector, an activity heatmap for IFs / NADOs / NOCs, a table for all testing authorities and the per-sport tester-group table). "Other testing authorities" in the special analyses is the printed Totals of `ta_tests_wide.csv` (row_type `total`) minus the IF, NADO and NOC rows. "Urine special tests" are special analysis tests on urine samples (`ta_tests_by_ta.csv`, matrix `urine`) summed over the methods, excluding GnRH; "per 100 urine" relates them to the urine samples of `ta_by_year.csv`. Rank (share) compares a testing authority with the others of its kind (IFs, NADOs or NOCs) by samples.


**IFs and NADOs analysis (2026-12-19).** The files in `data/ta/derived/` give IF vs NADO comparisons and the testing programmes of the NADOs with Athletics AAFs from these files, for the AAF dashboard; definitions in `data/ta/derived/README.md`.
