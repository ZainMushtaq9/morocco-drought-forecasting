# Phases 5 + 6 — Model & Technology Audit and Training & Validation Verification — Project 66: Morocco Drought and Water Observatory Panel

- **Project:** 66-morocco-drought (75 provinces, 1991–2026; panel 32,250 province-months; target SPI-12 at *t+h*, *h* ∈ {1, 3, 6, 12})
- **Auditor:** Phases 5+6 worker (subagent), 8 Dec 2026
- **Inputs read:** `audit_logs/audit_log_66.md`, `working/66/phase2_dataset_audit.md`, `working/66/phase3_code_audit.md`, `working/66/66-corrected.ipynb` (all 40 cells re-read), `working/66/reexec_corr/results_summary.csv` (the Phase 3 corrected run), and the staged `results_summary.csv` (used only as a comparison target for the staged AR-Ridge CV values, never as the source of a claimed number)
- **Environment:** `~/workspace/venv_nb/bin/python` — Python 3.12, scikit-learn 1.9.1, XGBoost 3.4.1, LightGBM 4.7.0, pandas 3.1.1, NumPy 2.5.5, SciPy 1.18.1 (same environment as the Phase 3 re-execution)
- **Method:** every number below was recomputed from the on-disk data in this pass. No notebook was re-executed as a notebook; the corrected notebook's cells 0–24 were executed in-process (scripts A–C) to rebuild the panel, and all six models were refit from that panel with the exact hyperparameters of the corrected notebook. No project file was written. Pre/post-run md5s of the 2 original notebooks, the staged CSV, the corrected notebook and the corrected run's CSV and executed notebook are identical (`phase5_6_pre_run_md5.txt` vs `phase5_6_post_run_md5.txt` — diff empty).
- **Headline under audit (corrected):** AR-Ridge test R² **0.8767** (1-month), **0.5942** (3-month headline), **0.3194** (6-month), **−0.6195** (12-month); honest month-sorted CV R² **0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914**; persistence best drought-event F1 at every horizon; 90% NOT reached. The staged AR-Ridge CV (0.8757 ± 0.0048 / 0.6400 ± 0.0085 / 0.4652 ± 0.0129 / 0.0072 ± 0.0051) is the Phase 3 finding C-01 — a province-blocked CV mislabelled as TimeSeriesSplit — and is quoted here only beside the correction, per the standing rule. It is never quoted as a time-series CV.

## 0. What this phase verified, in one paragraph

The corrected model comparison is arithmetically honest: an independent refit of all six models on all four horizons reproduces the Phase 3 corrected run **exactly — max abs delta 0.0000 on all 168 metric values** (6 models × 4 horizons × 7 metrics, full precision), plus the honest AR-Ridge CV folds, the notebook's own CV cells, the true AR-Ridge zone breakdown, and the demo (8/12). The open items from Phases 2+3 are all closed by measurement: (1) the AR-Ridge same-train-window sensitivity (P2-1) shows the 23-year train window does **not** explain the AR-Ridge edge — trained on the same 2000-05–2015 window it scores 0.8771 / 0.5907 / 0.2903 / −0.6494, i.e. the edge survives with 32% fewer training rows; (2) the CV gaps are filled — honest 5-fold month-sorted CV now exists for every model at every horizon, and **no** model is stable: every model's CV collapses at h=12 and every model except AR-Ridge is already negative at h=6; (3) bootstrap 95% CIs (10k resamples) are added for every headline test R² and F1, and 5-seed stability for the three stochastic models; (4) the test/train drought-share gap is stated with every test F1 (train 8.9–13.6% vs test 45.6–52.1%); (5) per-zone and per-province breakdowns are recomputed with the correct model (AR-Ridge, not LightGBM-labelled); (6) the 90% gate is confirmed failed — no model reaches 0.90 at any horizon on test or on honest CV. Three findings qualify the paper's conclusions: (a) **model selection uses the held-out test set** (best model by mean test R², corrected cell 30) — though val-based and CV-based selection would pick the same winner, so the outcome is unchanged; (b) **the AR-Ridge edge over persistence is tiny at h=1** (+0.0032 R², paired-bootstrap CI [0.0013, 0.0066]) and **persistence beats AR-Ridge on drought-event F1 at every horizon** (McNemar p < 0.001 at h=1/3/6) — the headline R² win is not a drought-detection win; (c) **the 22 non-SPI features hurt, they do not help** — the 30-feature Ridge loses to the 8-feature AR-Ridge at every horizon, and all three tree ensembles on 30 features lose to it too, so the "full-feature" panel adds noise, not signal, for this linear target.

---

# PHASE 5 — Model & Technology Audit

## 5.1 Is Ridge regression justified for this panel problem?

**Verdict: justified, and the comparison is broad enough for the claim made — but "best model" means best at fixed, untuned settings only, and the winning model is the simplest one tried.**

Evidence:

| Comparator | Score on this dataset / split | What it means |
|---|---|---|
| **AR-Ridge (8 SPI features, α=1.0) — KEPT** | **Test R² 0.8767 / 0.5942 / 0.3194 / −0.6195; honest CV 0.8347 / 0.5644 / 0.3276 / −0.2081** | Best test R² at every horizon; best honest CV mean at every horizon; best mean test R² (0.2927). The win is significant vs Ridge and vs persistence on R² at h=1/3/6 (paired-bootstrap CIs exclude 0, §5.5) but the h=1 edge over persistence is 0.0032 R² — within the seed noise of the tree models. |
| Ridge (30 features, α=1.0) | Test R² 0.8719 / 0.5651 / 0.2033 / −0.6731; honest CV 0.7894 / 0.3867 / −0.2692 / −1.4937 | Same estimator, 22 extra features (NDVI, weather, dam, calendar) — loses at every horizon. The extra features hurt a linear model on this target (§5.6). |
| RandomForest (100 trees, leaf 2) | Test R² 0.8540 / 0.5535 / 0.0721 / −0.7778; CV 0.7827 / 0.3470 / −0.3046 / −1.6930 | Train R² 0.9856 at h=1 vs test 0.8540 — memorises train, generalises worse than the linear models. |
| XGBoost (200 trees, depth 5) | Test R² 0.8441 / 0.5410 / 0.0778 / −0.8420; CV 0.7684 / 0.3455 / −0.2207 / −1.6353 | Below both linear models at every horizon; train R² 0.9592 at h=1. |
| LightGBM (500 iters, 31 leaves) | Test R² 0.8238 / 0.5426 / 0.0680 / −0.7858; CV 0.7655 / 0.3342 / −0.2558 / −1.7938 | Worst test R² at h=1 of the six; train R² 0.9861 at h=1. |
| Persistence (predict current SPI-12) | Test R² 0.8735 / 0.5532 / 0.1435 / −0.6429; CV 0.8054 / 0.3610 / −0.3067 / −1.7549 | **Best drought-event F1 at every horizon** (0.8761 / 0.7634 / 0.6481 / 0.5026) and within 0.0032 R² of AR-Ridge at h=1. The honest comparator the paper must lead with for the drought-detection claim (§5.4). |

A linear model on lagged SPI is the right family for a target that is, by construction, a 12-month moving standardisation of rainfall: SPI-12 at *t+h* shares 12−*h* rainfall months with SPI-12 at *t*, so the target is largely an autoregressive object and the persistence baseline already captures most of it (test R² 0.8735 at h=1). The tree ensembles add capacity the target does not reward — they overfit train (train R² 0.95–0.99) and lose on test and on CV at every horizon. No neural/deep comparator is missing in a way that matters here: the target is a smooth univariate-per-province series with 8 informative lags, and the linear model already sits within 0.0032 of the no-training persistence baseline at h=1; there is no headroom a deeper model could plausibly claim. The technology gap is different: **no hyperparameter tuning was performed for any model** (all six use fixed settings; α=1.0, 100 trees, depth 5, 31 leaves are all unsearched), so the comparison identifies the best of six fixed configurations, not the best achievable model (issue M5). The honest claim is "AR-Ridge is the best of the six fixed configurations tried" — and, more sharply, "the 8 SPI lags are all the signal there is; the other 22 features add nothing" (§5.6).

## 5.2 Model comparison table

