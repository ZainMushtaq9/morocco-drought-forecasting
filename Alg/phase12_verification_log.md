# Phase 12 Verification Log — Project 66 (Morocco Drought and Water Observatory Panel)

Worker: Phase 12 subagent (session 06434517-5def-4730-8cfc-02c401cbc1c7). Date: 8 Dec 2026.
Parent/coordinator: 0eb536b7-5afc-4200-ad00-f796434a3557. Language: English.
Deliverables live in `~/workspace/master-research-audit/working/66/final/`.

## 1. Final notebook — format verification (programmatic, nbformat + tokenize)

- File: `final/66-final.ipynb` (source) and `final/66-final-executed.ipynb` (executed output).
- 53 code cells, 0 markdown cells, 0 comments, 0 docstrings — verified programmatically on both files.
- Built from `working/66/66-corrected.ipynb` (40 code cells) plus 13 new cells (40–52): S1 selection split (40), month-blocked CV (41), ablation (42), held-out-province arm (43), ARIMA (44), SPEI-12 (45), Diebold–Mariano (46), recalibration (47), common-test-set cell (48), bootstrap CIs (49), new figures fig09–fig13 (50), fig14–fig17 + fig18_link_a (51), final CSVs (52).

## 2. Final notebook — execution verification

- Clean full re-run (second attempt; see §7 for the first two attempts): executed 8 Dec 2026 with `~/workspace/venv_nb/bin/python`, harness `working/66/run_final2.py` (nbclient, per-cell progress log `final/phase12_exec_progress.txt`, checkpoint `66-final-executed-partial.ipynb`).
- Runtime 1,582.2 s (~26.4 min). Execution counts 1–53 sequential. Errors 0. Inline images 19.
- Log tail (`final/phase12_exec_log.txt`): `EXECUTION_OK`, `RUNTIME_S 1582.2`, `EXEC_COUNTS [1..53]`, `ERRORS 0`, `INLINE_IMAGES 19`.
- Note on harness hook semantics: in nbclient 0.11 `on_cell_execute` fires BEFORE the cell is sent to the kernel, so the progress log's `CELL_DONE` lines mark cell starts, not completions; true completion is established by the executed notebook itself (counts 1–53, 0 error outputs). No result depends on the progress log.
- Environment (as executed): Python 3.12, pandas 3.1.1, numpy 2.5.5, scikit-learn 1.9.1, LightGBM 4.7.0, XGBoost 3.4.1, statsmodels 0.15.0, SHAP 0.54.1.

## 3. Headline-number reproduction check (final run vs staged vs honest CV)

Final-notebook executed outputs reproduce the staged headlines exactly (max abs delta 0.0000):

| Metric | Final run (cells 30/32/33) | Staged | Match |
| --- | --- | --- | --- |
| AR-Ridge test R² h=1/3/6/12 | 0.8767 / 0.5942 / 0.3194 / −0.6195 | same | exact |
| Persistence test R² | 0.8735 / 0.5532 / 0.1435 / −0.6429 | same | exact |
| AR-Ridge drought F1 | 0.8582 / 0.6231 / 0.3992 / 0.0000 | same | exact |
| Persistence drought F1 | 0.8761 / 0.7634 / 0.6481 / 0.5026 | same | exact |
| Honest month-sorted CV (AR-Ridge) | 0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914 | audit-computed | exact |
| Mean test R² winner | AR-Ridge 0.2927 | same | exact |
| Mean validation R² winner | AR-Ridge 0.3146 (Ridge 0.3032) | same | exact |
| Demo | 8/12 correct (Midelt 1/4, Chefchaouen 3/4, Oued Ed-Dahab 4/4) | same | exact |
| Spatial holdout (15 prov., cell 34) | 0.8712 (h=1), −0.4222 (h=12) | same | exact |
| Zones h=1 | non-arid 0.8819, arid 0.8509 | same | exact |
| Bootstrap 95% CI, test R² (2,000 resamples, seed 42, cell 49) | [0.8666, 0.8859] / [0.5720, 0.6158] / [0.2877, 0.3471] / [−0.6885, −0.5591] | audit 10k CIs [0.8668, 0.8857] / [0.5718, 0.6162] / [0.2900, 0.3476] / [−0.6869, −0.5583] | agree to ≤0.0023 |
| Link A full precision (cell 48) | coef 5.2904193145507224e-05, SE 3.2559752303994116e-06, p 2.294939790985379e-59, R² 0.47419724902093674 | audit | exact |

