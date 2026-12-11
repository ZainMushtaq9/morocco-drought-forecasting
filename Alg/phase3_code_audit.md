# Phase 3 — Notebook Code Audit — Project 66: Morocco Drought and Water Observatory Panel

- **Date:** 8 Dec 2026 (audit run 8 Dec 2026 ~08:30–09:45 PKT)
- **Auditor:** Phase 2+3 worker (parent coordinator 0eb536b7)
- **Notebooks audited:**
  - `~/workspace/kaggle-original/66-morocco-drought/66-morocco-drought-full.ipynb`
    (39 code cells, 0 markdown, 0 comments, 0 docstrings — verified programmatically
    with `tokenize` + `ast`; 578 source lines; the primary build per the task)
  - `~/workspace/kaggle-original/66-morocco-drought/66-morocco-drought-original.ipynb`
    (36 code cells, 0 markdown, 0 comments, 0 docstrings; 595 source lines; the
    final notebook that produced the staged `results_summary.csv` and `figures/`)
- **Method:** every code cell of both notebooks read in full (cell dumps in
  `working/66/66-morocco-drought-full_cells.txt` and
  `working/66/66-morocco-drought-original_cells.txt`); exact cell-by-cell source
  diff between the two notebooks; clean-kernel re-execution of **both** notebooks
  via **nbclient** with `~/workspace/venv_nb/bin/python` (nbclient 0.11.0,
  scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0, pandas 3.1.1, NumPy 2.5.5,
  statsmodels 0.15.0, SHAP 0.54.1) in isolated scratch dirs
  (`working/66/reexec/`, `working/66/reexec_orig/`, `working/66/reexec_corr/`;
  data reached through a symlink to the on-disk data dir — **no data copy**,
  project folder never written to). Independent in-process recomputation of the
  AR-Ridge CV under both row orderings, and of the original notebook's
  `DROPPED_ROWS` literals against the full run's computed values.
- **Headline verdict: NEEDS CORRECTION — one Critical defect, fixed in the
  corrected notebook.** The headline numbers themselves are genuine computations:
  the clean-kernel re-execution of the full notebook reproduces AR-Ridge test R²
  **0.8767 / 0.5942 / 0.3194 / −0.6195** exactly (§1), and the original notebook's
  re-execution reproduces the staged `results_summary.csv` **byte-identically**
  and all 8 staged figures **md5-identically** (§2). But the AR-Ridge
  cross-validation quoted everywhere — test-CV 0.8757 ± 0.0048 (h=1),
  0.6400 ± 0.0085 (h=3), 0.4652 ± 0.0129 (h=6), 0.0072 ± 0.0051 (h=12) — is
  **not a time-series CV at all**: the original notebook runs `TimeSeriesSplit`
  on province-major row order, so each "fold" validates on whole provinces
  spanning the full 1992–2015 period (C-01). The genuinely time-ordered CV is
  **0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914**,
  with a collapsing last fold at every horizon — the "tight and stable" CV story
  in report §4.4 is an artefact of the row ordering, and the report's contrast
  between AR-Ridge's "tight" CV and LightGBM's unstable CV compares a
  province-blocked CV against a time-ordered one. A second Major defect: the
  full notebook's zone breakdown, spatial holdout and demo all use LightGBM
  predictions while being labelled as the best model AR-Ridge (C-02, C-03, C-04),
  and its cell 21 prints a false summary of the >500% rainfall rows (C-05).
  The corrected notebook fixes all of these (§4); its honest AR-Ridge CV is
  0.8347 / 0.5644 / 0.3276 / −0.2081, and it regenerates all 8 staged figures
  byte-identically.

## 0. The two notebooks are not two versions of one notebook — they are two different builds

The task calls the 39-cell "full" notebook the primary build, but the staged
deliverables (`results_summary.csv`, `figures/`) are the **original** notebook's
products, not the full notebook's. The source diff (exact-match cell comparison):

