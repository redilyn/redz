# CBLM Tracker: Inbred Rice Production Level II, Common Competencies

Source: TESDA Competency Standards (CS), Inbred Rice Production Level II. This is a CS document only: no Training Regulation Sections 3–4, so all nominal hours are *proposed*.
Process: one builder agent per UC (cblmbuilder1, Generate mode), then an independent QA agent per CBLM (cblmbuilder1, Validate mode plus manual checks).

| # | Code | Unit of Competency | LOs | Pages | IS / SC / TS / JS / PCC | PC coverage | Proposed hrs | QA verdict | Checklist | Crit / Maj / Min |
|---|------|--------------------|-----|-------|-------------------------|-------------|--------------|------------|-----------|------------------|
| 1 | AFF321201 | Apply safety measures in farm operations | 3 | 133 | 20 / 20 / 9 / 3 / 12 | 12/12 | 8 (QA: too low; 16–24) | PASS WITH MINOR FIXES | 96.8% | 0 / 3 / 10 |
| 2 | AFF321202 | Use farm tools and equipment | 3 | 141 | 19 / 19 / 12 / 3 / 15 | 12/12 | 16 | PASS WITH MINOR FIXES | ~95% | 0 / 3 / 12 |
| 3 | AFF321203 | Perform estimation and basic calculation | 2 | 100 | 13 / 13 / 8 / 3 / 11 | 9/9 | 24 | PASS WITH MINOR FIXES | ~97% | 0 / 1 / 8 |

IS = Information Sheets, SC = Self-Checks with Answer Keys, TS = Task Sheets, JS = Job Sheets, PCC = Performance Criteria Checklists.

## Major findings to fix
| UC | Finding | Fix |
|----|---------|-----|
| AFF321201 | **Safety:** spraying "with the wind behind or beside you" (TS 1.2-1 s17, PCC 1.2-1 #13, JS 1-1 s15) | Walk across the wind, nozzle downwind; move step before spraying; expert to confirm |
| AFF321201 | 77% of Self-Check keys are "B"; absurd wrong options | Spread answers across A–D; use realistic wrong options; reissue handoff register v2 |
| AFF321201 | 8 h can't cover 20 IS / 9 TS / 3 JS; JS 1-2 hand-harvests a full hectare | Re-estimate hours; shrink scenario to a demo plot |
| AFF321202 | 84% of Self-Check keys are "B"; seven Self-Checks all B | Same as above |
| AFF321202 | ~35 compound PCC criteria (internal audit wrongly says PASS) | Split to single-action criteria; correct audit |
| AFF321202 | JS 2-3 skips threshing, winnowing and bagging | Add steps and PCC criteria, or reword scenario |
| AFF321203 | 12 of 13 Information Sheets are thin (~1.6–1.8 pages of content) | Add a worked example or "what can go wrong" to each |

## Notable minor findings
- AFF321202 IS 2.2-2: "3,000 or 3,600 rpm" for 60 Hz. 3,000 rpm gives 50 Hz.
- AFF321203: 219 calculations rechecked, 0 wrong answers. TS 3.2-4 says "four errors" but there are five. The IS 3.1-4 product is shown with a rounding slip. Block C crew and dates conflict between TS 3.1-1 and TS 3.1-3.
- AFF321201: emergency drill and evacuation never practised; sprayer filling order is wrong; no PPE items in PCC 1.2-1; gloves at the thresher feed opening.
- All: compound PCC lines; each internal audit marks everything PASS (unreliable).

## Errors in the source CS (all 3 units)
- AFF321203 Element 2 PCs are printed 1.1–1.4 (renumbered to 2.1–2.4); PC 2.3 is garbled.
- AFF321202 PC 2.1 is worded as an instruction; tires and brake fluid are listed with no wheeled equipment; "farm implements" is not in the Range of Variables.
- AFF321201: RoV "Agencies contract"; "Feed mixing and feeding" is a livestock item; knowledge items 2.5 and 3.5 are duplicates.
- Glossary item "8) 15) HILLY" is misnumbered. Common unit codes lack the "CS-" prefix. No nominal hours or promulgation date.

## Industry expert validation still needed
Legal citations, maintenance intervals, prices and labour rates (PHP), seeding and fertilizer rates, proposed hours, reference editions.

## Files (cblm/)
For each UC: `*_CBLM.docx`, `*_CLM.docx`, `UC_HANDOFF_*.md`, `QA_<code>.md`.