Per-year values (feature year, cell 50) match the audit table exactly, including the 2026 lift (h=1 2026 R² 0.9274; full years 0.72–0.81). All S1 cells (40–49) reproduce the first full execution's outputs exactly (the first run's values were extracted to `/tmp/66-first-run.ipynb`, lost in the 8 Dec service restart; the re-run values were re-extracted to `/tmp/rerun_outputs.txt` and match the first run on every number recorded in the Phase 12 working notes).

## 4. MUST-FIX disposition — 12/12 DONE

Source: Phase 11 §4.3. All applied in `final/REPORT-corrected.md` (and, where the item is a computation, in `final/66-final.ipynb`).

- M1 (reframed title + abstract scope sentence): DONE. Title is the §4.7 reframed title verbatim; Abstract opens with the all-75 headline + CIs + the persistence-F1 loss + the 2026 lift + the gauge caveat, and closes with "not an early-warning system, not a water-management tool, and not a basis for operational decisions" + "NOT SUBMITTED" + venue + DbCL-1.0 + ODbL 1.0.
- M2 (honest CV everywhere; staged CV only as disclosed mislabelled province-blocked CV): DONE. §4.4 gives the honest month-sorted CV with folds; the staged numbers (0.8757/0.6400/0.4652/0.0072) appear only beside the correction, labelled as the mislabelled province-blocked CV. "Tight and stable" is removed.
- M3 (all-75 headline framing with zone breakdown): DONE. Abstract, §4.3 and §4.6 headline the all-75 numbers (0.8767 h=1) with non-arid (0.8819) and arid (0.8509) beside them.
- M4 (h=12 as demonstrated failure, verdict UNPREDICTABLE): DONE. §4.3, §4.5, §4.12, §6, §7: test R² −0.6195, honest CV −0.2081, slope −0.85, F1 0.0000, within-year R² −1.99, 100% misses, extreme-drought bias +2.32; "OVERFIT" replaced by UNPREDICTABLE; h=12 dropped from the forecast set after recalibration (cell 47).
- M5 (persistence F1 win stated wherever the R² win is stated): DONE. Abstract, §1, §4.3, §4.11, §5, §6, §7 all carry the F1 loss beside the R² win; §4.11 states the selection-set F1 loss in the same sentence as the R² win.
- M6 (90% target reported as not reached): DONE. Abstract, §4.3, §4.11, §6, §7: no model reaches 0.90 on test (best 0.8767) or on the selection set (max 0.6639).
- M7 (per-year + within-year R² and the 2026 lift): DONE. §4.12 + fig11: per-year table, pooled-excl-2026 0.7867/0.3900/0.1547, within-year 0.7968/0.4107/0.0466/−1.9929 (both labelled audit-computed).
- M8 (CIs on headline numbers): DONE. Bootstrap 95% CIs (cell 49, 2,000 resamples) in Abstract, §4.3 Table 5, §8.
- M9 (Methods wording: train periods + panel size): DONE. §3.4: AR-Ridge train 1992-12–2015, full-feature train 2000-05–2015, panel 32,250 rows from 1991-01.
- M10 (full reference list incl. Aderdour 2026): DONE. References §1–22: the 22 Phase 4 verified sources, Aderdour 2026 as ref. 7 with DOI 10.1007/s00704-026-06633-w; Ke et al. 2017 LightGBM cited without DOI (none retrieved); software listed separately as versions only.
- M11 (complete Limitations incl. test-based selection, no tuning, no CI as submitted, pooled-vs-per-year gap, h=12 anti-calibration): DONE. §6 covers all of these plus gauge non-recomputability, the 69-province full-feature panel, no deep model, Link B n=25, regime shift, single dataset/split, and the 90% target.
- M12 (common-test-set cell, both computations, reconciled wording): DONE — see §8 below.

All 19 overreaching sentences (O-1–O-19, Phase 9+10 §19) corrected in the report using Phase 11 §4.3 wording, EXCEPT O-16, which uses the reconciled both-computations wording (§8).

## 5. SHOULD-FIX disposition — S1–S9

