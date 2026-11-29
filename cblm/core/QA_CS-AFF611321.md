# QA Validation Report: CS-AFF611321 Establish Rice Crops (CBLM)

- **Document reviewed:** `CS-AFF611321_Establish_Rice_Crops_CBLM.docx` (Revision 00, November 2026), with `CS-AFF611321_Establish_Rice_Crops_CLM.docx` and `UC_HANDOFF_Inbred_Rice_Production_Level_II_Establish_Rice_Crops_v1.md`
- **Source:** TESDA Competency Standards, Inbred Rice Production Level II, unit CS-AFF611321 (CS pp. 57–62), plus the header and glossary. This is the CS only, with no TR Sections 3–4, so "proposed" hours are legitimate.
- **Method:** cblmbuilder1 Validate mode (validation_checklist.md, read against the Book Layout). Independent checks:
  - full text extraction
  - LibreOffice render to PDF (235 pp)
  - bounding-box measurement of every IS teaching span
  - page counts for every Task Sheet, Job Sheet and PCC
  - automated parse of all 216 Self-Check items, with every item and key read by hand
  - Python re-evaluation of 133 inline computations, plus hand recomputation of every date, area, seed, tray, medium, hill and pass figure in the Task Sheets and Job Sheets
  - XML scan for authorship, layout settings and table properties
  - comparison of the Self-Check register with the UC Handoff package
- **CBLM status:** the CBLM was not modified.

## Verdict: PASS WITH MINOR FIXES

**One Major item (the mat-tray medium allowance) must be fixed before release.** All other findings are Minor. The CBLM is a thorough draft that is technically sound overall.

| Metric | Result |
|---|---|
| Checklist score | 79 Pass / 6 Partial / 0 Missing of 85 applicable items (3 N/A: MRA-TP, not Tourism), about 96% with Partial counted as half |
| PC coverage | **23/23**: verbatim, taught (IS), Self-Checked, Task-Sheet PCC-assessed, and Job-Sheet PCC-assessed |
| Self-Check answer keys | **216/216 checked, 0 wrong** |
| Key balance | A 54 / B 54 / C 54 / D 54. **Every one of the 27 Self-Checks has exactly 2 A, 2 B, 2 C and 2 D** (see M1). The correct option is the longest (ties counted) in 42/216 items (19%) |
| Register vs document | 216/216 stems and keys match UC Handoff Section 4 |
| Arithmetic recomputed | 133 automated plus about 60 by hand: **0 arithmetic errors**. There is one modelling error (MJ1) |
| Findings | **Critical 0, Major 1, Minor 13** |

## Verified as correct

- **Source alignment**
  - The UC title, code and descriptor are verbatim.
  - The five LO titles match Elements 1–5 exactly.
  - All 23 PCs are reproduced verbatim, twice each (Module Content and LO Summary).
  - The source defects are kept verbatim and declared: "hiils" (PC 5.1), "Canalets is" (PC 2.2), "safety gears are" with no final period (PC 4.3), and "OSHS standards" (PC 1.3).
  - The CS numbering is clean, so no renumbering was needed.
- **Front matter**
  - The cover is complete.
  - `Developed by:` is a blank rule.
  - **TOC: 61/61 sheet entries match the rendered pages.** Body pages are numbered 1–230, matching the cached SECTIONPAGES = 230. The front matter is in roman numerals.
  - How to Use is self-paced and explains the "Did I…?" flow and the crop-calendar timing.
  - The **List of Competencies shows all 17 units** (9 basic, 3 common, 5 core). The titles and codes match the CS header, and row 15 is highlighted `FFF2CC`.
  - Module Content carries the descriptor, the proposed 80 h with the per-LO split, the LO summary, all the PCs and the critical aspects.
- **Required Knowledge**
  - All 44 RK items (E1 1.1–1.8, E2 2.1–2.10, E3 3.1–3.13, E4 4.1–4.8, E5 1–5) are taught across 27 ISs (6/6/6/5/4).
  - The merges are declared and justified in Assumptions and Flags.
  - The wet bed is added to RK 3.7 and flagged as such.
- **Required Skills:** all are practised in Task Sheets. These include soaking, incubating, handling pre-germinated seed, sowing, checking the water level, site selection, seedbed preparation, seedling management, transplanting, replanting, tool maintenance, recordkeeping and waste disposal. One partial exception is seedbed fertilizer computation (m8).
- **Range of Variables, fully exercised**
  - Tools: seed container, bolo, seedling tray and meter stick.
  - Equipment: weighing scale, drum seeder (Task Sheet 6.2-4) and rice transplanter (Task Sheet 6.4-4, Job Sheet 6-3).
  - Materials: sacks, pre-germinated seed, seedlings, planting guide and fuel.
  - All three seed-preparation items and all three PPE items.
  - Nutrient, water and pest seedling maintenance (Task Sheet 6.3-5).
  - Manual and mechanical transplanting.
