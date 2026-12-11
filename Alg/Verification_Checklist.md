# Verification Checklist — Project 66: Morocco Drought and Water Observatory Panel

- **Project:** 66 — Morocco Drought and Water Observatory Panel (abdelkrimelayachi/morocco-drought-and-water-observatory-1991-2026)
- **Phase:** 14 — Final Quality Control (Phases 13/14/15 worker, 8 December 2026)
- **Delivery folder:** `~/workspace/master-research-audit/Project_66_Morocco_Drought/Alg/`
- **Sources verified against:** `~/workspace/master-research-audit/working/66/final/` (executed final notebook, Phase 22 DOCX/PDF, REPORT-corrected.md, CSVs, phase22_crosscheck.md, figures) and `~/workspace/master-research-audit/working/66/` (phase audit docs, `pre_run_md5.txt`); live project folder `~/workspace/kaggle-original/66-morocco-drought/` for the originals check.
- **Method:** every check below was run programmatically against the Alg/ copies on 8 December 2026 (nbformat + Python `tokenize`/`ast` for the notebook; PIL for the PNGs; python-docx and `pdftotext`/`pdfinfo`/`pdfimages` for DOCX/PDF; md5/sha256 for byte-identity; `wc -w` for the report word count, matching the Phase 12 method). No check result below is asserted from memory.

## 1. Per-deliverable QC results

### Deliverable 1 — Final notebook: `66-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly |
| Cell count / types | PASS — **53 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 53 cells); **0 source lines containing `#`** |
| Docstrings | PASS — **0 docstring-expression statements** (AST check) |
| Execution counts | PASS — **1–53 sequential, 0 error outputs**. This is the **executed** copy (the 58–65 precedent). |
| Inline images | PASS — **19 inline PNG images** (the 18 saved figures plus one inline-only LightGBM SHAP importance plot, cell 35, `plt.show()` with no savefig — see `phase12_verification_log.md` §1) |
| Byte-identical to the Phase 12 executed notebook | PASS — md5 `c7073065d2d8a1f734bf016dc0afe541`, identical to `working/66/final/66-final-executed.ipynb`; size 1,983,631 bytes |
| Execution evidence | Phase 12 delivered run: nbclient, exit OK, runtime **1,582.2 s**, kernel `~/workspace/venv_nb/bin/python` (Python 3.12, pandas 3.1.1, numpy 2.5.5, scikit-learn 1.9.1, LightGBM 4.7.0, XGBoost 3.4.1, statsmodels 0.15.0, SHAP 0.54.1); `phase12_exec_log.txt` "EXECUTION_OK | RUNTIME_S 1582.2 | EXEC_COUNTS [1..53] | ERRORS 0 | INLINE_IMAGES 19". See `phase12_verification_log.md` §1/§7 for the two failed attempts before the clean run. |
| Stderr outputs | **4 stderr outputs, all in exec 45 (the ARIMA cell)** — statsmodels `ValueWarning` (no frequency information, inferred MS) ×3 and one `ConvergenceWarning` (Maximum Likelihood optimization failed to converge) on a per-province ARIMA fit. These are warnings, not errors; the ConvergenceWarning is the one disclosed in the report (§4.11) and in `phase12_verification_log.md` §S4. Recorded, not a failure. |
| Re-execution in this phase | **NOT performed, by design** — the notebook already passed its full clean-kernel delivered run in Phase 12 (1,582.2 s, 0 errors). A re-execution is not required by the Phase 13/14/15 task and was not repeated here. The unexecuted source (`66-final.ipynb` in `working/66/final/`, 114,012 B, md5 `853672c9895fe460699946dc8c98a120`) was deliberately **not** shipped. |
| Last cell | PASS — final headline cell: builds `results_summary.csv` (6 models × 4 horizons, provenance `66-final.ipynb executed run`), `phase12_s1_results.csv` and `phase12_ablation_results.csv` from the in-notebook rows. |

### Deliverable 2 — `Project_Final_Report.docx` — PASS