- S1 (validation redesign, §17): DONE, executed in-notebook (cells 40–49, 52). Selection split fit <2014 / selection 2014–2015 (AR-Ridge selection n=1,796, full-feature n=1,652 — the §17 "~3,600 rows" estimate was wrong); selection by R² primary + F1 co-primary; AR-Ridge re-crowned on mean selection R² (0.2838) but loses F1 to persistence at h=1/3/6; month-blocked 5-fold CV with fold boundaries at month ends (fold 1 trains 1992-12–1996-06, validates 1996-07–1999-12; fold 5 trains to 2010-06, validates 2010-07–2013-12), preprocessing refit inside every fold; AR-Ridge month-blocked CV 0.8740 ± 0.0175 / 0.6338 ± 0.0610 / 0.3197 ± 0.0862 / −0.2807 ± 0.2880. NOTE: this CV is on the fit set (before 2014) and is NOT directly comparable to the honest CV on full train — both are reported with their windows. The 90% gate fails on the selection set too (max 0.6639).
- S2 (feature-group ablation): DONE, executed (cell 42). Full 30-feature set hurts Ridge and RandomForest vs SPI-only at every horizon on the selection set; refinement recorded honestly: NDVI helps RandomForest at every horizon (e.g. h=3 0.3282 vs SPI-only 0.2662) and weather helps RandomForest at h=3/6 (0.3124 / 0.2934 vs 0.2662 / 0.2088); Ridge NDVI/dam groups are neutral at h=1/3. The deep-model arm of S2 was NOT executable: no torch installed in this environment — recorded as NOT DONE with that reason; no deep model was tested and no sentence about deep models is written.
- S3 (held-out-province arm): DONE, executed (cell 43). Fresh random 20% (15 provinces, seed 123: Assa-Zag, Berrechid, Boujdour, Fahs-Anjra, Figuig, Laâyoune, Mohammadia, Moulay Yacoub, Nador, Rabat, Skhirate-Témara, Tata, Tinghir, Tétouan, Youssoufia). AR-Ridge 0.8728 / 0.5835 / 0.3871 / −0.2522 (n=1,035/1,005/960/870); persistence still wins F1 everywhere (0.8796 / 0.7534 / 0.6434 / 0.4951).
- S4 (ARIMA comparator): DONE, executed (cell 44). Order (2,0,0) by AIC on national-mean SPI-12 (AIC 49.6 / 41.0 / 42.7 for (1,0,0)/(2,0,0)/(3,0,0)). Test R² 0.8751 / 0.5575 / 0.1665 / −0.3926; selection R² 0.6601 / 0.2570 / −0.0543 / −0.3516. AR-Ridge beats ARIMA on R² at every horizon; ARIMA is less bad at h=12. One per-province ARIMA fit issued a statsmodels ConvergenceWarning (MLE failed to converge); its forecasts are included as fitted — disclosed in the report (§4.11) and here.
- S5 (SPEI-12 arm): DONE, executed (cell 45). SPI-12 vs SPEI-12 correlation 0.8653 on overlapping rows (n=31,425). SPEI-12 AR-Ridge test R² 0.8573 / 0.5588 / 0.1624 / −0.9671; selection 0.6137 / 0.2887 / 0.1954 / −0.2527. SPEI-12 is worse at every horizon and markedly worse at h=12; the headline is SPI-12-specific in that weak sense. SPEI-12 non-finite counts: 825 of 32,250 (exactly the 11-month warm-up per province, expected). The 12-row test-n difference at h=1 (SPEI 5,175 vs SPI 5,163) is consistent with the known SPI-1 July gaps (6 July months × 2 provinces) — partial characterisation of N5.
- S6 (Diebold–Mariano tests): DONE, executed (cell 46). Month-clustered HAC SEs; loss differences (AR-Ridge minus persistence) −0.0033 / −0.0294 / −0.1566 / −0.0209; statistics −0.46 / −0.58 / −0.73 / −0.03; p 0.6485 / 0.5606 / 0.4647 / 0.9743 (months 69/67/64/58). ALL non-significant — the R² edge over persistence is not statistically significant at any horizon under month clustering, including the h=6 edge (+0.1635 R²). Reported honestly in §4.3.
- S7 (recalibration + calibration figures): DONE, executed (cell 47 + fig10). Test calibration slopes 1.0218 / 1.0231 / 1.0524 / −0.8527 (reproduce the audit exactly); selection slopes 0.9106 / 0.8392 / 0.9493 / −2.1132; recalibrated test R² 0.8601 / 0.5647 / 0.3931 / −0.7669 vs raw 0.8767 / 0.5942 / 0.3194 / −0.6195 — recalibration HURTS at h=1/3, helps at h=6, and h=12 is DROPPED (negative selection slope).
- S8 (Kaggle Code-tab live check): NOT DONE. A text fetch of the dataset Code-tab URL returned no readable content (JS-heavy page); a developer instruction forbade repeating that request (including with changed arguments or another tool/endpoint). A subagent has no live browser. Carried to Phase 22 as a residual: the "first benchmark on this dataset" claim stays search-verified only and is stated with that qualification in the report (§1).
- S9 (per-province table + gauge caveat in Abstract): DONE. Per-province h=1 R² in §4.12 + fig12 (min 0.4577 Guelmim, max 0.9230 Figuig, mean 0.8322); gauge caveat in the Abstract.

