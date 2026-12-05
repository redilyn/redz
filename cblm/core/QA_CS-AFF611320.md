# QA Validation Report: CS-AFF611320 Perform Land Preparation (CBLM)

- **Document reviewed:** `CS-AFF611320_Perform_Land_Preparation_CBLM.docx` (Revision 00, November 2026), with `CS-AFF611320_Perform_Land_Preparation_CLM.docx` and `UC_HANDOFF_Inbred_Rice_Production_Level_II_Perform_Land_Preparation_v1.md`
- **Source:** TESDA Competency Standards, Inbred Rice Production Level II, unit CS-AFF611320 (CS pp. 51–56), plus header and glossary. This is the CS only, with no TR Sections 3–4, so "proposed" hours are legitimate.
- **Method:** cblmbuilder1 Validate mode (validation_checklist.md, read against the Book Layout). Independent checks:
  - full text extraction
  - LibreOffice render to PDF (184 pp)
  - per-page component measurement
  - automated parse of all 154 Self-Check items, with every item and key read by hand
  - Python recomputation of the arithmetic
  - XML scan for the authorship and layout settings
- **CBLM status:** the CBLM was not modified.

## Verdict: PASS WITH MINOR FIXES

**One Major item (Task Sheet 5.2-1 hand-tractor step order) must be fixed before release.** All other findings are Minor. The CBLM is a strong, technically sound draft.

| Metric | Result |
|---|---|
| Checklist score | 87 Pass / 6 Partial / 0 Missing of 93 applicable items (3 N/A: MRA-TP, not Tourism), about 97% |
| PC coverage | **13/13**: verbatim, taught (IS), Self-Checked, Task-Sheet PCC-assessed, and Job-Sheet PCC-assessed |
| Self-Check answer keys | **154/154 checked, 0 wrong** |
| Key balance | A 38 / B 39 / C 39 / D 38. The correct option is the single longest in 30/154 (19%), as the audit claims |
| Register vs document | 154/154 stems and keys match the UC Handoff Section 4 |
| Arithmetic recomputed | 40+ computations (Self-Checks and worked examples): 0 errors |
| Findings | **Critical 0, Major 1, Minor 11** |

## Verified as correct

- **Source alignment**
  - The UC title, code and descriptor are verbatim.
  - The LO titles match the three Elements exactly.
  - All 13 PCs are reproduced verbatim in Module Content and in each LO Summary. The "Safety procedures is followed" anomaly is kept verbatim and flagged.
- **Front matter**
  - The cover is complete.
  - `Developed by:` is a blank rule.
  - The TOC has 46 entries. Spot-checked entries match the rendered pages (front matter roman, body decimal from 1).
  - How to Use frames the material as self-paced and explains the "Did I…?" flow.
  - The **List of Competencies shows all 17 units** (9 basic, 3 common, 5 core), with CS-AFF611320 highlighted. The codes match the CS header.
- **Required Knowledge**
  - All 24 RK items (E1 1.1–1.11, E2 2.1–2.7, E3 3.1–3.6) map to 22 Information Sheets.
  - Combinations and the one split (RK 2.2 into IS 5.2-2 and 5.2-3) are declared and justified.
  - Every LO has 2 or more ISs (10 / 7 / 5).
- **Required Skills**
  - The E1 and E3 skills are all practised in Task Sheets.
  - The E2 Required Skills printed in the CS are a copy of E3. The builder correctly flags this and derives the tillage skills from PC 2.1–2.3 and RoV 8–9.
- **Range of Variables, fully exercised**
  - Tools, materials and equipment.
  - All 6 PPE items.
  - Hand tractor with plow, harrow and leveler (Task Sheets 5.1-1 and 5.2-1, Job Sheet 5-1).
  - Irrigated clearing (Task Sheet 5.1-2) and rainfed clearing (Job Sheet 5-2).
  - All four topographies across IS 5.1-1 and Job Sheets 5-1, 5-2 and 5-3.
  - Dike construction and repair: screens, elevating, sealing, bamboo poles.
  - All three tillage practices.
  - All four monitoring items (Task Sheet 5.2-3).
- **Evidence Guide critical aspects:** all 10 sub-aspects appear in the Task Sheet and Job Sheet procedures and PCCs.
- **IS length**
  - Each IS renders as 3 A4 pages; the Self-Check starts on a new page.
  - Teaching text is roughly 2.1–2.3 pages, which meets the 2-page floor.
  - Every IS has an Image Description, a closing line and References (22/22).
