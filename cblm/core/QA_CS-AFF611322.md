# QA Validation Report: CS-AFF611322 Care and Maintain Rice Crops (CBLM)

- **Document reviewed:** `CS-AFF611322_Care_and_Maintain_Rice_Crops_CBLM.docx` (228 rendered pages; front matter i–v, body 1–223)
- **Companions checked:** `CS-AFF611322_Care_and_Maintain_Rice_Crops_CLM.docx`, `UC_HANDOFF_Inbred_Rice_Production_Level_II_Care_and_Maintain_Rice_Crops_v1.md` (stage `complete`, v1)
- **Source:** TESDA Competency Standards, Inbred Rice Production Level II, CS-AFF611322 (pp. 63–70), plus the qualification header and glossary. CS only (no TR Sections 3–4), so the hours are legitimately "proposed".
- **Method:** cblmbuilder1 Validate mode (78-item checklist plus sub-items, authorship gate, book-layout audit). I also ran these independent checks: rendered the document to PDF with LibreOffice and measured page spans; parsed every Self-Check and Answer Key from the docx text; recomputed the arithmetic in Python; compared each PC with the source text; read the teaching text, Task Sheets, Job Sheets and PCCs.
- **Reviewer stance:** independent; the reviewer did not write the document. The CBLM was not modified.

## Verdict: PASS WITH MINOR FIXES

The CBLM is accurate, complete and safe. All 28 PCs are verbatim, and each is both taught and assessed. Pesticide-safety teaching meets every required point. No arithmetic error was found in 52 recomputed calculations. Nothing blocks use. The fixes are mostly about Self-Check item quality (duplicate distractors and a predictable key pattern) and one legal attribution that goes too far.

| Measure | Result |
|---|---|
| Checklist score | 86 Pass / 5 Partial / 0 Missing of 91 applicable items (94.5%); section C (MRA-TP) N/A, not Tourism |
| PC coverage | **28 / 28** verbatim; 28/28 taught (IS) and assessed (Self-Check + TS/JS PCC) |
| Severity counts | **Critical 0 · Major 2 · Minor 8** |
| Self-Check items | 192 (27 Self-Checks × 7–8); all MCQ, 4 options, one key; **all 192 keys checked: 0 wrong keys** |
| Key distribution (recounted from the docx) | A 48 · B 48 · C 48 · D 48. This matches the builder's claim, but see Major-1 on sequence predictability |
| Arithmetic | 52 calculations recomputed (fertilizer, calibration, dilution, pump, water, damage %, costs, dates): **0 mismatches** |
| IS length | Every IS spans 3 rendered pages from banner to Self-Check (floor 2 met, ceiling 4 not exceeded) |
| Authorship / layout | PASS: blank `Developed by`, empty footer placeholders, empty core properties, no masthead or tool credit, A4 mirrored margins 1691/1190, odd/even running heads, SECTIONPAGES cache 223 = real body page count, TOC offsets verified |

## Priority Fix List (top findings)