Performance is the **independent refit in this phase** (§5.3), which equals the Phase 3 corrected run exactly. CV is the honest 5-fold month-sorted TimeSeriesSplit on train only, computed for all models in this phase (§6.3). Ranks are by test R² as the notebook ranks them; statistical significance is assessed in §5.5, not in this table.

| Model | Reason for Selection | Performance (test R² / honest CV mean / train R²) | Limitations | Final Decision |
|---|---|---|---|---|
| **AR-Ridge (8 SPI features, Ridge α=1.0, StandardScaler) — KEPT** | Best test R² and best honest CV at every horizon; simplest model tried; wins on the common 69-province test set too (sensitivity, §5.6) | **0.8767 / 0.5942 / 0.3194 / −0.6195**; CV **0.8347 / 0.5644 / 0.3276 / −0.2081**; train 0.8737 / 0.6371 / 0.4637 / 0.0096 | Edge over persistence is 0.0032 R² at h=1 (within tree-model seed noise); loses to persistence on drought-event F1 at every horizon (§5.4); CV last fold collapses at every horizon (0.7081 / 0.3584 / 0.09 / −0.46); h=12 is unpredictable, not overfit (train R² 0.0096); selected on the test set (§6.2, check 1); no tuning (M5) | **KEEP as the reported model, but downgrade "best" to "best test R² among the six fixed configurations".** The honest claim is the R² edge at h=3 (+0.0332 vs persistence, +0.0213 vs Ridge) and h=6 (+0.1635 vs persistence) — not an h=1 edge and not a drought-detection edge. |
| Ridge (30 features, α=1.0) | Same estimator on the full feature set; the direct test of whether the 22 non-SPI features help | 0.8719 / 0.5651 / 0.2033 / −0.6731; CV 0.7894 / 0.3867 / −0.2692 / −1.4937; train 0.8733 / 0.6727 / 0.4599 / 0.0546 | Loses to AR-Ridge at every horizon on test and CV — the extra features hurt (§5.6); CV h=12 mean −1.4937 with a −4.3383 fold | **REJECT as kept model; RETAIN as the feature-set counterfactual.** Its loss is the cleanest evidence that the non-SPI features add noise, not signal. |
| RandomForest (100 trees, leaf 2) | Canonical tree-ensemble baseline | 0.8540 / 0.5535 / 0.0721 / −0.7778; CV 0.7827 / 0.3470 / −0.3046 / −1.6930; train 0.9856 / 0.9774 / 0.9687 / 0.9487 | Train–test gap 0.1316 at h=1 and 1.7265 at h=12 — memorises train; seed sd up to 0.0101 (§5.7) | **REJECT.** |
| XGBoost (200 trees, depth 5, lr 0.05) | Standard gradient-boosting comparator | 0.8441 / 0.5410 / 0.0778 / −0.8420; CV 0.7684 / 0.3455 / −0.2207 / −1.6353; train 0.9592 / 0.9029 / 0.8575 / 0.7060 | Below both linear models at every horizon; seed sd up to 0.0292 at h=12 (§5.7) | **REJECT.** |
| LightGBM (500 iters, 31 leaves, lr 0.05) | Standard gradient-boosting comparator; the model the full notebook wrongly used for the zone/demo analyses (Phase 3, C-02/C-04) | 0.8238 / 0.5426 / 0.0680 / −0.7858; CV 0.7655 / 0.3342 / −0.2558 / −1.7938; train 0.9861 / 0.9673 / 0.9531 / 0.9053 | Worst test R² at h=1 of the six; exactly seed-invariant (sd 0.0000) so any seed-stability claim for it is vacuous (issue m3); CV h=12 fold −4.0949 | **REJECT.** |
| Persistence (predict current SPI-12) | The no-training baseline; measures the SPI-12 autocorrelation the target inherits by construction | 0.8735 / 0.5532 / 0.1435 / −0.6429; CV 0.8054 / 0.3610 / −0.3067 / −1.7549 | **Best drought-event F1 at every horizon** (0.8761 / 0.7634 / 0.6481 / 0.5026); worse than AR-Ridge on R² at every horizon, including h=12 (−0.6429 vs −0.6195) | **RETAIN as the headline baseline.** Any drought-detection claim must be measured against it, and AR-Ridge does not beat it. |

## 5.3 Independent refit of all six models (script A)

The corrected notebook's cells 0–24 were executed in-process (same code, same order, 5.8 s), rebuilding the 32,250-row panel, the 30-feature set and the 8-feature AR set with the stored split (train < 2016, val 2016–2020, test ≥ 2021), and then all six models were refit with the exact hyperparameters of the corrected notebook (seed 42 throughout). **Every number reproduces the Phase 3 corrected run exactly: max abs delta 0.0000 across all 168 metric values** (6 models × 4 horizons × 7 metrics — train/val/test R², test RMSE/MAE/Pearson r/drought F1 — full precision, `phase5_6_refit.json`), including the two last-digit RF Pearson-r floats that differed between the full and corrected runs in Phase 3 (here: RF h=1 r 0.928284332848127, matching the corrected run). Split counts, n_train/n_test, and the per-horizon test months/provinces all match Phase 2 exactly. The notebook's own CV cells also reproduce exactly in this phase (script B): LightGBM 5-fold folds, XGBoost/Ridge/RF 3-fold h=1 folds, and AR-Ridge 5-fold folds all match the corrected CSV's rounded values (§6.3).

Rankings from the refit: by **test R²** — AR-Ridge > persistence > Ridge > RandomForest > XGBoost > LightGBM at h=1; AR-Ridge > Ridge > RandomForest > persistence > LightGBM > XGBoost at h=3; AR-Ridge > Ridge > persistence > XGBoost > RandomForest > LightGBM at h=6; AR-Ridge > persistence > Ridge > RandomForest > LightGBM > XGBoost at h=12. By **mean test R²** — AR-Ridge 0.2927 > Ridge 0.2418 > persistence 0.2318 > RandomForest 0.1755 > LightGBM 0.1621 > XGBoost 0.1552. By **val R²** — AR-Ridge first at h=1/3/6 and second at h=12 (Ridge first); by mean val R² AR-Ridge 0.3146 > Ridge 0.3032 > RandomForest 0.2116 > XGBoost 0.1780 > LightGBM 0.0813 > persistence −0.1495. By **honest CV mean** — AR-Ridge first at every horizon (0.8347 / 0.5644 / 0.3276 / −0.2081). All three selection rules (test, val, CV) pick AR-Ridge — the test-based selection in check 1 is procedurally wrong but outcome-neutral (§6.2).

## 5.4 Baselines — the final model beats most, but not persistence on drought detection

| Baseline | Test R² (h=1 / 3 / 6 / 12) | Test drought F1 (h=1 / 3 / 6 / 12) | Margin vs AR-Ridge |
|---|---|---|---|
| Dummy-mean (predict train mean) | 0.0000 by construction | 0.0000 (never predicts drought) | +0.8767 / +0.5942 / +0.3194 / −0.6195 R² |
| Predict-no-drought (F1 floor) | — | 0.0000 at every horizon | AR-Ridge F1 +0.8582 / +0.6231 / +0.3992 / 0.0000 |
| **Persistence (predict current SPI-12)** | **0.8735 / 0.5532 / 0.1435 / −0.6429** | **0.8761 / 0.7634 / 0.6481 / 0.5026 — best at every horizon** | AR-Ridge R² +0.0032 / +0.0410 / +0.1759 / +0.0234; AR-Ridge F1 **−0.0179 / −0.1403 / −0.2489 / −0.5026** |
| Ridge, 30 features | 0.8719 / 0.5651 / 0.2033 / −0.6731 | 0.8388 / 0.6319 / 0.3842 / 0.0000 | AR-Ridge R² +0.0048 / +0.0291 / +0.1161 / +0.0536; F1 +0.0194 / −0.0088 / +0.0150 / 0.0000 |
| Best tree model on R² (RandomForest at every horizon) | 0.8540 / 0.5535 / 0.0721 / −0.7778 | 0.8309 / 0.6319 / 0.3088 / 0.0019 | AR-Ridge R² +0.0227 / +0.0407 / +0.2473 / +0.1583 |

