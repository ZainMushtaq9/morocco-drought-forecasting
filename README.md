# Project 66 — Morocco Drought and Water Observatory Panel: A Data-Fusion, Multi-Horizon SPI-12 Benchmark

**Delivery folder:** `~/workspace/master-research-audit/Project_66_Morocco_Drought/Alg/`
**Audit:** Master Research Audit, Project 66 (Scope B — Journal builds 66–73). Phases 1–12 + 22 complete; this folder is the Phases 13/14/15 delivery (final structure, quality control, packaging).
**Author:** Muhammad Zain Mushtaq
**Dataset:** Morocco Drought and Water Observatory panel — 75 provinces, 1991–2026; 32,250 province-months. Kaggle `abdelkrimelayachi/morocco-drought-and-water-observatory-1991-2026`; sources fused: CHIRPS, MODIS NDVI, ERA5, JRC surface water, FAOSTAT, HCP census, Morocco Ministry of Equipment and Water, NOAA GHCN-Daily gauges. On disk: `data/` 78 MB (`weather_daily.csv` 68,204,111 B; `drought_spi_monthly.csv` 8,860,879 B; + 8 smaller files). Every headline dataset count reproduces exactly from disk (Phase 2).

## Headline results

**Final notebook (delivered run, 8 Dec 2026 — verified, primary):**

- **AR-Ridge (autoregressive Ridge on 8 SPI-12 lags), test R² 0.8767 (1-month), 0.5942 (3-month), 0.3194 (6-month), −0.6195 (12-month)** — train 1992-12–2015, test on all 75 provinces. The 90% gate was **not** reached at any horizon by any model.
- **Honest 5-fold month-sorted TimeSeriesSplit CV (train only): 0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914.** The staged 0.8757 / 0.6400 / 0.4652 / 0.0072 was a province-blocked CV mislabelled as TimeSeriesSplit; it is never quoted as a time-series CV anywhere in this folder.
- **Persistence wins drought-event F1 at every horizon** (0.8761 / 0.7634 / 0.6481 / 0.5026) — AR-Ridge wins on R², persistence wins on F1. This is a benchmark of short-lead SPI-12 persistence, **not** an early-warning system, **not** a water-management tool, **not** causal mediation.
- **The 22 non-SPI features hurt every model that uses them** — Ridge on all 30 features loses to AR-Ridge (8 SPI lags) at every horizon on test and CV. "Data-Fusion" in the title refers to the panel assembly (CHIRPS + MODIS + ERA5 + JRC + FAOSTAT + HCP fused into one 75-province panel), not to a forecasting gain.
- **S1 validation redesign (executed in the final notebook):** a selection split (fit before 2014, selection 2014–2015) re-crowns AR-Ridge on mean selection R² (0.2838) while the R² winner still loses F1 to persistence at h=1/3/6; month-blocked CV 0.8740 ± 0.0175 / 0.6338 ± 0.0610 / 0.3197 ± 0.0862 / −0.2807 ± 0.2880; held-out-province arm (fresh 15 provinces, seed 123) 0.8728 / 0.5835 / 0.3871 / −0.2522; ARIMA(2,0,0) 0.8751 / 0.5575 / 0.1665 / −0.3926; SPEI-12 arm 0.8573 / 0.5588 / 0.1624 / −0.9671 (SPI–SPEI r 0.8653); Diebold–Mariano all non-significant (p 0.6485 / 0.5606 / 0.4647 / 0.9743); bootstrap 95% CIs (2,000 resamples) [0.8666, 0.8859] / [0.5720, 0.6158] / [0.2877, 0.3471] / [−0.6885, −0.5591].