- **Evidence Guide critical aspects:** all 16 sub-aspects (1.1.1 to 1.5.2) appear as procedure steps and PCC criteria in Task Sheets, and again in at least one Job Sheet. The builder honestly notes that the critical aspects are narrower than the PCs, and teaches and assesses every PC anyway.
- **IS length:** I verified the builder's claim.
  - Teaching text runs from the first topic subtitle to the Image Description. Measured from the PDF bounding boxes, it spans **1.998–2.12 pages**.
  - The shortest are IS 6.1-2 and 6.1-4 (1.998), and 6.2-6 and 6.4-1 (2.00).
  - This is exactly at the floor within measurement tolerance (see m3).
  - Every IS prints on 3 pages, with 6–10 specific topic subtitles, an Image Description, a closing line and References (27/27).
- **Self-Checks**
  - MCQ only, 8 items each, with four options each on its own paragraph.
  - Every key has a rationale.
  - Every key was checked by hand, including every computation item (dates, area, seed, density, trays, medium, urea, hills, water volume, missing-hill percentage).
- **Task Sheets and Job Sheets**
  - Every Task Sheet and Job Sheet has all six components.
  - Performance Objectives use the "Given… you should be able to… in accordance with…" form.
  - Procedures are numbered single actions and are complete and doable.
  - Lengths: Task Sheets 2 pp each, Job Sheets 3 pp each, PCCs 1 p each, except PCC 6-2 (2 pp).
  - Each Task Sheet is immediately followed by its PCC, placed after all ISs of its LO.
- **Arithmetic and dates (all correct)**
  - Calendar for Task Sheet 6.1-1 and Job Sheet 6-2: sow 3 Jun, soak 1 Jun, land preparation 3 Jun, replant by 1 Jul, harvest 21 Sep.
  - Job Sheet 6-1: soak 3 Dec, sow 5 Dec, harvest 25 Mar.
  - Job Sheet 6-3: sow 22 Nov, transplant 10 Dec (18 DAS), harvest 12 Mar.
  - Seed: 2.0 → 2.125 → 2.2 kg; 4.0 kg at 80 kg/ha.
  - Canalets: 8 strips, 7 internal, 265 m total.
  - Drum seeder: 1.6 m pass, 40 m² test, 45 kg/ha, 13 passes.
  - Seedbed: 20 m², with a site of 2.9 × 10.6 m.
  - Hills: 12,500 hills; 39,375 seedlings including the reserve.
  - Transplanter: 20.8 hills/m²; 8 passes / 240 m² / 6 trays; 16 passes, 921.6 m², 19,200 hills, plus 78.4 m² and 1,960 hills by hand.
  - Site scoring totals: 11 / 6 / 7.
  - Urea: 65.2 kg.
- **Technical values:** all are within commonly cited Philippine (PhilRice and IRRI) practice, and the builder flags them for expert validation. The one exception is the drum-seeder density in m2. Checked values:
  - Seeding rates: 40 kg/ha for transplanting, mat tray and drum seeder; 80 kg/ha broadcast.
  - Germination floor of 85%.
  - Wet bed: 400 m²/ha (1:25), 1 m beds, 100 g/m², seedlings at 20–25 d.
  - Dapog 9–14 d; mat tray 15–20 d.
  - Trays 28 × 58 cm; 250 trays/ha at 160 g, which equals 40 kg/ha.
  - Transplanter spacing 30 × 16 cm.
  - Manual transplanting: 20 × 20 cm, 2–3 seedlings per hill, 2–3 cm deep.
  - Water: 2–3 cm for manual transplanting, 1–2 cm for machine transplanting.
  - Replant within 7 DAT; gap-fill at 10–14 DAS.
  - PalayCheck KC3: ±14 days, fallow of at least 30 d.
  - Incubation and canalet values match the CS glossary.
  - Laws: RA 11058 (PHP 100,000/day, DO 198), RA 6969 (DENR-EMB), RA 9003 and FPA (PD 1144).
