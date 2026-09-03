> 한국어: [README.ko.md](README.ko.md)

# lab-research-workflow

How one undergraduate wet-lab project was run with Claude Code as the research companion: literature harvest, novelty check, experiment design, run sheets, reagent ordering, and five rounds of audit, all before the first flask was touched.

The project is an amine-based functional-polymer modification study in a university chemical-engineering lab (Sogang University, Chemical & Biological Engineering). **The chemistry is not in this repository.** Targets, reagents, conditions, and results are withheld because a patent filing is planned. What is published is the workflow, the document system, the audit loop, the decision ledger format, and the three Claude Code Skills that ran it.

Sibling repositories: [claude-harness](https://github.com/steven0224-glitch/claude-harness) (the configuration layer this ran on), [review-paper-workflow](https://github.com/steven0224-glitch/review-paper-workflow), [achird](https://github.com/steven0224-glitch/achird), [ustrade-showcase](https://github.com/steven0224-glitch/ustrade-showcase).

## Why publish a workflow without the science

The claim this repository supports is narrow: an undergraduate with no software team can run a literature-to-bench research program to a standard that survives adversarial review, if the AI is treated as a colleague whose work gets audited rather than as an oracle. The evidence for that claim is the process, not the chemistry. Every number below comes from the project's own files.

## Division of labor

| Human (author, advisor, senior lab members) | Claude Code |
|---|---|
| Research question, hypotheses, every design decision (43 logged) | Literature harvest, full-text conversion, per-paper notes |
| Chemistry judgment on audit findings (accept, partial, reject) | Drafting plans, SOPs, run sheets, BOM tables from the notes |
| Lab work, safety sign-off, purchase approval | Consistency checks across sibling documents |
| Cross-model review request (exporting to a second model family) | Adversarial audit rounds with role-split subagents |
| Weekly meeting presentation and Q&A | Meta-review of earlier audits, decision-ledger bookkeeping, Notion sync |

## The workflow, stage by stage

1. **Literature harvest** ([skills/paper-harvest-pipeline](skills/paper-harvest-pipeline/SKILL.md)). A DOI list from a search sweep becomes PDFs (open-access repositories first, then library access, then interlibrary-loan requests for the rest), then Markdown full text, then one `note.md` per paper with key numbers quoted verbatim and their page location. Result: 525 BibTeX entries, 250 PDFs converted to Markdown full text, and 197 paper notes, mirrored into Zotero and an Obsidian vault.
2. **Question-driven research runs.** Each open question got its own dated run folder (10 runs over three weeks): search, evidence dossier, and a short verdict. Later runs cite earlier dossiers instead of re-searching.
3. **Novelty re-verification.** Candidate claims were checked against Web of Science and OpenAlex, and each was tagged as verified-novel, prior-art-found, or residual-variable. A claim that fails here is dropped from the plan, not softened.
4. **Numbered design documents.** A single index file (`00_INDEX.md`) maps twelve mainline documents. Among them: literature analysis, experiment plan, SOP, evidence cross-reference table, run sheets, reagent review ledger, minimum-risk configuration, BOM. Superseded versions move to dated `_archive_*` folders, never deleted. Every decision names the documents it touched.
5. **Reagent safety and BOM** ([skills/reagent-safety-bom](skills/reagent-safety-bom/SKILL.md)). Each reagent gets a hazard status under Korean chemical regulations, a safer-substitute search, a vendor comparison sheet, and a required quantity derived from the run sheets. Output is an order sheet the advisor can approve line by line.
6. **Run sheets** ([skills/lab-runsheet-sop](skills/lab-runsheet-sop/SKILL.md)). Step-by-step sheets where every parameter carries a literature anchor, plus an audit mode that contrasts the sheet against the cited papers and flags steps with no anchor.
7. **Audit loop, five rounds.** Each round: parallel Opus subagents with different adversarial roles read the current documents and return graded findings. Every finding is logged with an evidence grade and then promoted (edit applied to all sibling documents via a checklist) or rejected with a reason. Rounds one to four were internal.
8. **Cross-model review.** The consolidated document was exported to a different model family. Its 12 comments were checked against the actual document state (8 already handled, 2 real, 2 partial), then judged by an Opus reviewer (4 accept, 6 partial, 2 reject). One finding was a genuine critical: two steps in a run sheet were in the wrong order, which four rounds of value-based grepping had missed because grep compares values, not sequence.
9. **Meta-review.** The audits themselves were re-audited: five agents re-judged rounds one to four (8 agree, 4 note, 1 disagree) and checked whether 74 accepted edits had actually landed (56 had; the rest were propagated).
10. **Mechanism feasibility review.** The 470-file corpus was flattened into one 17.7 MB text file and read by four parallel Opus reviewers on four axes. A second pass with a stronger model re-read the cited passages and overturned 5 of the findings, each with the specific quote that contradicted the earlier reading.
11. **Decision ledger.** Forty-three decisions (Q1 to Q43), each recorded as options, chosen option, reason, and the list of document locations updated. See [templates/decision-ledger.md](templates/decision-ledger.md).
12. **Sync and hand-off.** Documents mirrored to Notion for the lab; two presentations (weekly meeting, summer symposium) generated from the same sources; a first-week bench checklist written when the document phase was declared closed.

## Templates

Sanitized, chemistry-free versions of the formats that held the project together:

- [templates/doc-index.md](templates/doc-index.md): the numbered-document map and archive rule.
- [templates/decision-ledger.md](templates/decision-ledger.md): one decision entry.
- [templates/audit-round.md](templates/audit-round.md): one audit round, from brief to promote/reject ledger.
- [templates/runsheet.md](templates/runsheet.md): a run-sheet skeleton with literature anchors.

## Lessons that came out of this project

These are in [claude-harness/lessons](https://github.com/steven0224-glitch/claude-harness/tree/main/lessons) and apply beyond chemistry:

- Value-based consistency checks miss step-order errors. Check sequence explicitly.
- Propagating a decision needs a checklist of every sibling location, not a list of named lines.
- Audit findings need an evidence grade, then a promote-or-reject verdict. An ungraded finding gets re-raised next round.
- A subagent's notification carries only its last message. Anything tabular goes to a file first.

## What is not here

The experiment plan, SOP, run sheets, BOM, evidence tables, research-run dossiers, presentations, and every number that describes the chemistry. The three Skills are published as they ran, with local paths replaced.

## License

MIT, see [LICENSE](LICENSE).