**Qualifications (read before quoting any headline):** the test set is a severe-drought regime (drought share 45.6–52.1% vs 8.9–13.6% in train), so F1s are regime-inflated and R²s are regime-dependent; excluding the partial 2026 year, pooled R² falls to 0.7867 / 0.3900 / 0.1547, and within-year R² at h=6 is 0.0466 — at h=6 the pooled headline is almost entirely between-year level shifts. The model systematically under-predicts drought depth (bias on extreme-drought rows +0.32 → +0.84 → +1.25 → +2.32 SPI units) and misses 100% of true drought months at h=12. The h=1 edge over persistence (0.0032 R²) is smaller than tree-model seed noise. Headline metrics are on **all 75 provinces** (non-arid-only is 0.8819 / 0.5891 / 0.2979 / −0.6863) — the staged claim of 61 gauge-validated provinces was wrong, because the gauge validation itself cannot be recomputed (no gauge data on disk) and fails its own "every station" rule. Model selection used the held-out test set (procedurally wrong; outcome-neutral — val- and CV-based selection pick the same winner — but disclosed, and S1 fixes the procedure going forward). The test set is therefore spent on selection and cannot be re-used as a clean hold-out (CANNOT-FIX). The h=12 horizon is unfixable from this panel: negative on test (−0.6195) and CV (−0.2081), anti-calibrated (slope −0.85), predictions never below −1.

## The §4.7 reconciliation (one paragraph)