| # | Severity | Location | Finding | Fix |
|---|---|---|---|---|
| 1 | **Major** | Self-Checks, all LOs (see list below) | **Duplicate-meaning distractors and a predictable key pattern.** (a) 10 items have two distractors that say the same thing, one being a padded copy of the other. Examples: 7.4-1 Q1 A/D (both "Deadhearts…"); 7.4-3 Q3 A/D (both "At the milk stage…"); 7.4-3 Q6 A/D (both scarecrows); 7.4-6 Q2 A/D (both "Importing new predators…"); 7.5-1 Q3 A/D (both "Burn it…"), Q4 B/C (both "Poured on the dike…"), Q7 A/C (both "Left on the dike…"); 7.3-2 Q6 B/C; 7.3-3 Q6 B/C; 7.5-3 Q4 A/D. A test-wise learner removes both, so each of these works as a 2-option item. (b) Padding distractors to defeat the longest-answer cue created the opposite cue: the key is the single shortest option in only 18/192 items (9%, against 25% expected). (c) In the whole 192-item sequence no letter ever repeats twice in a row, which has a near-zero chance at random, and ascending runs (ABCD, BCDA, …) occur 30 times against about 7 expected. Internal Audit item 7 reports "PASS… option length gives no clue" and does not disclose (b) or (c). | Rewrite one distractor in each of the 10 items as a different plausible misconception. Re-seed the keys so that adjacent repeats occur at a normal rate and no cyclic runs remain. Let the key be the shortest option in about a quarter of items. Correct Internal Audit item 7 to report these measures. |
| 2 | **Major** | IS 7.4-7, sub-topic "PNS 141:2019, RA 11058 and RA 6969 for Pesticides", last sentence | "Under both laws, children, pregnant and breastfeeding women and untrained persons must not handle pesticides." Neither RA 11058 nor RA 6969 says this in those terms (RA 6969 regulates toxic substances and hazardous wastes; RA 11058 is general OSH). The rule comes from label/FPA guidance, the FAO/WHO International Code of Conduct, and OSH good practice. Teaching a wrong legal basis can mislead learners and assessors. | Change to: "Following the label, FPA guidance and the FAO/WHO Code of Conduct, and as part of the employer's OSH duty under RA 11058, children, pregnant and breastfeeding women and untrained persons must not handle pesticides." Have the plant protection or legal staff confirm. |
| 3 | Minor | IS 7.3-3, "The Four Strategies" and "Irrigation and Flooding" | Inconsistent window for continuous flooding. The text says "flooding … from panicle initiation to flowering". The AWD rule in the same IS, SC 7.3-3 Q2 and JS 7-2 steps 19–20 say "one week before heading to one week after flowering" (IRRI safe-AWD rule). PI comes about 3 weeks before heading, so the learner gets two different instructions for the PI-to-heading window. | Harmonize on the safe-AWD wording, e.g., "shallow flooding from one week before heading to one week after flowering; avoid any water stress from PI onward (keep AWD within the −15 cm threshold)". |
| 4 | Minor | Task Sheet 7.1-2 / PCC 7.1-2 | IS 7.1-2 teaches measuring the effective swath width and marking swaths, but the calibration Task Sheet has no step to measure the swath at nozzle height, and no matching PCC item. | Add the step "Measure the effective swath width on dry ground at about 50 cm nozzle height" after step 6, and add "Did I measure the effective swath width?" to the PCC. |
| 5 | Minor | PCC 7-2 item 9; PCC 7-1 item 24 | PCC 7-2 asks "Did I refuel with the engine off and cool?" but no JS 7-2 procedure step tells the learner to refuel (step 7 only says "check… fuel"). PCC 7-1 item 24 uses the vague word "properly" ("dispose of the empty bag properly"). | Add the step "Refuel with the engine off and cool, away from flames" to JS 7-2. Reword PCC 7-1 item 24 to "Did I fold the empty bag for recycling or close and store the opened bag?" |

### Other Minor findings

6. **Compound procedure steps** (checklist 33): JS 7-3 step 1 ("Sample 20 hills … and count tillers, pests, natural enemies and damaged tillers"), step 19 ("Half-fill the tank, premix through the strainer and top up"), step 23 ("Remove the PPE, gloves last, and wash"); TS 7.1-3 step 17 (removes 5 items in one step). Split them into single-action steps. JS 7-3 step 19 matters most because it repeats the safety-critical mixing order.
7. **Generic subtitle** (checklist 20b): IS 7.2-4 opens with "Introduction to Nutrient Diagnostic Support Tools". The content is substantive, but the skill forbids "Introduction" labels. Rename to "Purpose of Nutrient Diagnostic Support Tools".
8. **Multi-object PCC criteria** (checklist 44a): a few record items chain 3–4 objects, e.g., "Did I record the date, plot, stage and weather?", "Did I record the RCM fertilizer kinds, amounts and timing?", "Did I record the product, grade and amount?". They are acceptable as one recording action, but split them if strict single-object criteria are required.
9. **Internal Audit honesty**: the audit is accurate except item 7 (see Major-1). Its other counts were confirmed: 27 IS, 17 TS, 20 PCCs, 388 "Did I" criteria, 192 items at 48 per letter, 48/192 single-longest key, 228 pages.
10. **TS 7.1-3 / PCC 7.1-3**: the PCC checks the respirator seal and gloves-last. It has no item for putting on goggles and hat, or for following the clothing → apron → respirator → goggles/hat → gloves order (procedure steps 9–13). Consider adding "Did I put on the PPE in the order clothing, apron, respirator, goggles, gloves last?"