- **Safety sequencing**
  - Every Task Sheet puts on PPE before the hazard.
  - Seed handling: Task Sheet 6.1-2 warns about chemically treated seed and requires gloves and instructions. No task asks the learner to apply a seed treatment.
  - Bleach: rubber gloves and eye protection are put on before mixing, in a ventilated place, never mixed with other cleaners (Task Sheet 6.5-2).
  - Walk-behind transplanter: the manual is read first, the engine is cool before refuelling, the clutch is disengaged before starting and at turns, the engine is stopped for jams and cleaning, bystanders are kept clear, and the work is done under supervision (Task Sheet 6.4-4, Job Sheet 6-3).
  - Exception: Job Sheet 6-2 has one ordering slip (m6).
- **PCC voice:** 399/399 criteria begin with "Did I". There is no forbidden phrasing, and every PCC has a Trainer Verification.
- **Book layout**
  - A4, mirrored margins 1691/1190 twips, `mirrorMargins`, `evenAndOddHeaders` and `autoHyphenation` all set.
  - The cover section has empty headers and footers.
  - Front matter is in lower-roman; the body section is odd-page, decimal, starting at 1.
  - Running heads are correct on odd and even pages.
  - The footer block placeholders are empty.
  - 0 direct `rFonts` overrides.
  - 99 tables, all 9028 twips wide, with header fill `DCE4EE`, `cantSplit` and `tblHeader`.
  - No typed bullets.
- **Authorship:** blank. The core properties creator, lastModifiedBy and description are empty. A scan found no masthead, QSO, tool credit, personal name, user path or INCLUDEPICTURE. The handoff has `generated_by: ""`.
- **CLM**
  - US Legal landscape (20160 × 12240 twips), 0.5" margins, Arial.
  - The 11 columns are in the correct order.
  - The 21st Century Skills column uses Sept-2019 BC codes.
  - Hours: 80 proposed, traceable per LO (knowledge and practice split) in the CLM and Handoff Section 2.
- **Module numbering:** module 6 is consistent with the sibling CBLMs (319 = 4, 320 = 5).

## Findings

### Major

**MJ1. The mat-tray medium allowance is too small for the 0.5 cm cover layer**

- **Where:** IS 6.3-6 (worked example and table), Task Sheet 6.3-3 (spec table, step "Set aside about one-tenth…", quality checkpoint), Job Sheet 6-3 (job data, quality checkpoint), and PCC 6-3 criterion 5 ("Did I compute 90 L of medium?").
- **Problem:** the 10% allowance is meant to cover both the cover layer and spillage, but the cover alone needs far more.
  - The cover alone is 28 × 58 × 0.5 cm = 0.812 L per tray, which is **20.3 L for 25 trays**. That is 25% of the 81.2 L fill.
  - The true need is therefore about 101.5 L before spillage.
  - In Task Sheet 6.3-3, the learner sets aside one-tenth of 90 L (9 L) for cover. That leaves 81 L for the 81.2 L fill and less than half the cover needed.
  - A learner following the sheet will run short or cover thinly.
- **Why the audit missed it:** the builder's "144 checks, 0 mismatches" verified the arithmetic, not the model.
- **Fix:** use fill + cover + about 5% spillage: 81.2 + 20.3 = 101.5 L, × 1.05 ≈ **107 L, rounded to 108 L** (81 L soil + 27 L CRH at 3:1). Alternatively, state a 30% allowance (about 106 L). Then:
  - set aside about one-fifth of the medium for cover;
  - update IS 6.3-6, its Self-Check item 2 if the 90 L context is kept, Task Sheet 6.3-3, Job Sheet 6-3, PCC 6-3 #5, and the Assumptions line;
  - re-run the TOC and page check, since this is a content edit.

### Minor

**m1. Answer-key pattern is predictable**

- **Where:** all 27 Self-Checks.
- **Problem:** each 8-item set has exactly two of each letter. A learner who notices this can deduce the last one or two answers. The Internal Audit describes the rule ("no Self-Check has more than 2 of one letter") as a virtue.
- **Fix:** re-shuffle so that per-set counts vary (for example 3/2/2/1 or 1/3/2/2) while overall balance stays near 25%.

**m2. Drum-seeder seeding rate does not match the density target**

- **Where:** IS 6.2-2 and 6.2-4, Task Sheet 6.2-4.
- **Problem:** at 40 kg/ha and a 1,000-grain weight of 25 g, the drum seeder sows only about 160 seeds/m² (IS 6.2-2 says so itself). At 90% germination and any realistic establishment rate, it cannot reach the module's single target of 150 plants/m² at 10 DAS. The IS's own broadcast example shows about 50% establishment.
- **Fix:** have the industry expert confirm either a drum-seeder rate (commonly 40–60 kg/ha) or a row-seeded density target. Then state the target per method in IS 6.2-2, or raise the drum rate.