Report §4.7 compares all six models on the common test rows (the 69 provinces present in every model's dropna panel). Two computations of the AR-Ridge common-set numbers exist and both are correct for their own fitted model: the §4.7 numbers kept in the corrected report (0.8781 / 0.5825 / 0.2722 / −0.6815) come from the original notebook's cell 28, which **retrains** Ridge(alpha=1.0) on the 8 SPI lags on the 69-province dropna panel (train rows restricted to those 69 provinces) and evaluates on the common test rows (n=4,749 / 4,611 / 4,406 / 3,992); the Phase 9+10 recomputation (0.8774 / 0.5864 / 0.3070 / −0.6622) evaluates the **headline** AR-Ridge — trained on the full 75-province panel — on the same common rows. Different training sets, hence different numbers; the verdict direction (AR-Ridge wins on R² at every horizon) survives in both. The corrected report and the paper state both computations with their different training sets and keep the cell-28 numbers as the §4.7 common-set check, with the headline-model-on-common-rows values as a second, labelled comparison. The Phase 9+10 proposal to replace the §4.7 numbers was withdrawn (coordinator reconciliation, audit log §Phase 11 / change history, 8 Dec 2026).

## The CV-fold record correction

The Phase 11 brief's "collapsing last fold at h=12: −0.46" is wrong in two ways. REPORT-corrected.md §4.4 prints the honest 5-fold month-sorted CV folds for AR-Ridge at h=12 as **−0.4600, −0.0074, −0.0229, −0.4095, −0.1406** (mean −0.2081): −0.4600 is the **first** fold, and also the **worst** fold — the last fold is −0.1406. The last fold does collapse at every horizon (0.7081 at h=1, 0.3584 at h=3, 0.0900 at h=6, −0.1406 at h=12), but −0.46 is not the last fold. The paper follows REPORT-corrected.md verbatim on this point. Phase 11's "last fold −0.46" was the first/worst fold, not the last.

## Licence — READ BEFORE SUBMISSION

The dataset licence is **DbCL-1.0** (metadata, contents) **+ ODbL 1.0** (description / live page, database) — share/adapt including commercial use, with attribution + share-alike + keep-open; the original report cited DbCL only (Phase 2 finding P2-10, fixed here). **The paper is NOT SUBMITTED** (stated in both paper outputs). Target venue: *Theoretical and Applied Climatology* (Springer) — verified: published Aderdour et al. 2026, the direct precedent (*Theor. Appl. Climatol.* 2026, *157*(11), art. 700, DOI 10.1007/s00704-026-06633-w); scope explicitly includes AI/ML climate modelling and drought analysis. Fallback: *Earth Science Informatics* (Springer) — verified (S-Transformer SPI drought forecasting, DOI 10.1007/s12145-025-01845-6). Stretch: *Journal of Hydrology* (Elsevier) — only after S1, S4 and S5 exist (S1 now exists). No impact factors are stated (not verified). Framed as a benchmarking paper, NOT an early-warning, water-management or causal-mediation paper.

## What is in this folder

| File | What it is |
|---|---|
| `66-final.ipynb` | **The EXECUTED final notebook** (1,983,631 B): 53 code cells, 0 markdown, 0 comments, 0 docstrings; exec 1–53 sequential, 0 errors, 19 inline PNGs; delivered run 1,582.2 s (Phase 12). Byte-identical (md5 `c7073065d2d8a1f734bf016dc0afe541`) to `working/66/final/66-final-executed.ipynb`. |
| `Project_Final_Report.docx` | Final research paper, DOCX (4,269,518 B): 13,989 words (content model), 14 sections, 17 tables, 18 figures, 22 references. |
| `Project_Final_Report.pdf` | Same paper, PDF (4,654,923 B, 39 pages, A4, WeasyPrint 70.0). DOCX and PDF were built from one content model, so they cannot drift; Phase 22 cross-check PASS, 0 numeric mismatches over 543 key numbers; this phase's 31-number spot-check also 0 deltas (see `Verification_Checklist.md` §1). |
| `REPORT-corrected.md` | The Phase 12 corrected report (60,939 B, 9,303 words by the Phase 12 count) — the paper's source text. Byte-identical to `working/66/final/REPORT-corrected.md`; 0 placeholders. |
| `results_summary.csv` | Consolidated results table (4,798 B, 24 data rows + header: 6 models × 4 horizons) with a provenance column (`66-final.ipynb executed run`). |
| `phase12_s1_results.csv` | Phase 12 validation-redesign results (3,213 B, 24 data rows + header) with a provenance column. |
| `phase12_ablation_results.csv` | Phase 12 feature-group ablation results (8,493 B, 80 data rows + header) with a provenance column. |
| `graphs/` | The 18 figures (fig01–fig18, PNG, 300 dpi), byte-identical to the Phase 12 verified figures. |
| `phase2_dataset_audit.md` | Phase 2 — dataset authenticity & quality audit (every headline count reproduces exactly from disk; licence DbCL-1.0 + ODbL 1.0; 15 findings: 2 Major, 6 Minor, 5 Info + 2 further; verdict PASS with Major findings). |
| `phase3_code_audit.md` | Phase 3 — notebook code audit (full notebook re-executed clean-kernel 231.9 s, 0 errors; Critical C-01 province-blocked CV mislabelled as TimeSeriesSplit, fixed in the corrected notebook; 18 issues total). |
| `phase4_novelty.md` | Phase 4 — research gap & novelty (22 sources surveyed, 2020–2026; novelty E Strong / C, F, G Moderate / rest Weak or None; "first ML drought forecast for Morocco" is false against Aderdour et al. 2026; 21 banned claims; 10 open items). |
| `phase5_6_model_validation.md` | Phases 5+6 — model & technology audit + training/validation verification (independent refit reproduces the corrected run exactly, max abs delta 0.0000 on 168 metric values; 8-check tally 4 PASS / 2 qualified PASS / 1 PARTIAL / 1 FAIL — selection by test; 13 issues: 0 Critical, 5 Major, 8 Minor). |
| `phase7_8_graphs_consistency.md` | Phases 7+8 — graph audit + report/notebook consistency audit (published figures PASS 8 / FAIL 0 on arithmetic; report 19 issues: 2 Critical, 5 Major, 12 Minor — incl. the CV mislabelling and the 61-vs-75 headline framing). |
| `phase9_10_domain_robustness.md` | Phases 9+10 — domain review + statistical robustness (one-sided misses 69.7% → 100% of errors; 2026 partial-year lift quantified; test-selection winner's curse 0.0000 on R² but P(other beats AR-Ridge on F1) = 1.0000; calibration slope −0.85 at h=12; 21 issues: 0 Critical, 9 Major, 8 Minor, 4 Info). |
| `phase11_reviewer_simulation.md` | Phase 11 — three simulated reviewers (R1 Major Revision; R2 Reject as an early-warning / water-management / causal-mediation paper, Major Revision as a benchmark paper; R3 Major Revision) + consolidated Major Revision decision and 33 items (MUST-FIX 12 / SHOULD-FIX 9 / NICE-TO-HAVE 6 / CANNOT-FIX 6). |
| `phase12_verification_log.md` | Phase 12 — verification log for the final notebook, figures and corrected report (MUST-FIX 12/12 DONE; SHOULD-FIX 8/9 — S8 Code-tab live check NOT DONE; S1 executed; originals 14/14 md5 OK). |
| `phase22_crosscheck.md` | Phase 22 — DOCX↔PDF cross-check record (543 key numbers, 0 numeric mismatches; banned-claim sweep clean; source-fidelity sweep resolved; the h=12 fold correction). |
| `Verification_Checklist.md` | Phase 14 — full quality-control record (per-deliverable PASS/FAIL with measured values). |
| `README.md` | This file — delivery index. |
| `SHA256SUMS.txt` | SHA-256 checksums for every file in this folder except itself. Verify with `sha256sum -c SHA256SUMS.txt` from inside this folder. |

**Deliverable filenames:** this folder ships `Project_Final_Report.docx` / `.pdf` — the same names as Projects 58–60 and 62–65. The names were **kept as built** (they match the delivery pattern and the Phase 22 build outputs); no rename was made.

**Figures folder name:** the figures live in `graphs/` (the 58–65 delivery-pattern name), not `figures/` — the PNGs are byte-identical to `working/66/final/figures/`.

**Not shipped:** the `data` symlink in `working/66/final/` (points outside the delivery tree to `~/workspace/kaggle-original/66-morocco-drought/data` — never shipped, the dataset is not part of the delivery); the unexecuted source notebook `66-final.ipynb` from `working/66/final/` (the executed copy is the deliverable; the source is 114,012 B, md5 `853672c9895fe460699946dc8c98a120`); the working artefacts `build_paper66.py`, `crosscheck66.py`, `Project_Final_Report.html` and the Phase 12 execution logs (`phase12_exec_log.txt`, `phase12_exec_progress.txt`) — all remain in `working/66/final/`, unedited. Nothing was excluded for carrying a wrong number (see `Verification_Checklist.md` §4 — the sweep found none in the shipped paper outputs; one residual wording note on `REPORT-corrected.md` is recorded there honestly).

## How to reproduce

1. Original data and notebooks are under `~/workspace/kaggle-original/66-morocco-drought/` (never modified; pre/post-run md5 of 14 files identical — see `phase12_verification_log.md` §3 and `Verification_Checklist.md` §5).
2. Open `66-final.ipynb` and run all cells in a clean kernel (`~/workspace/venv_nb/bin/python`: Python 3.12, pandas 3.1.1, numpy 2.5.5, scikit-learn 1.9.1, LightGBM 4.7.0, XGBoost 3.4.1, statsmodels 0.15.0, SHAP 0.54.1; ~26 min on the audit machine — delivered run 1,582.2 s). The notebook reads the original data read-only and writes only into its own run directory.
3. The paper is generated from `working/66/final/build_paper66.py` (python-docx + WeasyPrint 70.0) from `REPORT-corrected.md` + the executed final notebook; the DOCX/PDF in this folder are the Phase 22 outputs, not re-rendered here.

---

**Author:** Muhammad Zain Mushtaq — AI/ML Engineer & Data Scientist, Multan, Pakistan

**Portfolio:** [zainmushtaq9.github.io](https://zainmushtaq9.github.io/) · **LinkedIn:** [Muhammad Zain Mushtaq](https://www.linkedin.com/in/muhammad-zain-mushtaq-ab54871b2)

**Free tools:** [CreatorToolbox](https://zainmushtaq9.github.io/creator-toolbox/) — 60 free online tools for creators, no sign-up