| Check | Result |
|---|---|
| Opens (python-docx) | PASS — 204 paragraphs, 17 tables, 18 inline shapes |
| Sections | PASS — **14/14** present: Title block + 13 Heading 1s (Abstract, Keywords, 1. Introduction, 2. Related Work, 3. Research Gap and Contributions, 4. Materials and Methodology, 5. Experimental Setup, 6. Results, 7. Discussion, 8. Limitations and Threats to Validity, 9. Ethical Considerations, 10. Conclusion and Future Work, References). |
| Figures embedded | PASS — **18** inline shapes |
| Figure captions | PASS — **18/18** distinct caption numbers ("Figure 1" … "Figure 18"; 19 raw mentions, one figure referenced twice in text) |
| Table captions | PASS — **17/17** distinct caption numbers ("Table 1" … "Table 17"; 22 raw mentions, tables referenced in text as well as captioned) |
| References | PASS — **22** reference-entry paragraphs ([1]–[22]) |
| Key numbers | PASS — 31-number DOCX↔PDF spot-check, 0 deltas (see §2). Headline counts in the DOCX (paragraphs + tables): 0.8767 ×20, 0.5942 ×16, 0.3194 ×15, −0.6195 ×15, 0.8347 ×5, 0.5644 ×5, 0.3276 ×4, −0.2081 ×5, 0.8781 ×3, 0.8774 ×2, 0.8761 ×5, 0.7634 ×5. |
| Licence + status | PASS — "DbCL-1.0" and "ODbL 1.0" both present; "NOT SUBMITTED" ×5 in body text |
| Banned-claim sweep | PASS — see §3 (all occurrences negated or in a disclosed-correction context) |
| Byte-identical to Phase 22 DOCX | PASS — md5 `b2ad40312dbce05fe0415979165bd0e9`; size 4,269,518 bytes |

**Note on word counts:** the Phase 22 record is 13,989 words (content model). This phase's python-docx count is 14,011 words (paragraphs + tables, Python `split()`) — a counting-method artefact, not a content difference; the key-number counts above match the Phase 22 record exactly (see §2 for the DOCX↔PDF agreement).

### Deliverable 3 — `Project_Final_Report.pdf` — PASS

