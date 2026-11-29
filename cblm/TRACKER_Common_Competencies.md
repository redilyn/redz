# CBLM Tracker: Inbred Rice Production Level II, Common Competencies (Rev 01)

Source: TESDA Competency Standards (CS), Inbred Rice Production Level II. This is a CS document only: no Training Regulation Sections 3–4, so all nominal hours are *proposed, verify against CBC*.
Process: one builder agent per UC (cblmbuilder1, Generate mode), then an independent QA agent per CBLM (Validate mode plus manual checks), then a fix agent per CBLM (Rev 01). Each fix agent logged its fixes in the matching QA report.

| # | Code | Unit of Competency | LOs | Pages (Rev 01) | PC coverage | Proposed hrs | QA findings (Crit/Maj/Min) | Fixed | Answer keys A/B/C/D | Status |
|---|------|--------------------|-----|----------------|-------------|--------------|----------------------------|-------|---------------------|--------|
| 1 | AFF321201 | Apply safety measures in farm operations | 3 | 134 | 12/12 | 24 (was 8) | 0 / 3 / 10 | 13/13 | 35/35/35/35 | Rev 01, ready for expert validation |
| 2 | AFF321202 | Use farm tools and equipment | 3 | 146 | 12/12 | 16 | 0 / 3 / 12 | 15/15 | 36/36/35/35 (was 12/119/9/2) | Rev 01, ready for expert validation |
| 3 | AFF321203 | Perform estimation and basic calculation | 2 | 113 | 9/9 | 24 | 0 / 1 / 8 | 9/9 | 26/26/26/26 | Rev 01, ready for expert validation |

UC handoff files reissued as **v2**, with the Self-Check item registers updated. Any ICAT or Session Plan built from v1 needs a fresh leakage check.

## Key Rev 01 changes
| UC | Change |
|----|--------|
| AFF321201 | Spraying: walk across the wind with the nozzle on the downwind side; this step now comes before spraying. Answer keys balanced and absurd distractors replaced. Hours 8 → 24. JS 1-2 is a 500 m² demo plot. Emergency drill and evacuation now practised; eye rinse comes first. Sprayer filling order fixed. Mask, hat and apron added to PCC 1.2-1. No gloves at the thresher feed. |
| AFF321202 | Answer keys balanced. PCC criteria split into single actions (211 → 262). JS 2-3 adds threshing, winnowing and bagging. Generator speed 3,600/1,800 rpm for 60 Hz. Sickle direction harmonised. One rule on manual vs farm procedure. |
| AFF321203 | 12 Information Sheets expanded with worked examples and common errors (≥2 pages of teaching text). TS 3.2-4 now has five errors. Block C crew and dates consistent. 10% seed allowance applied: total now PHP 50,636.25. JS 3-1 schedule dates added. Full 17-unit List of Competencies. 486 calculations verified, 0 mismatches. |

## Still needs industry expert sign-off
- AFF321201: spraying walk direction, 24 proposed hours, glove use at the thresher, legal citations and local emergency numbers.
- AFF321202: maintenance intervals, generator sizing, pesticide-container disposal, plot sizes, 16 proposed hours, new threshing steps.
- AFF321203: labour rates, prices, seeding and fertilizer rates, 24 proposed hours, reference editions.

## Known display quirk
LibreOffice recomputes page fields when it exports a PDF, and may show wrong numbers in the table of contents. The .docx files are correct: in Word, press **Ctrl+A** then **F9** before printing.

## Errors in the source CS (all 3 units)
- AFF321203 Element 2 PCs are printed 1.1–1.4 (renumbered to 2.1–2.4); PC 2.3 is garbled.
- AFF321202 PC 2.1 is worded as an instruction; tires and brake fluid are listed with no wheeled equipment; "farm implements" is not in the Range of Variables.
- AFF321201: RoV "Agencies contract"; "Feed mixing and feeding" is a livestock item; knowledge items 2.5 and 3.5 are duplicates.
- Glossary item "8) 15) HILLY" is misnumbered. Common unit codes lack the "CS-" prefix. No nominal hours or promulgation date.

## Industry expert validation still needed
Legal citations, maintenance intervals, prices and labour rates (PHP), seeding and fertilizer rates, proposed hours, reference editions.

## Files (cblm/)
For each UC: `*_CBLM.docx`, `*_CLM.docx`, `UC_HANDOFF_*_v2.md`, `QA_<code>.md`.
