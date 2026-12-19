# WADA Testing Figures – ABP (Blood Passport) Report: data dictionary

Source: WADA *Anti-Doping Testing Figures* annual reports 2013–2024, ABP Report section. ABP tables count
**Athlete Biological Passport blood samples** only: in-competition (IC), out-of-competition (OOC), Total and %.
There are no AAF or ATF columns. **Scope:**

- Table 1 (year history; kept for checking);
- Table 2, **samples per laboratory** (all sports);
- the **sport and discipline tables** for ASOIF and AIOWF/WOF sports (2013: one combined "Olympic" table,
  split into ASOIF / AIOWF by federation as in the Sport section);
- the table **by testing authority** (all TAs; the joined file keeps ASOIF / AIOWF IF rows and NADO / NOC rows);
- the table **by testing-authority category** (2013–2019 only; used to set categories and for checking);
- the **per-sport tables** ("ABP Testing Figures – ASOIF/AIOWF/WOF Sport – X"), with **every** testing authority.

Left out, as in the Sport and TA sections: ARISF, AIMS, IPC / Paralympic, athletes with an impairment, other
sports, university and military tables.



## Conventions (all files)

| Rule | Meaning |
|---|---|
| `year`, `table_no`, `page` | Report year, table number in that year's ABP Report, page in the **original** PDF. |
| `row_type` | `ta` / `lab` / `discipline` / `sport_total` = data rows; `total` = the printed Totals row (kept for checking; **sum the data rows**); `memo` = a row printed after the Totals (2024 Table 11: UEFA); `placeholder` = a row printed as "- -". |
| `ic`, `ooc`, `total` | ABP samples. A printed `-` or blank means **0**. A Totals cell printed as `######` (Excel overflow) is restored from IC + OOC by an override with its proof (the Method page's list of corrections). |
| `pct` | As printed, in percent units. Not used for any summary (several tables print it wrongly, e.g. 2015–2016 Rugby fractions). |
| `sport`, `discipline`, `discipline_group`, `discipline_family` | Standardised exactly as in the Sport section, so the two dashboards line up. Athletics families: Sprint / Middle / Long distance from 2015 ("Track (not split)" before), Long distance includes road running and race walk. Printed labels: `sport_label`, `discipline_label`. |
| `lab`, `lab_city`, `lab_country` | Standardised as in the Laboratory section; `lab_label` as printed. `abp_only` = `yes` for laboratories approved only for ABP blood analysis (Nairobi, Cairo; added to the laboratory name list together with Copenhagen, Auckland, Panama City and the JCAC mobile unit). `not_accredited` marks `n/a` cells. |
| `ta`, `ta_label`, `adams_code` | `ta` is the standardised name shared with the TA section, including the one-NADO-per-country merges; `ta_label` as printed. |
| `category`, `category_source` | `ASOIF`, `AIOWF`, `NADO`, `NOC` or `OTHER`. Set from the federation list, then the ABP category table (2013–2019), then the TA section's category for the same body and year, then the TA section overall; anything unmatched is `OTHER`. `category_source` says which. |
| `who` | Collector group in the per-sport tables, as in the TA section: `Own IF` (the federation governing the sport), `Other IF`, `NADO`, `NOC` (2013–2016), `Other`. |

## Files

| File | Rows | Content |
|---|---|---|
| `abp_lab_wide.csv` / `_long.csv` | one per laboratory per year (+ Totals) | Table 2. |
| `abp_sport_wide.csv` / `_long.csv` | one per discipline and per sport total | Sport tables; `sport_total` rows carry the sport's printed Total. |
| `abp_ta_wide.csv` / `_long.csv` | one per ASOIF / AIOWF IF and NADO / NOC per year (+ Totals) | Table by testing authority, filtered. |
| `abp_sport_ta_wide.csv` / `_long.csv` | one per testing authority per sport table | Per-sport tables, all rows, with `who`. |
| `abp_all_long.csv` | one per value | The four long files together (`dataset`, `competition`, `metric` = `samples`, `value`). |
| `abp_totals_by_year.csv` | one per sport per year | `abp_samples` (printed sport Total), `ic_samples`, `ooc_samples` (sum of disciplines), `pct_ooc`, `pct_of_olympic_abp`, `sport_report_samples` (urine + blood + DBS samples of the sport in the Sport Report) and `abp_per_100_samples`. |
| `abp_discipline_groups_by_year.csv` | one per sport × discipline group × year | ABP, IC, OOC and the printed discipline labels. |
| `abp_sport_by_who.csv` | one per sport × collector group × year | `abp_samples`, `ic_samples`, `ooc_samples`, `n_testing_authorities`. |
| `abp_lab_by_year.csv` | one per laboratory per year | ABP samples and `lab_report_abp_samples`, the ABP column of the Laboratory Report for the same laboratory and year (empty if not listed there). |
| `abp_history.csv` | one per year printed in each report's Table 1 | `report_year`, `year`, `abp_samples`, `pct_change`. |
| `abp_names.csv` | one per standardised testing authority | As `ta_names.csv` of the TA section; NADO / NOC `label` is the TA section's (e.g. `ADAK (KEN)`). |

## ABP modules (HEM / BSP / END)

WADA's ABP Report counts the **haematological module (HEM)** only. The **blood steroidal markers (BSP)** and
**endocrine profile (END)** modules, introduced in 2023, are printed only as special analysis tables in the other
sections ("Steroid Blood Profile" / "Blood Steroidal Markers" and "Endocrine Profile" tests): per laboratory
(Laboratory Report), per ASOIF / WOF sport and discipline (Sport Report) and per testing authority over all sports
(Testing Authority Report). They are taken from the other sections' joined files (`tests_per_lab_wide`,
`sport_tests_by_year`, `sport_tests_wide`, `ta_tests_wide`).