| | Full (39 cells) | Original (36 cells) |
|---|---|---|
| Computes in-notebook | All 6 models (persistence, AR-Ridge, Ridge, RF, XGBoost, LightGBM) | Persistence + AR-Ridge only; Ridge/RF/XGBoost/LightGBM carried as `DROPPED_ROWS` literals (cell 26) |
| AR-Ridge CV | **Not computed** (cell 31 covers LightGBM/XGBoost/Ridge/RF only) | Computed, 5-fold, all 4 horizons (cell 28) — but on province-major row order (C-01) |
| Zone breakdown | LightGBM predictions labelled AR-Ridge (cell 32) | True AR-Ridge predictions (cell 29) |
| Spatial holdout | LightGBM, 69-province panel (cell 33) | AR-Ridge, 75-province panel (cell 30) |
| Explainability figure | SHAP, LightGBM, `fig07_shap_importance.png` dpi=150 (cell 34) | AR-Ridge standardised coefficients, `fig07_coefficient_importance.png` dpi=120 (cell 31) |
| Forecast-vs-actual figure | LightGBM, `fig05_forecast_vs_actual.png` dpi=150; `fig06_horizon_r2.png` dpi=150 (cell 30) | AR-Ridge, `fig05_forecast_vs_actual.png` dpi=120; `fig06_test_r2_by_model.png` dpi=120 (cell 26) |
| Demo | LightGBM, "LightGBM (best model)", 6/12 correct (cell 37) | AR-Ridge, 8/12 correct (cell 34) |
| Outlier cell | Condensed, false >500% print (cell 21) | Full breakdown, correct (cell 21) |
| Overfit verdict h=12 | "OVERFIT" (gap 0.629) | "UNPREDICTABLE (train R² below 0.10)" |
| Common-test-set check | Absent | Present (cell 27): AR-Ridge beats LightGBM on the identical 69-province test set at every horizon |

25 cells are byte-identical between the two notebooks (cells 0–20, 22–24 and the
mediation cells, modulo the lists above). The full notebook is the six-model
computation run; the original is the final, report-facing notebook. Neither
alone reproduces the whole staged deliverable set: the full notebook cannot
produce the staged CSV's AR-Ridge CV columns, and the original cannot produce
the four dropped models' rows except as literals. The corrected notebook
(§4) merges them: all six models computed in-notebook **plus** the AR-Ridge
CV, zone, holdout, coefficient and demo analyses, all from the best model.

## 1. Clean-kernel re-execution of the FULL notebook (39 cells)

- **Command:** `~/workspace/venv_nb/bin/python run_reexec.py` — nbclient
  `NotebookClient`, kernel `python3` (venv_nb), `timeout=3600`, cwd
  `working/66/reexec/` (notebook copy only; `data/` is a symlink to the on-disk
  data dir). Log: `working/66/phase3_reexec_log.txt`.
- **Result — SUCCESS, 8 Dec 2026. Runtime 231.9 s. Exit code 0. Errors: 0.
  Execution counts: 1–39 sequential, all 39 cells.** Sources byte-identical to
  the stored notebook. Stdout compared cell-by-cell against the stored outputs:
  **31 of 39 cells byte-identical; the other 8 differ only in blank-line
  placement inside stream outputs** (cells 3, 6, 24, 25, 26, 30, 31, 32 — a
  blank line appears one line earlier or later; every non-blank line and every
  number is identical). **All 8 inline PNGs are byte-identical (md5) to the
  stored PNGs.** Regenerated on-disk figures fig01–fig04 and fig08 are
  md5-identical to the staged figures; fig05/fig06/fig07 differ in filename
  and/or dpi by design (see §0 — the staged fig05/06/07 are the original
  notebook's, dpi=120; the full notebook saves fig05 LightGBM dpi=150,
  `fig06_horizon_r2.png`, `fig07_shap_importance.png`).
- **Headline numbers reproduced exactly (local run):**

