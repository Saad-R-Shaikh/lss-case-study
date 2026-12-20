# The totals matched closely enough. The records didn't.

**Lean Six Sigma (DMAIC) case study: a daily check between two QA and speech-analytics platforms**

A daily reconciliation between a **Speech Analytics engine** (interaction counts) and an **Evaluation system** (AI quality evaluations) took about 45 minutes and only compared daily totals. Gaps were reported as numbers, with no causes. I replaced it with a record-level check that explains every gap, and the check then caught defects the old process could not see.

- **Read the case study:** https://saad-r-shaikh.github.io/lss-case-study/
- **Try the interactive demo:** https://saad-r-shaikh.github.io/lss-case-study/demo.html (fictional company, synthetic data, tick the fixes and watch the gap shrink)

> Confidentiality: the client is described as "a global luggage brand". No client, employer or agent names appear anywhere in this repository. The real tool belongs to my employer and runs on client data, so the demo is rebuilt from scratch with a fictional company and synthetic data.

## Headline results

| Result | Value | Evidence label |
| --- | --- | --- |
| Daily check time | about 45 min before, about 5 min after | Self-reported |
| Time released | about 14 hours a month (40 min x about 21 working days) | Calculated |
| Duplicate evaluations found and removed | 105 (email, 1-10 Nov) | From exports |
| Time-zone share of apparent variance | 62% (daily gap 109 as measured vs 41 after alignment, 1-20 Oct) | From exports |
| Legacy logic reproduced | all 8 legacy pivots matched exactly | From exports |
| QA score effect of the duplicates | one scorecard's month-to-date score 90.13% with duplicates vs 88.35% without | From exports |

## DMAIC in brief

- **Define:** a 45-minute daily check copying between four workbooks and comparing only daily totals. Critical to quality: accurate counts under the same rules on both platforms, every gap explained to record level, the email sent every working day, trustworthy QA scores.
- **Measure:** reproduced the legacy spreadsheet logic exactly, then matched records by ID instead of comparing totals. Measurement-system finding: the two platforms store times 3 hours apart.
- **Analyze:** Pareto of 140 mismatched records (1-7 Nov): duplicate scoring 76 (54%), unmatched chat/SMS IDs 20, time-zone offset 19, new scorecards not ingesting 13, wrong scorecard mapping 10, count-rule mismatch 2. The dominant cause was invisible in totals because it pushed one scorecard up while others went down.
- **Improve:** an offline, single-file browser tool. Nine manual steps became three. Mistake-proofing: unknown names flagged, duplicate IDs counted once, the cause breakdown must add up to the gap, exports missing a required column flagged.
- **Control:** duplicates stopped appearing from 11 Nov, after the defect was escalated with record-level evidence (the data does not show whether the escalation caused it); all 105 were then removed. The checks then caught three more defects (a recurrence, a broken export, a truncated agent name). The check is part of the standard daily process and is used by my backup analyst.

## Constraint

Company systems ruled out API connectors and automation agents, so the tool is a single offline browser file: nothing to install, and data never leaves the machine.

## Future state (a proposal, not a result)

Scheduled data pulls, overnight reconciliation with stored history, statistical control-limit alerts, automatic tickets to the platform owner, and an AI-drafted root-cause note approved by a human.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The full case study with charts and a "how each number was measured" table |
| `demo.html` | Interactive demo on synthetic data (fictional company) |
| `README.md` | This summary |

Tools used: a speech analytics engine, an evaluation system, Excel, browser-based tooling. Methods: DMAIC, Pareto analysis, run charts, measurement-system analysis, mistake-proofing, control plan.