- **Task Sheets, Job Sheets and PCCs**
  - Task Sheets are 2 pp each, Job Sheets 3 pp, and PCCs 1–2 pp.
  - There are 14 PCCs with 322 criteria. Every criterion begins "Did I", and the numbering is sequential.
  - Each Task Sheet is followed directly by its PCC, after all ISs of its LO.
- **Technical spot checks: all correct**
  - PAGASA climate types
  - RA 11058 rights and duties; the fine of up to PHP 100,000 per day
  - PPE free of charge
  - PalayCheck Key Checks 2, 3, 7 and 8 (fallow of at least 30 days)
  - BPI as the PhilGAP crop certifier
  - BAFS as issuer of the PNS
  - RCEF under RA 11203
  - DENR-EMB as lead agency for RA 8749
  - RA 9003 open-burning ban and segregation at source
  - Used oil handled under RA 6969
  - Triple-rinse and puncture of containers
  - Two-stroke fuel mix
  - Trousers worn outside the boots when spraying
  - Black-smoke diagnosis
  - 5S terms
  - The 26-day wet-tillage schedule, which is consistent between IS 5.1-2, IS 5.2-2 and Job Sheet 5-1
- **Layout and authorship**
  - A4 page size, mirrored margins (1691/1190), `evenAndOddHeaders` and `autoHyphenation` are set.
  - There are no direct run fonts and no typed bullets.
  - Sections: roman front matter, then the body starts on an odd page at 1.
  - Footer placeholders are empty.
  - Core properties `author`, `last_modified_by` and `comments` are empty.
  - No QSO, TESDA masthead, tool credit, user path or INCLUDEPICTURE field was found.
- **CLM**
  - US Legal landscape, 0.5" margins, 11 columns.
  - Hours are 19 / 19 / 11 / 30 = 79, consistent with the CBLM.
  - `Prepared by:` is blank.

## Priority Fix List

### MAJOR

**M1. Task Sheet 5.2-1 (Carry Out Wet Tillage Using a Hand Tractor): the hand-tractor safety sequence is out of order.**

The tractor is moved before the safety steps that should come first:
- Steps 7–8 ("Walk the tractor to the paddy in low gear with the plow raised"; "Cross the dike straight on … in low gear") need a running engine. They come before:
  - the clear-zone step (10)
  - the neutral/clutch-disengaged engine start (11)
- Step 9 ("Hitch the moldboard plow") comes after the tractor has already travelled "with the plow raised", which contradicts step 7.
- The guard check is a safety reminder and is assessed in PCC 5.2-1 #9, but it is not a procedure step.

This also makes Internal Audit #15 ("Safety sequencing PASS … in every Task and Job Sheet") inaccurate.

*Fix:* reorder steps 4–13 to:
1. Confirm that the pre-operation check is logged.
2. Hitch the plow with the engine off.
3. Check that the belt and PTO guards are in place.
4. Put on PPE and tuck in loose clothing.
5. Clear people from the path.
6. Start in neutral with the clutch disengaged.
7. Put on the vest and walk the tractor along the road in low gear with the plow raised.
8. Cross the dike straight on at the ramp.
9. Clear the paddy of people except the operator and trainer.
10. Lower the plow and set the depth to 10–15 cm.
11. Engage the clutch gently.

Add a guard-check step so that PCC #9 maps to the procedure. Job Sheet 5-1 (steps 29–33) should also get the hitching and dike-crossing steps, or a reference to Task Sheet 5.2-1. Update Internal Audit #15.

### MINOR

**m1. PPE is put on after the hazard in four sheets.** Move the PPE or plank step to come first in each:
- Task Sheet 5.2-2: step 3 (remove stumps and stones) comes before step 4 (put on PPE).
- Job Sheet 5-1: steps 4–5 (prepare tools, sharpen bolos) come before the gloves and boots at step 10.
- Job Sheet 5-2: step 6 (sharpen bolos) comes before PPE at step 8.
- Task Sheet 5.3-1: step 18 (stand on the plank) comes after repair steps 10–17 near the leveled paddy.

**m2. Hand-tractor fuel and work-rate figures are internally inconsistent and unrealistic.** Harmonise the figures. Realistic full wet preparation with a hand tractor is roughly 30–50 L/ha and 30–60 machine-hours/ha. Have the industry expert confirm the figures and the current custom rates. PHP 4,800–5,600/ha looks low for a full plow, 2× harrow and level package in 2026; it is labelled illustrative, but should be set by the expert.