| File | Rows | Content |
|---|---|---|
| `abp_modules_sport_by_year.csv` | one per module × sport × year | `module` (HEM / BSP / END), `unit` (HEM samples, BSP / END tests), `tests`, `ic`, `ooc`, `sport_report_samples`, `tests_per_100_samples`, `source`. HEM rows repeat `abp_totals_by_year`. |
| `abp_modules_discipline_groups_by_year.csv` | one per BSP / END module × sport × discipline group × year | `tests` (= IC + OOC of the discipline rows; WADA prints no discipline Total), `discipline_family`, printed labels, `table_no`, `page`. |
| `abp_modules_lab_by_year.csv` | one per module × laboratory × year (+ Totals) | `ic`, `ooc`, `tests`, `table_no`, `page` (Laboratory Report). |
| `abp_modules_ta_by_year.csv` | one per module × testing authority × year (+ Totals) | ASOIF / AIOWF IF rows and NADO / NOC rows (as kept in the TA section), the printed Totals, and a derived `row_type` = `other` row "Other testing authorities (not listed)" = Totals − listed rows. Over all sports: WADA does not split BSP / END tests by sport and testing authority. |

Units differ: HEM counts samples, BSP and END count tests (one sample can be analysed for several modules). QA: Lab Report Totals = TA Report Totals per module and year (BSP 875 / 2,500, END
661 / 1,594 in 2023 / 2024); ASOIF + AIOWF sports ≤ Totals; discipline rows = sport tests. On the dashboards BSP
and END appear only on the ABP dashboard (editorial decision, 2026-12-19); the Lab, Sport and TA dashboards leave them
out of their special analyses, while their CSVs keep them as printed.

## Judgement calls and limits

- **ABP samples are not a subset of the Sport Report's blood samples.** In most sport-years a sport's ABP
  samples exceed its blood samples in the Sport Report, because WADA counts ABP blood samples separately from
  doping-control samples. The dashboard therefore shows "ABP samples per 100 doping-control samples" (a ratio,
  not a share), and no "% of blood samples".
- **Laboratory totals differ from the Laboratory Report** every year (e.g. 2024: 35,740 vs 31,727). The ABP
  Report also lists ABP-only laboratories and laboratories suspended that year (Moscow 2016–2020, Bloemfontein
  2017, Doha 2014), which the Laboratory Report leaves out. Both are kept as printed.
- **Reference line** "All Olympic sports excl. Football", as in the Sport and TA dashboards; its per-100 ratio uses
  the Sport Report samples of all ASOIF + AIOWF sports except Football, including sports without ABP samples.
- **Names shared with the TA section.** Rebuilding the name clusters from both sections linked the 2013 French
  national federations (no ADAMS codes in the TA Report) to their later English names through ABP codes; no
  IF or NADO name changed. Codes printed as `n/a` are ignored for linking (they had merged unrelated bodies).
- **Source inconsistencies** (27, all checked on the rendered page and kept as printed; listed with reasons on
  the Method page): e.g. 2014 Athletics per-sport table 3,332 vs Table 3 3,317; 2015 Anti-Doping Norway
  17 + 55 printed with Total 572; 2018 Boxing Subtotal 115 for 109 samples; 2023 Table 3 sport totals 27,202 vs
  Totals row 27,174; 2014 category table prints "National Federations – France" twice.

**Dashboard (2026-12-19).** Four sections, all following the HEM / BSP / END switch: Summary statistics (samples per year, per 100 doping-control samples, the modules side by side, who collects, NADOs); Laboratories (by laboratory, per year against the Laboratory Report, a year-by-year table with the largest laboratory, a laboratory heatmap); Sport profile (disciplines and a year-by-year table with who collected and Rank (share) among the Olympic sports); Raw data (Olympic sports ranking with its own year selector, a sport heatmap, and a year-by-year table for all Olympic sports next to the all-sports total).

