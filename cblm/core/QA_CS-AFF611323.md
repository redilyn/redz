# QA Validation Report: CS-AFF611323 Conduct Harvest and Postharvest Operation (CBLM)

- **Document reviewed:** `CS-AFF611323_Conduct_Harvest_and_Postharvest_Operation_CBLM.docx` (Revision 00, November 2026). Companions: `CS-AFF611323_Conduct_Harvest_and_Postharvest_Operation_CLM.docx` and `UC_HANDOFF_Inbred_Rice_Production_Level_II_Conduct_Harvest_and_Postharvest_Operation_v1.md`.
- **Source:** TESDA Competency Standards, Inbred Rice Production Level II, unit CS-AFF611323 (CS pp. 71–77), plus the header and glossary. Only the CS was available (no TR Sections 3–4), so "proposed" hours are legitimate.
- **Method:** cblmbuilder1 Validate mode (validation_checklist.md, read against the Book Layout). Independent checks:
  - full text extraction
  - LibreOffice render to PDF (193 pp; body 188 pp)
  - per-component page measurement
  - automated parse of all 192 Self-Check items, with every stem, option set and key read by hand
  - Python recomputation of every computation in the Information Sheets (IS), Self-Checks, Task Sheets (TS) and Job Sheets (JS)
  - XML scan for authorship and layout settings
  - cross-check of the Section 4 register in the UC Handoff package
- **CBLM status:** the CBLM was not modified.

## Verdict: PASS WITH MINOR FIXES

**Fix the one Major item (conflicting data for "Lot P-3" across the LO 3 and LO 4 sheets) before release.** The other findings are Minor. The CBLM is a thorough, technically sound draft. It is strong on safety and on Philippine practice.

| Metric | Result |
|---|---|
| Checklist score | 89 Pass / 4 Partial / 0 Missing of 93 applicable items (3 N/A: MRA-TP, not Tourism), about 98% |
| PC coverage | **22/22**: verbatim, taught (IS), Self-Checked, practised in a Task Sheet with its PCC, and practised in a Job Sheet with its PCC |
| Self-Check answer keys | **192/192 checked, 0 wrong** |
| Key balance (recounted) | A 48 / B 49 / C 47 / D 48. No Self-Check has more than 3 of one letter, and the longest run of one letter is 3. The correct option is the single longest in 39/192 (20%) and the single shortest in 43/192 (22%), as the audit claims |
| Register vs document | 192/192 stems and keys match the UC Handoff Section 4 |
| Arithmetic recomputed | 45+ computations: 0 substantive errors, 2 rounding or date nits (Minor 3) |
| Findings | **Critical 0, Major 1, Minor 10** |

## Verified as correct

- **Source alignment**
  - The UC title, code and descriptor are verbatim.
  - The four LO titles match the Elements exactly, including the CS's "Complete harvest and post activities".
  - All 22 PCs appear verbatim in Module Content and in each LO Summary.
  - The CS anomalies are reproduced and flagged: "Good Housekeeping in is performed" and the misnumbered RoV item 2.1–2.3.
- **Front matter**
  - The cover is complete, and `Developed by:` is a blank rule.
  - The TOC has 47 entries. Every IS, TS, JS and chapter page number matches the rendered PDF: front matter in roman numerals, body decimal from 1. The body page count is 188, which matches the cached `SECTIONPAGES` value.
  - How to Use frames the material as self-paced and explains the "Did I…?" flow.
  - The **List of Competencies shows all 17 units** (9 basic, 3 common, 5 core) with codes matching the CS header, and No. 17 highlighted.
- **Required Knowledge.** All Required Knowledge (RK) items in E1 (1.1–1.8), E2 (2.1–2.11), E3 (3.1–3.22) and E4 (4.1–4.6) map to the 24 ISs. The duplicates (RA 11058 ×3, PNS 141 ×2, hand signals, recordkeeping) are taught once and then applied, as declared. Every LO has 2 or more ISs (6 / 8 / 7 / 3). See Minor 7 for RK 3.9 and RK 4.5.
- **Required Skills.** All are practised. The combine (TS 8.2-3, supervised), the thresher (TS 8.2-4), field inspection and pre-inspection (TS 8.1-1, 8.1-2), BLOWAF and housekeeping (TS 8.4-1) and recordkeeping (TS 8.4-2) are each covered.
- **Range of Variables, fully exercised**
  - every tool and material
  - the combine, thresher, mechanical dryer and grain cleaner
  - solar drying (JS 8-1) and mechanical drying (TS 8.3-2, JS 8-2, JS 8-3)
  - storage preparation: cleaning, pallets and labels (TS 8.1-3)
  - all three maturity indicators (TS 8.2-1)
  - all 7 PPE items
  - all 7 impurity types (IS 8.3-4, TS 8.3-1)