| Location | Figure given | What it implies |
|---|---|---|
| IS 5.1-7 worked example | 12 L diesel/ha for the whole plow, 2× harrow and level package | 12 L/ha in total |
| IS 5.1-4 | 1 L/h; 2 h to plow 1,000 m² | 20 L/ha for plowing alone |
| IS 5.2-2 | 250 m²/h plowing | about 40 h/ha for plowing alone |
| IS 5.3-3 (own tractor, 0.5 ha) | 12 operator-hours and 10 L for the full preparation | about 24 h/ha in total, well below the IS 5.2-2 plowing rate |

**m3. PCC items with no matching procedure step:**
- PCC 5-2 #1 "Did I walk the paddies from the top down?" The procedure step 1 is "Sketch the three paddies…".
- PCC 5.2-1 #9 (guards); see M1.

Align the wording of the criteria and the steps.

**m4. Two-object PCC criteria.** These criteria name two items in one check. Split them, or reword them to a single observable:
- 5.1-2 #3 (dikes *and* ditch), #11 (trash *and* glass), #18 (burrow, crack *and* low section)
- 5.1-3 #18 (canvass form *and* job order)
- 5.3-3 "lot name and area"
- 5-2 #15 "yoke and harness"

**m5. Task Sheet 5.3-4 Performance Objective** uses "following …" instead of "in accordance with …". It is the only one of 14 objectives that does not use the TESDA format.

**m6. The answer-key sequence is patterned.** In all 22 Self-Checks the keys run in adjacent pairs (for example AADDCCB, CBBAADD, DDCCBBA). Balance is perfect, but the pairing is predictable. Re-sequence the items and update the Handoff register.

**m7. Some distractors are implausible.** Replace these with plausible misconceptions:
- 5.1-7 Q4A "provider's family background"
- 5.1-7 Q7C "color of the tractor"
- 5.2-2 Q7D "Carabaos refuse to work after the morning"
- 5.3-4 Q5C "make the tools heavier"
- 5.2-4 Q4D "gives off no color change after soaking"

**m8. The Internal Audit overstates two items:**
- #15 (see M1).
- #14 says "one observable action per criterion"; see m4.

Correct the entries after fixing.

**m9. Proposed hours (79 h).** The total is realistic for a core rice unit with 22 ISs, 11 Task Sheets and 3 Job Sheets. Excluding the 3–4 weeks of soaking and decomposition calendar time is correct. However:
- 0.75 h per IS plus its 7-item Self-Check is lean for about 2.2 pages of technical text at NC II reading level. 1.0 h is more realistic, which gives about +5.5 h, roughly 85 h in total.
- The basis "time set for each Task Sheet" is not shown anywhere in the CBLM or CLM, so the hours cannot be traced.

State the time per Task Sheet in the Learning Experiences or the CLM, and consider about 85 h. This is a judgment call for the CBC.

**m10. Terminology (IS 5.1-3):** "floating tiller (kuliglig or turtle-type tiller)". In common Philippine usage *kuliglig* usually means the hand tractor or the hand-tractor-drawn cart. Verify the term with an industry expert, or keep only "floating tiller (turtle-type)".

**m11. List of Competencies capitalisation.** UC titles are in sentence case ("Select rice seed variety"), while the CS lists them in title case ("Select Rice Seed Variety"). Match the source capitalisation.

## Notes for industry-expert validation (already flagged by the builder; confirmed appropriate)

- Dike dimensions, plowing depth, waiting periods, the 3-cm levelness check and the 15-m grass-cutter clear zone.
- The PalayCheck 2022 edition wording.
- The PNS/BAFS 141:2019 title and clauses.
- RoV 4.1.1 "Cleaning of dikes and leaves". This is probably a typo for "levees"; the builder's interpretation is reasonable.
- Ear protection and the carabao/four-wheel-tractor context added beyond the RoV.

Only Job Sheet 5-1 and Task Sheet 5.2-1 have the learner operating the RoV hand tractor. That is acceptable, but assessors should make sure ICAT Performance Tests use the hand tractor.

## Checklist Partials (6)

| Item | Partial | Reason |
|---|---|---|
| 30 | PO format | Task Sheet 5.3-4 (m5) |
| 44a | Compound criteria | m4 |
| 54 | Internal Audit accuracy | m8 |
| 63 | PCC ↔ procedure mapping | m3 |
| 69 | Steps sequenced | M1 |
| 70 | Safety/PPE addressed | M1, m1 |