## Verification details

### 1. PC parity (28/28)
All 28 PCs were compared word for word with the CS text: E1 1.1–1.4, E2 2.1–2.9, E3 3.1–3.5, E4 4.1–4.6, E5 5.1–5.4. Source grammar errors ("Safety procedures is followed", "Water needs is assessed", "manufacturers manual") are kept verbatim and declared in Assumptions and Flags. The Module Content, the LO Summary tables, the CLM and the Handoff Section 1 all carry the same 28 PCs.

- **Taught and assessed:** the Handoff PC coverage table maps each PC to an IS, a Self-Check, a TS and a JS. I spot-checked the mappings against the document, and every mapped sheet exists and contains the content. PC 2.1 (soil sampling) has no Job Sheet, but the Evidence Guide does not require one; it is assessed in TS 7.2-1/PCC.
- **LO titles = Element titles:** "Conduct preparatory activities", "Conduct nutrient management", "Perform water management", "Apply Integrated Pest Management", "Conduct post activities". All exact.

### 2. Required Knowledge, Required Skills, Range of Variables
- **Required Knowledge:** all items appear as IS topics. Declared combinations are listed in Assumptions and Flags (e.g., RK 4.4 + 4.5 → IS 7.4-2; 4.6 + 4.7 → IS 7.4-5). The IS split (RK 2.6 → IS 7.2-4 / 7.2-5) is declared in the outline and under both IS titles.
- **Required Skills:** all covered, including calibration, AESA, the water-level instrument and "applying right kind and dosage of pesticides" (dilution computed, practised with water only).
- **Range of Variables:** covered.
  - Tools: NDST, observation well, meter stick, catching net, killing bottles, rat bait.
  - Materials: fertilizer, bags, fuel, engine oil, insect traps, herbicides, molluscicides, rodenticides, fungicides, insecticides.
  - Equipment: water pump, sprayer.
  - Nutrient diagnostic support tools: MOET, LCC, RCM.
  - Fertilizer kinds: organic and inorganic. Computation: ratio-proportion and simple computation.
  - Water resources: NIA, deep well, creek, river, rain. Climate: wet and dry.
  - Water strategies: all four. Pests: insects, weeds, rats and birds, GAS, nematodes. Diseases: fungal, bacterial, viral.
  - IPM strategies: all four. Crop damages: covered.

### 3. Evidence Guide critical aspects
Every critical aspect 1.1.1–1.1.6, 1.2.1–1.2.3 and 1.3.1–1.3.6 appears as observable PCC criteria in JS 7-1 (nutrients), JS 7-2 (water) and JS 7-3 (IPM), and in the matching Task Sheets. Resource Implications (PTD area, storage, tools, PalayCheck manual, PPE) are reflected in the Conditions rows. JS 7-3 (an owner who wants to spray, several pests, rats next to a creek) supplies the contingency and job/role-environment dimensions.

### 4. Self-Checks and Answer Keys
- I recounted from the docx, not the register: 192 items, A/B/C/D = 48 each, every Self-Check uses all four letters, and option counts are all 4.
- I checked all 192 keys against the IS content and technical sources: **0 incorrect keys**. All rationales are one sentence and consistent with the key.
- Distractor quality: most are plausible misconceptions. The exceptions are the 10 duplicate-meaning items in Major-1. The near-duplicates on computation items (e.g., 30/300/3,000 L/ha) are deliberate error-based distractors and are fine.
- Sequence predictability: see Major-1(c).