The persistence comparison is the finding that matters. On R², AR-Ridge beats persistence at every horizon, but the h=1 margin (+0.0032) is smaller than the seed range of XGBoost (0.0089) and of RandomForest (0.0037) — at the headline's shortest horizon the "best model" is statistically distinguishable from persistence only because the paired bootstrap uses the same test rows (CI [0.0013, 0.0066], §5.5), not because the gap is large. At h=3 the margin is +0.0410 on the full test sets (+0.0332 on the common 69-province rows, CI [0.0181, 0.0484]) and at h=6 it is +0.1759 (+0.1635 common, CI [0.1225, 0.2052]) — the real AR-Ridge edge lives at h=3 and h=6, not h=1. On drought-event F1 the direction reverses completely: persistence wins at every horizon, by 0.0179 at h=1, 0.1403 at h=3, 0.2489 at h=6 and 0.5026 at h=12 (where AR-Ridge predicts no drought at all, F1 0.0000, while persistence still catches half the events, F1 0.5026). McNemar on the common test rows confirms persistence is more often correct on the event classification at h=1 (103 vs 175 discordant, exact p < 0.0001), h=3 (338 vs 632, p < 0.0001) and h=6 (775 vs 916, p = 0.0007); at h=12 the two are tied (p = 0.6973) because AR-Ridge's event predictions are degenerate. The paper's headline is an R² headline, not a drought-detection headline, and it must say so: **for the operational question "will next month be a drought month?", the no-training persistence rule is the best model in this project at every horizon.** AR-Ridge's advantage is in the continuous SPI-12 value at 3–6 months, not in the event call.

## 5.5 Is the kept model's lead real? (paired bootstrap + McNemar)

