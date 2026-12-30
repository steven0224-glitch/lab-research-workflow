> 한국어: [README.ko.md](README.ko.md)

# lab-research-workflow

This repository describes how I ran an undergraduate wet-lab project with Claude Code as the research companion. It covers literature harvest, novelty check, experiment design, run sheets, reagent ordering, and five rounds of audit, all done before any lab work started.

The project is an amine-based functional-polymer modification study in a university chemical-engineering lab (Sogang University, Chemical & Biological Engineering). **The chemistry is not in this repository.** Targets, reagents, conditions, and results are withheld because a patent filing is planned. The repository contains the workflow, the document system, the audit loop, the decision ledger format, and the three Claude Code Skills used in it.

Sibling repositories: [claude-harness](https://github.com/steven0224-glitch/claude-harness) (the configuration layer this ran on), [review-paper-workflow](https://github.com/steven0224-glitch/review-paper-workflow), [achird](https://github.com/steven0224-glitch/achird), [ustrade-showcase](https://github.com/steven0224-glitch/ustrade-showcase).

## Why publish a workflow without the science

This repository supports one narrow claim: an undergraduate with no software team can run a literature-to-bench research program to a standard that survives adversarial review, if the AI is treated as a colleague whose work gets audited. The evidence for that claim is the process and does not depend on the chemistry. Every number below comes from the project's own files.

## Division of labor

| Human (author, advisor, senior lab members) | Claude Code |
|---|---|
| Research question, hypotheses, every design decision (43 logged) | Literature harvest, full-text conversion, per-paper notes |
| Chemistry judgment on audit findings (accept, partial, reject) | Drafting plans, SOPs, run sheets, BOM tables from the notes |
| Lab work, safety sign-off, purchase approval | Consistency checks across sibling documents |
| Cross-model review request (exporting to a second model family) | Adversarial audit rounds with role-split subagents |
| Weekly meeting presentation and Q&A | Meta-review of earlier audits, decision-ledger bookkeeping, Notion sync |

## The workflow, stage by stage

1. **Literature harvest** ([skills/paper-harvest-pipeline](skills/paper-harvest-pipeline/SKILL.md)). A DOI list from a search sweep is turned into PDFs (open-access repositories first, then library access, then interlibrary-loan requests for the rest), then Markdown full text, then one `note.md` per paper with key numbers quoted verbatim and their page location. This produced 525 BibTeX entries, 250 PDFs converted to Markdown full text, and 197 paper notes, mirrored into Zotero and an Obsidian vault.
2. **Question-driven research runs.** Each open question got its own dated run folder (10 runs over three weeks) with a search, an evidence dossier, and a short verdict. Later runs cite earlier dossiers instead of re-searching.
3. **Novelty re-verification.** Candidate claims were checked against Web of Science and OpenAlex, and each was tagged as verified-novel, prior-art-found, or residual-variable. Claims that failed here were dropped from the plan and not reworded into softer ones.
4. **Numbered design documents.** A single index file (`00_INDEX.md`) maps twelve mainline documents, including the literature analysis, experiment plan, SOP, evidence cross-reference table, run sheets, reagent review ledger, minimum-risk configuration, and BOM. Superseded versions are never deleted and move to dated `_archive_*` folders. Every decision names the documents it touched.
5. **Reagent safety and BOM** ([skills/reagent-safety-bom](skills/reagent-safety-bom/SKILL.md)). Each reagent gets a hazard status under Korean chemical regulations, a safer-substitute search, a vendor comparison sheet, and a required quantity derived from the run sheets. The output is an order sheet the advisor can approve line by line.
6. **Run sheets** ([skills/lab-runsheet-sop](skills/lab-runsheet-sop/SKILL.md)). These are step-by-step sheets where every parameter carries a literature anchor. An audit mode compares the sheet with the cited papers and flags steps with no anchor.
7. **Audit loop, five rounds.** In each round, parallel Opus subagents with different adversarial roles read the current documents and return graded findings. Every finding is logged with an evidence grade and then promoted (edit applied to all sibling documents via a checklist) or rejected with a reason. Rounds one to four were internal.
8. **Cross-model review.** The consolidated document was exported to a different model family. Its 12 comments were checked against the actual document state (8 already handled, 2 real, 2 partial), then judged by an Opus reviewer (4 accept, 6 partial, 2 reject). One finding was critical: two steps in a run sheet were in the wrong order. Four rounds of value-based grepping had missed it because grep compares values and does not check sequence.
9. **Meta-review.** The audits themselves were re-audited. Five agents re-judged rounds one to four (8 agree, 4 note, 1 disagree) and checked whether 74 accepted edits had actually been applied. Of these, 56 had been, and the rest were then propagated.
10. **Mechanism feasibility review.** The 470-file corpus was flattened into one 17.7 MB text file and read by four parallel Opus reviewers on four axes. A second pass with a stronger model re-read the cited passages and overturned 5 of the findings, each with the specific quote that contradicted the earlier reading.
11. **Decision ledger.** Each of the forty-three decisions (Q1 to Q43) is recorded with its options, the chosen option, the reason, and the list of document locations updated. See [templates/decision-ledger.md](templates/decision-ledger.md).
12. **Sync and hand-off.** Documents were mirrored to Notion for the lab. Two presentations (weekly meeting, summer symposium) were generated from the same sources, and a first-week bench checklist was written when the document phase was declared closed.

## Templates

These are sanitized versions of the formats used in the project, with the chemistry removed:

- [templates/doc-index.md](templates/doc-index.md): the numbered-document map and archive rule.
- [templates/decision-ledger.md](templates/decision-ledger.md): one decision entry.
- [templates/audit-round.md](templates/audit-round.md): one audit round, from brief to promote/reject ledger.
- [templates/runsheet.md](templates/runsheet.md): a run-sheet skeleton with literature anchors.

## Lessons that came out of this project

These are in [claude-harness/lessons](https://github.com/steven0224-glitch/claude-harness/tree/main/lessons) and also apply outside chemistry:

- Value-based consistency checks miss step-order errors, so sequence has to be checked explicitly.
- Propagating a decision needs a checklist of every sibling location. A list of named lines is not enough.
- Audit findings need an evidence grade and then a promote-or-reject verdict. An ungraded finding gets re-raised next round.
- A subagent's notification carries only its last message, so anything tabular should go to a file first.

## What is not here

The experiment plan, SOP, run sheets, BOM, evidence tables, research-run dossiers, presentations, and every number that describes the chemistry are left out. The three Skills have been updated to the current procedure, with local paths, reagent names and lab identifiers removed.

## License

MIT, see [LICENSE](LICENSE).
