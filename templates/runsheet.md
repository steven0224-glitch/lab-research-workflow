# Run sheet (template)

```
# RS-<n> <run name>            status: draft | audited | approved | executed
Purpose: one sentence.
Prerequisites: RS-0b stock reconciliation complete · gate G-<k> passed · approval Q<n>
Safety: hazard class per reagent (from the reagent-safety-bom ledger) · PPE · waste route

| step | action | parameter | anchor | check |
|---|---|---|---|---|
| 1 | ... | value + unit | [Author-Year] p.N, quoted phrase | how you know it worked |
| 2 | ... | value + unit | design doc 09 §3.2 (derived, no direct anchor) | ... |

Order constraints: step 3 before step 4 because <reason> (stated explicitly; audits compare values, not sequence).
Stop rules: abort if <observation>; record and continue if <observation>.
Record: fields to log, sample IDs, where the sheet goes when done.
```

Audit mode of the `lab-runsheet-sop` skill reads the sheet and the cited papers together and flags: parameters with no anchor, anchors whose quoted phrase is not found in the source, and steps whose order contradicts the source procedure.