- **Evidence Guide critical aspects.** Each one appears as procedure steps and PCC lines:
  - pre-inspected machine: TS 8.1-2, JS 8-1 #12, JS 8-2 #9
  - checked maturity: TS 8.2-1, JS 8-1 #4–5, JS 8-3 #4–5
  - operated thresher: TS 8.2-4, JS 8-1, JS 8-3
  - dried grains: TS 8.3-2, all JS
  - cleaned grains: TS 8.3-1, all JS
  - stored grains: TS 8.3-3, all JS
- **IS length**
  - Every IS renders as exactly 3 A4 pages, and the Self-Check with its Answer Key starts on a new page (2 pp).
  - The Image Description falls 12–27 lines into page 3, so teaching text is about 2.05–2.4 pages. This meets the 2-page floor and matches the audit's claimed 2.03–2.37.
  - The thinnest are IS 8.3-5, 8.3-6 and 8.4-3, at 12 lines into page 3. They are adequate but close to the floor.
  - Every IS has 6–10 specific topic subtitles (190 in total), an Image Description, a closing line and References.
- **Task Sheets, Job Sheets and PCCs**
  - Task Sheets are 2 pp each and Job Sheets 3 pp each. PCCs are 1 pp, except the three JS PCCs at 2 pp, which is within the ceiling.
  - Each Task Sheet is followed directly by its PCC.
  - There are 354 PCC criteria, all beginning "Did I". There is no forbidden voice and no "trainee" or "student".
  - Criteria are single actions, with one tolerated exception ("stones and soil").
- **Procedure order.** JS 8-1, 8-2 and 8-3 each run harvest → thresh → (pre-)clean → dry → (final clean) → bag → store → BLOWAF and housekeeping → waste → records, with no missing or out-of-order steps. Machine steps are in the right order:
  - combine: walk-around, horn, start, threshing clutch, then header clutch
  - dryer: blower before burner; heat off 0.5–1 point above target; cool with ambient air; confirm on cooled samples
  - thresher: chock, position upwind, agree the stop-engine signal, start, feed panicles first, release early
- **Safety**
  - No gloves at the thresher feed: IS 8.1-6, 8.2-6 and 8.2-8; TS 8.2-4 steps 1–2 and PCC #6; JS 8-1 and 8-3. Cleaner sheets say the same. Oil-handling gloves are removed before working near machines.
  - Clogs are cleared only with the engine off and the drum stopped.
  - Guards: missing guard means "Do Not Operate".
  - Dryer bin entry requires lockout and a watcher.
  - Furnace: never unattended, spark screen, ash wetted, no gasoline.
  - CO in enclosed sheds is addressed.
  - Hand signals are agreed before machines start, with one signaler per machine, anyone may give "stop", and the operator stops if the signaler is out of sight.
  - PPE is put on in step 1 of every TS and JS, before the hazard.
  - Fumigation is reserved for licensed operators.
- **Technical accuracy (Philippine rice)**
  - Harvest at 80–85% straw-coloured grains, 20–25% MC, about 30 days after heading.
  - Drain 7–10 days before harvest.
  - Dry to about 14% for milling or short storage, ≤13% for longer storage and about 12% for seed.
  - Seed drying air ≤ about 43°C.
  - Thresh and dry within a day.
  - Sun-dry in 2–4 cm layers, turned every 30–60 min.
  - Cool before bagging.
  - Pallets ≥10 cm; wall gaps and 1 m alleys; crosswise stacking; FIFO.
  - Hermetic storage; no road drying (PD 17); RA 6969, RA 9003 and RA 8749 waste rules; DO 198-18.

  All are consistent with IRRI, PhilRice and PhilMech guidance, and doubtful values are honestly flagged for expert validation.
- **Cleaning before drying (judgement: acceptable)**
  - The CS lists PC 3.1 (dry) before 3.2 (clean), but CS PC numbering is not a mandated work sequence.
  - Pre-cleaning before drying is correct industry practice: it improves airflow and dryer capacity and cuts fire risk.
  - The builder still teaches and practises a post-drying "removal of impurities" (PC 3.4) in TS 8.3-3 and all JS, so both CS readings are demonstrated.
  - The choice is declared in Assumptions and Flags, and all PCs remain verbatim.
  - No change needed. One optional addition: tell the assessor in the Flags that either order is accepted.