## 6. Figure verification

- `final/figures/`: 18 PNGs, all verified at 300 dpi with PIL (299.9994 dpi recorded): fig01_spi12_national (3300×1500), fig02_rain_seasonality (3600×1500), fig03_spi12_by_zone (2400×1500), fig04_rain_ndvi_scatter (2400×1500), fig05_forecast_vs_actual (3600×2400), fig06_test_r2_by_model (3000×1500), fig07_coefficient_importance (2700×1500), fig08_mediation (2700×1200), fig09_cv_folds (3600×1500), fig10_calibration (3600×1500), fig11_per_year (3000×1500), fig12_per_province (3000×3600), fig13_confusion (3000×2400), fig14_f1_by_model (3000×1500), fig15_bootstrap_ci (2400×1500), fig16_spatial_holdout (2400×1500), fig17_ablation (3600×1500), fig18_link_a (2700×1500).
- New in Phase 12 (11 figures): fig09–fig13 (cell 50), fig14–fig17 + fig18_link_a (cell 51). Regenerated at 300 dpi (8): fig01–fig08.
- All 18 are embedded in `REPORT-corrected.md` with numbered captions stating n, set and run.
- Inline images in the executed notebook: 19 — the 18 saved figures plus one inline-only LightGBM SHAP importance plot (cell 35, `plt.show()` with no savefig), which is displayed in the notebook but not saved to disk. No figure is duplicated.

## 7. Execution attempts — full record