| Check | Result |
|---|---|
| Pages | PASS — **39 pages** A4 (WeasyPrint 70.0; `pdfinfo` Page size 595.276 × 841.89 pts) |
| Embedded images | PASS — **18 unique embedded images** (`pdfimages -list`: 18 rows of type `image`, 18 distinct object IDs; the 18 additional `smask` entries are the images' alpha masks, not figures; rendered at 436–714 ppi). *Correction note:* an initial count of 36 "image" rows was a parsing artefact — the `enc` column reads `image` for smask rows too; counting by the `type` column gives 18 image + 18 smask, exactly as Phase 22 recorded. |
| Sections | PASS — **14/14** present in the extracted text (title text, Abstract, Keywords, "1. Introduction" … "10. Conclusion", References) |
| Key numbers | PASS — 31-number DOCX↔PDF spot-check, 0 deltas (see §2); every one of the 31 numbers occurs the same number of times in both outputs |
| Licence + status | PASS — "DbCL-1.0" and "ODbL 1.0" both present; "NOT SUBMITTED" ×43 in extracted text (body occurrences + the running footer on every page) |
| Banned-claim sweep | PASS — see §3 |
| Byte-identical to Phase 22 PDF | PASS — md5 `a4b9215a7f9476929fb87c514650e831`; size 4,654,923 bytes |

**Note on word counts:** `pdftotext` on the PDF gives 14,730 words — higher than the DOCX count because the PDF extraction repeats the running header/footer on every page. Counting/extraction artefact only; key-number counts are identical in both outputs. Not a QC failure.

### Deliverable 4 — `graphs/` (18 PNGs) — PASS

| Check | Result |
|---|---|
| Count | PASS — **18 PNGs** (fig01–fig18) |
| Resolution | PASS — **all 300 dpi** (PIL reports 299.9994 dpi for every file; pixel sizes 3300×1500 down to 2400×1500, fig12 3000×3600) |
| Byte-identity | PASS — **all 18 md5-identical** to the Phase 12 verified figures in `working/66/final/figures/` |
| Figure list | fig01 SPI-12 national; fig02 rain seasonality; fig03 SPI-12 by zone; fig04 rain–NDVI scatter; fig05 forecast vs actual; fig06 test R² by model; fig07 coefficient importance; fig08 mediation; fig09 CV folds; fig10 calibration; fig11 per-year; fig12 per-province; fig13 confusion; fig14 F1 by model; fig15 bootstrap CI; fig16 spatial holdout; fig17 ablation; fig18 Link A. |

### Deliverable 5 — `REPORT-corrected.md` — PASS (with one residual wording note, §3)

| Check | Result |
|---|---|
| Size / words | PASS — 60,939 B; `wc -w` 9,328 words in this phase vs 9,303 by the Phase 12 count — counting-method difference (tokenisation of the long single-paragraph lines), not a content difference; byte-identical file, so the content is the Phase 12 content. |
| Byte-identical to source | PASS — md5 `9f22e70a6841e46d0214aa189f5a7d35`, identical to `working/66/final/REPORT-corrected.md` |
| Placeholders | PASS — 0 placeholders (Phase 12 record; file byte-identical) |
| Residual note | **1× "leakage-free"** remains in the Introduction (line 15, "a leakage-free, multi-horizon forecasting benchmark") — see §3. The shipped paper outputs (DOCX/PDF) contain 0 occurrences. Recorded honestly; the corrected report was delivered by Phase 12 and is not rebuilt in this phase. |

### Deliverables 6–8 — CSVs — PASS

| File | Result |
|---|---|
| `results_summary.csv` | PASS — 4,798 B, **24 data rows + header** (6 models × 4 horizons), provenance column present on every row (`66-final.ipynb executed run`); md5 `50ecc26d7d203e06481bcfa54eeace39`, byte-identical to source |
| `phase12_s1_results.csv` | PASS — 3,213 B, **24 data rows + header**, provenance column present; md5 `8d96a98cb301429cac47234212f1bbfb`, byte-identical to source |
| `phase12_ablation_results.csv` | PASS — 8,493 B, **80 data rows + header**, provenance column present; md5 `42abfcdd53203c7a5b26e869b84e2f1b`, byte-identical to source |

### Deliverables 9–17 — Phase audit docs — PASS (all byte-identical to sources)

| File | Result |
|---|---|
| `phase2_dataset_audit.md` | PASS — md5 `942b6393be3c65fd8be236c86c1a2025` |
| `phase3_code_audit.md` | PASS — md5 `f60bf328bdb9f75eba292f4d9f921d33` |
| `phase4_novelty.md` | PASS — md5 `4a8d3f736d12983ca9c9322649a092cb` |
| `phase5_6_model_validation.md` | PASS — md5 `96340d21872f461a9514dab9171c0e0a` |
| `phase7_8_graphs_consistency.md` | PASS — md5 `538cbeee5d0364797652436c0711cd24` |
| `phase9_10_domain_robustness.md` | PASS — md5 `b406e1e222f22826ee3d3c4829621d70` |
| `phase11_reviewer_simulation.md` | PASS — md5 `c88c5ae560c850a07437c98614779814` |
| `phase12_verification_log.md` | PASS — md5 `d40f6fb28007c560d8711ec2dffef294` |
| `phase22_crosscheck.md` | PASS — md5 `2a43e3ee9016681d21b4c96ef0c5536b` (source: `working/66/final/phase22_crosscheck.md`) |

### Deliverable 18 — `README.md` — PASS

Delivery index: what each file is, headline results with their qualifications (0.8767 / 0.5942 / 0.3194 / −0.6195; honest CV 0.8347 / 0.5644 / 0.3276 / −0.2081; persistence F1 win; 22 non-SPI features hurt; S1 arms; 2026 lift; 61-vs-75 correction; spent test set), the §4.7 reconciliation in one paragraph, the CV-fold record correction (h=12 folds −0.4600, −0.0074, −0.0229, −0.4095, −0.1406; mean −0.2081; −0.4600 is the first/worst fold, not the last), licence DbCL-1.0 + ODbL 1.0 + paper NOT SUBMITTED, target venue Theoretical and Applied Climatology, how to reproduce, how to verify checksums (`sha256sum -c SHA256SUMS.txt`), the deliverable-filename decision, the figures-folder name, and the not-shipped files. Headline numbers in the README were checked against the notebook/paper and the audit log. PASS.

### Deliverable 19 — `SHA256SUMS.txt` — PASS

SHA-256 checksums computed after all files were final (including this checklist and the README), covering every file in `Alg/` except `SHA256SUMS.txt` itself (a file cannot contain its own hash — standard practice, stated in the README). Verification: `cd Alg && sha256sum -c SHA256SUMS.txt` — **all files report OK** (see §5).

## 2. Headline numbers DOCX↔PDF (31 numbers, 0 real mismatches)

Counts are occurrences in the DOCX text (paragraphs + tables) vs the PDF extracted text. Minus signs were normalised (U+2212 → hyphen) before counting; the counts below are after normalisation.

| Number | DOCX | PDF | Verdict |
|---|---|---|---|
| 0.8767 | 20 | 20 | OK |
| 0.5942 | 16 | 16 | OK |
| 0.3194 | 15 | 15 | OK |
| −0.6195 | 15 | 15 | OK |
| 0.8347 | 5 | 5 | OK |
| 0.5644 | 5 | 5 | OK |
| 0.3276 | 4 | 4 | OK |
| −0.2081 | 5 | 5 | OK |
| 0.8781 | 3 | 3 | OK |
| 0.8774 | 2 | 2 | OK |
| 0.8761 | 5 | 5 | OK |
| 0.7634 | 5 | 5 | OK |
| 0.8819 | 3 | 3 | OK |
| 0.5891 | 2 | 2 | OK |
| 0.2979 | 2 | 2 | OK |
| −0.6863 | 2 | 2 | OK |
| 0.5825 | 3 | 3 | OK |
| 0.5864 | 2 | 2 | OK |
| 0.2722 | 3 | 3 | OK |
| 0.3070 | 2 | 2 | OK |
| −0.6815 | 3 | 3 | OK |
| −0.6622 | 2 | 2 | OK |
| 0.8751 | 3 | 3 | OK |
| 0.5575 | 3 | 3 | OK |
| 0.8573 | 3 | 3 | OK |
| 0.5588 | 3 | 3 | OK |
| 0.8653 | 2 | 2 | OK |
| 0.8740 | 2 | 2 | OK |
| 0.6338 | 2 | 2 | OK |
| 0.3197 | 2 | 2 | OK |
| −0.2807 | 2 | 2 | OK |

**0 real mismatches.** This spot-check agrees with the Phase 22 cross-check (543 key numbers, 0 numeric mismatches). The Phase 22 record of two proven artefacts (a '36' footer count delta and two page-break footer insertions in the pdftotext extraction) was not re-triggered by this spot-check — no delta of any kind appeared.

## 3. Banned-claim sweep

Counts are exact-phrase occurrences. "Negated / disclosed-correction context" means the occurrence appears only inside a sentence that rejects the claim or records it as a corrected error.

| Term | DOCX | PDF | REPORT-corrected.md | Notebook | Verdict |
|---|---|---|---|---|---|
| "leakage-free" | 0 | 0 | **1** | 0 | Paper outputs clean; REPORT residual — see note below |
| "SOTA" | 0 | 0 | 0 | 0 | Clean |
| "state-of-the-art" | 0 | 0 | 0 | 0 | Clean |
| "Early Warning" | 0 | 0 | 0 | 0 | Clean |
| "Causal Mediation" | 0 | 0 | 0 | 0 | Clean |
| "first ML drought forecast for Morocco" | 3 | 3* | 1 | 0 | All negated |
| "tight and stable" | 1 | 1 | 1 | 0 | All negated |
| "0.8757" | 2 | 2 | 2 | 0 | All disclosed-mislabelled-CV context |

\* PDF exact-phrase count in raw `pdftotext` output is 1, because two of the three occurrences are split across line breaks in the extraction (e.g. "never \"first" at the end of one line, "drought forecast for Morocco\" is false" at the start of the next). Verified by grep: "drought forecast for Morocco" occurs 3× in the PDF text, matching the DOCX's 3×. Extraction artefact, not content drift.

**Contexts (DOCX — the PDF contexts are the same sentences):**

- "first ML drought forecast for Morocco" ×3, all negated: (1) "never \"first ML drought forecast for Morocco\""; (2) "\"first ML drought forecast for Morocco\" is false; the defensible scope is the first 6-model, 4-horizon SPI-12 benchmark…"; (3) "is never \"first ML drought forecast for Morocco\", which is false against Aderdour et al. (2026) [7]".
- "tight and stable" ×1, negated: "but \"tight and stable\" does not describe either model" (in the CV discussion, after the LightGBM CV spread).
- "0.8757" ×2, both disclosed-correction: "the previously quoted 0.8757 / 0.6400 / 0.4652 / 0.0072 was a province-blocked CV mislabelled as TimeSeriesSplit" (once in §4.4 with the honest CV, once with the h=12 folds).

**Residual note — REPORT-corrected.md "leakage-free" ×1 (line 15):** "the contribution of this paper is a leakage-free, multi-horizon forecasting benchmark on it" — an unqualified claim in the corrected report's Introduction. Phase 8 had flagged the staged "leakage-free" claim (M1, with test-based selection undisclosed); Phase 12 disclosed the test-based selection but the word survives in the corrected report. The shipped paper outputs do **not** carry it (0× in both). This is recorded here honestly as a residual wording note on the Phase 12 source text; it is not a QC failure of the paper outputs, and the report is not rebuilt in this phase. The feature construction itself was verified leakage-free in Phase 3 (C-11), so the word is an unqualified framing choice, not a wrong number.

## 4. §4 checklist — the §4.7 reconciliation and the CV-fold correction

- **§4.7 reconciliation — VERIFIED PRESENT in both paper outputs and in the corrected report.** The paper states both computations with their different training sets: the cell-28 retrained numbers kept as the §4.7 common-set check (0.8781 / 0.5825 / 0.2722 / −0.6815; §2 counts above confirm both outputs carry them 3× each) and the headline-model-on-common-rows values as a second, labelled comparison (0.8774 / 0.5864 / 0.3070 / −0.6622; 2× each in both outputs). The Phase 9+10 replacement wording was not used. The README states the reconciliation in one paragraph.
- **CV-fold record correction — VERIFIED PRESENT.** REPORT-corrected.md §4.4 and the paper print the h=12 folds as −0.4600, −0.0074, −0.0229, −0.4095, −0.1406 (mean −0.2081); −0.4600 is the first and worst fold, the last fold is −0.1406. The Phase 11 brief's "last fold −0.46" is thereby corrected in the shipped text. The README states the correction explicitly.
- **Residuals carried forward (disclosed in the paper's Section 8, not hidden):** S8 Kaggle Code-tab live check not done; N1 deep-model arm not done (no torch installed); N2 external validation; N3 normal-regime cohort; N4 gauge-data acquisition; N5 SPI-1 July gaps (partially characterised); N6 full-text reads of Aderdour/Bijaber; ARIMA ConvergenceWarning (exec 45 stderr, see Deliverable 1); ablation nuance (full 30-feature set hurts, NDVI/weather groups help RandomForest at h=3/6); test set spent on selection (CANNOT-FIX); h=12 unfixable from this panel (CANNOT-FIX).

## 5. Checksums and ZIP verification

- `SHA256SUMS.txt` was computed after all files in `Alg/` were final (including this checklist and the README), covering every file in `Alg/` except itself. Re-verification with `sha256sum -c SHA256SUMS.txt` from inside `Alg/`: **all files OK** (36 entries — see the audit log for the final entry count and the ZIP hash).
- ZIP (Phase 13): `~/workspace/master-research-audit/Project_66_Morocco_Drought.zip` contains the complete `Project_66_Morocco_Drought/` folder (extracts to `Project_66_Morocco_Drought/Alg/...`). The ZIP was built fresh (never appended), extracted to a temp dir and verified: all 19 deliverables present (37 files including the 18 graphs), unique entries, `testzip` OK, and `sha256sum -c SHA256SUMS.txt` re-verified **all OK** inside the extracted copy, with the extracted tree diff-identical to `Alg/`. ZIP size and SHA-256 are recorded in the audit log (they are not repeated here because this checklist is itself inside the ZIP and cannot contain the ZIP's hash of itself — the ZIP hash is in the delivery report and the audit log).
- Originals untouched: nothing under the originals tree was edited, overwritten, or deleted in Phases 13–15 (no notebook execution was performed in this phase, so no `results_summary.csv` side effect could occur). Re-verified after this phase's work: `md5sum -c working/66/pre_run_md5.txt` from inside the project folder — **14/14 OK, 0 FAILED**. Nothing was submitted to or modified on Kaggle or GitHub.

## 6. Excluded files

**Nothing was excluded for carrying a wrong number.** The banned-claim sweep over every shipped file (§3) returns only negations, disclaimers, and disclosed-correction contexts in the paper outputs, plus the one residual wording note on `REPORT-corrected.md` recorded in §3. No shipped file carries a known-wrong number as a fact, so nothing was excluded on that ground.

**Deliberately not shipped (pattern, not a wrong number):**

| File / item | Reason |
|---|---|
| `data` symlink in `working/66/final/` | Points outside the delivery tree (`~/workspace/kaggle-original/66-morocco-drought/data`); the dataset is not part of the delivery and a symlink would break outside this machine |
| Unexecuted source `66-final.ipynb` (`working/66/final/`, 114,012 B) | The executed copy is the deliverable (58–65 precedent); the source stays in `working/66/final/` |
| `build_paper66.py` | Working artefact (paper builder); stays in `working/66/final/` |
| `crosscheck66.py` | Working artefact (cross-check script); stays in `working/66/final/` |
| `Project_Final_Report.html` | Intermediate build output; stays in `working/66/final/` |
| `phase12_exec_log.txt`, `phase12_exec_progress.txt` | Phase 12 execution logs; stay in `working/66/final/` |

## 7. Section 18 status recommendation — VERIFIED WITH LIMITATIONS (PROPOSED)

**Proposed label: VERIFIED WITH LIMITATIONS** (from the allowed set: VERIFIED, VERIFIED WITH LIMITATIONS, NEEDS CORRECTION, NOT VERIFIED, BLOCKED). Proposed by the Phases 13/14/15 worker; the coordinator/parent confirms the final label.

**Justification.** The work itself is verified to the full extent the audit program can verify it:

- The final notebook (53 code cells, 0 markdown, 0 comments, 0 docstrings) executes clean from a clean kernel (Phase 12, delivered run 1,582.2 s, 0 errors, 19 inline PNGs) and the shipped executed copy is byte-identical to the Phase 12 final notebook.
- Every headline number that can be checked reproduces exactly (Phase 3 clean-kernel re-execution, headline R² exact; Phase 5+6 independent refits, max abs delta 0.0000 on 168 metric values; Phase 12 headline reproduction table, every row matched; Phase 22 DOCX↔PDF key-number cross-check, 0 mismatches across 543 numbers; this phase's 31-number DOCX↔PDF spot-check, 0 deltas).
- All 12 MUST-FIX reviewer items were implemented; the validation redesign R2 conditioned its verdict on was executed (S1: selection split, month-blocked CV, ablation, held-out-province arm, ARIMA, SPEI, Diebold–Mariano, recalibration) and its results are in the notebook, the report and the paper.
- The figures are the 300-dpi set, byte-identical to the Phase 12 verified figures.
- The licence is verified (DbCL-1.0 + ODbL 1.0), unlike Projects 60/61 where the licence was the blocker.

**Why not VERIFIED:** five limitations prevent an unqualified label, and marking VERIFIED just because the notebook executes would misrepresent them:

1. **S8 Kaggle Code-tab live check not done.** The "first benchmark on this dataset" claim stands only as "first as far as search can establish" — a text fetch returned no readable content and a live browser is needed.
2. **N1 deep-model arm not done.** No torch is installed on the audit machine, so the deep-model comparison Aderdour et al. imply was never run.
3. **N2–N6 all open.** No external validation (N2), no normal-regime cohort (N3), no gauge-data acquisition (N4), SPI-1 July gaps only partially characterised (N5), and no full-text reads of Aderdour/Bijaber (N6).
4. **The test set was spent on selection (CANNOT-FIX).** The original project selected by test R² with no validation split; the winner's-curse bound on R² is 0.0000 and val/CV selection pick the same winner, but the procedure cannot be retroactively un-spent, and the headline's real fragility is the 2026 composition effect, not sampling noise.
5. **h=12 is unfixable from this panel (CANNOT-FIX).** Negative on test (−0.6195) and CV (−0.2081), anti-calibrated (slope −0.85), 100% of true drought months missed, predictions never below −1.

**Why not a lower label:** NEEDS CORRECTION would require an uncorrected defect in the deliverables — there is none (every MUST-FIX item is implemented; the residuals above are missing experiments and disclosed limitations, not wrong results in the shipped files). NOT VERIFIED / BLOCKED would misrepresent a package whose numbers, code, figures, and paper all pass QC; the missing items block *submission as a stronger paper*, not verification of the work that was done. VERIFIED WITH LIMITATIONS is the honest label: the audit is complete, the numbers are verified to the extent the data and machine allow, and the limitations that remain are disclosed in the paper's Section 8, not hidden.