- **Proposed hours: 88 h, realistic and traceable**
  - Breakdown: LO1 15, LO2 16, LO3 19, LO4 6, JS 32.
  - The knowledge hours (24) equal the IS count; the practice hours (32) equal the TS total. TS 8.3-2 gets about 8 h because a batch takes about 6½ h.
  - The JS hours are given per sheet.
  - The figures are identical in the CLM, the Module Content, the LO Summaries and the Flags, and all are marked "proposed, verify against CBC".
- **Internal Audit: honest.** Every numeric claim I re-measured is true: counts (24 IS / 192 items / 12 TS / 3 JS / 15 PCCs / 354 criteria), key distribution, longest and shortest option shares, page lengths, TOC accuracy, 190 subtitles and authorship. It also discloses the LibreOffice odd-page limitation; the body starts on an even PDF page in LibreOffice, and Word will insert the blank page. Its only overstatement is "PCC single actions PASS" while 10 criteria use "correctly" (Minor 1).
- **Authorship and layout**
  - Core properties `creator`, `lastModifiedBy` and `description` are empty.
  - No QSO, TESDA masthead, tool credit, user path or INCLUDEPICTURE field.
  - Footer placeholders are blank.
  - Page settings are correct: A4 11909×16834, mirrored margins 1691/1190, top/bottom 1500/1400, `evenAndOddHeaders`, `autoHyphenation`, oddPage body section, roman then decimal page numbers.
  - No direct `rFonts` in the body runs.
  - Running heads are correct (odd: UC title; even: qualification).

## Findings

### Major

**M1. Lot P-3 has conflicting data across consecutive sheets** (checklist N.64).
- In LO 1, LO 2, IS 8.2-7, IS 8.3-6, IS 8.4-3 (Example 1), TS 8.4-2 and JS 8-1, plot or lot P-3 (500 m²) yields about **248 kg** fresh, 224.93 kg dried, 5 bags.
- But TS 8.3-1 says "Lot P-3, threshed palay **612 kg**". TS 8.3-2 dries "Lot P-3, **600 kg**", TS 8.3-3 stores "Lot P-3, **544.19 kg**, 11 bags", and the IS 8.4-3 sample drying log reads "Loaded **600 kg**, Lot P-3".
- So a learner following the sequence records 11 bags of P-3 on the stock card in TS 8.3-3, then 5 bags of P-3 in TS 8.4-2.
- This breaks the traceability principle that LO 4 teaches ("the same lot number on the tags and all records"), and the Quality Checkpoint values cannot all be true for one lot.
- **Fix:** rename the LO 3 practice lot (for example "Lot C-1, pooled training-farm palay, 612 kg") in TS 8.3-1, 8.3-2 and 8.3-3 and in the IS 8.4-3 drying-log sample. No number changes are needed.

### Minor

1. **Vague "correctly" in 10 PCC criteria** (checklist I.45).
   - Where: PCC 8.1-1 #7, 8.2-1 #9 and #11, 8.3-1 #17, 8.4-2 #15 and #16, JS 8-1 #37, JS 8-2 #35 and #36, JS 8-3 #34.
   - Fix: tie each to its Quality Checkpoint value, for example "Did I get a maturity index of 85.0%?" or "Did my yield match the Quality Checkpoint value?". The Internal Audit item 10 should then be updated.
2. **Hand-signal descriptions in IS 8.2-8 do not all match ASABE S351.**
   - "Raise equipment" and "Lower equipment" are described as arm forward, palm up or down, moved up or down. As commonly published, S351 uses a circular hand motion at head level (raise) and a circular motion pointing to the ground (lower).
   - The worked example uses "lower equipment" to position the unloading auger, which is not what that signal means.
   - Fix: align the signal table with the S351 text, or drop the "based on ASABE S351" attribution and call it the farm's agreed set. Use the "stop" signal in the worked example.