Test-set predictions from the independent refit (script A); paired bootstrap (script C, 10k resamples, seed 42) on the **common** test rows (69 provinces for AR-Ridge vs persistence/Ridge — the AR panel's extra 6 arid provinces are excluded from the paired comparison so the rows are identical); McNemar exact test on the drought-event classification (predicted < −1 vs actual < −1) on the same common rows.

| Comparison (AR-Ridge vs) | Horizon | R² diff (common rows) | Paired-bootstrap 95% CI | Event-classification McNemar (discordant b/c, exact p) |
|---|---|---|---|---|
| Persistence | 1 | **+0.0039** | **[+0.0013, +0.0066] — excludes 0** | b=103, c=175, **p < 0.0001 — persistence better** |
| Persistence | 3 | **+0.0332** | **[+0.0181, +0.0484] — excludes 0** | b=338, c=632, **p < 0.0001 — persistence better** |
| Persistence | 6 | **+0.1635** | **[+0.1225, +0.2052] — excludes 0** | b=775, c=916, **p = 0.0007 — persistence better** |
| Persistence | 12 | −0.0193 | [−0.1144, +0.0704] — includes 0 | b=1080, c=1061, p = 0.6973 — tie |
| Ridge (30 features) | 1 | **+0.0055** | **[+0.0042, +0.0069] — excludes 0** | b=101, c=56, **p = 0.0004 — AR-Ridge better** |
| Ridge (30 features) | 3 | **+0.0213** | **[+0.0157, +0.0271] — excludes 0** | b=157, c=160, p = 0.9106 — tie |
| Ridge (30 features) | 6 | **+0.1037** | **[+0.0964, +0.1113] — excludes 0** | b=117, c=63, **p = 0.0001 — AR-Ridge better** |
| Ridge (30 features) | 12 | +0.0109 | [−0.0076, +0.0293] — includes 0 | b=0, c=0, p = 1.0 — identical (both predict no drought) |

**Reading:** AR-Ridge is significantly better than Ridge on R² at h=1/3/6 and significantly better than persistence on R² at h=1/3/6 — but at h=12 the R² differences are not significant against either comparator, and on the event classification AR-Ridge **loses** to persistence at h=1/3/6. The two metrics tell opposite stories at the horizons that matter: R² says AR-Ridge, F1 says persistence. The h=1 R² gap (0.0039) is smaller than the seed range of the stochastic models (XGBoost 0.0089, RandomForest 0.0037), so it is small relative to the noise scale of the model family; only the h=3 and h=6 gaps are large relative to seed noise. The paper may claim "AR-Ridge has the best test R² of the six fixed configurations at every horizon" and "significantly better than Ridge at h=1/3/6", but must not claim AR-Ridge is the best drought detector, and must not present the h=1 R² edge over persistence as a substantive modelling win.

## 5.6 Feature-group ablation and the train-window sensitivity (P2-1)

The project contains no explicit ablation, but two comparisons in the notebook already function as one, and this phase adds the decisive sensitivity.

**Feature-set ablation (linear family, same estimator, same split):** Ridge on 30 features vs AR-Ridge on 8 SPI features — the only difference is the 22 non-SPI features (NDVI all-land + cropland anomaly + lags, temperature/precipitation/ET0 sums + lags, dam surface %, calendar sin/cos, annual normal, arid indicator). AR-Ridge wins on test R² at every horizon (+0.0048 / +0.0291 / +0.1161 / +0.0536) and on honest CV at every horizon (+0.0453 / +0.1777 / +0.5968 / +1.2856). The tree ensembles, which also use all 30 features, lose to AR-Ridge at every horizon on both test and CV. **The 22 non-SPI features hurt every model that uses them.** Two mechanisms are consistent with the numbers (not separately identified here): (a) the NDVI/weather/dam features are near-contemporaneous correlates of rainfall that add variance without adding lead time over the SPI lags; (b) the 30-feature panel drops the 6 zero-cropland provinces and starts in 2000-05, so the full-feature models also lose 6 provinces and 8 years of training data. The sensitivity below separates (b) from the feature effect.

**Train-window sensitivity (P2-1 — the open item):** AR-Ridge refit with its training rows restricted to the same 2000-05–2015 window as the full-feature models (n_train 14,068 instead of 20,729, −32%), same test sets:

| Configuration | h=1 test R² | h=3 test R² | h=6 test R² | h=12 test R² | h=1 F1 | h=3 F1 |
|---|---|---|---|---|---|---|
| AR-Ridge, full window 1992-12–2015 (n=20,729) | 0.8767 | 0.5942 | 0.3194 | −0.6195 | 0.8582 | 0.6231 |
| AR-Ridge, 2000-05–2015 window, 75 provinces (n=14,068) | **0.8771** | **0.5907** | **0.2903** | **−0.6494** | 0.8577 | 0.6321 |
| AR-Ridge, 2000-05–2015 window, 69 provinces (n=11,436) | 0.8833 | 0.5867 | 0.2672 | −0.6650 | 0.8566 | 0.6360 |

**The 23-year train window does not explain the AR-Ridge edge.** On the same window, AR-Ridge is *better* at h=1 (+0.0004) and essentially tied at h=3 (−0.0035), and only worse at h=6 (−0.0291) and h=12 (−0.0299) — and it still beats every 30-feature model at every horizon (best 30-feature test R² on the same window's models: Ridge 0.8719 / 0.5651 / 0.2033 / −0.6731). The edge is a **feature-set effect, not a training-data effect**: the 8 SPI lags are the signal, and the 1990s droughts in the longer window add nothing measurable at h=1/3. The 69-province variant (same window *and* same provinces as the full-feature models) scores higher still at h=1 (0.8833) — the 6 arid Saharan provinces are the hardest to predict, not an advantage. P2-1 is closed: the report's train-period misstatement (§3.3/§3.4) remains a wording error for Phase 12, but it is **not** a confound that inflates the headline. The remaining confound is the one the sensitivity cannot remove: the AR panel's test set has 5,163 rows vs 4,749 for the full-feature panel, and the common-test-set comparison (paired bootstrap, §5.5) is the correct head-to-head — it confirms the edge.

## 5.7 Seed stability (script B)

RandomForest, XGBoost and LightGBM, same protocol, seeds 0, 1, 2, 42, 123 (seed changes the booster randomness; Ridge/AR-Ridge are deterministic — verified by bit-identical refit predictions, and LightGBM is exactly seed-invariant at these settings, see below):

| Model | h=1 test R² (mean ± sd, range) | h=3 (mean ± sd, range) | h=6 (mean ± sd, range) | h=12 (mean ± sd, range) |
|---|---|---|---|---|
| RandomForest | 0.8562 ± 0.0012 (0.0037) | 0.5569 ± 0.0021 (0.0063) | 0.0700 ± 0.0090 (0.0250) | −0.7841 ± 0.0101 (0.0251) |
| XGBoost | 0.8409 ± 0.0033 (0.0089) | 0.5443 ± 0.0037 (0.0091) | 0.0648 ± 0.0120 (0.0348) | −0.8029 ± 0.0292 (0.0814) |
| LightGBM | 0.8238 ± 0.0000 (0.0000) | 0.5426 ± 0.0000 (0.0000) | 0.0680 ± 0.0000 (0.0000) | −0.7858 ± 0.0000 (0.0000) |
| AR-Ridge / Ridge | deterministic (sd 0.0000 by construction; refit predictions bit-identical) | — | — | — |

Seed noise is small at h=1/3 (sd ≤ 0.0037) and grows with horizon (XGBoost h=12 sd 0.0292, range 0.0814) — at h=12 the ranking between the tree models is seed-dependent, but no ranking that matters is: AR-Ridge leads every stochastic model at every horizon by more than the largest seed range except at h=1, where its gaps vs persistence (0.0039 on common rows) and vs Ridge (0.0048) are smaller than the XGBoost seed range (0.0089) — though Ridge and AR-Ridge are both deterministic, so their 0.0048 gap is exact, not seed-dependent.

## 5.8 Missing experiments (recorded, not run)

| Missing experiment | Why it matters | Status |
|---|---|---|
| Hyperparameter search for any model | All six models use fixed settings (α=1.0; 100 trees; depth 5; 31 leaves); "best model" means best at these settings only | **Not run.** No tuning protocol exists in the project; tuning here would also need a validation-based protocol the audit does not own (selection already consumes the test set — check 1). |
| Feature-pruning study beyond the 8-vs-30 comparison | The 22 non-SPI features hurt; which of them hurt, and whether a 9–12 feature subset beats the 8-feature set, is untested | **Not run.** §5.6 is the first analysis; a proper ablation (add NDVI / weather / dam groups one at a time to the 8 SPI features) is a Phase 12 recommendation. |
| Held-out-province generalisation beyond the 15-province spatial holdout | The spatial holdout (Phase 3: AR-Ridge 0.8712 h=1, n=1,035) is a single 15-province draw; province-level generalisation is otherwise untested | **Not run in this phase.** The per-province breakdown (§6.5) is the substitute evidence: h=1 R² spans 0.4577–0.9230 across provinces. |
| Recalibration / bias correction, especially h=12 | AR-Ridge h=12 is anti-calibrated (slope −0.85, §6.3); no recalibration exists | **Not run.** Phase 12 recommendation; h=12 should not be reported as a forecast at all. |
| A drought-event-optimised model (threshold or classifier) | Persistence beats every trained model on event F1; no trained classifier was tried | **Not run.** The project is a regression task as posed; record as a limitation (issue M2). |
| External validation on another country's panel | Single dataset, single time split; no generalisation beyond Morocco is demonstrated | **Not run.** Panel design is the task as posed; record as a limitation. |

---

# PHASE 6 — Training & Validation Verification

## 6.1 The procedure as built (corrected notebook cells 23–32)

1. **Features:** 30 features per province-month (current SPI at 1/3/6/12 months, SPI-12 lags 1/3/6/12, rainfall % of normal + lags, 3- and 12-month rolling rainfall %, NDVI all-land + cropland anomaly + lags, temperature/precipitation/ET0 sums + lags, national dam surface %, calendar month sin/cos, annual normal rainfall, arid indicator), built from values at time *t* or earlier only; the AR-Ridge model uses only 8 SPI features (cells 23–25). Targets are SPI-12 at *t+h*.
2. **Split:** by month — train < 2016-01-01, validation 2016-01–2020-12, test ≥ 2021-01-01. No month straddles the split. Full-feature train 2000-05–2015 (12,940 rows); AR train 1992-12–2015 (20,729 rows); test 2021-01–2026-09 (h=1) shrinking with horizon (Phase 2, P2-1).
3. **Preprocessing:** `StandardScaler` inside a `Pipeline` for both Ridge models, fit on train only (cells 25–26); tree models use raw features. No imputation anywhere — rows with any missing feature are dropped (`dropna`), which is what removes the 6 zero-cropland provinces from the full-feature panel.
4. **Model selection:** all six models trained on train, evaluated on val and test; the best model is chosen by **mean test R² across the four horizons** (cell 30, `BEST_NAME = meanr2.index[0]`) — see check 1.
5. **CV:** 5-fold `TimeSeriesSplit` on train sorted by `month` (LightGBM all horizons and AR-Ridge all horizons, cells 31–32); XGBoost/Ridge/RF 3-fold at h=1 only (cell 31). No CV for persistence.
6. **Threshold:** drought event is target < −1, fixed a priori (WMO moderate-drought threshold); no threshold tuning anywhere.
7. **Final evaluation:** comparison table, zone breakdown, spatial holdout, coefficient importance, counterfactual, demo (3 province-months × 4 horizons), `results_summary.csv` (cells 30–39).
8. **Seed:** 42 everywhere (all stochastic models, the spatial-holdout province draw, SHAP background sample).

## 6.2 The 8 checks — strictly verified

| # | Check | Verdict | Evidence |
|---|---|---|---|
| 1 | Test never used for tuning | **FAIL** | Corrected cell 30 selects the best model by **mean test R²** (`BEST_NAME = meanr2.index[0]`), and the 90% gate is evaluated on test. No hyperparameters were tuned on test (there is no tuning at all), so the failure is selection-only. Consequences measured in this phase: (a) the val ranking agrees with test — by mean val R² AR-Ridge 0.3146 > Ridge 0.3032 > RF 0.2116 > XGB 0.1780 > LGBM 0.0813 > persistence −0.1495, so val-based selection picks the same winner; (b) the honest-CV ranking also agrees — by mean CV AR-Ridge 0.3797 > Ridge −0.1467 > XGB −0.1855 > RF −0.2170 > persistence −0.2238 > LGBM −0.2375; (c) the threshold (drought < −1) is fixed a priori and was never tuned on test. The test set is therefore a *selection* set, not an untouched holdout, and the headline test numbers carry an optimistic selection bias of unquantified size — bounded by the fact that all three selection rules agree, and by the seed sd of ±0.001–0.003. The honest correction is a validation-based selection (or nested CV) in Phase 12 — or, at minimum, leading with the CV numbers and labelling the test numbers as selection-influenced. |
| 2 | Feature selection uses no test info | **PASS** | No feature selection was performed in the project: the 30-feature set and the 8-feature AR set are both fixed a priori (cells 24–25). The 8-feature set is a domain choice (SPI lags only), not a test-set statistic. This audit's §5.6 comparison was computed *after* the fact and does not feed back into any reported model. Nothing to leak. |
| 3 | Scaling / imputation fit on train only | **PASS** | Both Ridge models fit their `StandardScaler` inside a `Pipeline` on train only, and the CV cells refit the pipeline inside each fold (cells 31–32) — verified by code read and by exact refit. There is no imputation: `dropna` removes incomplete rows before any split, so no statistic is estimated from incomplete data. Caveat (minor, issue m2): the `annual_normal` climatology is computed over 1991–2020, which ends before the test period, so it leaks nothing into test; the NDVI anomaly columns are publisher-provided, not computed in-notebook. The full-sample province demeaning in cells 20/35 touches only descriptive/mediation cells (Phase 3, C-13), never the forecast features. |
| 4 | CV correctly implemented | **PASS, with reporting notes** | 5-fold TimeSeriesSplit on train only, sorted by `month`, expanding windows, for every model in this phase (§6.3); the notebook's own CV cells reproduce exactly. Three notes: (a) **within-month straddle** — `sort_values("month")` splits a single month across every fold boundary (train-max-month == val-min-month at all 5 boundaries, both panels, script B §f). Quantified in this phase by a month-blocked variant (fold boundaries at month ends): AR-Ridge CV means change by ≤ 0.009 (0.8339 / 0.5625 / 0.3327 / −0.2171 vs 0.8347 / 0.5644 / 0.3276 / −0.2081); Ridge h=3 by −0.021 and LightGBM h=3 by −0.023 — the straddle slightly flatters the full-feature models and is immaterial for AR-Ridge (issue m1); (b) the reported "±" is the **population** std (NumPy default, ddof=0): e.g. AR-Ridge h=1 0.8347 ± 0.0643 (sample std 0.0719), h=12 −0.2081 ± 0.1914 (sample 0.2140) — the ± understates fold spread and the convention is unstated (issue m4); (c) the notebook's own CV coverage was uneven (C-14) — this phase completes it for all models at all horizons (§6.3). |
| 5 | Validation independent where required | **PARTIAL** | CV itself is independent of the test set (train only) — that part is clean, and the month-blocked variant confirms it. But because model selection consumed the test set (check 1), there is no independent validation of the *selected* model anywhere in the project. The CV numbers validate the *procedure* (AR-Ridge at fixed settings generalises roughly as CV predicts), not the *selection*. This is the same root cause as check 1, counted once (issue M1). |
| 6 | Duplicates cannot leak between splits | **PASS, with a bounded caveat** | Exact-duplicate leakage: none found — the split is by month, no row appears in two splits, and the feature/target construction was re-verified in Phases 2–3 (all features ≤ *t*, all targets at *t+h*). Caveats, both bounded: (a) **panel overlap by design** — all 75 provinces appear in train, val and test, so province-level generalisation is untested except through the single 15-province spatial holdout (Phase 3: AR-Ridge 0.8712 h=1, −0.4222 h=12) and this phase's per-province breakdown (§6.5); (b) **the SPI-12 overlap** — SPI-12 at *t* and at *t+h* share 12−*h* rainfall months by construction (Phase 2, P2-13), which is exactly what the persistence baseline measures (test R² 0.8735 at h=1), not a leakage artefact; (c) the within-month CV straddle (check 4) lets a validation fold share one calendar month with training — bounded at ≤ 0.009 on the AR-Ridge CV mean by the month-blocked comparison. |
| 7 | Results come from actual predictions | **PASS** | Independent refits from the on-disk data reproduce every reported number exactly: all six models (168/168 metric values, delta 0.0000, §5.3), the notebook's CV cells, the true AR-Ridge zone breakdown (§6.5), and the demo 8/12 (§6.5). Predictions saved (`phase5_6_predictions.npz`). Nothing is a typed-in number in the *results*; the hard-coded literals Phase 3 found in the original notebook were removed in the corrected notebook. The spatial holdout and counterfactual were verified by Phase 3's corrected run and not re-run in this phase. |
| 8 | Reported performance reproducible | **PASS for the corrected run; qualified for the staged run** | Corrected run: bit-exact on refit in this environment (sklearn 1.9.1 / XGBoost 3.4.1 / LightGBM 4.7.0). The bootstrap CIs (§6.3) and the month-blocked CV (§6.2, check 4) are new measurements of this phase and reproduce from the saved predictions. Qualification: the *staged* AR-Ridge CV values (0.8757 / 0.6400 / 0.4652 / 0.0072) also reproduce exactly (Phase 3, §5) but are invalid as a time-series CV — they are the province-blocked artefact (C-01). A paper leading with the corrected numbers must present the staged CV values only beside the C-01 correction. |

**Check tally: 4 PASS (2, 3, 6, 7 — with bounded caveats on 3 and 6), 1 qualified PASS (4), 1 qualified PASS (8), 1 PARTIAL (5), 1 FAIL (1).**

## 6.3 Recomputed headline numbers + confidence intervals

All from the independent refit (script A) and the bootstrap (script C, 10k resamples, seed 42). The honest CV is the 5-fold month-sorted TimeSeriesSplit on train only (script B); the notebook's own CV cells reproduce exactly (§5.3). The staged province-blocked AR-Ridge CV is shown only for the correction record.

| Quantity | Point estimate | 95% interval | Method |
|---|---|---|---|
| Test R², AR-Ridge h=1 (n=5,163) | **0.8767** | **[0.8668, 0.8857]** | Percentile bootstrap, 10k resamples |
| Test R², AR-Ridge h=3 (n=5,013) | **0.5942** | **[0.5718, 0.6162]** | Bootstrap 10k |
| Test R², AR-Ridge h=6 (n=4,790) | **0.3194** | **[0.2900, 0.3476]** | Bootstrap 10k |
| Test R², AR-Ridge h=12 (n=4,340) | **−0.6195** | **[−0.6869, −0.5583]** | Bootstrap 10k |
| Test F1, AR-Ridge h=1 | **0.8582** | [0.8469, 0.8691] | Bootstrap 10k |
| Test F1, AR-Ridge h=3 | **0.6231** | [0.6045, 0.6416] | Bootstrap 10k |
| Test F1, AR-Ridge h=6 | **0.3992** | [0.3763, 0.4211] | Bootstrap 10k |
| Test F1, AR-Ridge h=12 | **0.0000** | [0.0000, 0.0000] | Bootstrap 10k (no drought ever predicted) |
| Test F1, persistence h=1 / 3 / 6 / 12 | 0.8761 / 0.7634 / 0.6481 / 0.5026 | — | Refit (script A); persistence is the best event detector at every horizon (§5.4) |
| Honest CV R², AR-Ridge h=1 | **0.8347 ± 0.0643** (sample std 0.0719) | fold range [0.7081, 0.8844] | Folds [0.8844, 0.8633, 0.8493, 0.8683, 0.7081] |
| Honest CV R², AR-Ridge h=3 | **0.5644 ± 0.1185** (sample 0.1325) | fold range [0.3584, 0.6734] | Folds [0.6599, 0.6734, 0.6235, 0.5066, 0.3584] |
| Honest CV R², AR-Ridge h=6 | **0.3276 ± 0.1371** (sample 0.1533) | fold range [0.0900, 0.4839] | Folds [0.4162, 0.4839, 0.3749, 0.0900, 0.2731] |
| Honest CV R², AR-Ridge h=12 | **−0.2081 ± 0.1914** (sample 0.2140) | fold range [−0.4600, −0.0074] | Folds [−0.4600, −0.0074, −0.0229, −0.4095, −0.1406] |
| Staged (province-blocked) CV, AR-Ridge — **superseded** | 0.8757 ± 0.0048 / 0.6400 ± 0.0085 / 0.4652 ± 0.0129 / 0.0072 ± 0.0051 | — | Phase 3, C-01; reproduces exactly but is not a time-series CV |
| Month-blocked CV R², AR-Ridge (boundaries at month ends) | 0.8339 / 0.5625 / 0.3327 / −0.2171 | — | Script C; differs from the month-sorted CV by ≤ 0.009 — the within-month straddle is immaterial for AR-Ridge |
| Train–test gap, AR-Ridge | −0.0030 / +0.0428 / +0.1443 / +0.6290 | — | h=12 gap is unpredictability (train R² 0.0096), not overfit |

**Honest CV for all models (new in this phase — fills the C-14 gap):** 5-fold month-sorted TimeSeriesSplit on train only, all horizons. Mean ± population std (sample std in brackets where it differs materially):

| Model | h=1 | h=3 | h=6 | h=12 |
|---|---|---|---|---|
| Persistence | 0.8054 ± 0.0838 | 0.3610 ± 0.2000 | −0.3067 ± 0.2894 | −1.7549 ± 0.6846 |
| **AR-Ridge** | **0.8347 ± 0.0643** | **0.5644 ± 0.1185** | **0.3276 ± 0.1371** | **−0.2081 ± 0.1914** |
| Ridge | 0.7894 ± 0.0947 | 0.3867 ± 0.1425 | −0.2692 ± 0.4318 | −1.4937 ± 1.4721 |
| RandomForest | 0.7827 ± 0.0698 | 0.3470 ± 0.1811 | −0.3046 ± 0.4950 | −1.6930 ± 1.2043 |
| XGBoost | 0.7684 ± 0.0728 | 0.3455 ± 0.1680 | −0.2207 ± 0.4290 | −1.6353 ± 1.2456 |
| LightGBM | 0.7655 ± 0.0755 | 0.3342 ± 0.1635 | −0.2558 ± 0.4154 | −1.7938 ± 1.2916 |

Reading: AR-Ridge has the best CV mean at every horizon, but **no model is stable**. At h=6 every model except AR-Ridge is already negative on CV, and at h=12 every model is negative with standard deviations of 0.19–1.47 — a single fold can be −4.34 (Ridge h=12 fold 3) or −4.09 (LightGBM h=12 fold 3). The last fold collapses for AR-Ridge at every horizon (0.7081 / 0.3584 / 0.0900 / −0.1406 in the month-sorted run; 0.7075 / 0.3568 / 0.2705 / −0.1413 month-blocked) — the most recent training years (2012–2015) validate worst, which is the same direction as the test period being a severe-drought regime (P2-2). The CV–test relationship is as expected for a regime-shifted test set: test R² sits above the CV mean at h=1 (0.8767 vs 0.8347) and h=3 (0.5942 vs 0.5644) and below it at h=12 (−0.6195 vs −0.2081) — the test set is easier than the hardest CV folds at short horizons and harder at long ones, because the 2021–2026 drought regime is extreme in level but persistent in structure.

**Calibration (new measurement, test set, AR-Ridge):** regression of actual on predicted SPI-12 gives slope / intercept 1.0218 / −0.0372 (h=1), 1.0231 / −0.1508 (h=3), 1.0524 / −0.3281 (h=6) and **−0.8527 / −0.7278 (h=12)**. At h=1/3/6 the slope is near 1 — the forecasts are well calibrated in slope, with a growing negative intercept (the model over-predicts the level as the horizon lengthens). Decile bins confirm it: at h=1 the mean predicted vs mean actual per decile runs (−1.94 → −1.96) … (1.17 → 1.23), i.e. within 0.11 everywhere; at h=3 the gaps reach 0.29 in the middle deciles (predicted −0.59 vs actual −0.88); at h=12 every decile's mean prediction sits in [−0.11, +0.17] while the actual means sit in [−0.48, −0.91] — the model predicts near-zero for everything while the truth is deeply negative, and the negative slope means its small variations point the wrong way. Drought-event reliability: at h=1, predicted SPI-12 < −2 is drought 100% of the time (189/189), [−2,−1) is drought 90.0% (1,918 rows), [−1,0) is drought 22.0% (1,965 rows), [0,1) 0.9% and >1 0.3% — the −1 threshold is well placed at h=1. At h=3 the [−1,0) band is drought 44.3% of the time (2,590 rows) — the threshold band is a coin flip at the headline horizon. At h=12 the model never predicts below −1 at all, so the reliability table is degenerate (1,523 rows in [−1,0), 48.5% drought; 2,817 rows in [0,1), 52.5% drought). Event-classification error rate (predicted < −1 vs actual < −1): 12.3% (h=1), 28.1% (h=3), and 51.1% (h=12 — worse than a coin flip on the balanced test set, driven by the degenerate no-drought predictions). A deployed version needs recalibration before its h=12 outputs are quoted at all (issue M4).

**The 90% gate (open item 6 — confirmed failed):** best test R² at the headline h=3 is 0.5942 (AR-Ridge); best test R² at any horizon is 0.8767 (AR-Ridge h=1); best honest CV mean at h=3 is 0.5644; no model reaches 0.90 at any horizon on test or on honest CV. The bootstrap 95% upper bound for AR-Ridge h=1 test R² is 0.8857 — still 1.4 points below 0.90 — and the h=3 upper bound is 0.6162, 28 points below. The 90% target was not honestly reachable with these models on this panel, exactly as the corrected notebook's cell-30 print states.

## 6.4 The drought-regime gap, stated with every test F1 (P2-2)

Drought share (target SPI-12 < −1) by split, both panels — recomputed in this phase, matching Phase 2 exactly:

| Panel | Horizon | Train drought share | Val drought share | Test drought share |
|---|---|---|---|---|
| Full 30 features | 1 | 8.9% (n=12,940) | 32.7% (n=4,130) | 45.6% (n=4,749) |
| Full 30 features | 3 | 9.3% | 30.8% | 46.7% (n=4,611) |
| Full 30 features | 6 | 9.6% | 28.4% | 48.2% (n=4,406) |
| Full 30 features | 12 | 9.9% | 25.0% | 52.1% (n=3,992) |
| AR 8 features | 1 | 13.6% (n=20,729) | 31.8% (n=4,490) | 45.6% (n=5,163) |
| AR 8 features | 3 | 13.5% | 30.2% | 46.6% (n=5,013) |
| AR 8 features | 6 | 13.6% | 28.4% | 47.8% (n=4,790) |
| AR 8 features | 12 | 13.4% | 25.9% | 51.1% (n=4,340) |

Test F1s with their base rates (AR-Ridge, 75-province test set; persistence on the 69-province test set in brackets): h=1: **0.8582** at 45.6% base rate [persistence 0.8761 at 45.6%]; h=3: **0.6231** at 46.6% [0.7634 at 46.7%]; h=6: **0.3992** at 47.8% [0.6481 at 48.2%]; h=12: **0.0000** at 51.1% [0.5026 at 52.1%]. A 45–52% base rate flatters F1 relative to the 9–14% train base rate: a model that predicted drought at the train rate would score far lower, and the same F1 on a 9% base rate would imply much higher precision. Every F1 in this report and in the final paper must carry its split's base rate — the headline F1s measure skill in an extreme-drought regime, not average skill. The validation share (25–33%) sits between train and test, which is why val R² is a better guide to test R² than train R² is at h=3/6, and why the val→test threshold transfer would be partial if any threshold had been tuned (none was).

## 6.5 Per-year, per-zone and per-province breakdowns, and the demo

**Per-year test performance (AR-Ridge):** the 2021–2026 test period is not homogeneous (Phase 2 open item 2).

| Year | h=1 R² (n, drought share) | h=3 R² | h=6 R² | h=12 R² |
|---|---|---|---|---|
| 2021 | 0.7514 (898, 21.7%) | 0.3944 | −0.5733 | −4.1850 |
| 2022 | 0.7670 (898, 67.4%) | 0.3807 | 0.1226 | −1.3957 |
| 2023 | 0.7191 (898, 52.9%) | 0.2601 | −0.0238 | −2.7682 |
| 2024 | 0.7719 (898, 61.6%) | 0.3583 | −0.4686 | −2.2150 |
| 2025 | 0.8080 (898, 54.6%) | 0.3418 | 0.2742 | −0.6758 |
| 2026 (partial) | 0.9274 (673, 5.7%) | 0.8480 | 0.8481 | — (no h=12 rows) |

Two things stand out. First, the pooled h=1 headline (0.8767) is above every full test year (0.7191–0.8080) — the pooled number is lifted by the partial 2026 year (R² 0.9274, drought share only 5.7%: the 2026 target months are mostly non-drought, and the model scores well on easy non-drought months) and by the pooling itself (the pooled R² uses the pooled mean as baseline, so between-year level shifts count as explained variance). The honest per-year range at h=1 is 0.72–0.81, not 0.88. Second, at h=12 the per-year R² values are catastrophically negative (−4.19 to −0.68) — far worse than the pooled −0.6195, because the per-year baseline is each year's own mean and the model's predictions barely vary within a year while the truth swings by a full SPI unit. The pooled h=12 number understates how bad the 12-month forecasts are within any single year. Per-year F1 (AR-Ridge): h=1 ranges 0.7195 (2021) to 0.9610 (2026); h=3 ranges 0.4110 (2021) to 0.9286 (2026); h=6 ranges 0.2021 (2021) to 0.8485 (2026); h=12 is 0.0000 in every year. The 2021 h=1 F1 of 0.7195 at a 21.7% base rate is the closest thing in the test set to a normal-regime score, and it is 14 points below the pooled 0.8582.

**Per-zone breakdown (AR-Ridge — the correct model; Phase 3, C-02 fixed):**

| Zone | h=1 R² (n, F1, drought share) | h=3 R² (n, F1) | h=6 R² (n, F1) | h=12 R² (n, F1) |
|---|---|---|---|---|
| Non-arid, 61 provinces | 0.8819 (4,197, 0.8535, 47.1%) | 0.5891 (4,075, 0.6202) | 0.2979 (3,894, 0.4164) | −0.6863 (3,528, 0.0000) |
| Arid, 14 provinces | 0.8509 (966, 0.8827, 39.2%) | 0.6142 (938, 0.6387) | 0.4093 (896, 0.2920) | −0.3798 (812, 0.0000) |
| Weak-gauge, 4 provinces | 0.8634 (276, 0.9037, 50.7%) | 0.6014 (268, 0.7265) | 0.3090 (256, 0.4889) | −0.7317 (232, 0.0000) |

These match the corrected notebook's cell-33 output and report §4.6 exactly (0.8819 / 0.5891 / 0.2979 / −0.6863 non-arid; 0.8509 / 0.6142 / 0.4093 / −0.3798 arid). The arid zone is **not** worse: at h=3 and h=6 the arid R² is higher than the non-arid R² (0.6142 vs 0.5891; 0.4093 vs 0.2979), and at h=1 it is only 0.031 lower — consistent with Phase 2's finding that SPI-12 values are statistically near-identical across zones (std 1.0291 vs 1.0153). The report's decision to headline the 61 non-arid provinces therefore does not change the headline materially (all-75 h=1 R² 0.8767 vs non-arid 0.8819, a 0.005 difference) — but the *reason* for the restriction (the gauge validation) remains non-recomputable (Phase 2, P2-3), so the split must still be presented as a publisher-validation judgement, not a verified property of the data. The weak-gauge provinces (Essaouira, Marrakech, Midelt, Ouarzazate) score 0.8634 at h=1 — above the arid mean and only 0.019 below the non-arid mean — so the gauge weakness does not show up as worse SPI-12 forecast skill either. Note the F1 inversion at h=6: the arid zone has the better R² (0.4093) but the worse F1 (0.2920 vs 0.4164), because its drought share is lower (38.1% vs 50.0%) — another instance of F1 tracking the base rate rather than the skill.

**Per-province breakdown (AR-Ridge):** h=1 test R² across 75 provinces: mean 0.8322, median 0.8468, range 0.4577–0.9230, **0 provinces below 0**. Worst 5: Guelmim 0.4577 (F1 0.8571), Assa-Zag 0.5297, Sidi Ifni 0.5626, Taourirt 0.6708, Tiznit 0.7053. Best 5: Figuig 0.9230, Khouribga 0.9213, Azilal 0.9201, Fquih Ben Salah 0.9189, Rehamna 0.9085. The three worst provinces (Guelmim, Assa-Zag, Sidi Ifni) are all arid Saharan/southern provinces with high drought shares (43–59%) — the model struggles most where drought is most common, which is the opposite of what the pooled F1 suggests. At h=3: mean 0.4655, median 0.5003, range −0.2649–0.7437, **4 provinces below 0** (Guelmim −0.2649, Assa-Zag −0.2522, Sidi Ifni −0.0754, Taourirt −0.0260 — the same four worst as h=1, plus Berkane 0.1016). Best at h=3: Azilal 0.7437, Fquih Ben Salah 0.7035, Béni Mellal 0.6918, Khouribga 0.6896, Laâyoune 0.6784. The province ranking is stable across horizons (Spearman rank correlation between h=1 and h=3 province R² is high by inspection — the same provinces top and bottom both lists), so the weak provinces are weak for a persistent reason (likely noisier SPI series or more extreme local rainfall), not by chance. The full per-province tables (h=1 and h=3, 75 rows each) are in `phase5_6_results_c.json`.

**Demo (corrected cell 38, 3 province-months × 4 horizons):** **8/12 correct**, reproducing the Phase 3 corrected run exactly — Midelt 2023-06: h=1 correct (−1.05 vs −1.07), h=3/6/12 incorrect (predicted −0.90/−0.68/+0.05 vs actual −1.13/−2.10/−1.61 — the model misses the deepening drought); Chefchaouen 2024-01: h=1 correct (−1.61 vs −1.50), h=3 incorrect (−1.34 vs +0.25 — a false drought alarm), h=6/12 correct; Oued Ed-Dahab 2022-03: all 4 correct (predicted 0.30/0.44/0.63/0.08 vs actual 0.24/0.26/1.78/1.10 — correct verdicts, but the h=6 error is 1.15 SPI units). The demo is n=12 verdicts on 3 hand-picked province-months, two of them drought cases; it must never be quoted as evidence (issue m5). It does illustrate the failure mode honestly: the model's misses are all in the direction of under-predicting drought depth at long horizons.

## 6.6 Overfitting / underfitting / generalisation verdict

- **Train–test gaps are small for the linear models and large for the trees:** AR-Ridge gaps −0.0030 / +0.0428 / +0.1443 / +0.6290 (h=1/3/6/12); Ridge +0.0014 / +0.1076 / +0.2565 / +0.7276; RandomForest +0.1316 / +0.4239 / +0.8966 / +1.7265; XGBoost +0.1151 / +0.3619 / +0.7797 / +1.5480; LightGBM +0.1623 / +0.4246 / +0.8851 / +1.6911. The trees memorise train (train R² 0.95–0.99) and the gap grows with horizon — classic overfitting that the linear models largely avoid. AR-Ridge's h=12 gap (+0.6290) is not overfitting: train R² is 0.0096, so the model learns nothing even in-sample — the corrected notebook's UNPREDICTABLE verdict (Phase 3, C-07) is the right one.
- **CV and test agree in the expected direction for ranking, not for level:** CV R² is below test R² at h=1/3 (0.8347 vs 0.8767; 0.5644 vs 0.5942) and above it at h=12 (−0.2081 vs −0.6195). The gap is a regime effect (§6.3), not leakage: the same pattern appears for persistence and for every other model, and the month-blocked CV confirms the level.
- **The model is persistence-limited, not data-limited in the usual sense:** the §5.6 sensitivity shows 32% fewer training rows cost nothing at h=1/3; the ablation shows the extra features hurt; the seed analysis shows ±0.001–0.003 noise at h=1/3. More training rows or more features would not fix the h=3/6 gap — the binding constraints are the SPI-12 autocorrelation structure itself (persistence already captures it) and the absence of any feature that predicts the *change* in SPI-12 over 3–6 months.
- **Generalisation beyond this dataset: none demonstrated.** Single dataset, single time split, no external validation, no held-out-province split beyond the single 15-province spatial holdout (Phase 3: 0.8712 h=1, −0.4222 h=12). The per-province breakdown shows the model generalises across provinces within Morocco at h=1 (worst 0.4577) but not at h=3 (4 provinces below 0). No generalisation claim beyond Morocco is defensible, and none is made in the REPORT beyond the dataset.

## 6.7 Reproducibility verdict

- **Corrected run: REPRODUCIBLE, bit-exact.** Independent refit reproduces every measured number (all six models, 168/168 metric values at delta 0.0000; the notebook's CV cells; the true AR-Ridge zone breakdown; the demo 8/12). Seed 42 is used consistently; the environment (sklearn 1.9.1 / XGBoost 3.4.1 / LightGBM 4.7.0) is recorded.
- **Staged-run cross-checks: REPRODUCED, with the known defect.** The staged AR-Ridge CV values reproduce exactly from the province-major ordering (Phase 3, §5) but are invalid as a time-series CV; the staged `results_summary.csv` is otherwise identical to the corrected run except the AR-Ridge CV columns and 2 last-digit RF floats.
- **Uncertainty now quantified for the first time in the project:** bootstrap 95% CIs (10k resamples) for every headline test R² and F1, paired-bootstrap CIs for the AR-Ridge vs persistence and vs Ridge differences, exact McNemar tests on the event classification, 5-seed stability for the three stochastic models, per-year and per-province breakdowns, and a calibration analysis (slope/intercept + decile bins + drought-reliability bands). None of these existed in the REPORT; the REPORT previously reported no CI of any kind.
- **Not independently recomputed in this phase:** the spatial holdout (Phase 3 corrected run: AR-Ridge 0.8712 h=1, −0.4222 h=12) and the counterfactual (rain +50% → change 0.00; SPI-12 −0.5 → −0.50) — both verified by Phase 3 and quoted as Phase-3-verified, not as this audit's measurements.

---

# ISSUE LIST (Phases 5 + 6)

## Critical (0)

None. No reported headline number is wrong; no result is fabricated; no model was evaluated on data it trained on (exact-row sense); the province-blocked CV is already fixed by the Phase 3 corrected notebook.

## Major (5)

| # | Issue | Evidence | Required action (Phase 12 / final paper) |
|---|---|---|---|
| M1 | **Model selection uses the held-out test set; no validation-based selection exists.** Corrected cell 30 picks the best model by mean test R², and the 90% gate is evaluated on test. | Cell 30 code; §6.2 check 1 | Select on val R² (or nested CV) in Phase 12; or lead with the CV numbers and label the test numbers selection-influenced. Mitigating fact, measured here: val-based and CV-based selection pick the same winner, so the outcome is unchanged — but the procedure must still be fixed. |
| M2 | **Persistence beats AR-Ridge on drought-event F1 at every horizon.** F1 0.8761 / 0.7634 / 0.6481 / 0.5026 vs AR-Ridge 0.8582 / 0.6231 / 0.3992 / 0.0000; McNemar p < 0.001 at h=1/3/6. The headline is an R² headline, not a drought-detection headline. | §5.4, §5.5 | Lead with persistence as the drought-detection comparator; claim only the continuous-SPI R² edge at h=3/6. Do not present 0.8767/0.5942 as beating the simple baseline on drought detection. Consider a trained classifier as future work. |
| M3 | **The AR-Ridge edge over persistence at h=1 is 0.0032 R² — smaller than the seed noise of the tree models.** The h=1 "best model" claim rests on a gap of 0.0039 on common rows (paired CI [0.0013, 0.0066]) vs an XGBoost seed range of 0.0089. | §5.4, §5.5, §5.7 | Present the h=1 edge as marginal; the substantive edge is at h=3 (+0.0332) and h=6 (+0.1635). Do not lead the paper with the h=1 margin. |
| M4 | **Calibration collapses at h=12 and is untested as a forecast.** AR-Ridge h=12 slope −0.85 (anti-calibrated); the model never predicts below −1, so its drought F1 is 0.0000 and its event error rate is 51.1%; per-year h=12 R² runs −4.19 to −0.68. | §6.3, §6.5 | Do not report h=12 as a forecast; report it as a demonstrated failure (UNPREDICTABLE). Recalibrate before quoting any h=12 output. |
| M5 | **No hyperparameter tuning was performed for any model.** All six models use fixed settings; there is no tuning protocol, no search, and no validation-based tuning. "Best model" means best at these fixed settings only. | Corrected cells 25–29 (fixed dicts); §5.8 | Disclose as a limitation; do not claim the comparison identifies the best Ridge or gradient-boosting model, only the best of the six fixed configurations. |

## Minor (8)

| # | Issue | Evidence |
|---|---|---|
| m1 | **Within-month straddle in the month-sorted CV.** Every fold boundary splits a calendar month (train-max-month == val-min-month at all 5 boundaries, both panels). Quantified: month-blocked CV changes AR-Ridge means by ≤ 0.009, Ridge h=3 by −0.021, LightGBM h=3 by −0.023 — immaterial for AR-Ridge, small for the full-feature models. | §6.2 check 4; script C month-blocked CV |
| m2 | `annual_normal` is a 1991–2020 climatology and the NDVI anomaly columns are publisher-provided; neither is computed in-notebook. The climatology ends before the test period so it leaks nothing, but the provenance should be stated. | §6.2 check 3 |
| m3 | LightGBM is exactly seed-invariant (identical metrics at all 5 seeds, sd 0.0000) — at these settings its `random_state` has no effect (no bagging/feature fraction), so any seed-stability claim for LightGBM is vacuous. | §5.7 |
| m4 | CV "±" is the **population** std (NumPy ddof=0), not the sample std: e.g. AR-Ridge h=1 0.8347 ± 0.0643 (sample 0.0719), h=12 −0.2081 ± 0.1914 (sample 0.2140). The ± understates fold spread and the convention is unstated. | §6.3 |
| m5 | Demo is n = 12 verdicts on 3 hand-picked province-months, two of them drought cases; the h=6 Oued Ed-Dahab error is 1.15 SPI units despite a "correct" verdict. The REPORT already treats it as an illustration; keep it that way and never quote it as evidence. | §6.5 |
| m6 | Pooled headline overstates per-year skill: pooled h=1 R² 0.8767 exceeds every full test year (0.7191–0.8080); the partial 2026 year (R² 0.9274, drought share 5.7%) lifts the pooled number. Per-year h=1 range is 0.72–0.81. | §6.5 |
| m7 | The 22 non-SPI features hurt every model that uses them (Ridge loses to AR-Ridge at every horizon on test and CV; all three tree ensembles lose too). The 30-feature panel was never pruned; a one-group-at-a-time ablation was not run. | §5.6 |
| m8 | "Best" depends on the metric: AR-Ridge beats persistence on R² at h=1/3/6 but loses on F1 at every horizon, and loses to Ridge on val R² at h=12. A single-metric "best model" claim overstates the separation. | §5.5 |

**Issue count: 0 critical, 5 major, 8 minor — 13 total (Phases 5+6 only).**

---

# Evidence index

All files under `~/workspace/master-research-audit/working/66/` (originals untouched; pre/post md5 diff empty):

| File | Contents |
|---|---|
| `phase5_6_model_validation.md` (this file) | Phases 5 + 6 report |
| `phase5_6_a.py` + `phase5_6_log_a.txt` | Independent refit of all 6 models × 4 horizons on the corrected pipeline (cells 0–24 in-process); comparison vs corrected run (max delta 0.0000 on 168 values); predictions + refit table |
| `phase5_6_refit.json` / `phase5_6_refit.csv` | Full-precision refit metrics (168 values) and the comparison table |
| `phase5_6_predictions.npz` | Test true labels + per-model predictions, months, provinces, arid flags (6 models × 4 horizons) |
| `phase5_6_b.py` + `phase5_6_log_b.txt` + `phase5_6_results_b.json` | Notebook-CV reproduction; honest 5-fold month-sorted CV for all 6 models × 4 horizons; AR-Ridge 2000–2015 window sensitivity (75- and 69-province); 5-seed stability; CV fold-boundary straddle check. **Note:** script B exited 1 in its paired-bootstrap section (persistence/Ridge test sets are the 69-province panel, AR-Ridge the 75-province panel — paired rows must be aligned first); all sections it completed are in the log and were parsed verbatim into `phase5_6_results_b.json`, and the paired section was completed correctly in script C. |
| `phase5_6_c.py` + `phase5_6_log_c.txt` + `phase5_6_results_c.json` | Bootstrap 10k CIs for AR-Ridge test R²/F1; paired-bootstrap + McNemar on common test rows (AR-Ridge vs persistence/Ridge); drought-share table; per-zone / per-province / per-year breakdowns; demo 8/12; 90% gate; calibration; month-blocked CV variant |
| `phase5_6_scratch/` | Scratch run dir (data/ symlink to the on-disk data dir; figures from the in-process cell 0–24 execution land here, not in the project folder) |
| `phase5_6_pre_run_md5.txt`, `phase5_6_post_run_md5.txt` | md5s of the 2 original notebooks, staged CSV, corrected notebook, corrected-run CSV + executed notebook before/after — identical |

**Blockers:** none. **Open items carried forward:** validation-based model selection (or nested CV) to replace test-based selection (M1); persistence as the lead drought-detection comparator (M2); h=12 reported as a demonstrated failure, not a forecast (M4); a one-group-at-a-time feature ablation (m7); month-blocked CV as the stated CV protocol (m1); the per-year headline range (0.72–0.81 at h=1) beside the pooled 0.8767 (m6). Phase 2/3 open items closed in this phase: P2-1 window sensitivity (edge is a feature effect, not a window effect); C-14 CV gaps filled for all models at all horizons; CIs + seed stability added; drought-share gap stated with every F1; per-zone/per-province breakdowns with the correct model; 90% gate confirmed failed.
