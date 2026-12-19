# Derived Testing Authority figures: IFs and NADOs

These files are derived from the joined Testing Authority data (`data/ta/joined/`) for the "IFs and NADOs" section of the AAF dashboard ("WADA adverse analytical findings – what the lab data show"). WADA does not print these sums and shares, but each one adds up printed numbers; nothing here is estimated.

## What the data can and cannot say
- An AAF counts for the **testing authority that ordered the test**. WADA publishes neither the athletes' nationality nor substance classes by testing authority, so a NADO's AAFs are not "its country's athletes' AAFs".
- The per-sport tables cover the Olympic sports only (ASOIF and AIOWF/WOF), so a NADO's programme by sport is its **Olympic-sport** programme. Its whole programme (all sports, including non-Olympic ones) comes from the NADO category table and has no sport split.
- Special analyses per testing authority are printed for all sports together (no sport split).

## Groups (editorial decision 2026-12-19)
| Group | Meaning (`who` in `data/ta/joined/ta_sport_wide.csv`) |
|---|---|
| IF | The sport's own international federation (`Own IF`), e.g. World Athletics (AIU), UCI |
| NADO | National anti-doping organisations; from 2019 including NOCs acting as a NADO (`NADO`) |
| Other | NOCs 2013–2016, other federations, the IOC and major event organisers, others (`NOC`, `Other IF`, `Other`) |

Before 2019 WADA does not print the category of each testing authority; it comes from the same year's category tables, so the NADO / Other boundary shifts slightly in 2019 (see `data/ta/joined/data_dictionary.md`). Programme figures use the category tables: "IF" = all ASOIF + AIOWF/WOF members.

**Top NADOs in Athletics:** ranked by Athletics AAFs summed over 2013–2024 (India 379, Russia 176, USA 176, China 162, Kenya 108 from 2017, France 104, South Africa 98, Turkey 67, Italy 52, Germany 48). The dashboard shows the top 10 and lets any NADO with at least one Athletics AAF be selected.

**Urine special tests per 100 urine samples:** special analysis tests on urine (`ta_tests_by_ta.csv`), GnRH, blood steroidal markers and endocrine profile left out, per 100 urine samples of the category table, as on the other dashboards.

## Files
| File | Rows | Content |
|---|---|---|
| `who_by_sport_year.csv` | sport × group × year | `samples`, `ic`, `ooc`, `urine`, `blood_dbs`, `aaf`, `aaf_rate` (AAFs per 100 samples), `ooc_share`, `blood_dbs_share` (%) |
| `who_olympic_by_year.csv` | group × year | The same, summed over all Olympic sports |
| `programmes_by_year.csv` | group (IF, NADO, NOC) × year | Whole programmes from the category tables: `tas` (bodies listed), samples and splits, `aaf`, rates, `urine_special`, `urine_special_per_100` |
| `nado_athletics_rank.csv` | NADO with ≥ 1 Athletics AAF | `aaf`, `samples`, `aaf_rate` in Athletics 2013–2024, `first_year`, `last_year`, `years`, AAFs in the latest year |
| `nado_sport_year.csv` | NADO × Olympic sport × year (same NADOs) | samples, IC/OOC, urine, blood + DBS, AAFs, rates |
| `nado_programme.csv` | NADO × year (same NADOs) | `programme_*` (category table, all sports), `olympic_*` (sum of the per-sport tables), `urine_special`, `tests:<family>` (special analysis tests by family, all sports; families as on the AAF dashboard) |

## Checks (2024)
- Athletics: IF 9,701 samples / 69 AAFs, NADOs 33,018 / 246, Other 1,325 / 4 (319 in all; the Sport Report prints 320).
- India (NADA): whole programme 7,113 / 260; Olympic sports 5,299 / 179; Athletics 1,862 / 76 (rank 1 of 31 sports).
- Whole programmes: 37 Olympic IFs 66,983 samples / 267 AAFs (0.40 per 100); 190 NADOs 212,394 / 1,791 (0.84 per 100).