3. **Two arithmetic or date nits.**
   - SC 8.1-3 item 4: 5 March + 30 days = **4 April**, not "5 April". The key still holds as "about", but use "4 April" or "early April".
   - IS 8.3-6 error table: 224.93 ÷ 500 × 1,000 = 449.86, so write **"450 kg/ha"**, not "449".
   - All other figures recompute exactly: 84.5%, 76.0%, 22.7%, 2.358 kg → 4,716 kg/ha, 1,179/1,300 kg, 2.60%, 88.37, 883.72/116.28, 926.83, 224.93/4,499, 1,208.72/4,835, 125.68/4,189, 65.76, 544.19, 1.96%, 1.71%, 14.13%, 1.25 and 6.4 h, 1.2 points per hour, 12 bags and 96 bags, 20 m², and TS 8.2-1 at 1,190/1,011 grains, 85.0%, 22.9%, 29 days.
4. **No numeric drying-air ceiling for milling grain** (IS 8.3-1, IS 8.3-3, TS 8.3-2). Seed is capped at about 43°C, but milling grain is "as set by the manual". Add an indicative ceiling (commonly about 43–45°C for flatbed dryers; higher for recirculating batch dryers, per manual and PAES), flagged for expert validation.
5. **The IS 8.4-3 sample drying log contradicts its own rule.** The text says to read moisture hourly, but the 11:00 row is missing. Heat is also shut off at 15.1%, which is 1.1 points above target and outside the stated 0.5–1 point rule. Add an 11:00 row and shut off at about 14.8%.
6. **Unverified claims are tested as fact.**
   - SC 8.2-2 item 3 rests on the combine maturity guide of 85–90% straw-coloured grains, which the IS itself marks "verify locally".
   - SC 8.2-3 item 2 tests "Know, Check, Learn" as PalayCheck's three steps.
   - Confirm both with PhilRice and PhilMech sources. Otherwise reword the stems ("According to this Information Sheet…") or replace the items.
7. **Two thin Required Knowledge items** (checklist E.18).
   - RK 3.9 "Machine calibration" is taught only as moisture-meter and scale calibration (IS 8.3-2). Add a short paragraph on checking the dryer thermometer or temperature controller against a reference thermometer, and on cleaner and thresher setting checks.
   - RK 4.5 "Hand Signal" in LO 4 is a single paragraph in IS 8.4-3. This is acceptable, but could cross-reference the IS 8.2-8 signal table explicitly.
8. **The PC Coverage Table maps PC 3.1 ("dried using machines") to JS 8-1.** JS 8-1 uses solar drying, so remove JS 8-1 from the 3.1 row or note it as RoV 4.1 only. TS 8.3-2, JS 8-2 and JS 8-3 already cover PC 3.1 fully.
9. **Seed moisture: the regulatory limit and the storage recommendation are not separated** (IS 8.3-1, IS 8.3-3, JS 8-3). The 12% figure is a good-practice storage target. The current BPI-NSQCS certification maximum may differ (often cited as 14%). State both, and keep the existing flag for expert validation.
10. **TS 8.2-3 PCC does not check the clutch sequence or header position.** The procedure engages the threshing clutch before the header clutch, but neither this nor raising the header before travel or unloading is in the PCC. Add "Did I engage the threshing clutch before the header clutch?"

### Notes (no fix required)

- Module number "8" (sheets 8.x-x) is an assumption and is declared.
- PNS 141:2019 and PD 17 Sec. 23 wording are flagged for verification. This is appropriate, since neither can be checked against the CS alone.
- Several references are n.d. institutional sources, which is declared.
- There is a separate UC Analysis in Handoff Section 1; within the CBLM, the Module Content and LO Summaries carry the extraction.

## Checklist summary (validation_checklist.md)

| Section | Result |
|---|---|
| A Scope and source (1–4d) | 8/8 Pass |
| B CLM (5–10a) | 7/7 Pass (CLM present: US Legal landscape, 11 columns, BC codes from the Sept 2019 list, hours match) |
| C MRA-TP | N/A |
| D Front matter (14–17) | 5/5 Pass |
| E IS (18–24) | 9 Pass, 1 Partial (18: RK 3.9 and RK 4.5 thin) |
| F Self-Check (25–29a) | 8/8 Pass |
| G Task Sheet (30–35a) | 7/7 Pass |
| H Job Sheet (36–40a) | 6/6 Pass (JS 8-1 manual and solar; JS 8-2 combine and mechanical drying for milling; JS 8-3 seed lot at ≤43°C; contingencies include rain and clogs) |
| I PCC (41–46a) | 8 Pass, 1 Partial (45: "correctly") |
| J References (47–49) | 3/3 Pass |
| K Four dimensions (50–53) | 4/4 Pass |
| L Internal Audit (54) | Pass |
| M Per-LO (55–60) | 6/6 Pass |
| N Consistency (61–64) | 3 Pass, 1 Partial (64: Lot P-3 conflict, M1) |
| O Vocabulary (65–67) | 4/4 Pass |
| P Content quality (68–70) | 2 Pass, 1 Partial (68: hand-signal table, milling temperature, unverified items) |
| Q Format (71–73) | 3/3 Pass |
| R Page-fit (74–78) | 5/5 Pass |
| **Total** | **89 Pass / 4 Partial / 0 Missing of 93** |