**m3. IS length sits exactly at the 2-page floor**

- **Where:** IS 6.1-2, 6.1-4, 6.2-6 and 6.4-1.
- **Problem:** the teaching span measures 1.998–2.004 pages in the Caladea/Carlito render. The builder's "2.00" is honest, but there is no margin. Word with real Cambria/Calibri, or any trimming edit, could push them below the floor.
- **Fix:** add one substantive paragraph (about 6–8 lines) to each of these four ISs, for example a second worked example or a field-problem case.

**m4. Compound PCC criteria, although the audit says otherwise**

- **Problem:** the Internal Audit item 9 claims "399 single-action criteria", but these chain two actions:
  - "Did I wash and dry the reusable sacks?" (PCC 6.5-4 #7)
  - "Did I sign and date the record?" (6.5-3 #15)
  - "Did I clean and store the tools…?" (6-1 #23, 6-2 #24, 6-3 #23)
  - "Did I complete and sign the … record?" (6-1 #25, 6-2 #26, 6-3 #25)
  - "Did I soak and incubate the seed on schedule?" (6-2 #8, 6-3 #8)
  - "Did I fill and level all 25 trays…?" (6-3 #7)
- **Fix:** split each one into two criteria and correct the audit wording.

**m5. Near-empty spill page in PCC 6-2**

- **Where:** body p. 220 (PDF p. 225).
- **Problem:** the page carries only the trainer signature line of PCC 6-2. This fails layout-audit point 8.
- **Fix:** tighten spacing or merge two short criteria so that the Trainer Verification block stays on p. 219.

**m6. Job Sheet 6-2 has a PPE step in the wrong order**

- **Problem:** step 5, "Select the seedbed site using the site checklist" (walking the farm, dikes and canals), comes before step 6, "Put on your safety gears". Task Sheet 6.3-1 puts PPE first.
- **Fix:** move "Put on your safety gears" ahead of the site-selection step.

**m7. Job Sheet 6-2 scenario geometry is impossible**

- **Problem:** "You and four co-learners… Each learner transplants one 10 m × 10 m sub-plot and the team shares the remaining area." Five 10 × 10 m sub-plots equal the whole 500 m², and only four fit inside a 20 × 25 m plot.
- **Fix:** say "four learners transplant one 10 m × 10 m sub-plot each; the fifth learner and the team plant the remaining 20 m × 5 m strip". Alternatively, give the actual split.

**m8. Seedbed fertilizer is given, not computed**

- **Where:** Task Sheet 6.3-2 and Job Sheet 6-2.
- **Problem:** Required Skill 3.6, "Computing for fertilizer rate", is only partly practised. Both sheets hand the learner "0.4 kg of 14-14-14" already worked out, so the learner never computes the seedbed rate. It is computed only in IS 6.3-6 and the Self-Checks.
- **Fix:** add the step "Compute the fertilizer for the 20 m² seedbed from 2 kg per 100 m²", with a matching PCC criterion ("Did I compute 0.4 kg…?").

**m9. Task Sheet 6.2-3 closes the inlet too late**

- **Problem:** step 14, "Close the inlet so that no water enters the strips", comes after broadcasting. Water could enter during sowing.
- **Fix:** check and close the inlet with the drainage check at step 2, and keep the post-sowing check.

**m10. Information Sheets contain procedures (checklist item 21)**

- **Where:**
  - IS 6.3-2 has the subtitle "Preparing a Dapog Seedbed Step by Step" with a numbered 7-step procedure.
  - Inline numbered procedures also appear in IS 6.2-2 (quadrat), 6.2-3 (canalet construction), 6.3-3 and 6.5-1 ("The Replanting Procedure").
- **Context:** RK items literally name "procedures", so some description is justified. A step-by-step layout still breaks the knowledge-only rule.
- **Fix:** rephrase these as principles and sequence descriptions, and leave the numbered steps to Task Sheets. A dapog Task Sheet could be added if dapog practice is wanted.

**m11. Some distractors are implausible**

- **Problem:** about 15 distractors can be ruled out at sight and add nothing, for example:
  - "Rub it with fertilizer" (6.4-4 #5)
  - "To make the record book heavier" (6.5-3 #8)
  - "Because pulled seedlings change variety overnight" (6.4-1 #8)
  - "Any time during a strong wind" (6.3-3 #8)
  - "They change the variety of the next crop" (6.5-4 #8)
  - "Burning makes the soil too fertile" (6.5-4 #4)
- **Fix:** replace them with common worker misconceptions.

**m12. Proposed hours are on the light side**

- **Problem:** the 80 h total is traceable (CLM, Handoff and Module Content agree), but two parts look low:
  - The Job Sheet text allows "about four hours" of hands-on work per Job Sheet (12 h). Job Sheet 6-2 alone includes seedbed construction, pulling, transplanting 500 m², replanting, cleaning and records. Job Sheet 6-3 includes 25 trays, machine set-up, 1,000 m² and manual headlands.
  - The daily seedbed and tray visits for about 18–21 days (Task Sheet 6.3-5, Job Sheets 6-2 and 6-3) are contact time but are excluded.
- **Fix:** consider about 90–100 h (Job Sheets about 6 h each, plus about 5 h of seedling-maintenance visits), or state the 80 h as a minimum. Either way, it must be verified against the CBC.

**m13. Outline traces PCs only and a few glyphs fall back to other fonts**

- **Traceability:** Handoff Section 3 trace tags cite PCs only, not the RK items (K-codes appear only in the "merged" note). The RK-to-IS mapping is complete when checked by hand, but it is not auditable from the package. **Fix:** add K-codes to each IS trace tag.
- **Fonts:** the render embeds FreeSerif and DejaVu for a few symbols (for example ☐ and ≈). This is cosmetic. **Fix:** check in Word, or use glyphs that Cambria and Calibri carry.

## Checklist summary (validation_checklist.md)

| Section | Items | Pass | Partial | Missing | Notes |
|---|---|---|---|---|---|
| A Scope and source | 8 | 8 | 0 | 0 | |
| B CLM | 7 | 7 | 0 | 0 | |
| C MRA-TP | 3 | N/A | | | Not Tourism |
| D Front matter | 5 | 5 | 0 | 0 | TOC 61/61; 17 units |
| E Information Sheets | 10 | 9 | 1 | 0 | 21: procedures in IS (m10). 20a passes at the floor (m3) |
| F Self-Checks | 8 | 8 | 0 | 0 | Pattern issue m1 noted outside the checklist |
| G Task Sheets | 7 | 7 | 0 | 0 | |
| H Job Sheets | 6 | 6 | 0 | 0 | Contingencies: germination, low density, missing hills, delayed water |
| I PCCs | 9 | 7 | 2 | 0 | 44, 44a: compound criteria (m4) |
| J References | 3 | 3 | 0 | 0 | n.d. citations flagged by the builder |
| K 4 Dimensions | 4 | 4 | 0 | 0 | |
| L Internal Audit | 1 | 0 | 1 | 0 | Mostly honest, but overstates "single-action" and "0 mismatches" (MJ1, m4) |
| M Per-LO | 6 | 6 | 0 | 0 | 6/6/6/5/4 ISs |
| N Consistency | 4 | 4 | 0 | 0 | Register 216/216 |
| O Vocabulary | 4 | 4 | 0 | 0 | "Learner" and "Trainer" used throughout |
| P Content quality | 3 | 1 | 2 | 0 | 69: sequencing m9. 70: PPE order m6 |
| **Total** | **88** | **79** | **6** | **0** | 85 applicable |

## Internal Audit honesty

The audit is largely accurate. I confirmed the following:

- the counts (27 / 27 / 21 / 3 / 24, 216 items, 399 criteria);
- the key balance;
- the length ranges (IS 2.00–2.12, Task Sheets 2 pp, Job Sheets 3 pp, PCCs 1–2 pp);
- the TOC accuracy;
- the authorship result;
- the PC coverage table.

Two claims are overstated:

- "399 single-action criteria": about 12 are compound (m4).
- "Computations: 0 mismatches": the arithmetic is right, but the medium-allowance model is wrong (MJ1).

The Assumptions and Flags section is candid. It covers the CS defects, the PC 4.4 sequence, the merges, the RoV gaps, the narrow critical aspects and the values needing expert validation.

## Items for industry-expert validation

- Seeding rates, especially the drum seeder (m2).
- The 150 plants/m² target per establishment method.
- Seed per mat tray (160 g) and trays per hectare.
- Seedling ages.
- The 1:9 bleach dilution.
- The 2 kg/100 m² seedbed rate and the 200 kg/ha basal 14-14-14 samples.
- PNS 141:2019 designation.
- PalayCheck Key Check wording (current PhilRice edition).