- Attempt 1 (8 Dec, first full run): 52/53 cells OK in 1,482.7 s; cell 51 failed at the Link A block with `AttributeError: 'str' object has no attribute 'sample'` — variable `m` clobbered twice (cell 44 ARIMA loop used `m = ARIMA(...)`, overwriting cell 20's rain–NDVI merge DataFrame; cell 51 fig17 loop used `for m, mk in ...`). fig18_link_a.png missing; cell 52 (CSVs) never ran. Preserved at `/tmp/66-first-run.ipynb` — LOST in the 8 Dec service restart (see below); its S1 outputs had been extracted into the Phase 12 working notes and match the successful re-run exactly.
- Fixes applied and verified in the rebuilt notebook: cell 44 `m` → `arm`; cell 51 fig17 loop `m` → `mname`; Link A block recomputes the merge as `mla`; cell 45 SPEI correlation `.dropna()` added (first run printed NaN from the 11-month warm-up NaNs); cell 50 per-year grouping changed from target-year to feature-year (`te["month"].dt.year`) so the notebook matches the audit's feature-year table.
- Attempt 2 (8 Dec ~09:57 UTC): killed at ~23.5 min elapsed by a service restart of the runtime; no executed notebook or CSVs were written (nbconvert writes at the end). The restart also wiped `/tmp` (`/tmp/run_final.py`, `/tmp/66-first-run.ipynb`, `/tmp/report_draft.md`, builder scripts). The source notebook `66-final.ipynb` and the `final/` deliverables survived (they live under `~/workspace`). The report draft was reconstructed from the working notes and rewritten directly to `final/REPORT-corrected.md` with the SPEI correlation (0.8653) filled from the successful re-run — zero placeholders in the delivered file.
- Attempt 3 (8 Dec 10:23–10:51 UTC): CLEAN FULL RUN. New harness `working/66/run_final2.py` (nbclient, per-cell progress log, checkpoint partial notebook after every cell, so a future restart loses at most one cell). First launch failed in 6 s on a callback-signature error (`on_cell_start` receives keyword `cell_index` in nbclient 0.11); fixed; a relaunch command was then killed by its own `pkill -f ipykernel_launcher` self-match (the pattern matched the agent's own shell) — no harness was running afterwards; relaunched cleanly. Runtime 1,582.2 s, counts 1–53, 0 errors, 19 inline images. Stale figures from attempts 1–2 were moved to `figures_first_run/` before attempt 3 and deleted after the clean run regenerated all 18 (the executed notebook embeds all figures, so nothing was lost).

## 8. §4.7 reconciliation as implemented

Coordinator ruling followed exactly. Cell 48 of the final notebook executes BOTH computations and prints them labelled:

- RETRAINED model (original notebook cell 28: Ridge(alpha=1.0) retrained on AR_COLS on the 69-province dropna panel, evaluated on the common test rows n=4,749/4,611/4,406/3,992): AR-Ridge 0.8781 / 0.5825 / 0.2722 / −0.6815, F1 0.8507 / 0.6258 / 0.3619 / 0.0000. These are KEPT as the §4.7 common-set check in the report.
- HEADLINE model (trained on the full 75-province panel) evaluated on the same common rows: 0.8774 / 0.5864 / 0.3070 / −0.6622, F1 0.8504 / 0.6150 / 0.4001 / 0.0000 — added as a second, labelled comparison.
- Both computations agree AR-Ridge wins on R² at every horizon; against LightGBM on the same rows the retrained model wins at every horizon (0.8781 vs 0.8238; 0.5825 vs 0.5426; 0.2722 vs 0.0680; −0.6815 vs −0.7858). The Phase 9+10 §19 O-16 "corrected wording" (replace the §4.7 numbers) was NOT used; the withdrawn D66-11 wording was NOT used.

## 9. CSV outputs (final/, provenance column on every row)

- `results_summary.csv`: 24 rows (6 models × 4 horizons), provenance "66-final.ipynb executed run" on every row.
- `phase12_s1_results.csv`: 24 rows (selection-set R²/F1 per model × horizon), provenance column present.
- `phase12_ablation_results.csv`: 80 rows (5 groups × 2 models × 4 horizons × seeds), provenance column present.

## 10. Originals unchanged

`md5sum -c working/66/pre_run_md5.txt` run 8 Dec 2026 after all Phase 12 work: 14/14 OK, 0 FAILED. Nothing in `~/workspace/kaggle-original/66-morocco-drought/` was modified, overwritten or deleted. All corrections live only in `working/66/final/`. Nothing submitted, published or modified on Kaggle/GitHub.

## 11. Audit-log update

`~/workspace/master-research-audit/audit_logs/audit_log_66.md`: Phase 12 section added (DONE) + change-history entry (this log's companion update).

## 12. Residuals carried to Phase 22

- S8 Kaggle Code-tab live check NOT DONE (text fetch returned no readable content; live browser required; subagent has none). "First benchmark on this dataset" stays search-verified only.
- N1 deep-model arm NOT DONE: no torch in the environment; Temporal Fusion Transformer / N-HiTS not installed. No deep model was tested.
- N2 external validation: none — one dataset, one time split, no province/year outside 1991–2026 Morocco ever seen.
- N3 normal-regime cohort: performance on a normal-regime cohort is unknown (test drought share 45.6–52.1% vs train 8.9–13.6%).
- N4 gauge-data acquisition: gauge data are not in the download; the publisher's gauge validation cannot be recomputed.
- N5 SPI-1 July gaps: partially characterised — the 12-row test-n difference at h=1 between the SPI and SPEI arms (5,163 vs 5,175) is consistent with the 6 July months × 2 provinces gap; the underlying cause of the 72 missing SPI-1 July rows (Casablanca + Inezgane-Aït Melloul) is still unexplained.
- N6 full-text reads of Aderdour 2026 / Bijaber 2018: not done (abstract/metadata-level verification only).
- ARIMA ConvergenceWarning: one per-province ARIMA fit failed to converge; forecasts included as fitted (disclosed, not hidden).
- Ablation nuance: the full 30-feature set hurts, but NDVI and weather groups HELP RandomForest at h=3/6 — the blanket "extra features hurt" test-set finding is refined, not simply replicated.
- Test set already spent on selection (original version): disclosed as CANNOT-FIX; the redesign fixes the procedure going forward but cannot un-spend the test set.
- The first full execution's preserved notebook (`/tmp/66-first-run.ipynb`) and the original report draft were lost in the 8 Dec service restart (`/tmp` wipe); the successful re-run reproduces every recorded value exactly, and the delivered report was rewritten from the working notes with zero placeholders — no number in the deliverables depends on the lost files.