## Priority Fix List

1. **(Major) M1:** rename the LO 3 practice lot in TS 8.3-1, 8.3-2 and 8.3-3 and in the IS 8.4-3 drying-log sample, so that Lot P-3 data is consistent.
2. **(Minor) 2:** align the IS 8.2-8 hand-signal table (raise and lower) with ASABE S351, and fix the worked example.
3. **(Minor) 1:** replace "correctly" in the 10 PCC criteria with observable values, and update audit item 10.
4. **(Minor) 6:** verify or reword SC 8.2-2 item 3 and SC 8.2-3 item 2.
5. **(Minor) 4 and 9:** add an indicative milling-grain drying-air ceiling, and separate the seed-certification moisture limit from the 12% storage target.
6. **(Minor) 3 and 5:** change "5 April" to "4 April" and "449" to "450 kg/ha"; add the 11:00 log row and shut the heat off at about 14.8%.
7. **(Minor) 7, 8 and 10:** add the calibration paragraph for RK 3.9; correct the PC 3.1 coverage row; add the clutch-sequence PCC line.

## Fix Log (Rev 01)

- **Applied:** 2026-11-29. The CBLM is now Revision No. 01 (cover and footer). It was rebuilt from the source scripts, not hand-patched. The Revision 00 scripts and files are backed up in the session scratchpad (`core323_rev00_backup/`).
- **Companions:** the CLM was regenerated. The UC Handoff was reissued as `UC_HANDOFF_Inbred_Rice_Production_Level_II_Conduct_Harvest_and_Postharvest_Operation_v2.md`, with the register regenerated and a v2 change-log entry. v1 was deleted from the folder and stays in git history.
- **Verification**
  - LibreOffice render: 193 pp (body 188), the same as Rev 00.
  - TOC: all 50 PAGEREF entries match the render.
  - Every IS is 3 pp, every SC with its Answer Key 2 pp, every TS 2 pp, every TS PCC 1 p, and every JS 3 pp with a 2-p PCC.
  - Both docx files pass `validate.py`.
  - Answer keys recounted from the final docx: A 48 / B 49 / C 47 / D 48 (largest share 26%, at most 3 per SC). These are unchanged.
  - Register: 192/192 stems and keys match the docx.
  - All `calc.py` assertions pass, including the new ones for the drying log, the 450 kg/ha value and the heat-off rule.

