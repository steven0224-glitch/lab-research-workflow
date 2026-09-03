# Decision ledger entry (template)

One entry per decision the human makes. Append-only. The ledger lives in the project status file so it is injected at session start.

```
**Q<n> <short title> (<YYYY-MM-DD>)**
Options: (a) ... (b) ... (c) ...
Chosen: (b)
Reason: one or two sentences, in the human's words.
Propagated to: <doc 09 §4.3 (3 sites)> · <doc 05 (2 sites)> · <doc 09c run sheet RS-6 step 4> · <BOM row 7>
Reopen if: the observation or constraint that would make this decision wrong.
```

Rules that made the ledger useful:

1. Options are written before the human answers, with a recommended option first.
2. "Propagated to" is a checklist of every sibling location, filled in only after each edit is verified by re-reading the site. A named line number is not enough; documents move.
3. A decision that changes a number also names the spreadsheet cell and the presentation slide that carry that number.
4. Deferred decisions are entered as "held" with the trigger that reopens them, so they are not silently re-asked.