### 5. Pesticide safety (critical): PASS
| Requirement | Evidence |
|---|---|
| PPE before mixing | TS 7.4-4 step 6 comes before steps 7–12; Safety Reminder "Wear the full PPE … before measuring or mixing"; JS 7-3 step 18 comes before step 19; PCC 7-3 item 15 |
| Label reading | IS 7.4-7 (rate, PPE, REI, PHI, first aid, FPA reg. no., toxicity bands); TS 7.1-3 step 1; TS 7.4-4 step 1 |
| Across the wind, nozzle downwind, moving upwind | IS 7.4-7; TS 7.4-4 steps 15–18; PCC 7.4-4 items 18–19; SC 7.4-7 Q4 |
| Half-fill → premix via strainer → top up | IS 7.4-7; TS 7.4-4 steps 7–12; SC 7.4-7 Q3; PCC items 13–16 |
| Triple rinse, puncture, store for collection | IS 7.1-4, 7.4-7, 7.5-1; TS 7.5-2 steps 8–10; SC 7.1-4 Q6, 7.4-7 Q6 |
| Re-entry and pre-harvest intervals | IS 7.4-7; warning sign steps; PCC 7.4-4 item 24 |
| Water-only practice | Stated in How to Use, IS 7.1-2, 7.4-7, every spraying TS/JS; "non-toxic practice bait" for rodents in JS 7-3 |
| No brand names | Scanned for common PH product and a.i. names (e.g., carbofuran, cypermethrin, butachlor, niclosamide, zinc phosphide, bromadiolone, ®/™): **none found** |
| Extras | Excluded persons; poisoning signs and first aid (no milk or coconut oil); no mouth-blowing of nozzles; dedicated measuring cup; mix away from water; FPA toxicity colour bands correct (red I, yellow II, blue III, green IV) |

### 6. Technical accuracy (Philippine rice)
- **Nutrients:**
  - LCC: youngest fully expanded leaf, shade with the body, 10 hills, 6-of-10 rule, critical value 4 for transplanted inbreds, start 14 DAT (21 DAS for direct seeding), every 7–10 days to flowering, 23 kg N/ha in the WS and 35 kg N/ha in the DS. This is consistent with IRRI real-time N guidance.
  - MOET: principle, set-up and interpretation correct; it correctly says MOET does not give rates.
  - RCM: correctly described as a DA–IRRI free advisory service.
  - Grades, P₂O₅/K₂O convention, ammonium sulfate 21% N / about 24% S: correct.
  - PI about 60–65 days before maturity: acceptable.
- **Water:**
  - Safe AWD at −15 cm, irrigate to about 5 cm, observation well 20 cm in the soil and 10 cm above with the soil removed, about 15–30% water saving: correct (IRRI/PhilRice).
  - RA 10969 (≤ 8 ha) and RA 9275: correct.
  - Suction lift about 6–7 m: correct.
  - The internal inconsistency on the flooding window is Minor-3.
- **IPM:**
  - Disease triangle, BLB, blast, sheath blight sclerotia, tungro/GLH and grassy stunt (viral): correct.
  - Resurgence and the conservation of natural enemies: correct. AESA convention (pests left, NEs right): correct.
  - GAS: shallow water ≤ 2 cm for the first 2 weeks; handpicking, screens, stakes: correct.
  - Root-knot nematode hook-shaped galls: correct.
- **Rodents:** community-wide action, synchronous planting, narrow (about 30 cm) dikes, burrow destruction, the Trap Barrier System, and early-crop baiting only in bait stations with FPA-registered rodenticides as the agriculture office advises. Consistent with ecologically-based rodent management.
- **Legal:**
  - RA 11058 / DO 198-18 (free PPE, right to refuse): correct.
  - RA 6969 (DENR-EMB, hazardous wastes): correct.
  - PD 1144 (FPA) and RA 9003 (segregation at source, LGU/MRF): correct.
  - The attribution in Major-2 is the exception.