| # | Finding | Status | Location / change |
|---|---|---|---|
| M1 | Lot P-3 data conflict | **Fixed** | TS 8.3-1, 8.3-2 and 8.3-3 Practice data and the IS 8.4-3 sample drying log now use **Lot C-1** (pooled training-farm palay, 612 kg threshed → 600 kg cleaned → 544.19 kg dried, 11 bags). No figures changed. Lot P-3 remaining occurrences: TS 8.1-1, IS 8.2-7, TS 8.2-1, TS 8.2-2, IS 8.4-2 straw log, IS 8.4-3 Example 1, TS 8.4-2 and JS 8-1. All are consistent at 248 kg / 224.93 kg / 5 bags. A note was added to Assumptions and Flags ("Training-plot scale"). CLM and Handoff had no lot data. |
| 1 | "correctly" in 10 PCC criteria | **Fixed** | Each criterion now states its observable value, for example "Did I compute a maturity index of 85.0%?" and "...the Quality Checkpoint yield (4,835 kg/ha for the expected weights)?". The 10 criteria are PCC 8.1-1 #7 (22 to 25 September), 8.2-1 (85.0%, 22.9%), 8.3-1 (1.96%), 8.4-2 (4,499 kg/ha, 23.07 kg), JS 8-1 (4,499 kg/ha), JS 8-2 (4,835 kg/ha, 141.28 kg) and JS 8-3 (4,189 kg/ha). The tolerated JS 8-1 "stones and soil" line was split into two, so there are 357 criteria. Internal Audit item 10 was rewritten to state that every criterion is a single action with no "correctly". |
| 2 | IS 8.2-8 hand signals vs ASABE S351 | **Fixed** (attribution removed) | The table header and introduction now describe a "sample farm-agreed set", explicitly not copied from ASABE S351. S351 is mentioned only as an example of published standards, and the reference is kept. The worked example now ends with "stop" when the auger is over the trailer. Flags: "validate the raise and lower equipment signals in particular". CLM Technology cell changed to "hand signals (farm-agreed set)". |
| 3 | Date and rounding nits | **Fixed** | SC 8.1-3 item 4 option is now "4 April", and the rationale shows 5 March + 30 days = 4 April (key letter unchanged). IS 8.3-6 common-error table now reads 450 kg/ha, computed as round(224.93 ÷ 500 × 1,000) = 450 and asserted in calc.py. |
| 4 | No milling drying-air ceiling | **Fixed** (flagged) | IS 8.3-1 Drying Requirements adds an indicative ceiling of about 43 to 45°C for a flatbed dryer, higher in some recirculating dryers per the manual and PAES. The same is added to the IS 8.3-3 milling/seed table, TS 8.3-2 step 9 and the TS 8.3-2 Quality Checkpoint (at most about 45°C). Listed in Flags for expert validation. |
| 5 | IS 8.4-3 sample drying log | **Fixed** | Hourly rows 11:00 (18.2%) and 13:00 (15.9%) were added. Heat is now off at 14:00 at 14.8%, which is 0.8 point above target and within the 0.5 to 1 point rule. The cooled reading is 14.0% at 14:30. The text below the log states the shut-off. Averages are computed and asserted in calc.py. |
| 6 | Unverified claims tested as fact | **Fixed** (reworded and flagged) | The stems of SC 8.2-2 item 3 and SC 8.2-3 item 2 now begin "According to this Information Sheet…". Both items are listed in Flags for confirmation against current PhilRice and PhilMech sources. Options and keys are unchanged. |
| 7 | Thin RK 3.9 / RK 4.5 | **Fixed** | IS 8.3-2 gains the subtitle "Checking Machine Settings and Gauges". It covers the dryer thermometer and controller against a reference thermometer (tolerance about 2°C, flagged), thresher and combine drum speed, concave clearance and fan/sieve settings with a test run, and cleaner screens and air shutter, all logged. The IS 8.3-2 objective was broadened to match. RK 4.5: the IS 8.4-3 paragraph "Hand Signals and Communication in Recording" now cross-references the IS 8.2-8 farm-agreed signal set. |
| 8 | PC 3.1 coverage row | **Fixed** | The Coverage Table row for 3.1 now reads "TS 8.3-2; JS 8-2, 8-3" (JS 8-1 removed). The Handoff Section 3 JS 8-1 trace now reads "all E1-E4 PCs except E3-PC1 (solar drying, RoV 4.1)". |
| 9 | Seed moisture: storage target vs certification limit | **Fixed** (flagged) | IS 8.3-1 table, IS 8.3-3 table and JS 8-3 data now distinguish the 12% good-practice storage target from the seed-certification maximum, often cited as 14%, to be verified with the current BPI-NSQCS standard. Added to Flags. |
| 10 | TS 8.2-3 PCC clutch and header | **Fixed** | PCC 8.2-3 adds "Did I engage the threshing clutch before the header clutch?" and "Did I raise the header before travelling to unload?". TS 8.2-3 step 18 now reads "Raise the header and drive to the unloading point…". |
| Opt. | Assessor note on clean/dry order | **Fixed** | Assumptions and Flags ("Sequence of cleaning and drying") now says that assessors accept either order, provided both PCs are demonstrated. |
| Coord. | CLM "STEM Knowledge (Disciplinary)" header duplicated | **Fixed** | In clm.py, header cells are now cleared of the empty default run before the bold run is added, and the overwrite of `runs[0]` was removed. The regenerated CLM contains the heading once. |

**Remaining issues**
- These values are still marked for industry expert validation in Assumptions and Flags:
  - the milling drying-air ceiling of 43 to 45°C
  - the seed-certification moisture limit
  - the dryer thermometer tolerance
  - the farm-agreed raise and lower signals
  - the two reworded Self-Check items
- LibreOffice may omit the odd-page blank before Module Content; Word inserts it. Refresh fields in Word after opening.