## Fix Log (Rev 01)

- **Applied to:** `CS-AFF611320_Perform_Land_Preparation_CBLM.docx` (Revision No. 01, Date Developed November 2026, file dates 2026-11-29), `CS-AFF611320_Perform_Land_Preparation_CLM.docx`, and `UC_HANDOFF_Inbred_Rice_Production_Level_II_Perform_Land_Preparation_v2.md`. The v2 handoff replaces v1, which was removed from the folder and remains in git history.
- **Method:** the build-script sources were edited, and the documents were rebuilt with `make.sh`, `clm.py` and `handoff.py`. The docx files were not hand-patched. The Rev 00 scripts are backed up in `scratchpad/core320_rev00_backup/`.
- **PC wording:** all 13 PCs are unchanged and verbatim. The authorship fields are still blank.

### Results of the rebuild checks

| Check | Result |
|---|---|
| docx validation (CBLM and CLM) | PASSED |
| Rendered length | 189 pp: 5 front matter, 184 body. Was 184 pp |
| TOC | 46 entries, 0 mismatches against the rendered PDF |
| Arithmetic | 87 computations recomputed in Python, 0 failures |
| Answer keys, recounted from the final docx | A 38 / B 39 / C 38 / D 39. 0 consecutive repeats. The highest letter share is 25.3%. Every Self-Check uses at least 3 letters |
| Handoff register | 154/154 rows match the docx |

### Status of each finding

