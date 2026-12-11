# Phase 22 cross-check record — Project 66 (Morocco Drought and Water Observatory Panel)

- Worker: Phase 22 subagent (depth 2/2), parent orchestrator 0eb536b7
- Date: 8 Dec 2026
- Builder: `working/66/final/build_paper66.py` — ONE content model renders both outputs
  (python-docx for DOCX + WeasyPrint 70.0 at `~/workspace/.venv-weasyprint/bin/weasyprint`
  for PDF from the same HTML). No hand edits to either output after the build.
  (The builder lives in `final/` alongside the paper, per the task; the Project 65
  precedent keeps it one level up. After the move it was re-run from `final/`:
  PDF byte-identical to the first build, DOCX the same size (4,269,518 B) with the
  same cross-check result — the DOCX md5 differs only because python-docx zip
  archives embed timestamps.)
  One defect was found and fixed in the builder before running: Table 14
  (feature-group ablation) initially filled unreported cells with assumed values;
  the table now shows only values stated in REPORT-corrected.md, with "not reported"
  for the cells the report does not record, and no value is imputed.

## Deliverables (working/66/final/)

| File | Size (bytes) | Pages |
|---|---|---|
| `Project_Final_Report.docx` | 4,269,518 | — (Word pagination, viewer-dependent) |
| `Project_Final_Report.pdf` | 4,654,923 | 39 (A4, pdfinfo) |
| `Project_Final_Report.html` | 102,811 | intermediate, same model |
| `build_paper66.py` | — | builder (single content model) |
| `crosscheck66.py` | — | cross-check script (this record's method) |

- Word count (content model): 13,989 words.
- Sections: 14 exactly — Title, Abstract, Keywords, 1 Introduction, 2 Related Work,
  3 Research Gap and Contributions, 4 Materials and Methodology, 5 Experimental Setup,
  6 Results, 7 Discussion, 8 Limitations and Threats to Validity, 9 Ethical Considerations,
  10 Conclusion and Future Work, References. (13 H1 headings + the Title block;
  25 H2 subsections.)
- Tables: 17 (all 17 captions present in the PDF text). Figures: 18 (all 18 captions
  present in the PDF text; all 18 verified 300-dpi PNGs from `final/figures/` embedded in
  both outputs — DOCX 18 inline shapes; PDF 18 image objects + 18 transparency masks
  via pdfimages).
- References: 22.

## Number verification before writing (Phase 22)

Every number was checked against `REPORT-corrected.md` (60,939 B, 9,303 words) and the
executed final notebook `66-final-executed.ipynb` (53 code cells, exec 1–53, 0 errors,
runtime 1,582.2 s) before the paper was written. Headline, model tables, CV folds,
zone breakdown, common-test-set check, selection-set scores, month-blocked CV, ablation,
ARIMA/SPEI arms, recalibration, per-year and per-province tables, calibration slopes,
mediation paths and demo all reproduce exactly from the corrected report and the final
notebook's executed outputs.

A systematic sweep in Phase 22 compared all 664 distinct decimal number tokens in the
paper against REPORT-corrected.md (Unicode minus normalised to ASCII hyphen). Only 15
tokens were not found verbatim, all resolved: 7 are audit-computed values verified in
the audit corpus (calibration slopes 1.0218 / 1.0231 / 1.0524 / -0.8527, CHIRPS–ERA5
r 0.9169, runtime 1,582.2, "2.4" from the audit record); 7 are section cross-references
(6.2, 6.3, 6.4, 6.6, 6.8, 6.9, 6.12 — "Section 6.x" pointers, not results); and "6.11"
is likewise a section pointer. No token was invented: every result number traces to
REPORT-corrected.md or to the final notebook's executed outputs, labelled as such where
audit-computed.

One discrepancy between the task brief and the single content source was found and
resolved in favour of the source: the brief's parenthetical lists the collapsing last
CV fold at h=12 as -0.46, but REPORT-corrected.md §4.4 prints the h=12 folds as
-0.4600, -0.0074, -0.0229, -0.4095, -0.1406 (last fold -0.1406; -0.4600 is the first/worst
fold) and states the last-fold collapse as 0.7081 / 0.3584 / 0.0900 / -0.1406. The paper
follows REPORT-corrected.md verbatim (fold lists plus that sentence). The brief's
"-0.46" is the worst h=12 fold, not the last fold.

## DOCX-vs-PDF cross-check (method)

Text extracted from DOCX (python-docx: paragraphs + all table cells) and from PDF
(pdftotext -layout), whitespace/unicode normalised, then the occurrence count of
every key number (543 distinct numeric strings: all headline numbers, every table
cell value, all CIs, calibration, ablation, validation-redesign, per-year, zone,
common-set, mediation, demo and count values) compared between the two outputs.

- Result: 0 numeric mismatches. Every key number occurs the same number of times
  in DOCX and PDF.
- 1 flagged string-count delta, investigated and proven a pdftotext/footer artefact,
  NOT content drift (no rebuild needed):
  1. Short string '36' (DOCX 18, PDF 19): the 19th PDF occurrence is exactly the footer
     "Page 36 of 39" (verified: 39 footers extracted, "of 39" count 39; the DOCX footer
     carries no page number). All 18 body occurrences match.
- 2 sweep-count deltas, likewise artefacts, NOT content drift:
  1. 'early-warning system' (DOCX 6, PDF 5) and 'water-management tool' (DOCX 6, PDF 5):
     the 6th occurrence of each sits in the same sentence in Section 10, which spans a
     page break in the PDF; pdftotext inserts the footer text ("... NOT SUBMITTED -
     Page 37 of 39") mid-sentence, breaking the phrase in the extraction. Both phrases
     are present in the PDF text on either side of the footer insertion (verified by
     context search). No content is missing.
- 'NOT SUBMITTED': DOCX 5, PDF 44 — expected: the PDF footer repeats on all 39 pages
  (39) + 5 body occurrences.
- Mismatches found and fixed by rebuilding: none — the first build passed the
  cross-check, so no rebuild was required.

## Banned-claim sweep (both outputs)

- "0.8757": 2 occurrences in both outputs, ALL in disclosed-mislabelled contexts
  ("the previously quoted 0.8757 / 0.6400 / 0.4652 / 0.0072 was a province-blocked CV
  mislabelled as TimeSeriesSplit"). Never presented as a time-series CV. "tight and
  stable": 1 occurrence in both outputs, in the sentence "but \"tight and stable\" does
  not describe either model" — the phrase is quoted only to reject it.
- "leakage-free": 0 occurrences. "SOTA": 0 occurrences. "state-of-the-art": 0 occurrences.
- "first ML drought forecast for Morocco": 3 occurrences in both outputs, always negated
  / scoped ("never \"first ML drought forecast for Morocco\""; "is false"; "is false
  against Aderdour et al. (2026)"). The positive claim is always the scoped "first
  6-model, 4-horizon SPI-12 benchmark on this dataset / on the 75-province national
  panel", qualified as search-verified only (Code tab not read live).
- "Early Warning": 0 occurrences. "Causal Mediation": 0 occurrences. "causal mediation":
  4 occurrences in both outputs, all negated ("not causal mediation", "not a causal
  mediation", "not as causal mediation").
- "early-warning system" / "water-management tool": 6 occurrences each in DOCX (5 in PDF
  text extraction, footer artefact — see above), all negated ("not an early-warning
  system, not a water-management tool").
- "NOT SUBMITTED": DOCX 5, PDF 44 (39 footers + 5 body).
- "DbCL-1.0": 5 occurrences in both outputs. "ODbL 1.0": 5 occurrences in both outputs.
- "Theoretical and Applied Climatology": 3 occurrences in both outputs (target venue).

## Required statements (Abstract and Limitations)

Both present in the Abstract AND in Section 8 (Limitations), and in Section 10
(Future Work) where the task requires it:
- The staged CV (0.8757 / 0.6400 / 0.4652 / 0.0072) is a province-blocked CV
  mislabelled as TimeSeriesSplit; the honest month-sorted CV is 0.8347 / 0.5644 /
  0.3276 / -0.2081.
- Persistence beats every learned model on drought-event F1 at every horizon
  (0.8761 / 0.7634 / 0.6481 / 0.5026); the h=1 R2 edge (0.0032) is within tree-model
  seed noise and not significant under month-clustered Diebold-Mariano tests.
- h=12 is a demonstrated failure, verdict UNPREDICTABLE (test R2 -0.6195, honest CV
  -0.2081, calibration slope -0.85, F1 0.0000, within-year R2 -1.99, 100% misses,
  extreme-drought bias +2.32), dropped from the forecast set after recalibration fails.
- 90% NOT reached (best test R2 0.8767; maximum selection R2 0.6639).
- 2026 partial-year lift (pooled R2 excluding 2026: 0.7867 / 0.3900 / 0.1547;
  within-year R2 0.7968 / 0.4107 / 0.0466 / -1.9929).
- Test set already spent on selection (CANNOT-FIX) — disclosed in Section 8.
- S1 validation redesign executed: selection split re-crowns AR-Ridge on mean selection
  R2 (0.2838) with the F1 loss to persistence stated beside the win; month-blocked CV,
  ablation (full set hurts, NDVI/weather groups help RandomForest at h=3/6),
  held-out-province arm (0.8728 / 0.5835 / 0.3871 / -0.2522), ARIMA(2,0,0)
  (0.8751 / 0.5575 / 0.1665 / -0.3926, one ConvergenceWarning disclosed), SPEI-12
  (0.8573 / 0.5588 / 0.1624 / -0.9671; SPI–SPEI correlation 0.8653), Diebold–Mariano
  all non-significant (p 0.6485 / 0.5606 / 0.4647 / 0.9743), recalibration hurts at
  h=1/3 and h=12 dropped.
- §4.7 reconciled position followed exactly: cell-28 retrained numbers (0.8781 / 0.5825 /
  0.2722 / -0.6815) are the common-set check; headline-model-on-common-rows (0.8774 /
  0.5864 / 0.3070 / -0.6622) is a second, labelled comparison, with different training
  sets stated.
- Venue: target Theoretical and Applied Climatology (Springer); fallback Earth Science
  Informatics; stretch Journal of Hydrology (only after S1, S4, S5 — S1 now exists).
- Residuals disclosed in Section 8: S8 Kaggle Code-tab live check (not done, needs a live
  browser); N1 deep-model arm (no torch); N2 external validation; N3 normal-regime cohort;
  N4 gauge-data acquisition; N5 SPI-1 July gaps (partially characterised); N6 full-text
  reads of Aderdour/Bijaber; ARIMA ConvergenceWarning; ablation nuance; test set spent.

## Citations that could not be fully verified

- Ke et al. 2017 (LightGBM): no DOI (NeurIPS proceedings paper); cited by name and
  version only, per the corrected report; flagged inside the reference.
- Sharjah multi-scale SPI study (2026): authors not verified in the retrieved text;
  flagged inside the reference, as in the corrected report.
- Oubaha et al. 2024: author list given as "Oubaha et al." in the corrected report;
  reproduced as such; DOI verified in the corrected report.
- All other reference DOIs are as verified in REPORT-corrected.md / Phase 4 (Aderdour
  2026 DOI 10.1007/s00704-026-06633-w included). No DOI was constructed or invented.
- The CHIRPS–ERA5 correlation 0.9169, the winner's-curse bound 0.0000, the McNemar
  p-values, the per-year/within-year R2 values, the miss shares and the extreme-drought
  bias are audit-computed (Phases 5+6 / 9+10) and are labelled audit-computed wherever
  they appear.