- **Unverifiable or flagged by the builder** (left for industry-expert validation): KASAKALIKASAN reference, exact PNS/BAFS 141:2019 edition, local action thresholds, assumed fertilizer prices. These are declared appropriately.

### 7. Arithmetic (Python, 52 checks, 0 mismatches)
| Area | Calculations rechecked |
|---|---|
| Calibration | 2.4 L/100 m² → 240 L/ha → 15 tanks → 12 L per 500 m²; 1 L/ha label rate → 66.7 mL per tank, 50 mL per plot |
| Fertilizer broadcasting and pump | 26 scoops; pump 200 L/40 s = 5 L/s = 300 L/min; 25 m³ → 83 min; 20,000 L → 67 min |
| Fertilizer, Example 1 | 90-30-30: 214.3 kg of 14-14-14 + 130.4 kg urea; plot 10.7 / 6.5 / 3.26 kg |
| Fertilizer, Example 2 | 150 kg of 16-20-0 (24 kg N) + 50 kg of 0-0-60 + 143.5 kg urea; plot 7.5 / 2.5 / 7.2 kg |
| Fertilizer, Example 3 and LCC dose | RCM example 10 kg / 5 kg and 74-28-28; LCC 23 kg N → 50 kg urea → 2.5 kg per plot |
| Compost and costs | Compost 24 kg N, about 8 kg available; option costs PHP 11,460 vs 10,791 (difference PHP 668); PHP 69.6 per kg N |
| Water | Dilution 22.5 mL; 1 mm/ha = 10 m³; 50 ÷ 8 = 6.25 days; 50 ÷ 9 = 5.6 days; average 4 cm |
| Damage percentages | Deadhearts 4.5% and 5.1%; whiteheads 2.4%; incidence 30%; NE:pest ratio 0.6 |
| Other | Fuel PHP 180; JS 7-1 urea 2.5 kg; JS 7-1 date 25 June → 17 July = 22 DAT |

### 7a. Procedures (Task Sheets and Job Sheets)
All 17 Task Sheets and 3 Job Sheets have the six components, a Performance Objective in the TESDA format, and numbered steps in a workable order. Each runs 2 rendered pages and each PCC 1–2 pages. The procedures can be done on a 500 m² plot. The exceptions are Minor-4, Minor-5 and Minor-6.

### 8. Hours (96 h proposed)
LO1 10 h + LO2 24 h + LO3 12 h + LO4 26 h + LO5 6 h + Job Sheets 18 h = 96 h. This is identical in the Module Content, the LO Summary rows, the CLM column and Assumptions and Flags, and is labelled "proposed; verify against the CBC". It is realistic: 27 ISs at about 40–45 min each (about 20 h), 17 TSs at about 2–3 h (about 40 h) and 3 JSs (18 h), with the rest for repeated field visits. The basis is stated, so the figure is traceable. Note that the LCC, AWD and AESA tasks run over several weeks of crop calendar; the hours are contact hours, and the How-to section says so.

### 9. Front matter and List of Competencies
- **Cover:** sector, qualification and level, UC title, code, module title, date, revision, and a blank `Developed by`.
- **Front matter:** TOC; How to Use (self-paced framing, "Did I…?" flow, water-only rule); List of Competencies.
- **List of Competencies:** all **17 units**: 9 BC (400311210–400311218), 3 Common (AFF321201–203) and 5 Core (CS-AFF611319–323). Codes and titles match the CS header, and the current unit is highlighted.
- **Module Content:** descriptor verbatim, duration, prerequisite, LO summary, assessment criteria.
- The module numbering (7.x) is explained in Assumptions and Flags.

