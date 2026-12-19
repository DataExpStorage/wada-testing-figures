# Derived Laboratory figures: what the tables say about AAFs

These files are derived from the joined Laboratory data. WADA does not print any of these figures. They combine tables that WADA does print, and each one is marked as **certain** (it follows from the printed numbers) or **estimate** (it rests on a stated assumption).

## Key caveat
- An **AAF sample** is one sample with at least one adverse analytical finding.
- A **finding** (or occurrence) is one substance found in a sample.
- One sample can hold several substances, so there are more findings than AAF samples: about 1.35–1.55 per AAF sample from 2014 to 2024.
- WADA prints AAF samples split by in-/out-of-competition (IC/OOC) and by matrix, but findings only by class and substance, without the IC/OOC split.

## Class groups (editorial decision 2026-12-19)
- **At all times:** S0–S5 and M1–M3.
- **In competition only:** S6 stimulants, S7 narcotics, S8 cannabinoids, S9 glucocorticoids, and the P classes.
- **P classes:** beta-blockers are P1 from 2018 and P2 until 2017; P1 was alcohol until 2017. They are prohibited in particular sports and in competition only, and beta-blockers also out of competition in a few sports (archery, shooting and others). They are grouped with the in-competition-only classes.
- **Merged codes:** S1.1 and S1.2 are shown as S1, and the P classes as P.
- **2013:** the class tables combine AAFs and ATFs, so all class-based figures start in 2014.

## Files
| File | Content |
|---|---|
| `aaf_per_lab_year.csv` | One row per laboratory and year: inputs, bounds, estimate and three consistency checks. |
| `aaf_by_year.csv` | The same summed per year, with `printed_aaf` (the Totals row) and `checks_failed`. |
| `aaf_class_ic_ooc_estimate.csv` | Findings per class and year, split into estimated IC and OOC (**estimate**). |
| `special_by_test.csv` | Special analysis AAFs per test, matrix and year, IC/OOC, from the printed Totals rows of the test tables (BSP/END excluded). |
| `special_vs_substances.csv` | AAFs of each test family next to the occurrences of the matching substances in the substance tables. |

## Definitions
- **`aaf_ic`, `aaf_ooc`, `<matrix>_<ic/ooc>_aaf`:** AAF samples from the IC/OOC table per laboratory. **Certain.**
- **`findings`, `findings_at_all_times`, `findings_ic_only`:** class findings per laboratory (AAFs) in the two groups. **Certain.**
- **`urine_special` (and `_ic`, `_ooc`):** AAFs in the urine special analysis tables (GC/C/IRMS, ERA, GHRF, insulins, IGF-1 and others), excluding GnRH, which is consistent with the "urine special tests" measure.
  - One sample can be positive in two tests, so this is an upper bound on the urine AAF samples that needed a special analysis.
- **`urine_standard_only_min`:** urine AAF samples − `urine_special`. These are urine AAF samples established by the standard screen alone. **Certain lower bound.**
- **`blood_dbs_aaf`, `blood_dbs_special`:** blood and DBS AAF samples, and the AAFs of the blood and DBS test tables.
  - Blood and DBS samples are collected only for special analyses, so all of their AAFs count as special.
  - The two columns agree to within 1–4 in every year.
- **`ic_samples_with_ic_only_min` / `_max`:** IC AAF samples that contain at least one in-competition-only substance. **Certain bounds.**
  - Max: min(IC, IC-only findings).
  - Min: max(0, IC − (at-all-times findings − OOC)).
  - Why the min holds: every OOC sample contains at least one at-all-times finding. Every IC sample without an in-competition-only substance also contains at least one, so there can be at most (at-all-times findings − OOC) such IC samples.