| Metric | Stored output | Re-executed | Delta |
|---|---|---|---|
| AR-Ridge test R² h=1 / 3 / 6 / 12 | 0.8767 / 0.5942 / 0.3194 / −0.6195 | identical | 0 |
| AR-Ridge test RMSE h=1 / 3 / 6 / 12 | 0.3361 / 0.6143 / 0.8054 / 1.2780 | identical | 0 |
| AR-Ridge drought F1 h=1 / 3 / 6 / 12 | 0.8582 / 0.6231 / 0.3992 / 0.0000 | identical | 0 |
| Persistence test R² h=1 / 3 / 6 / 12 | 0.8735 / 0.5532 / 0.1435 / −0.6429 | identical | 0 |
| Persistence drought F1 (best at every horizon) | 0.8761 / 0.7634 / 0.6481 / 0.5026 | identical | 0 |
| Ridge / RF / XGBoost / LightGBM test R², all horizons | as stored (24-row table) | identical | 0 |
| LightGBM CV (5-fold, all horizons) | 0.7655 / 0.3342 / −0.2558 / −1.7938 | identical | 0 |
| Ridge / RF / XGBoost CV h=1 (3-fold) | 0.7790 / 0.7669 / 0.7527 | identical | 0 |
| Split counts (usable/train/val/test, both panels, all horizons) | as stored | identical | 0 |
| SHAP top features (spi12 1.0221, dam_pct_nat 0.0671, spi6 0.0583, …) | as stored | identical | 0 |
| Mediation Link A (n=23,850, coef 5e-05, theta 3e-05) and Link B (n=25, indirect 7.18, CI −2.89 to 16.79) | as stored | identical | 0 |
| `results_summary.csv` written by cell 38 | 24 rows | **identical except AR-Ridge CV columns (empty — C-03) and 2 last-digit float diffs** (RF Pearson r 0.9282843328481267→…127 and 0.5967917213016156→…169 — floating-point nondeterminism at the 16th digit, immaterial) | — |

## 2. Clean-kernel re-execution of the ORIGINAL notebook (36 cells) — the staged deliverables reproduce exactly

- **Command:** same nbclient setup, cwd `working/66/reexec_orig/`.
  Log: `working/66/phase3_reexec_orig_log.txt`.
- **Result — SUCCESS, 8 Dec 2026. Runtime 31.4 s. Errors: 0. Execution counts
  1–36 sequential.** 23 of 36 cells byte-identical to stored outputs; the other
  13 differ only in blank-line placement; **0 numeric differences in any cell**
  (every float in every stored output matches the re-execution).