| Finding | Status | Location / what changed |
|---|---|---|
| **M1** Hand-tractor safety sequence, TS 5.2-1 | **Fixed** | **TS 5.2-1, steps 4–15** now run: logbook check → hitch the plow with the engine off → check the belt guard and other guards (new step; it is the basis for the PCC guard item) → PPE and vest → tuck in loose clothing → clear people from the path → start in neutral with the clutch disengaged → walk in low gear with the plow raised → cross the dike straight on → clear the paddy → lower the plow and set the depth → engage the clutch. The safety reminder now says implements are hitched only with the engine off.<br>**PCC 5.2-1** was re-ordered to match the steps, with 3 new criteria (hitch with the engine off, clear the path, walk with the plow raised): 28 criteria. |
| M1 (Job Sheet 5-1) | **Fixed** | **JS 5-1, steps 30–39** add: hitch the plow with the engine off (with a reference to TS 5.2-1), the guard check, PPE and vest, clear the path, neutral start, walk in low gear with the plow raised, cross the dike straight on at the ramp, clear the paddy, set the depth. The harrow and leveler are also hitched with the engine off (steps 45 and 49).<br>**PCC 5-1** adds hitching, the guard check and dike crossing (36 criteria). |
| M1 / m8 Internal Audit #15 | **Fixed** | The wording now describes the corrected sequence and the PPE/plank-first rule. |
| **m1** PPE or plank after the hazard | **Fixed** | **TS 5.2-2:** PPE is now step 1, before stump removal. PCC 5.2-2 puts boots first and adds "gloves before removing stumps and stones".<br>**JS 5-1:** boots, gloves and hat are now step 4, before tool preparation; the dust mask is step 11, before clearing.<br>**JS 5-2:** boots, gloves and hat are now step 5, before sharpening; the dust mask is step 9, before clearing.<br>**TS 5.3-1:** the plank step is now step 7, before all repair steps, and PCC #8 was moved to match. |
| **m2** Fuel and work-rate figures inconsistent | **Fixed; flagged for expert validation** | One example set is now used throughout: about 1 L diesel per machine-hour; plowing about 500 m²/h; each two-direction harrowing about 1,250 m²/h; leveling about 2,500 m²/h. That gives about 40 machine-hours and 40 L/ha for full wet preparation. Changes by sheet:<br>• IS 5.1-4: 2 h for 1,000 m², stated as about 20 L/ha for plowing alone and about 40 L/ha in total.<br>• IS 5.2-2: worked example 1 + 0.4 + 0.4 + 0.2 = 2.0 machine-hours on 500 m². Self-Check item changed to 1,750 m² ÷ 500 = 3.5 h.<br>• IS 5.1-7: Provider B fuel is now 40 L/ha.<br>• IS 5.3-3: own tractor on 0.5 ha uses 20 h and 20 L. The logbook entry and its Self-Check option were changed to 2.5 h / 2.5 L.<br>All dependent totals were recomputed in `calc_check.py`, and the figures are listed in Assumptions and Flags for the expert. |
| m2 Custom rates | **Fixed; flagged** | **Package rates (IS 5.1-7):** A PHP 8,500/ha, B PHP 7,000/ha plus fuel, C PHP 8,000/ha. Totals are 6,800 / 7,520 / 6,400; A is still the best on-time offer.<br>**Self-Check 5.1-7:** PHP 8,200/ha × 0.6 = PHP 4,920.<br>**IS 5.3-2 closing:** rate PHP 8,500/ha, extra pass PHP 2,000/ha, advance PHP 2,000, deduction PHP 500. Final payment is PHP 4,375.<br>**IS 5.3-3:** service PHP 2,125, total PHP 4,105, PHP 16,420/ha. Own tractor PHP 2,900 vs hired PHP 4,250.<br>All are labelled illustrative, to be confirmed by the industry expert. |
| **m3** PCC with no matching step | **Fixed** | PCC 5-2 #1 is now "Did I sketch the paddies from the top down?", which matches step 1. The PCC 5.2-1 guard criterion now maps to step 6. |
| **m4** Two-object PCC criteria | **Fixed** | **5.1-2:** #3 split into dikes and farm ditch; #11 split into broken glass and other trash; the burrow/crack/low-section criterion reworded to "each dike defect I found".<br>**5.1-3:** #18 split into canvass form and job order copy.<br>**5.3-3:** split into lot name and lot area, with matching steps.<br>**5-2:** yoke and harness split, and the step split to match.<br>Reviewed and kept as single observables: "high and low spots" (one levelness check), "stumps and stones", "edges and corners", "damage type and location" (one log entry). |
| **m5** TS 5.3-4 Performance Objective | **Fixed** | Now reads "…clean the work area and dispose of the wastes in accordance with good housekeeping practices (5S), waste management practices and RA 9003." All 14 objectives use "in accordance with". |
| **m6** Patterned answer keys | **Fixed** | The keys were re-drawn with a seeded constrained sequence (`c_meta.key_sequence`): no consecutive repeats across all 154 items, no ABAB runs, 38 or 39 of each letter, and at least 3 letters per Self-Check. Answer Keys and rationales follow the items, and the handoff register (Section 4) was regenerated. The correct option is the single longest option in 30/154 items (19%), unchanged. |
| **m7** Implausible distractors | **Fixed** | • 5.1-7 "provider's family background" → "The rate per hectare the provider usually charges".<br>• 5.1-7 "color of the tractor" item: all three distractors replaced with "area of the field", "rate per hectare", "location of the field".<br>• 5.2-2 → "The soil becomes too hard for the plow by midday".<br>• 5.3-4 → "To make soil slide off more easily at the next use".<br>• 5.2-4 → "It is light brown and firm but has sunk below the water". |
| **m8** Internal Audit overstatements | **Fixed** | #14 now cites the split criteria and the PCC/step re-check, #15 is rewritten (see M1), and #9 reports adjacency as a computed value. |
| **m9** Proposed hours | **Fixed** | The rate is 1.0 h per IS with its Self-Check (was 0.75). The new total is **83 h**: LO1 21, LO2 20, LO3 12, Job Sheets 30. Per-IS, per-Task-Sheet and per-Job-Sheet times are shown in:<br>• Module Content (Nominal Duration)<br>• each LO Summary (Proposed Hours)<br>• the Learning Experiences rows<br>• the CLM hours column<br>• Assumptions and Flags<br>• handoff Section 2<br>The hours are still marked "proposed, verify against CBC". |
| **m10** "kuliglig" in IS 5.1-3 | **Fixed** | Now reads "floating tiller (turtle-type tiller)". No other occurrence. |
| **m11** List of Competencies capitalisation | **Fixed** | Matched to the CS header exactly: the basic and common units are in sentence case as printed, and the core units 13–17 are in title case ("Select Rice Seed Variety" and so on). |
| Checklist Partials 30, 44a, 54, 63, 69, 70 | **Fixed** | Resolved through M1, m1, m3, m4, m5 and m8 above. |

### Remaining items (not defects; for release or validation)

- **Industry-expert validation is still required for:**
  - the hand-tractor work rates and fuel use
  - custom and extra-pass rates, wages and the diesel price
  - the items already listed in "Notes for industry-expert validation"
- **TS 5.2-1 length:** it now prints on 3 pp, which is within the 3-page ceiling.
- **Hours:** 83 h is a proposal and needs CBC confirmation.