- **`ic_samples_with_at_all_times_min` / `_max`:** the same logic, the other way round. Min = max(0, IC − IC-only findings); max = min(IC, at-all-times findings − OOC).
- **`est_findings_ic`, `est_findings_ooc`, and the class estimate:** **estimate.**
  - **Assumption:** in each laboratory, IC and OOC AAF samples carry the same number of findings on average (that laboratory's findings per AAF sample).
  - OOC findings = OOC samples × that ratio. All of them are at-all-times findings, spread over the laboratory's at-all-times classes in proportion to their findings.
  - IC findings = the rest.
  - The laboratories are summed afterwards.
  - The special analysis tables give the real IC/OOC split for GC/C/IRMS, ERA, hGH and GHRF. Use them as a check on the estimate.

## Consistency checks and known source inconsistencies
- AAF samples per year equal the printed Totals rows in every year.
- Every lab-year has at-all-times findings ≥ OOC AAF samples.
- No laboratory has in-competition-only findings without IC AAF samples.
- In four lab-years, WADA prints fewer class findings than AAF samples:
  - Bogota 2017: 1 sample, 0 findings;
  - Ankara 2021: 13 samples, 10 findings;
  - Helsinki 2021: 7 samples, 6 findings;
  - Lisbon 2022: 3 samples, 2 findings.
  - For those rows the lower bounds are capped at the upper bounds.
- **Test families against substances:**
  - From 2015 the test-family AAFs and the matching substance occurrences agree closely (e.g. 2024: GC/C/IRMS 210 vs 211, ERA 149 vs 156, hGH 4 vs 4, GHRF 15 vs 18).
  - In 2014 most GC/C/IRMS results are printed under the steroid names, not as IRMS rows, so that family does not match.
  - Small surpluses on the substance side (e.g. GHRF) are findings that the standard screen also detects.
- **Test tables before 2015:** 2013–2014 print only 5–6 tests, so their special analysis AAFs are a floor. 2013 has no ERA/ESA blood table, so its 11 blood AAF samples have no matching test table.

## Olympic and non-Olympic sports (added 2026-12-19)

- **All sports**: the Laboratory Report (every sample analysed by the accredited laboratories), as above.
- **Olympic sports**: the ASOIF and AIOWF/WOF tables of the Sport Report, Football included, so Olympic + non-Olympic = all sports.
  - AAF samples come from the Total Samples tables (discipline rows, IC/OOC by matrix).
  - Special analysis AAFs come from the test tables, with the same rules as for laboratories: urine only for the special/standard split, GnRH left out, blood and DBS all special, BSP/END excluded.
  - Substance findings come from the "Total AAFs per Drug Class" tables (`data/sport/joined/sport_aaf_by_class_long.csv`, 2014–2024).
- **Non-Olympic sports**: all sports minus Olympic, year by year, for samples, special analysis AAFs and class findings. This group also holds Paralympic, ARISF, AIMS, university, military and other sports.
- **Bounds and estimate.**
  - All sports: worked out per laboratory, then summed.
  - Olympic: per sport, then summed.
  - Non-Olympic: on the remainder as a whole, because it cannot be split by laboratory or sport, so its bounds are wider.
  - These figures are therefore not additive across the three groups.
- **Where the reports disagree.** In a few places the Sport Report's Olympic figure is higher than the Laboratory Report's all-sports figure, so the remainder is below 0. The cases are listed in `residual_flags.csv`:
  - 2023 ERA urine −14, ERA blood −5;
  - small special-AAF differences in 2019, 2021 and 2022.

  The dashboard shows these as 0.
- **GC/C/IRMS** targets are split differently in the two reports, so `special_by_test_scope.csv` merges them into one "GC/C/IRMS (all targets)" row.

Files:
- `aaf_by_year_scope.csv`: per scope and year, the same fields as `aaf_by_year.csv`;
- `aaf_class_by_scope.csv`: class findings and the estimate per scope;
- `aaf_per_sport_year.csv`: one row per Olympic sport and year;
- `aaf_sport_class_estimate.csv`;
- `special_by_test_scope.csv`;
- `residual_flags.csv`.

## Breakdown of findings (dashboard only, no CSV)

The AAF dashboard's "Breakdown of findings" card is a click-to-drill tree built from the joined files above and
the Sport and Testing Authority joined files. It adds no new CSV.
- Every level states its unit: AAF samples, AAFs of one special analysis, or substance findings of one class. Shares are only within one unit.
- WADA publishes two-way tables only, so the tree never combines three dimensions. Example: a special analysis can be split by sport or by testing authority, but not both. Its testing-authority split covers all sports.
- Where a group's parts come from another table than the group's own total, a grey "difference" bar shows the gap.
  For example, Athletics 2024 is 320 AAF samples in the Sport Report and 319 in the Testing Authority tables.
- The Testing Authority Report prints only the GC/C/IRMS steroid-profile table. The other GC/C/IRMS targets
  (19-norandrosterone, boldenone, formestane, prednisolone) therefore appear as "Other GC/C/IRMS targets (no table by testing authority)".

