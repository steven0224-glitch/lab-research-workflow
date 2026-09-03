# Audit round (template)

## Brief to each reviewer (parallel subagents, one role each)

```
Role: <adversarial stance, e.g. "the reviewer who assumes every literature anchor is misquoted">
Read: <list of document paths> and <corpus path or flattened corpus file>
Return a table to <output file path>, not in the message body:
| id | doc:section | finding | evidence (quote + source + page) | severity (Critical/Major/Minor/Info) | proposed edit |
Do not edit documents. Do not repeat findings already in <prior ledger path>.
```

Practical notes: give each reviewer a different role, not a different slice of the document. Keep reagent names and conditions in the files, not in the brief text, so safety filters and truncation do not damage the brief. Ask for the table in a file; a subagent's final message may carry only its last paragraph.

## Adjudication (done by the human, or by a fresh-context reviewer for the human to confirm)

```
| id | evidence grade | verdict | reason | sibling sites to update |
| A3 | verified quote | PROMOTE | ... | 09 §4.3 ×3 · 05 ×2 · 09c RS-6 |
| A4 | inference only | REJECT | contradicts <source>, see quote | — |
| A5 | plausible, no source | HOLD | needs measurement; reopen after pilot | — |
```

Evidence grades used: verified quote (source reread, page cited), consistent with corpus, inference only, contradicted by corpus.

## Landing check

For every PROMOTE, re-read each sibling site after editing and tick it. The meta-review later re-checks these ticks; in this project 56 of 74 promoted edits had landed on first pass, the rest were found by this check.

## Round close

Record: round number, date, reviewer count, findings by severity, promote/reject/hold counts, and the one-line lesson if a class of defect was missed by the previous round (this is what produced the "grep compares values, not order" lesson).
