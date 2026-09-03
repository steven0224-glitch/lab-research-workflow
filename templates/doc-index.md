# Numbered document map (template)

`00_INDEX.md` is the only file a newcomer must open. It lists the mainline documents, what each owns, which older documents it absorbed, and the reading order.

```
| # | file | owns | absorbed |
|---|---|---|---|
| 01 | 01_literature_analysis.md | key-paper analysis, appendices for adjacent papers | 02, 03, 04 |
| 05 | 05_experiment_plan.md | phase design, hypotheses, success criteria | — |
| 08 | 08_novelty_check.md | claims N1..N4 with verification status | 11 |
| 09 | 09_SOP.md | bench procedure, characterization, ordering | — |
| 09b | 09b_evidence_table.md | anchor index: which claim rests on which source | — |
| 09c | 09c_runsheets.md | RS-0b .. RS-n | — |
| 17 | 17_reagent_ledger.md | reagent judgments, single source of truth | 12 |
| 19 | 19_minimum_risk_config.md | the configuration submitted for approval | — |
| 20 | 20_BOM.md | order table, vendor comparison | — |

Reading order for a newcomer: 19 → 05 → 09 → 17 → 09c.
```

Rules:

1. Numbers are permanent. A retired document keeps its number in the "absorbed" column so old references still resolve.
2. Superseded versions go to `_archive_<date>/`, never deleted. A `.bak-<date>-<reason>` copy is made before any multi-document edit pass.
3. One document is the single source of truth for each kind of fact (reagent status lives in 17 only; other documents link to it).
4. The project status file (injected at session start) carries the decision ledger and the "next" line, so no session starts with "where were we".