- **Staged `results_summary.csv`: byte-identical to the re-executed output.**
  **All 8 staged figures: md5-identical to the re-executed figures**
  (fig01 `2e5b2b77…`, fig02 `d659bb0d…`, fig03 `6934ca8c…`, fig04 `b82048cb…`,
  fig05 `d1081fd0…`, fig06 `86596960…`, fig07 `53a2e82e…`, fig08 `6db90d52…`).
  The staged deliverables are therefore genuine, exactly reproducible
  computations of the original notebook — with the defects listed in §3, which
  the original notebook shares (C-01, C-05's correct version excepted) or
  introduces (C-06).
- **Original-file integrity:** md5s recorded BEFORE any run in
  `working/66/pre_run_md5.txt` (both notebooks, `results_summary.csv`,
  `report.md`, all 9 data files + metadata) and verified AFTER every run:
  **all 15 files OK, byte-identical** (full `496f868f…`, original `23128feb…`).
  The notebooks write only into the scratch dirs in these runs (figures are
  `savefig` files in the scratch dir; `results_summary.csv` likewise).

## 3. Issue table (cell-by-cell)

Severity: **Critical** = the central claim is wrong; **Major** = wrong numbers or
a broken central claim; **Minor** = real defect with small or bounded effect;
**Info** = observation / limitation, no code change needed. Cell numbers refer to
the full notebook unless marked "orig".

| # | Cell(s) | Original code (essence) | Problem | Correction | Test result |
|---|---|---|---|---|---|
| C-01 | orig 28 (AR-Ridge CV) | `tr = AR_TRAIN[h]` then `TimeSeriesSplit(n_splits=5)` with no sort; `AR_TRAIN` comes from `panel.sort_values(["province","month"])` | **CRITICAL — the "5-fold TimeSeriesSplit CV" is not time-ordered.** The train frame is province-major sorted, so fold 1 trains on ~13 whole provinces and validates on the next ~14 whole provinces, all spanning 1992-12–2015-12 (verified: fold-1 val months 1992-12..2015-12, 14 provinces). It is a **province-grouped CV mislabelled as a time-series CV**. It reproduces the staged values exactly (0.8757/0.64/0.4652/0.0072). The genuinely time-ordered CV (month-sorted, as the full notebook's cell 31 does for the other models) is 0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914, with a collapsing last fold at every horizon (h=1: 0.7081; h=3: 0.3584; h=6: 0.09; h=12: −0.46). The report §4.4 "folds are tight and stable" claim and the AR-Ridge-vs-LightGBM CV contrast are artefacts of comparing a province-blocked CV against a time-ordered one. The full notebook does not compute AR-Ridge CV at all, so the staged CV values exist only via this flawed cell. | **Fixed in corrected notebook:** new cell 32 computes AR-Ridge CV on `AR_TRAIN[h].sort_values("month")`, 5-fold, all horizons, filling the CSV's CV columns in-notebook. | Corrected run: **CV 0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914** — identical to the independent month-sorted recomputation (§5). The staged "tight" CV is superseded; report §4.4 must be rewritten (Phase 12/22). |
| C-02 | full 32 (zone breakdown) | `te = TEST_FRAMES[h]; pred = LGBM_MODELS[h].predict(...)` then prints `BEST_NAME, "horizon", h, zone_name, ...` with BEST_NAME = "AR-Ridge" | **MAJOR — wrong-model attribution.** The zone/weak-gauge numbers are LightGBM predictions on the 69-province panel, labelled as AR-Ridge. They differ materially from the true AR-Ridge zone numbers: h=1 non-arid 0.8326 (vs true 0.8819), arid 0.7177 n=552 (vs true 0.8509 n=966), weak-gauge 0.8109 (vs true 0.8634); h=6 non-arid 0.0682 (vs true 0.2979). The report §4.6 quotes the true AR-Ridge numbers (from the original notebook), so the full notebook's cell-32 output contradicts the report. | **Fixed:** zone breakdown uses `AR_TEST`/`AR_MODELS` (orig cell 29). | Corrected run cell 33 prints the true AR-Ridge zone numbers (0.8819/0.5891/0.2979/−0.6863 non-arid; 0.8509/0.6142/0.4093/−0.3798 arid), matching report §4.6. |
| C-03 | full 31 (CV) + full 38 | Cell 31 sets CV only for LightGBM (all h), XGBoost/Ridge/RF (h=1); AR-Ridge and persistence are never given CV values, yet the staged CSV carries AR-Ridge CV 0.8757/0.64/0.4652/0.0072 | **MAJOR — the full notebook cannot reproduce the staged CSV.** Its re-executed CSV has empty AR-Ridge CV columns (§1). The staged CSV is the original notebook's product (orig cell 28 + literals), not the full notebook's. A reader re-running the "primary" notebook gets a different CSV. | **Fixed:** the corrected notebook computes AR-Ridge CV in-notebook (new cell 32, C-01) and trains all six models in-notebook, so its CSV is self-contained. | Corrected CSV differs from staged **only** in the AR-Ridge CV columns (the honest values) and 2 last-digit RF floats (§4). |
| C-04 | full 33 (spatial holdout), full 37 (demo), full 30 fig05 | Cell 33 trains LightGBM on the 69-province panel (n_test 966, R² 0.8059 h=1); cell 37 demos LightGBM as "LightGBM (best model)" (6/12 correct); cell 30 fig05 plots LightGBM forecasts | **MAJOR — best-model analyses run on the wrong model.** Best model by mean test R² is AR-Ridge, but these three cells analyse LightGBM. Report §4.7 (spatial 0.8712, n=1,035) and §4.10 (demo 8/12) quote the AR-Ridge versions from the original notebook, so the full notebook's outputs contradict the report. | **Fixed:** spatial holdout (orig cell 30), demo (orig cell 34) and fig05 (orig cell 26, AR-Ridge 2-panel) all use AR-Ridge. | Corrected run: spatial 0.8712 (n=1,035) / −0.4222 (n=870); demo 8/12 correct; fig05 md5-identical to staged. |
| C-05 | full 21 | `print("pct_of_normal > 500 rows", ..., "all are dry-summer months with monthly normal below 0.1 mm")` | **MAJOR — false printed claim.** Only 29/334 rows have normal < 0.1 mm and only 229/334 are Jun–Aug; 60 have normal ≥ 10 mm (max 80.89 mm, Sidi Slimane Jan 1996 — a genuine wet-month extreme). The original cell 21 computes the correct breakdown. The report §4.1 states the correct numbers, so the full notebook contradicts the report. | **Fixed:** cell 21 replaced with the original's exact breakdown + honest outlier sentence. | Corrected run cell 21 prints "334 months Jun-Aug 229 other months 105 … normal < 0.1 mm rows 29 … normal >= 10 mm rows 60 max normal 80.89". |
| C-06 | orig 26 (`DROPPED_ROWS`) | 16 rows × 12 values = 192 numbers as literals, written into `results_summary.csv` by orig cell 35 | **MAJOR (provenance, original notebook only) — hard-coded result literals.** Ridge/RF/XGBoost/LightGBM rows are not computed by the final notebook. **Verified accurate:** all 192 literal values match the full run's recomputed values exactly (0 mismatches vs both the full re-execution CSV and the staged CSV), so this is provenance, not fabrication — but a reader re-running the final notebook cannot reproduce 16 of its 24 CSV rows from that notebook alone. | **Fixed in the corrected notebook:** all six models are trained in-notebook (full cells 25–29 kept); no literals remain. | Corrected run trains all six models; its CSV matches the staged CSV on all 16 dropped-model rows exactly. |
| C-07 | full 32 (overfit verdict) | `if gap < 0.05 ... elif gap < 0.15 ... else OVERFIT` applied to AR-Ridge h=12 (gap 0.629) | **Minor — misleading verdict label.** At h=12 train R² is 0.0096: the model learns nothing even in-sample, which is unpredictability, not classic overfitting. The original cell 29 labels this case UNPREDICTABLE; the report §4.5 uses that framing. | **Fixed:** verdict logic from orig cell 29 (train R² < 0.10 → UNPREDICTABLE). | Corrected run cell 33 prints "UNPREDICTABLE at this horizon (train R2 below 0.10 …)" for h=12. |
| C-08 | full 30 (fig06), full 34 (fig07) | `fig06_horizon_r2.png` dpi=150; `fig07_shap_importance.png` dpi=150 | **Minor — figure filenames/dpi do not match the staged set.** Staged: `fig06_test_r2_by_model.png` and `fig07_coefficient_importance.png`, both dpi=120 (original notebook). The full notebook's saved figures cannot regenerate the staged `figures/` set (fig05 likewise: LightGBM dpi=150 vs staged AR-Ridge dpi=120). | **Fixed:** fig05/fig06/fig07 saved with the staged names at dpi=120 (orig cells 26/31). | Corrected run regenerates **all 8 staged figures md5-identically** (§4). |
| C-09 | full 10 | `print("... well-behaved in arid provinces (cell 10)")` | **Minor — wrong self-reference.** The zone table is cell 9. | **Fixed:** "(cell 9)". | Corrected run cell 10 prints "(cell 9)". |
| C-10 | full 34 | `bg = TRAIN_FRAMES[1].sample(200, random_state=42)[FEATURES]` then `ex = shap.TreeExplainer(LGBM_MODELS[1])` | **Minor — dead variable.** `bg` is computed but never passed to the explainer. No numeric effect. | Not changed (harmless; kept so the SHAP block stays byte-identical to the full notebook). | — |
| C-11 | full 23–24 | Lags via `groupby("province").shift(lag)`; rolling means ending at *t*; targets via `shift(-h)`; `annual_normal` from the 1991–2020 climatology | **Info — no leakage in the feature construction.** Every feature is a value at *t* or earlier; every target is SPI-12 at *t+h*. The 1991–2020 normal ends before the test period, so it leaks nothing into test. Verified by code reading + the split replay in Phase 2 (all counts exact). | Not changed. | — |
| C-12 | full 23 | `spiw` pivot: SPI-1 July rows missing for Casablanca / Inezgane-Aït Melloul (Phase 2, P2-7) → `spi1` NaN → those province-months drop from the full-feature panel via `dropna` | **Info — silent row loss.** 72 province-months are absent from the panel for a dataset reason, not a code reason; the notebook never mentions it. Bounded effect (SPI-1 is one of 30 features; the dropped rows are July rows of 2 provinces). | Not changed; flagged for Phase 12/22 data description. | — |
| C-13 | full 20, 35 | Province-demeaned anomalies via `groupby("province").transform(lambda s: s - s.mean())` over the full 2000–2026 span | **Info — full-sample demeaning in descriptive/mediation cells.** The province means include test-period years. For the cell-20 correlation this is descriptive; for Link A (cell 35) province fixed effects are estimated on the full sample by construction (standard FE practice), so this is a methodological note, not leakage into the forecast models (which never use these columns). | Not changed. | — |
| C-14 | full 31 | LightGBM CV: `tr.sort_values("month")` (correct time ordering); other models' CV only at h=1, 3-fold; no CV for persistence | **Info — CV coverage is uneven.** The full notebook's own CV cell is correctly time-ordered (unlike orig cell 28), but it covers LightGBM fully and the other tree/linear models only at h=1. The report quotes exactly what is computed, so no misstatement — but Phase 5/6 should add h=3/6/12 CV for Ridge/RF/XGBoost for comparability. Note `sort_values("month")` can split a single month across a fold boundary (within-month straddle); bounded, no cross-province leakage. | Not changed. | — |
| C-15 | full 30 | "90 PCT RULE: a model is kept if test R2 >= 0.90 at the 3-month horizon" — but no model is actually kept/dropped by the rule; BEST_NAME is chosen by mean test R² | **Info — the rule is descriptive, not enforced.** No numeric effect; the 90% non-achievement is reported honestly in both notebooks. | Not changed. | — |
| C-16 | full 36 | Bootstrap: `rngb.randint` per iteration with `RandomState(42)`; 2,000 bootstraps, all succeed | **Info — deterministic and complete.** Link B indirect effect 7.18, CI −2.89 to 16.79 reproduces exactly. | Not changed. | — |
| C-17 | full 35 | Link A FE OLS prints coef 5e-05, SE 0.0, p 0.0 (5-dp rounding) | **Info — printed precision, not a wrong value.** True SE/p are below printed precision (verification log flag 2; report §6 states the caveat). Full-precision values should be read before citation (Phase 8). | Not changed. | — |
| C-18 | full 1 | `CANDIDATES = ["data", ".", "/kaggle/input"]`, no absolute fallback | **Info — portability note.** The notebook runs as stored only where a `data/` dir (or `/kaggle/input`) exists next to it. The audit ran it via a `data/` symlink; on any other machine the relative `data/` candidate must exist. | Not changed. | Scratch runs resolved `data/` via symlink (the only setup difference). |

**Issue counts:** Critical 1 (C-01); Major 5 (C-02, C-03, C-04, C-05, C-06);
Minor 4 (C-07, C-08, C-09, C-10); Info 8 (C-11–C-18). Total 18 issues.
Hard-coded result literals found: 192 numbers in orig cell 26 (C-06), all verified
accurate (0 mismatches) before being removed in the corrected notebook. No
manually inserted outputs found in either notebook (all stored outputs are genuine
execution transcripts; the 8/13 differing cells differ only in blank-line placement).

## 4. Corrected notebook

- **File:** `~/workspace/master-research-audit/working/66/66-corrected.ipynb`
  (40 code cells, 0 markdown, 0 comments, 0 docstrings — verified programmatically
  with `tokenize` + `ast`; no stored outputs yet — it is the clean pre-execution
  source). Clean pre-execution source preserved as
  `reexec_corr/66-corrected-run.ipynb` by the runner. Builder:
  `working/66/build_corrected.py`. All cell ids unique (one duplicate id from
  the copied CV cell was caught by nbformat on the first run and fixed with a
  fresh uuid in the builder; the corrected notebook was then re-executed from
  the fixed file).
- **Fixes applied (7 cells changed + 1 cell inserted, nothing else):**
  1. **Cell 10 (C-09):** "(cell 10)" → "(cell 9)".
  2. **Cell 21 (C-05):** original notebook's exact >500% breakdown + honest
     outlier sentence.
  3. **Cell 25 (C-03/C-06):** saves `AR_MODELS`/`AR_TRAIN`/`AR_VAL`/`AR_TEST`
     (original cell 25), so later cells can reuse the best model; all six models
     still trained in-notebook.
  4. **New cell 32 (C-01/C-03):** AR-Ridge 5-fold TimeSeriesSplit CV on
     month-sorted train rows, all horizons, filling the CSV's CV columns.
  5. **Cell 30 (C-04/C-08):** comparison figures use AR-Ridge (fig05 2-panel)
     and the staged fig06 name/order at dpi=120; final print states all rows
     are recomputed in-notebook.
  6. **Cell 33, ex-32 (C-02/C-07):** AR-Ridge overfit verdicts (with
     UNPREDICTABLE) + true AR-Ridge zone/weak-gauge breakdown (orig cell 29).
  7. **Cell 34, ex-33 (C-04):** AR-Ridge spatial holdout (orig cell 30).
  8. **Cell 35, ex-34 (C-08):** SHAP print kept (LightGBM, labelled; its
     savefig dropped so the figure set stays at 8) + AR-Ridge coefficient
     importance as fig07 (dpi=120) + AR-Ridge counterfactual, both parts
     (orig cell 31).
  9. **Cell 38, ex-37 (C-04):** AR-Ridge demo (orig cell 34), 8/12 correct.
- **What was deliberately NOT changed:** the target definition (SPI-12 at *t+h*);
  the split (train < 2016 / val 2016–2020 / test ≥ 2021); the 30-feature panel
  and the AR 8-feature set; all model hyperparameters; the LightGBM/XGBoost/
  Ridge/RF CV cell (correctly month-sorted already); the threshold-free
  evaluation (no threshold tuning anywhere); the mediation cells; the
  `prep`-equivalent (Ridge pipelines fit their scalers on train only via
  `Pipeline`); the demo case selection (same 3 province-months).
- **Corrected re-execution:** `~/workspace/venv_nb/bin/python run_corrected.py`
  (nbclient, same scratch setup, fresh `reexec_corr/` dir). **Runtime 208.0 s
  (final run from the fixed file; first run 224.5 s).
  0 errors, 40 cells, execution counts 1–40 sequential.** Log:
  `working/66/phase3_reexec_corrected_log.txt`.
- **Corrected-run results (diff vs the staged deliverables):**

| Check | Result |
|---|---|
| AR-Ridge test R² h=1/3/6/12 | 0.8767 / 0.5942 / 0.3194 / −0.6195 — **unchanged, exact** |
| All other 20 CSV rows (persistence, Ridge, RF, XGBoost, LightGBM) | **Identical to staged**, except 2 last-digit RF Pearson-r floats (16th digit) |
| AR-Ridge CV (the fix) | **0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914** (was the province-blocked 0.8757 / 0.6400 / 0.4652 / 0.0072) |
| AR-Ridge CV folds h=1 | [0.8844, 0.8633, 0.8493, 0.8683, 0.7081] — last fold collapses |
| Zone (AR-Ridge, true) | non-arid 0.8819 / 0.5891 / 0.2979 / −0.6863; arid 0.8509 / 0.6142 / 0.4093 / −0.3798 — matches report §4.6 |
| Spatial holdout (AR-Ridge) | 0.8712 (n=1,035) h=1; −0.4222 (n=870) h=12 — matches report §4.7 |
| Demo (AR-Ridge) | 8/12 correct — matches report §4.10 |
| Counterfactual (AR-Ridge) | rain +50% → change 0.00; SPI-12 −0.5 → −0.50 — matches report §4.8 (the LightGBM counterfactual, change −0.01, is also still printed in the SHAP block) |
| Figures | **All 8 md5-identical to the staged figures** (fig01–fig08) |
| Cell 21 >500% print | Correct breakdown (229 Jun–Aug / 105 other; 29 normal < 0.1 mm; 60 normal ≥ 10 mm) |

- **Reading the corrected CV:** the honest time-ordered CV is 4.1 points lower
  than the staged value at h=1, 7.6 lower at h=3, 13.8 lower at h=6, and
  −0.2081 instead of +0.0072 at h=12 — and its standard deviations are 5–37×
  larger (0.0643–0.1914 vs 0.0048–0.0129). The "tight and stable" CV was the
  province-blocked artefact: provinces are interchangeable, so validating on
  held-out provinces at the *same* times looks stable; validating on *later*
  times (the actual deployment direction) shows the same fold instability as
  LightGBM. The headline test R² values are unaffected — they were always
  genuine — but any claim about CV stability, and any model comparison that
  leans on the AR-Ridge CV, must use the corrected numbers. The 90% target is
  still not reached (best test 0.8767, best honest CV mean 0.8347).

## 5. The CV ordering proof (independent recomputation)

Rebuilt the panel independently (Phase 2 code path) and ran AR-Ridge 5-fold
TimeSeriesSplit CV under both row orderings, all horizons:

| h | Province-major order (orig cell 28, as stored) | Month-sorted order (honest time-series CV) |
|---|---|---|
| 1 | folds [0.8774, 0.8783, 0.8763, 0.8800, 0.8663] mean **0.8757** std 0.0048 | folds [0.8844, 0.8633, 0.8493, 0.8683, 0.7081] mean **0.8347** std 0.0643 |
| 3 | [0.6426, 0.6460, 0.6450, 0.6432, 0.6232] mean **0.6400** std 0.0085 | [0.6599, 0.6734, 0.6235, 0.5066, 0.3584] mean **0.5644** std 0.1185 |
| 6 | [0.4708, 0.4626, 0.4836, 0.4651, 0.4438] mean **0.4652** std 0.0129 | [0.4162, 0.4839, 0.3749, 0.0900, 0.2731] mean **0.3276** std 0.1371 |
| 12 | [0.0084, 0.0126, 0.0114, 0.0054, −0.0018] mean **0.0072** std 0.0051 | [−0.4600, −0.0074, −0.0229, −0.4095, −0.1406] mean **−0.2081** std 0.1914 |

Province-major fold 1 validates on months 1992-12–2015-12 across 14 provinces
after training on 13 other provinces — a spatial split, not a temporal one.
The province-major column reproduces the staged CSV values exactly; the
month-sorted column reproduces the corrected notebook's values exactly.

## 6. Open items for later phases

1. Phase 12/22: rewrite report §4.4 with the honest CV (0.8347 / 0.5644 /
   0.3276 / −0.2081) and drop the "tight and stable" claim and the
   AR-Ridge-vs-LightGBM CV contrast; update the abstract and §7 conclusion,
   which quote CV 0.8757 ± 0.0048 and 0.6400 ± 0.0085.
2. Phase 12/22: the corrected notebook is now the single self-contained build —
   adopt it as the final notebook (40 cells, 0 markdown, 0 comments); the staged
   `results_summary.csv` must be replaced with the corrected run's CSV (only the
   AR-Ridge CV columns change); the staged figures are already identical.
3. Phase 5/6: add h=3/6/12 CV for Ridge/RF/XGBoost (C-14) so the CV comparison
   is complete; run the AR-Ridge same-train-window sensitivity (Phase 2, P2-1);
   add CIs / repeated seeds for the headline test R²; state the test/train
   drought-share gap with every test F1 (Phase 2, P2-2).
4. Phase 7/8: verify every figure against the corrected notebook (fig05/06/07
   provenance is now clean); resolve the report's "headline metrics on the 61
   non-arid provinces" framing against the all-province headline numbers
   (0.8767 is computed on all 75 provinces; the non-arid-only value is 0.8819);
   fix the §3.3/§3.4 train periods and panel size (Phase 2, P2-1) and the
   wheat-missing-years wording (Phase 2, P2-9); read Link A coefficients at
   full precision before citation (C-17).
5. Phase 4: the novelty claim rests on the benchmark, not on the CV — but any
   sentence citing the CV stability must be re-examined in light of C-01.

---
*Phase 3 code audit complete. Original notebooks and all original files verified
byte-identical after every run (15/15 md5 OK). The headline test R² values
0.8767 / 0.5942 / 0.3194 / −0.6195 reproduce exactly; the staged AR-Ridge CV
values do not survive a correctly ordered re-computation and are replaced in the
corrected notebook by 0.8347 / 0.5644 / 0.3276 / −0.2081. Corrected notebook
executed cleanly (40 cells, 208.0 s, 0 errors); corrected figures are
md5-identical to the staged set.*