### 10. CLM and Handoff
- **CLM:** US Legal landscape, 0.5" margins, 11 columns in the correct order, `Prepared by` blank, author property empty. 21CS uses Sept 2019 BC titles and codes, mapped selectively (not force-listed). Hours column total 96.
- **Handoff:** stage `complete`; Section 4 register present; PC IDs E1-PC1 … E5-PC4.

## Checklist Partials (5)
20b (generic "Introduction" subtitle), 33 (compound steps in JS 7-3/TS 7.1-3), 44a (multi-object record criteria), 45 ("properly" in PCC 7-1 #24), 63 (PCC 7-2 #9 refuel with no procedure step). Major-1 (distractor and key-sequence quality) and Major-2 (legal attribution) affect content quality (P68) and Self-Check validity. They are scored under F/P as Pass-with-defect because no checklist item states them directly. They are the priority fixes.

## Fix Log (Rev 01)

Applied 2026-11-29 to `CS-AFF611322_Care_and_Maintain_Rice_Crops_CBLM.docx` (Revision No. 01) by editing the build sources and rebuilding; the docx was not hand-patched. Handoff reissued as `UC_HANDOFF_Inbred_Rice_Production_Level_II_Care_and_Maintain_Rice_Crops_v2.md` (v1 removed from the folder; it remains in git history). The CLM was rebuilt and compared: its text is unchanged by these fixes, so the CLM file was not replaced. PC wording is unchanged; authorship fields stay blank; dates 2026-11-29.

| # | Severity | Finding | Status | Location / what changed |
|---|---|---|---|---|
| 1a | Major | Near-duplicate distractors | **Fixed** | One distractor rewritten as a different misconception in all 10 listed items: SC 7.4-1 Q1, 7.4-3 Q3, 7.4-3 Q6, 7.4-6 Q2, 7.5-1 Q3, Q4, Q7, 7.3-2 Q6, 7.3-3 Q6, 7.5-3 Q4. Three more found on a re-scan and fixed: SC 7.1-1 Q2 (two mixed lists both with "observation well"), 7.1-4 Q6 (two "wash and reuse" options), 7.5-2 Q7 (two "beside the engine" options); 7.2-2 Q5 B also rewritten (it was a second "one sampling unit" option). The pairs left after the re-scan are a key and its opposite (e.g., higher/lower, red/green band), which is intended. |
| 1b | Major | Length cue (key shortest in 9%) | **Fixed** | Correct options shortened or distractors lengthened in 31 items. Final docx: key is the single shortest in **51/192 (26.6%)** and the single longest in **48/192 (25.0%)**. |
| 1c | Major | Predictable key sequence | **Fixed** | Keys are now a seeded random permutation of 48 × A/B/C/D (`loader.py`, seed 150293). Final docx: A 48 · B 48 · C 48 · D 48 (25% each); **44 adjacent repeats** (about 48 expected by chance, previously 0); **2 cyclic ABCD-type runs** (about 3 expected, previously 30); longest run of one letter 3; 20 of 27 Self-Checks use all four letters and the other 7 use three. Answer Keys and the Handoff Section 4 register were regenerated from the same data and recounted from the final docx. |
| 1d | Major | Internal Audit item 7 overstated | **Fixed** | Internal Audit Result, item 7 "Self-Check key balance (measured)" now reports the measured key distribution, shortest/longest-key counts, adjacent repeats, ABCD runs and the Self-Checks using three letters. The matching Assumptions and Flags line was rewritten too. |
| 2 | Major | IS 7.4-7 legal attribution | **Fixed, flagged for validation** | IS 7.4-7, sub-topic "PNS 141:2019, RA 11058 and RA 6969 for Pesticides", last sentence: the rule is now attributed to the product label, FPA guidance, the FAO/WHO International Code of Conduct on Pesticide Management and the employer's OSH duty under RA 11058, not to RA 11058 or RA 6969 themselves. A new Assumptions and Flags entry and the Handoff v2 validation list ask plant protection or legal staff to confirm it. |
| 3 | Minor | Flooding window inconsistent | **Fixed** | IS 7.3-3 "The Four Strategies" and "Irrigation and Flooding", and the IS 7.3-2 stage list, now use the safe-AWD wording: shallow flooding from one week before heading to one week after flowering, with no water stress from PI onward (AWD within −15 cm). This matches SC 7.3-3 Q2 and JS 7-2. |
| 4 | Minor | No swath-width step in TS 7.1-2 | **Fixed** | TS 7.1-2: new step 7 "Measure the effective swath width on dry ground at about 50 cm nozzle height." ("Repeat steps 9 to 12" renumbered to match). PCC 7.1-2: new criterion "Did I measure the effective swath width?" |
| 5a | Minor | PCC 7-2 #9 refuel with no procedure step | **Fixed** | JS 7-2: old step 7 split into four steps (pump guard, engine oil, fuel), and new step 10 "Refuel with the engine off and cool, away from flames." |
| 5b | Minor | "properly" in PCC 7-1 #24 | **Fixed** | Now reads "Did I fold the empty bag for recycling or close and store the opened bag?" |
| 6 | Minor | Compound procedure steps | **Fixed** | JS 7-3 step 1 split into 5 steps (plus the 10-sweep step into 2); step 19 split into half-fill, premix, pour through the strainer, top up; step 23 split into wash gloves, remove the rest of the PPE, remove gloves last, wash hands and face. TS 7.1-3 step 17 split into 6 single-item removal steps (and "Put on the goggles and hat" into 2). New PCC 7-3 criterion: "Did I top up the tank after adding the premix?" |
| 7 | Minor | Generic "Introduction" subtitle | **Fixed** | IS 7.2-4 first subtitle renamed "Purpose of Nutrient Diagnostic Support Tools". |
| 8 | Minor | Chained record criteria | **Fixed** | Split into single-object criteria: PCC 7.2-3 (RCM kinds / amounts / timing), PCC 7.2-5 (product / grade / amount), PCC 7.4-1 (date and plot / growth stage / weather), PCC 7.4-2 (date and plot / DAT / weather), PCC 7.4-4 (label rate / PPE / REI and PHI). "Date and plot" is kept as one heading-line entry. |
| 9 | Minor | Internal Audit honesty | **Fixed** | See 1d. The other audit counts were re-derived on the rebuild (229 pages; TOC 57 entries, 0 mismatches; 95 calculations, 0 mismatches). |
| 10 | Minor | No PPE donning-order check in PCC 7.1-3 | **Fixed** | PCC 7.1-3 adds "Did I put on the goggles?", "Did I put on the hat?" and "Did I put on the PPE in the order clothing, apron, respirator, goggles, gloves last?" ("Did I put on the gloves last?" kept). |
| P20b/33/44a/45/63 | Partials | Checklist partials | **Fixed** | Covered by findings 7, 6, 8, 5b and 5a. |

**Rebuild verification (Rev 01):** docx passes OOXML validation; rendered with LibreOffice to **229 pages** (front matter i–v, body 1–224; the SECTIONPAGES cache is 224). TOC: 57 entries, 0 mismatches against the PDF. Arithmetic: `verify_calc.py` 95 checks, 0 mismatches. Every IS is still 3 rendered pages with ≥ 2.0 pages of teaching text; every TS and JS is 2 pages; PCCs are 1–2 pages (PCC 7.1-3 now 2). Self-Check recount from the final docx: 27 Self-Checks, 192 items, 4 options each.

**Not fixed / remaining:** none of the QA findings is left open. Still open from before, for industry-expert validation: the IS 7.4-7 attribution (item 2), KASAKALIKASAN reference, PNS/BAFS 141:2019 edition, local action thresholds and assumed fertilizer prices. Because Self-Check items and keys changed, any ICAT leakage check run against the v1 register should be run again against v2.
