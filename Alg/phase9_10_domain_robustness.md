# Phases 9+10 — Domain Review & Statistical Robustness — Project 66: Morocco Drought and Water Observatory Panel

- **Date:** 8 Dec 2026
- **Worker:** Phases 9+10 worker (parent coordinator 0eb536b7)
- **Scope:** Phase 9 domain-expert review (what the cleaned numbers mean for
  forecasting SPI-12 over Morocco's 75 provinces, and what they do not mean
  for operational early warning, water-management advice, or causal claims
  about the rainfall–vegetation–yield chain) and Phase 10 robustness /
  sensitivity (error analysis, per-horizon CIs, calibration, test-selection
  quantification, the 2026 partial-year lift, validation design, open items,
  verbatim overreaching sentences in report.md).
- **Sources read first:** `audit_logs/audit_log_66.md` (Phases 1–6);
  `working/66/phase2_dataset_audit.md`; `working/66/phase3_code_audit.md`;
  `working/66/phase4_novelty.md`; `working/66/phase5_6_model_validation.md`;
  `backups/kaggle-original/66-morocco-drought/report.md` (full text);
  `working/65/phase9_10_domain_robustness.md` (structure pattern).
- **Machine discipline:** all new numbers below come from the Phase 5+6
  stored test predictions (`phase5_6_predictions.npz` — audit-computed
  refits of all six models on the corrected pipeline, verified against the
  stored confusion counts in §1 of the script) joined to the stored month /
  province / arid flags in the same file. No notebook was re-executed; no
  model was refit; no original file was modified; nothing was sent to
  Kaggle/GitHub. Analysis script:
  `~/workspace/master-research-audit/working/66/phase9_10_analysis.py`,
  log `phase9_10_analysis.log`, results `phase9_10_results.json`.
  Bootstrap: 5,000 paired resamples, seed 42, on the common 69-province
  test rows (§16).
- **Headline verdict: the cleaned model is a persistence-plus-small-
  correction regression on SPI lags that scores test R² 0.8767 at 1 month
  (n = 5,163; bootstrap 95% CI 0.867–0.886) and 0.5942 at the 3-month
  headline (n = 5,013; CI 0.572–0.616) on a severe-drought test regime —
  but it never beats the no-training persistence rule on drought-event
  detection at any horizon (F1 0.8582 vs 0.8761 at 1 month, 0.6231 vs
  0.7634 at 3 months, 0.3992 vs 0.6481 at 6 months, 0.0000 vs 0.5026 at
  12 months), its 1-month R² edge over persistence (0.0032) is smaller
  than the seed range of the tree models (XGBoost 0.0089), its pooled
  headline is lifted by the partial 2026 year (excluding 2026, h=3 R²
  falls to 0.3900 and within-year R² at 6 months is 0.0466), its 12-month
  forecasts are anti-calibrated (slope −0.85) and degenerate (predictions
  in [−0.30, +0.35], never below −1), and the 22 non-SPI features the
  paper's data-fusion story rests on hurt every model that uses them —
  so it is an honest, well-audited benchmark of short-lead SPI-12
  persistence on this dataset, not an early-warning system, not a
  water-management tool, and not evidence for a causal
  rainfall-to-NDVI-to-wheat chain.**

## 0. Settled facts used as the starting point (Phases 2–6, not re-litigated here)

- Dataset Kaggle `abdelkrimelayachi/morocco-drought-and-water-observatory-1991-2026`
  (verified live, Phase 2); 75 provinces, 1991–2026; panel 32,250
  province-months; target SPI-12 at *t+h*, *h* ∈ {1, 3, 6, 12}; sources
  fused: CHIRPS, MODIS NDVI, ERA5, JRC surface water, FAOSTAT, HCP census,
  Morocco Ministry of Equipment and Water, NOAA GHCN-Daily gauges.
  Licence: DbCL-1.0 (metadata) + ODbL 1.0 (description/live page) — the
  report cites DbCL only (P2-10).
- **Phase 2 Majors:** (P2-1) train periods misstated — full-feature train
  2000-05–2015, AR-Ridge 1992-12–2015, 60% more rows; (P2-2) test is a
  severe-drought regime, drought share 45.6–52.1% vs 8.9–13.6% in train;
  (P2-3) gauge validation non-recomputable, fails its own "every station"
  rule in the arid zone.
- **Phase 3 Critical C-01:** the quoted AR-Ridge CV (0.8757 / 0.6400 /
  0.4652 / 0.0072) is a province-blocked CV mislabelled as TimeSeriesSplit;
  the honest month-sorted CV is **0.8347 ± 0.0643 / 0.5644 ± 0.1185 /
  0.3276 ± 0.1371 / −0.2081 ± 0.1914**, with a collapsing last fold at
  every horizon (h=1: 0.7081; h=3: 0.3584; h=6: 0.09; h=12: −0.46).
  Corrected notebook (40 cells, 0 md / 0 comments / 0 docstrings) executed
  cleanly; headline test R² reproduces exactly.
- **Phase 4:** novelty is dataset-specific + benchmark-methodological only;
  closest prior work Aderdour et al. 2026 (Theor. Appl. Climatol. 157(11),
  art. 700, DOI 10.1007/s00704-026-06633-w); "first ML drought forecast
  for Morocco" FALSE; 21 banned claims; report.md has no reference list.
- **Phase 5+6:** independent refit reproduces the corrected run exactly
  (max abs delta 0.0000, 168 metric values). Check 1 **FAILS** — selection
  by mean test R² (outcome-neutral: val- and CV-based selection pick the
  same winner). Bootstrap 95% CIs: AR-Ridge test R² h=1 [0.8668, 0.8857],
  h=3 [0.5718, 0.6162], h=6 [0.2900, 0.3476], h=12 [−0.6869, −0.5583];
  F1 h=1 [0.8469, 0.8691], h=3 [0.6045, 0.6416], h=6 [0.3763, 0.4211],
  h=12 [0, 0]. Seed sd: RF ≤ 0.0101, XGBoost ≤ 0.0292, LightGBM exactly
  0.0000; Ridge/AR-Ridge deterministic. Paired bootstrap vs persistence:
  R² diff +0.0039 / +0.0332 / +0.1635 / −0.0193 (ns at h=12). McNemar:
  persistence more often correct on drought-event classification at
  h=1/3/6 (p < 0.001, p < 0.001, p = 0.0007). 2000–2015 sensitivity:
  AR-Ridge on the same window 0.8771 / 0.5907 / 0.2903 / −0.6494 — the
  edge is a feature-set effect (the 22 non-SPI features hurt). Per-zone
  AR-Ridge: non-arid 0.8819 / 0.5891 / 0.2979 / −0.6863; arid 0.8509 /
  0.6142 / 0.4093 / −0.3798. Per-province h=1 R² mean 0.8322, range
  0.4577 (Guelmim) – 0.9230 (Figuig). Per-year h=1: 0.72–0.81 for full
  years (pooled 0.8767 lifted by partial 2026, R² 0.9274 at 5.7% drought
  share). Calibration slope ≈1.02 at h=1/3/6, −0.85 at h=12
  (anti-calibrated). Test/train drought-share gap: train 8.9–13.6% vs
  test 45.6–52.1%. Issues Phases 5+6: 0 critical, 5 major, 8 minor
  (M1 test-based selection; M2 persistence best F1; M3 h=1 edge 0.0032 R²
  smaller than tree seed noise; M4 h=12 anti-calibrated/unpredictable;
  M5 no hyperparameter tuning).

---

# PART A — PHASE 9: DOMAIN REVIEW

## 1. Domain verdict (one sentence)

**On the Morocco Drought and Water Observatory panel (75 provinces,
1991–2026), an autoregressive ridge regression on 8 SPI lags scores test
R² 0.8767 at 1 month (n = 5,163; bootstrap 95% CI 0.867–0.886) and 0.5942
at the 3-month headline (n = 5,013; CI 0.572–0.616) on a test set drawn
from the driest years in the national record — a persistence-dominated
benchmark whose 1-month edge over the no-training persistence rule is
0.0032 R² (smaller than tree-model seed noise), which never beats
persistence on drought-event detection at any horizon, whose pooled
headline is lifted by the partial 2026 year and by between-year level
shifts, whose 12-month forecasts are anti-calibrated and predict no
drought at all, and whose best model uses none of the 22 fused NDVI /
weather / dam features — and not an operational early-warning system, not
a water-management or farming decision tool, and not evidence for a causal
rainfall-to-NDVI-to-wheat chain, because no validated threshold, no
calibration, no deployment pipeline and no significant mediation exists in
this project.**

## 2. What 0.8767 / 0.5942 actually mean

### 2.1 What they mean — as an SPI-12 forecasting task

- The task the numbers describe is: *given a province-month's SPI values
  and (for the full-feature models) rainfall, NDVI, weather and dam
  features at time t or earlier, predict SPI-12 at t+h*. The best model
  (AR-Ridge) does this at test R² 0.8767 (h=1), 0.5942 (h=3), 0.3194
  (h=6), −0.6195 (h=12). The honest headline format is: "test R² 0.8767
  (bootstrap 95% CI 0.867–0.886, n = 5,163) at 1 month; 0.5942 (CI
  0.572–0.616, n = 5,013) at 3 months; 0.3194 (CI 0.290–0.348) at 6
  months; −0.6195 (CI −0.687 to −0.558) at 12 months; honest 5-fold
  month-sorted CV 0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 /
  −0.2081 ± 0.1914; drought-event F1 0.8582 / 0.6231 / 0.3992 / 0.0000
  against persistence 0.8761 / 0.7634 / 0.6481 / 0.5026".
- The numbers are dominated by the target's own construction. SPI-12 at
  *t* and at *t+h* share 12−*h* rainfall months, so the target is largely
  an autoregressive object: at h=1 the current SPI-12 already explains
  most of next month's SPI-12, which is why persistence alone scores
  0.8735 and the fitted model's largest standardised coefficient is
  current SPI-12 at 1.0029 (report §4.8). The model is, in domain terms,
  **persistence with small autoregressive corrections** — the
  counterfactual proves it: raising rain by 50% moves the forecast by
  exactly 0.00, because AR-Ridge uses only SPI lags and cannot respond
  to a rainfall shock.
- The ordering of difficulty is stable across all six models: R² falls
  with horizon for every model, every model is negative on honest CV at
  h=12, and every model except AR-Ridge is already negative on CV at
  h=6. That stability across six model families is a robust finding — it
  survives the model choice, while the headline R² and the model ranking
  do not (at h=12 the AR-Ridge vs persistence R² gap is not significant,
  and on F1 persistence wins everywhere).
- R² must lead, but F1 must lead beside it (§7): R² measures the
  continuous SPI-12 value, F1 measures the drought event — and the two
  metrics tell opposite stories at the horizons that matter. A paper that
  headlines R² alone is reporting the value forecast, not the drought
  forecast, and must say so.

### 2.2 What they do NOT mean

1. **No operational early-warning claim is supportable.** No validated
   threshold, no calibration, no significance test on the event call, no
   deployment pipeline, no prospective run — and the drought-event F1
   never beats the "drought continues" rule at any horizon (0.8582 vs
   0.8761 at h=1; 0.0000 vs 0.5026 at h=12). An early-warning system
   whose event detector loses to doing nothing at every lead time is not
   an early-warning system. The title's "Drought Early Warning", §1's
   "would let water managers, farmers and policymakers act", and §5/§7's
   "a 1 to 3-month SPI-12 early warning is feasible" are all framing the
   evidence does not support (§19, O-1/O-6/O-17/O-18).
2. **No water-management or farming advice is supportable.** The project
   contains no reservoir-operation data, no irrigation or crop-decision
   data, no cost of a false alarm or a missed drought, and no link from
   an SPI-12 forecast to any action a manager could take. The mediation
   chain that would connect rainfall to wheat yield is not significant
   (§10). **Positive finding: no sentence in report.md actually tells a
   water manager or farmer what to do** — the overreach is in the framing
   (title, §1, §5, §7), not in an advice sentence. The final paper must
   still carry an explicit not-a-decision-tool disclaimer, because
   "early warning" language invites exactly that reading.
3. **No causal claim about rain → NDVI → wheat is supportable.** Link A
   is a cross-fitted partial-linear association at province level
   (n = 23,850) with no instrument and no confounder set beyond fixed
   effects; Link B is an n=25 null (indirect effect 7.18, 95% CI −2.89
   to 16.79, first path p = 0.1775). The chain is not established, and
   the title's "Causal Mediation", §1's "a causal mediation test", and
   the abstract's "confirms a strong … link" are causal wording the
   evidence does not support (§10, §19 O-1/O-4/O-7).
4. **No "deep models tested / deep models failed" claim is supportable.**
   No deep sequence model (TFT/N-HiTS) was run — report §3.5 states
   this honestly. **Positive finding: the report does not claim deep
   models were tested** (Phase 4 banned claim 11 is absent from the
   report); Aderdour et al. 2026 found ConvGRU ≈ XGBoost on Moroccan
   SPI-6, which is the only deep-model evidence citable here.
5. **No claim about *why* a drought deepens or ends.** The winning model
   cannot respond to a rainfall shock at all (counterfactual 0.00), and
   no feature in either panel predicts the *change* in SPI-12 over 3–6
   months (Phase 5+6 §6.6). The model extrapolates the current SPI-12
   level; it cannot say whether rain, temperature, NDVI or dam levels
   will move the index.
6. **No claim beyond 1991–2026, and no claim about provinces or climates
   it has not seen.** Single dataset, single time split, no external
   validation, no held-out-province split beyond the single 15-province
   spatial holdout (Phase 3: AR-Ridge 0.8712 h=1, −0.4222 h=12). The
   test regime (2021–2026, the driest years in the record) differs
   sharply from train (P2-2), so the headline is a severe-regime number,
   not an average-skill number.
7. **No per-province generalisation claim.** The headline averages over a
   0.47-point h=1 R² spread across provinces (0.4577–0.9230) and a
   1.01-point h=3 spread (−0.2649–0.7437), with 4 provinces below 0 at
   h=3. Any "the model" framing must carry the per-province table
   (§3.3, §14).
8. **No claim that the 61-province restriction is a property of the
   data.** The gauge validation cannot be recomputed (no gauge data on
   disk), fails its own "every station" rule, and the four weak stations
   sit in non-arid provinces (P2-3). The restriction is the publisher's
   recommendation, not a verified property — and the headlined numbers
   are all-75-province numbers anyway (0.8767 vs non-arid-only 0.8819;
   §19, O-2/O-9/O-15/O-19).

### 2.3 Is 0.8767 a plausible result for forecasting SPI-12?

Yes — and the plausibility cuts both ways. A high-0.80s R² at 1 month is
exactly what a linear autoregression should reach on a target that shares
11 of 12 rainfall months with its own current value: well above the
mean-baseline (R² 0 by construction), well below the 90% gate, and almost
exactly reproduced by two independent routes (Phase 3 corrected run and
the Phase 5+6 refit, delta 0.0000 on all 168 metric values) and by this
phase's recomputation from the stored predictions (§3.1). Nothing about
0.8767 smells fabricated: the train–test gap is −0.0030 at h=1, the honest
CV agrees (0.8347), the bootstrap CI is tight ([0.8668, 0.8857]), and the
error structure is internally coherent (bias grows smoothly with horizon,
§3.1). Plausibility is not verification of the *papering* — the report's
text overreaches in 19 sentences (§19) and still headlines the staged CV
— but there is no internal reason to disbelieve the headline's magnitude.
The one number that would have smelled wrong is the staged CV's "tight
and stable" ±0.0048, and the audit has shown why: it was a
province-blocked CV, and the honest folds spread over 0.18 points at h=1
and 0.45 points at h=12.

## 3. Error analysis (from the stored Phase 5+6 test predictions)

All counts below are recomputed in this phase from
`phase5_6_predictions.npz` and reproduce the Phase 5+6 headline numbers
exactly (R², RMSE, F1, confusion counts — §A of the script). Rows = true
class, columns = predicted, event = SPI-12 < −1.

### 3.1 Confusion matrices — AR-Ridge vs persistence

| Horizon | AR-Ridge TP / FP / FN / TN | AR-Ridge F1 | Persistence TP / FP / FN / TN | Persistence F1 |
|---|---|---|---|---|
| h=1 (n=5,163 / 4,749) | 1,915 / 192 / 441 / 2,615 | 0.8582 | 1,909 / 282 / 258 / 2,300 | **0.8761** |
| h=3 (n=5,013 / 4,611) | 1,162 / 234 / 1,172 / 2,445 | 0.6231 | 1,658 / 531 / 497 / 1,925 | **0.7634** |
| h=6 (n=4,790 / 4,406) | 593 / 89 / 1,696 / 2,412 | 0.3992 | 1,397 / 789 / 728 / 1,492 | **0.6481** |
| h=12 (n=4,340 / 3,992) | 0 / 0 / 2,216 / 2,124 | 0.0000 | 1,061 / 1,080 / 1,020 / 831 | **0.5026** |

**The error structure is one-sided and it gets worse with horizon: the
model misses droughts, it almost never over-calls them.** Misses are
69.7% of all AR-Ridge errors at h=1, 83.4% at h=3, 95.0% at h=6 and
100% at h=12. The miss rate among true drought months rises 18.7% →
50.2% → 74.1% → 100%, while persistence misses only 11.9% → 23.1% →
34.3% → 49.0%. The false alarms the model does make are almost all
near-misses: 97.9% of h=1 false alarms, 74.4% at h=3 and 85.4% at h=6
have actual SPI-12 in [−1, 0) — the model calls drought one notch too
early, not wildly. For an early-warning use the miss is the error that
matters (a drought the warning did not give), and the model misses half
the drought months already at the 3-month headline horizon.

### 3.2 The bias is systematic: the model under-predicts drought depth at every horizon

Signed error (predicted − actual) by actual-SPI band, AR-Ridge. Positive
bias on a drought row means the forecast is too shallow — the model says
the drought is milder than it turns out to be.

| Actual band | h=1 bias / MAE | h=3 bias / MAE | h=6 bias / MAE | h=12 bias / MAE |
|---|---|---|---|---|
| ≤ −2 (extreme; n≈270) | +0.323 / 0.349 | +0.835 / 0.836 | +1.248 / 1.248 | **+2.322 / 2.322** |
| (−2, −1] (moderate drought) | +0.151 / 0.228 | +0.423 / 0.472 | +0.716 / 0.728 | **+1.424 / 1.424** |
| (−1, 0] (near drought) | +0.008 / 0.219 | +0.095 / 0.336 | +0.289 / 0.420 | +0.624 / 0.625 |
| (0, 1] | −0.117 / 0.211 | −0.295 / 0.456 | −0.282 / 0.453 | −0.404 / 0.415 |
| > 1 | −0.168 / 0.217 | −0.591 / 0.658 | −0.929 / 0.945 | −1.407 / 1.407 |

Reading:

- **The forecast is shrunk toward the mean in both directions, and the
  shrinkage grows with horizon.** On extreme-drought rows the model
  predicts −1.99 against an actual −2.31 at h=1, −1.47 at h=3, −1.06 at
  h=6, and +0.01 at h=12 — at 12 months it predicts a normal month for
  the deepest droughts in the sample. On wet rows (> 1) the same
  shrinkage runs the other way (−1.41 bias at h=12). This is the
  signature of a regression whose signal decays with lead time, not of a
  threshold or labelling problem: the coefficients collapse toward zero
  as the SPI-12 autocorrelation weakens.
- **The bias on drought rows is the same in both zones.** Bias on
  drought rows (actual < −1): non-arid vs arid +0.171 / +0.168 (h=1),
  +0.467 / +0.491 (h=3), +0.770 / +0.830 (h=6), +1.531 / +1.539 (h=12).
  The under-prediction of drought depth is a property of the model, not
  of the arid zone — consistent with Phase 5+6 §6.5, where the arid zone
  scores as well as or better than the non-arid zone on R².
- **The demo illustrates the same failure mode honestly.** Midelt
  2023-06: the model misses the deepening drought at h=6 (−0.68 vs
  −2.10) and h=12 (+0.05 vs −1.61); Chefchaouen 2024-01: a false drought
  alarm at h=3 (−1.34 vs +0.25). The demo's misses are all in the
  direction of under-predicting drought depth at long horizons — the
  same direction as the test-set bias.
- **Extreme droughts are rarely missed outright at short horizons, but
  they are never caught at long ones.** Of the 441 h=1 misses only 3
  (0.7%) are extreme (≤ −2); at h=3, 47 of 1,172 misses (4.0%) are
  extreme; at h=6, 122 of 1,696 (7.2%); at h=12 all 266 extreme-drought
  months are missed, because nothing is ever predicted below −1.

### 3.3 Per-year, per-zone and per-province error structure

**Per-year (AR-Ridge, verified from stored predictions):**

| Year | h=1 R² (n, drought share) | h=3 R² | h=6 R² | h=12 R² |
|---|---|---|---|---|
| 2021 | 0.7514 (898, 21.7%) | 0.3944 | −0.5733 | −4.1850 |
| 2022 | 0.7670 (898, 67.4%) | 0.3807 | 0.1226 | −1.3957 |
| 2023 | 0.7191 (898, 52.9%) | 0.2601 | −0.0238 | −2.7682 |
| 2024 | 0.7719 (898, 61.6%) | 0.3583 | −0.4686 | −2.2150 |
| 2025 | 0.8080 (898, 54.6%) | 0.3418 | 0.2742 | −0.6758 |
| 2026 (partial) | 0.9274 (673, 5.7%) | 0.8480 | 0.8481 | — |

**The 2026 partial year lifts the pooled headline — quantified here for
the first time.** Excluding 2026, pooled R² falls from 0.8767 to **0.7867**
(h=1), from 0.5942 to **0.3900** (h=3), and from 0.3194 to **0.1547**
(h=6). The 2026 rows are 13% of the h=1 test set, 10% at h=3 and 6% at
h=6, but they carry almost no drought (5.3–5.7% share vs 46–66% in the
full years) and the model scores 0.85–0.93 on them — easy non-drought
months. The pooled headline is therefore not representative of any full
test year: the honest per-year h=1 range is 0.72–0.81 and the honest
per-year h=3 range is 0.26–0.39 (pooled 0.5942).

**Within-year R² (each year's own mean as baseline) separates the
pooling artefact from within-year skill:**

| Horizon | Pooled R² | Within-year R² | Between-year share of total variance |
|---|---|---|---|
| h=1 | 0.8767 | 0.7968 | 39.3% |
| h=3 | 0.5942 | 0.4107 | 31.1% |
| h=6 | 0.3194 | **0.0466** | 28.6% |
| h=12 | −0.6195 | **−1.9929** | 45.9% |

At h=6 the pooled 0.3194 is almost entirely between-year level shifts:
within any single year the model explains 4.7% of the variance. At h=12
the within-year number (−1.99) is far worse than the pooled −0.62 —
the pooled baseline flatters the model by letting it take credit for
knowing which year it is in. The final paper must report per-year R²
beside the pooled number, and must not present the pooled h=3/h=6
values as within-year forecasting skill.

**Per-zone (AR-Ridge):** non-arid vs arid R² 0.8819 / 0.8509 (h=1),
0.5891 / 0.6142 (h=3), 0.2979 / 0.4093 (h=6), −0.6863 / −0.3798
(h=12). The arid zone is not worse — it is better at h=3/6/12 — so the
gauge-validation failure does not translate into worse forecast skill,
and the report's decision to headline the 61 non-arid provinces changes
the headline by only 0.005 at h=1. Note the F1 inversion at h=6: the
arid zone has the better R² (0.4093) but the worse F1 (0.2920 vs
0.4164), because its drought share is lower (38.1% vs 50.0%) — F1
tracks the base rate as much as the skill (§7).

**Per-province (AR-Ridge):** h=1 R² mean 0.8322, median 0.8468, range
0.4577–0.9230, 0 provinces below 0. Worst 5: Guelmim 0.4577, Assa-Zag
0.5297, Sidi Ifni 0.5626, Taourirt 0.6708, Tiznit 0.7053. Best 5:
Figuig 0.9230, Khouribga 0.9213, Azilal 0.9201, Fquih Ben Salah 0.9189,
Rehamna 0.9085. At h=3: mean 0.4655, range −0.2649–0.7437, **4 provinces
below 0** (Guelmim −0.2649, Assa-Zag −0.2522, Sidi Ifni −0.0754,
Taourirt −0.0260 — the same four worst as h=1). The three worst
provinces are all arid Saharan/southern provinces with high drought
shares (43–59%): **the model is weakest exactly where drought is most
common**, which is the opposite of what the pooled F1 suggests. The
province ranking is stable across horizons, so the weak provinces are
weak for a persistent reason (noisier SPI series or more extreme local
rainfall), not by chance.

### 3.4 The persistence comparison — the error analysis that matters

On the common 69-province test rows, AR-Ridge beats persistence on R²
by +0.0039 (h=1), +0.0332 (h=3), +0.1635 (h=6), −0.0193 ns (h=12)
(Phase 5+6 §5.5) — but on the event classification persistence is more
often correct at h=1 (103 vs 175 discordant, p < 0.0001), h=3 (338 vs
632, p < 0.0001) and h=6 (775 vs 916, p = 0.0007), and tied at h=12
(p = 0.6973, where AR-Ridge's event predictions are degenerate). The
mechanism is visible in §3.1–3.2: AR-Ridge's advantage is a small
continuous-value refinement (its predictions track the actual SPI-12
slightly better than the carried-forward value), while its shrinkage
toward the mean pushes its predictions above the −1 threshold on exactly
the rows where persistence — which carries the current, already-dry
value forward — stays below it. For the operational question "will next
month be a drought month?", the no-training persistence rule is the best
model in this project at every horizon. AR-Ridge's advantage is in the
continuous SPI-12 value at 3–6 months, not in the event call — and the
paper's headline is an R² headline, not a drought-detection headline.

## 4. Confounds

### 4.1 The severe-drought test regime (P2-2, restated as a domain confound)

The test set is not a representative sample of Moroccan drought: drought
share 45.6–52.1% against 8.9–13.6% in train and 25–33% in validation.
Three consequences, all measured in this phase: (a) every F1 in the
project is flattered relative to a normal-regime base rate — the 2021
h=1 F1 of 0.7195 at a 21.7% base rate is the closest thing in the test
set to a normal-regime score, and it is 14 points below the pooled
0.8582; (b) the regime is what makes persistence look so good on F1 —
"drought continues" is the right call in a regime where half the months
are drought; (c) the regime is also what breaks the 12-month forecasts
— the 2021–2026 drought is outside the training distribution, and the
model's h=12 predictions collapse to near-zero while the truth stays
deeply negative (§3.2). A paper that reports one pooled headline without
the per-year table and the base rates is reporting a severe-regime
number as if it were average skill.

### 4.2 The SPI-12 overlap — persistence is the target, not a competitor

SPI-12 at *t* and at *t+h* share 12−*h* rainfall months by construction
(Phase 2, P2-13). At h=1 the target is 11/12ths the same accumulation
window as the current value; at h=12 it shares nothing. This is why the
skill decays exactly as it does (0.8767 → 0.5942 → 0.3194 → −0.6195)
and why no feature can rescue h=12: a 12-month forecast must predict a
largely new accumulation window, and nothing in the panel predicts the
*change* in SPI-12 (Phase 5+6 §6.6). The overlap is not leakage — the
features are all ≤ *t* — but it means the h=1 headline is mostly a
measurement of SPI-12's own autocorrelation, and the honest comparator
for every horizon is persistence, not the mean baseline.

### 4.3 Panel overlap — the test set is provinces the model has seen

All 75 provinces appear in train, validation and test, so province-level
generalisation is untested except through the single 15-province spatial
holdout (Phase 3: AR-Ridge 0.8712 h=1, −0.4222 h=12) and this phase's
per-province breakdown (§3.3). The per-province table is therefore partly
a within-province score, not an out-of-province score, and the honest
reading of 0.8767 is "the model recognises SPI-12 patterns in provinces
it mostly already knows". A held-out-province split is the missing
experiment (§17).

### 4.4 The 2026 partial year — a composition confound, not a skill gain

The 2026 rows are Jan–Sep 2026 targets (673 rows at h=1, 523 at h=3,
300 at h=6, none at h=12) with a 5.3–5.7% drought share, against 46–66%
in the full test years. They are the easiest rows in the test set (the
model scores 0.85–0.93 on them) and they lift the pooled headline by
0.09 (h=1), 0.20 (h=3) and 0.16 (h=6) R² points (§3.3). The lift is a
composition effect plus a pooling artefact (between-year level shifts
count as explained variance — 29–46% of total variance, §3.3), not a
modelling achievement. The final paper must either report the pooled
headline excluding the partial year or carry the per-year table beside
it; presenting 0.5942 as the 3-month skill without the 2026 note
overstates full-year skill by 0.20 R² points.

### 4.5 The zone/gauge confound — measurement validity is not forecast skill

The publisher's gauge validation fails in the arid zone (P2-3), and the
report responds by headlining the 61 non-arid provinces. But the
forecast skill does not follow the gauge failure: the arid zone scores
as well as or better than the non-arid zone at every horizon on R², and
the four weak-gauge provinces (Essaouira, Marrakech, Midelt, Ouarzazate)
score 0.8634 at h=1 — above the arid mean. The gauge problem is a
measurement-validity problem for the SPI values themselves, not a
forecast-skill problem, and the two should not be confused (the report
says this correctly in §5, then contradicts it by keeping the
61-province headline framing in the abstract, §3.2, §4.6 and §7).

## 5. Scope, and the demo

- **75 provinces modelled, 35 years, 1 split.** The modelled population
  is: Moroccan provinces with SPI-12 series 1991–2026, as assembled from
  CHIRPS/MODIS/ERA5/JRC/FAOSTAT/HCP/Ministry/NOAA sources. No second
  dataset, no later cohort, no external validation. The model has never
  seen a month after September 2026, a province outside the 75, or a
  climate regime outside 1991–2026. The six zero-cropland Saharan
  provinces (Aousserd, Assa-Zag, Boujdour, Es-Semara, Tan-Tan, Tarfaya)
  are absent from the full-feature panel because the NDVI cropland
  anomaly is structurally missing for them — the full-feature models
  were never evaluated on those six provinces.
- **The demo is a 12-verdict anecdote, and it must stay labelled as one.**
  Report §4.10: AR-Ridge on three held-out test province-months across
  four horizons gives 8 correct drought verdicts out of 12, reproducing
  the Phase 3 corrected run exactly. The three province-months are
  hand-picked, two of them drought cases, and the h=6 Oued Ed-Dahab
  error is 1.15 SPI units despite a "correct" verdict. The demo's only
  legitimate role is a plain display of twelve predictions, reported as
  it ran — it must never be quoted as evidence (Phase 5+6 m5). It does
  illustrate the failure mode honestly (§3.2).

## 6. The "no overfitting" verdict's domain meaning

- **What "no overfitting" means here:** AR-Ridge train R² 0.8737 vs test
  0.8767 at h=1 (gap −0.0030) — essentially zero — so the verdict is
  NOT OVERFIT by any rule. The tree models overfit severely (RandomForest
  train 0.9856 vs test 0.8540 at h=1; LightGBM train 0.9053 vs test
  −0.7858 at h=12), and the report states this correctly in §4.5.
- **What the verdict does not cover.** The gap is small because the model
  is dominated by one feature (current SPI-12, standardised coefficient
  1.0029): there is almost nothing to memorise. A near-zero train–test
  gap on a persistence-dominated model is evidence of a *ceiling*, not of
  capacity control — the model cannot overfit because it has almost
  nothing to fit beyond "SPI-12 stays where it is". At h=12 the gap is
  +0.6290, but train R² is 0.0096, so the model learns nothing even
  in-sample — the corrected notebook's UNPREDICTABLE verdict (Phase 3,
  C-07) is the right one, and the report states it correctly in §4.5.
- **Capacity ceiling vs data ceiling — still unseparated.** Two ceilings
  are conflated in the report's §5 ("the honest ceiling" is not stated
  as such, but the framing implies it): a *model-family* ceiling (a
  linear autoregression cannot predict the change in SPI-12) and a *data*
  ceiling (no feature in the panel predicts that change either). The
  ablations separate them partially: no feature group closes the gap to
  90% (best honest combination is the 8 SPI lags alone), so the ceiling
  is not a missing feature group — it is the task as defined. What would
  separate them fully is the §17 design's held-out-province arm and a
  tested deep/ARIMA comparator, neither of which exists.

## 7. Which metric should lead, and why

**Test R² and drought-event F1 must lead together; neither may lead alone.**

1. The task has two readings and the two metrics disagree: R² says
   AR-Ridge (best at every horizon), F1 says persistence (best at every
   horizon). Reporting R² alone presents a value forecast as a drought
   forecast; reporting F1 alone hides the continuous-value skill at h=3
   (+0.0332 vs persistence) and h=6 (+0.1635). Both must appear in every
   headline sentence, with the base rate beside every F1 (train 8.9–
   13.6% vs test 45.6–52.1%).
2. R² is flattered by pooling: the pooled h=3 R² (0.5942) sits 0.18–0.33
   points above every full test year (0.26–0.39), and the within-year
   h=6 R² is 0.0466 against a pooled 0.3194 (§3.3). Per-year R² is
   mandatory beside the pooled number, not optional.
3. F1 is flattered by the severe-drought test regime: a 45–52% base rate
   makes "drought continues" look strong, and the same F1 on the 9–14%
   train base rate would imply much higher precision. The 2021 h=1 F1 of
   0.7195 at a 21.7% base rate is the honest normal-regime reference
   point.
4. RMSE/MAE are secondary: they track R² on this target and add nothing
   the bias table (§3.2) does not already show more sharply.
5. The honest headline format is: "AR-Ridge test R² 0.8767 (bootstrap
   95% CI 0.867–0.886) at 1 month and 0.5942 (CI 0.572–0.616) at 3
   months; drought-event F1 0.8582 / 0.6231 against persistence 0.8761 /
   0.7634; honest CV 0.8347 ± 0.0643 / 0.5644 ± 0.1185; per-year h=1 R²
   0.72–0.81 (full years); within-year R² 0.797 / 0.411 / 0.047 / −1.99."

## 8. Reporting-standards check (TRIPOD+AI by analogy + forecast-verification standards)

This is a model-development report on a public environmental panel, not
a clinical model — so TRIPOD+AI (2024) applies by analogy, and the
forecast-verification half (skill against persistence/climatology,
calibration, reliability, per-subgroup reporting) is the binding standard
for the early-warning claims. The distinction matters: the project should
not be failed for lacking a deployment evaluation it never claimed, but
it must not borrow operational credibility from checklist items it cannot
satisfy.

| Item (TRIPOD+AI / forecast verification) | Verdict | Evidence |
|---|---|---|
| Title/abstract identify model development, data, setting | Partial | Report §1/§2 state dataset, provinces, split, metrics — but the title claims "Drought Early Warning" and "Causal Mediation" (§19, O-1) and the abstract headlines the 61-province framing that does not describe the numbers (O-2) |
| Data source, eligibility, dates | Partial | Kaggle collection; 9 files, exact sizes reproduced (Phase 2 §1) — but train periods are misstated (P2-1; O-3/O-8/O-10) and the licence citation is DbCL only (P2-10) |
| Outcome definition | Met | SPI-12 < −1 drought event, WMO convention, fixed a priori; no threshold tuning anywhere |
| Predictors defined, timing, measurement | Met | 30 features listed, all ≤ *t* (Phase 3, C-11: no leakage in feature construction); the 8-feature AR set is a domain choice, not a test-set statistic |
| Sample size / flow | Met | Full flow 32,250 → panels, replayed with 0 mismatches (Phase 2 §4); split counts match for all 4 horizons × both feature sets |
| Missing data | Partial | NDVI cropland missing exactly the 6 zero-cropland provinces (1,926 values, 8.0%) — disclosed; but the 6 provinces are never scored by the full-feature models |
| Model development: algorithms, hyperparameters, tuning | Partial | All 6 models + hyperparameters stated; selection by **test** R² (M1) — the opposite of the clean procedure; no tuning is reported at all (hyperparameters are stated, not searched) |
| Internal validation | Partial | Honest 5-fold month-sorted CV now exists for all models (Phase 5+6 §6.3) — but the report quotes the staged province-blocked CV (C-01; O-12/O-13/O-18); single seed 42 for the headline; no validation-based selection |
| Skill against baselines | Partial in form, **not met in substance** | Persistence and mean baselines are reported and the F1 table is honest — but the headline sentences lead with R² and omit the persistence F1 comparison (§19, O-11/O-17) |
| Performance measures + uncertainty | Partial | R²/RMSE/MAE/Pearson r/F1 reported; **no CIs in the project** (audit adds them: Phase 5+6 §6.3, §14 here); calibration absent from the project (audit-computed §15) |
| Code / data availability | Partial | Notebooks + results CSV present; no model file in the project folder; data via Kaggle (public, licence DbCL+ODbL); staged `results_summary.csv` mixes computed and literal rows in the original (Phase 3 C-02, fixed in the corrected notebook) |
| Calibration / reliability | **Absent from the project** | No calibration analysis in either notebook or report.md; audit adds it (§15): slope ≈1.02 at h=1/3/6, −0.85 at h=12 |
| Limitations disclosed | Partial | Report §6 discloses the gauge non-recomputability, the 69-vs-75 panel, the missing deep/DoubleML arms and the mediation null honestly — but §§1/3/4/5/7 contain the 19 overreaching sentences catalogued in §19, and the per-year, 2026-lift and calibration failures are undisclosed |
| Intended use, target population | Contradicted in framing, absent in substance | The report never gives water-management advice (good) but never states an intended use either — "early warning" in the title is a use claim, not a task description; the only honest use is a benchmark for this dataset |

**Net assessment:** as a *reproducible benchmarking report* the work is
above the field's median (exact counts, a disclosed gauge caveat, CV
discipline in the corrected notebook, an honest demo intent, no deep-model
or advice overreach in the body); as an *early-warning or decision model*
it scores near zero on the validity half — which is fine, because it is
not one, provided the final paper says so in the same breath as its
numbers. The standards failure in the current report.md is not the
absence of a deployment evaluation; it is that the title, abstract and
§§5/7 borrow operational and causal language ("Early Warning", "Causal
Mediation", "feasible", "water managers … act") while the headline
itself rests on a staged CV and the event detector loses to doing
nothing at every lead time.

## 9. Honest scope sentence (for the final paper)

> On the Morocco Drought and Water Observatory panel (75 provinces,
> 1991–2026; 32,250 province-months), an autoregressive ridge regression
> on 8 SPI lags (α = 1.0), trained on 1992-12–2015 and tested on
> 2021-01–2026-09, scores test R² 0.8767 (bootstrap 95% CI 0.867–0.886,
> n = 5,163) at 1 month and 0.5942 (CI 0.572–0.616, n = 5,013) at 3
> months, with honest 5-fold month-sorted CV 0.8347 ± 0.0643 / 0.5644 ±
> 0.1185, while the no-training persistence rule scores 0.8735 / 0.5532
> on R² and beats it on drought-event F1 at every horizon (0.8761 vs
> 0.8582 at 1 month; 0.7634 vs 0.6231 at 3 months), the pooled headline
> falls to 0.7867 / 0.3900 when the partial 2026 year is excluded,
> within-year R² at 6 months is 0.0466, 12-month forecasts are
> anti-calibrated (slope −0.85) and predict no drought at all, and the 22
> non-SPI features (NDVI, weather, dam) hurt every model that uses them
> — so this is a benchmark of short-lead SPI-12 persistence on this
> dataset in a severe-drought test regime, not an operational
> early-warning system, not a water-management tool, and not evidence for
> a causal rainfall-to-NDVI-to-wheat chain.

## 10. The "22 non-SPI features add nothing" finding — and what it means for the data-fusion story

The paper's title promises "A Data-Fusion Panel Benchmark". The fusion
happened — CHIRPS, MODIS NDVI, ERA5, JRC surface water and FAOSTAT were
assembled into one 30-feature panel — but the modelling result inverts
the story:

- **Ridge on 30 features loses to AR-Ridge on 8 SPI features at every
  horizon on test** (+0.0048 / +0.0291 / +0.1161 / +0.0536 for AR-Ridge)
  **and on honest CV at every horizon** (+0.0453 / +0.1777 / +0.5968 /
  +1.2856). All three tree ensembles, which also use all 30 features,
  lose to AR-Ridge at every horizon on both test and CV (Phase 5+6
  §5.6).
- **The edge is a feature-set effect, not a training-window effect.**
  AR-Ridge trained on the same 2000-05–2015 window scores 0.8771 /
  0.5907 / 0.2903 / −0.6494 — essentially unchanged at h=1/3 with 32%
  fewer training rows (Phase 5+6 §5.6, closing P2-1).
- **The mechanism is visible in the coefficients and the counterfactual.**
  Current SPI-12 carries standardised coefficient 1.0029; the next
  largest is SPI-12 lag 1 at 0.1256 (report §4.8). Raising rain by 50%
  moves the forecast by exactly 0.00 — the best model cannot respond to
  a rainfall shock, because it uses only SPI lags. The NDVI/weather/dam
  features are near-contemporaneous correlates of rainfall that add
  variance without adding lead time over the SPI lags.
- **What this means:** the fusion is a *dataset* contribution, not a
  *modelling* contribution. The honest statement is: "we assembled a
  9-file, 30-feature province-month panel; the benchmark shows the
  fused NDVI/weather/dam features add no measurable forecast skill over
  8 SPI lags for this linear target — the fusion's value here is as a
  reusable panel and as the negative result, not as a performance gain."
  The title's "Data-Fusion" must be qualified to the assembly, and no
  sentence may imply the fusion improved the forecast. What the project
  never did: a one-group-at-a-time ablation (add NDVI / weather / dam
  groups one at a time to the 8 SPI features) — so *which* of the 22
  features hurt, and whether a 9–12 feature subset beats the 8-feature
  set, is untested (§17).

## 11. The rain → NDVI → wheat mediation — what it is and is not

- **Link A (province level, n = 23,850):** fixed-effects OLS coefficient
  of NDVI anomaly on rain percentage anomaly 0.00005 (cluster-robust SE
  below 0.00001, p below 0.000001, R² 0.4742); cross-fitted
  DoubleML-style estimate 0.00003 (SE below 0.00001, 95% CI 0.00003 to
  0.00004). This is a strong *association*: rainfall and NDVI move
  together across provinces and months. It is not a causal effect — no
  instrument, no confounder set beyond province and calendar-month fixed
  effects — and the coefficients are printed at 5-decimal precision
  (Phase 3, C-17: the underlying values are smaller than the printed
  precision and must be re-read at full precision before citation).
- **Link B (national yearly, n = 25 years, 2000–2024):** the
  rain-to-March-NDVI path is not significant (coefficient 0.00087, SE
  0.00063, p = 0.1775, R² 0.168); the March-NDVI-to-wheat path is strong
  (8,217.75, SE 879.88, p < 0.000001, R² 0.813); the direct rain-to-wheat
  path is −3.04 (p = 0.2728). The indirect effect is **7.18 with a
  2,000-bootstrap 95% CI of −2.89 to 16.79, which includes zero**. The
  national rain-to-NDVI-to-wheat chain is therefore **not established**;
  Link B is exploratory and small-n, not a causal proof — and the report
  says exactly this in §4.9 and §6, honestly.
- **The overreach is confined to three wordings** (title, §1, abstract):
  "Causal Mediation" in the title, "a causal mediation test" in §1, and
  "confirms a strong province-level rainfall-to-NDVI link" in the
  abstract. "Confirms" is doing causal work the association cannot do,
  and "DoubleML mediation" (as if the DoubleML package or a mediation
  estimator was used) is banned — the project uses a manual cross-fitted
  PLR for Link A and plain OLS + bootstrap for Link B, honestly labelled
  "DoubleML-style" in §3.5/§3.7. The corrected wording is: "the
  province-level association is strong; the national chain is not
  significant on n = 25 years" (Phase 4 banned claims 12–13).
- **What a causal claim would take:** an instrument or a natural
  experiment for rainfall (or a confounder set beyond fixed effects),
  the Link A coefficients re-read at full precision, and a Link B
  powered beyond n = 25 — none of which exists. Until then the mediation
  is a descriptive association (Link A) plus a null (Link B), and the
  final paper must state the n=25 null as a null, not as evidence of
  absence.

---

# PART B — PHASE 10: ROBUSTNESS / SENSITIVITY

## 12. Error-analysis summary (detail in §3)

- **Errors are one-sided, not balanced.** AR-Ridge test errors: misses
  441 vs false alarms 192 at h=1 (69.7% misses), 1,172 vs 234 at h=3
  (83.4%), 1,696 vs 89 at h=6 (95.0%), 2,216 vs 0 at h=12 (100%).
  Persistence, by contrast, balances its errors (258 vs 282 at h=1;
  497 vs 531 at h=3) — the learned model is the one-sided one.
- **Errors flow downhill into the mean.** The bias table (§3.2) shows the
  mechanism: predictions shrink toward the mean as the horizon grows
  (extreme-drought bias +0.32 → +0.84 → +1.25 → +2.32), so the model
  misses droughts by predicting them too shallow, and misses them
  entirely at h=12. The false alarms are near-misses (74–98% in
  [−1, 0)), not wild calls.
- **Errors concentrate in the weak provinces and the hard years.** The
  arid southern provinces (Guelmim 0.4577, Assa-Zag 0.5297, Sidi Ifni
  0.5626 at h=1; all below 0 at h=3) and the full test years 2021–2025
  (h=1 R² 0.72–0.81; h=3 R² 0.26–0.39) are where the failure lives; the
  partial 2026 year (R² 0.85–0.93) is where the headline is earned.
- **No error is a labelling error on the available evidence.** The SPI-12
  labels are publisher-computed and the audit verified their
  standardisation (SPI-12 1991–2020 mean −0.000010 / std 1.000035,
  Phase 2); the category labels match the WMO convention except 46
  boundary rows (report §4.1). The 2,216 h=12 misses are genuine model
  failures on the given labels. What the project never did: no error
  review of individual province-months beyond the 3-row demo, no sampled
  manual review of the missed droughts, no analysis of whether errors
  track rainfall-station density or elevation (no such fields exist), no
  per-group threshold analysis (the threshold is fixed a priori and was
  never tuned), no SHAP/permutation explanation of *which* features
  drive the misses (the linear coefficients answer this only for the
  8-feature model).

## 13. Sensitivity and worst-case bounds

| Sensitivity | Measurement | Effect on headline |
|---|---|---|
| Partial 2026 year excluded | 673/523/300 rows, 5.3–5.7% drought share | **−0.090 / −0.204 / −0.165 R²** (0.8767→0.7867, 0.5942→0.3900, 0.3194→0.1547) |
| Within-year baseline (year's own mean) | Between-year variance 29–46% of total | Pooled → within-year R²: 0.8767→0.7968, 0.5942→0.4107, 0.3194→**0.0466**, −0.6195→**−1.9929** |
| Test-selection (see §16) | Winner's curse 0.0000 on mean R²; P(other beats AR) = 0/5,000 | Negligible on R²; the procedure is still wrong, and on F1 the selection is inverted (P = 1.0000) |
| h=1 edge vs seed noise (§16) | Gap 0.0032 vs XGB seed range 0.0089 | Edge smaller than the seed range of a competing model family |
| Train window 1992–2015 → 2000–2015 | AR-Ridge same-window refit (Phase 5+6 §5.6) | −0.0004 / +0.0035 / +0.0291 / −0.0299 — the window does not explain the edge |
| Feature set 30 → 8 SPI lags | Ridge vs AR-Ridge (Phase 5+6 §5.6) | **+0.0048 / +0.0291 / +0.1161 / +0.0536 R²** — the 22 features hurt |
| Drought regime (train 9–14% → test 46–52%) | Drought-share gap (Phase 5+6 §6.4) | F1s are severe-regime numbers; 2021 h=1 F1 0.7195 at 21.7% share is the normal-regime reference |
| Calibration at h=12 (§15) | Slope −0.85, predictions in [−0.30, +0.35] | h=12 outputs are anti-calibrated; no recalibration can fix a degenerate predictor |
| Target definition (SPI-12 vs SPEI) | SPEI found more suitable in Morocco's arid/semi-arid regions (Phase 4, source 9) | Unmeasured; no number exists for any alternative index |
| Mediation Link B | n = 25, indirect 7.18, CI −2.89 to 16.79 | Null; the chain is not established at national level |

So the coherent worst case for the headline is: **the 3-month headline
R² of 0.5942 is 0.3900 on full years only and 0.4107 within-year — the
pooled number overstates full-year skill by ~0.20 points — and the
6-month headline of 0.3194 is 0.0466 within-year, i.e. essentially no
within-year skill at all.** The paper must carry the per-year and
within-year numbers beside the pooled headline, not in a caveat three
sections later. The floor is a *lower* bound in the strict sense only for
the 2026 exclusion (the pooled-excluding-2026 numbers are measured, not
argued); the within-year numbers are the honest within-year skill, and
the true "average-year" skill lies between the within-year and the pooled
numbers, not above the pooled number.

## 14. Per-horizon confidence intervals and subgroup analysis

### 14.1 AR-Ridge headline CIs (Phase 5+6 bootstrap, 10k resamples, seed 42 — reproduced from the stored predictions in this phase)

| Horizon | n | Test R² [95% CI] | Test F1 [95% CI] | Persistence F1 |
|---|---|---|---|---|
| h=1 | 5,163 | 0.8767 [0.8668, 0.8857] | 0.8582 [0.8469, 0.8691] | 0.8761 |
| h=3 | 5,013 | 0.5942 [0.5718, 0.6162] | 0.6231 [0.6045, 0.6416] | 0.7634 |
| h=6 | 4,790 | 0.3194 [0.2900, 0.3476] | 0.3992 [0.3763, 0.4211] | 0.6481 |
| h=12 | 4,340 | −0.6195 [−0.6869, −0.5583] | 0.0000 [0, 0] | 0.5026 |

Reading: with n ≈ 4,300–5,200 the headline R² is nailed down to
±0.01–0.06 points; the uncertainty that matters is not sampling
uncertainty but the subgroup spread (§14.2) and the regime/pooling
effects (§3.3, §13), which the headline CI hides. The h=3 CI
[0.5718, 0.6162] sits 28 points below the 90% gate — "90% not honestly
reachable" is a confidence statement here, not just a point-estimate
one — but the gate was evaluated on test (§16), which is the wrong set
to gate on, and the "not reachable" claim is unscoped (Phase 4 banned
claim 16; §19, O-5/O-14).

### 14.2 Subgroup analysis — per-year, per-zone, per-province (verified in this phase)

Per-year R² (AR-Ridge) with drought shares (§3.3): h=1 full years
0.7191–0.8080 (2026 partial 0.9274); h=3 full years 0.2601–0.3944
(2026 partial 0.8480); h=6 full years −0.5733–0.2742 (2026 partial
0.8481); h=12 full years −4.1850 to −0.6758. The 2026 values sit far
outside every full-year range at every horizon — the partial year is a
different population (5.7% drought share), not a better year.

Per-zone R² (AR-Ridge): non-arid vs arid 0.8819/0.8509 (h=1),
0.5891/0.6142 (h=3), 0.2979/0.4093 (h=6), −0.6863/−0.3798 (h=12).
The arid zone is better at h=3/6/12 — the zone gap runs the opposite
way from the gauge-validation story.

Per-province R² (AR-Ridge): h=1 mean 0.8322, range 0.4577–0.9230, 0
below 0; h=3 mean 0.4655, range −0.2649–0.7437, 4 below 0. The
province ranking is stable across horizons (same four provinces worst
at h=1 and h=3). No demographic, regime or station-density subgroup
exists in the data beyond zone/province/year, so no subgroup analysis
beyond per-year, per-zone and per-province is possible. The tables in
§3.3 *are* the subgroup analysis the data supports.

## 15. Calibration (audit-computed — NOT project output; recomputed from the stored predictions, reproducing Phase 5+6 §6.3 exactly)

**Status in the project: missing.** No calibration analysis, no
reliability diagram, no slope/intercept exists in either notebook or in
report.md. The numbers below are this phase's audit computation from the
Phase 5+6 stored refit predictions on the test set (regression of actual
on predicted SPI-12; decile bins by predicted value).

| Horizon | Slope | Intercept | Decile-gap range (pred − actual) |
|---|---|---|---|
| h=1 | 1.0218 | −0.0372 | +0.02 to +0.11 |
| h=3 | 1.0231 | −0.1508 | +0.01 to +0.29 |
| h=6 | 1.0524 | −0.3281 | +0.10 to +0.46 |
| h=12 | **−0.8527** | **−0.7278** | **+0.37 to +0.99** |

Reading: **at h=1/3/6 the slope is near 1 — the forecasts are well
calibrated in slope, with a growing negative intercept (the model
over-predicts the level as the horizon lengthens).** At h=1 the decile
gaps are within 0.11 everywhere; at h=3 they reach 0.29 in the middle
deciles (predicted −0.59 vs actual −0.88); at h=6 they reach 0.46. At
h=12 the slope is **negative**: the model's small variations point the
wrong way, every decile's mean prediction sits in [−0.11, +0.17] while
the actual means sit in [−0.48, −0.91], and the decile gaps run 0.37–
0.99. **A negative calibration slope means the h=12 forecasts are
anti-informative — flipping their sign would (arithmetically) do better
than quoting them as-is — and no recalibration can fix a predictor whose
range is [−0.30, +0.35] while the truth spans [−4.75, +4.75].** The
final paper must not quote any h=12 output as a forecast (Phase 12,
D66-7).

Drought-event reliability (Phase 5+6 §6.3, verified against the stored
predictions): at h=1, predicted SPI-12 < −2 is drought 100% of the time
(189/189), [−2,−1) is drought 90.0% (1,918 rows), [−1,0) is drought
22.0% (1,965 rows) — the −1 threshold is well placed at h=1. At h=3
the [−1,0) band is drought 44.3% of the time (2,590 rows) — the
threshold band is a coin flip at the headline horizon. At h=12 the
model never predicts below −1 at all, so the reliability table is
degenerate (1,523 rows in [−1,0), 48.5% drought; 2,817 rows in [0,1),
52.5% drought). Event-classification error rate: 12.3% (h=1), 28.1%
(h=3), 51.1% (h=12 — worse than a coin flip on the balanced test set,
driven by the degenerate no-drought predictions).

## 16. Test-selection effect — quantified

### 16.1 What happened

There is **no validation-based selection in this project.** The design
is train/val/test, but the corrected notebook (cell 30) selects the best
model by **mean test R² across the four horizons** (`BEST_NAME =
meanr2.index[0]`) — the winner is chosen by test R², in code,
explicitly — and the 90% quality gate is evaluated on test R² too. The
test set is therefore spent twice: once to crown the winner and once to
report its headline. Phase 5+6 check 1 is a FAIL; check 5 is PARTIAL
(CV is the only independent validation, and it agrees with test on the
winner). The report never states the selection rule — §4.3's "AR-Ridge
is the best model by mean test R-squared (0.2927)" reports the
selection statistic as if it were a finding, not a procedure (§19,
O-11).

### 16.2 What the test-selection cost, in headline points

Paired bootstrap, 5,000 resamples, seed 42, on the common 69-province
test rows (n = 4,749 / 4,611 / 4,406 / 3,992 per horizon), all six
models, computed in this phase from the stored predictions:

| Quantity | Value |
|---|---|
| Headline under test-selection (AR-Ridge, mean test R², common rows) | 0.2772 (full-panel 0.2927) |
| Headline under CV-selection (AR-Ridge, mean honest CV 0.3797 — best of six) | 0.2772 (same winner) |
| **Cost of the wrong selection rule, as measured** | **0.0000 points** |
| Headline under val-selection (AR-Ridge, mean val R² 0.3146 vs Ridge 0.3032) | 0.2772 (same winner) |
| Winner's-curse bound, mean test R² (mean over resamples of max-other − AR-Ridge) | **−0.0338 points** (AR-Ridge wins by a margin in every resample); positive part **0.0000** |
| Bootstrap resamples where some *other* model beats AR-Ridge on mean test R² | **0.0%** (0 of 5,000; AR-Ridge argmax in 5,000/5,000) |
| Bootstrap resamples where some *other* model beats AR-Ridge on test R², per horizon | h=1: **0.2%** (10/5,000); h=3: **0.0%**; h=6: **0.0%**; h=12: **67.5%** (persistence beats AR-Ridge in 65.5%) |
| Bootstrap resamples where some *other* model beats AR-Ridge on test F1, per horizon | h=1: **100%**; h=3: **100%**; h=6: **100%**; h=12: **100%** (persistence wins in all 5,000 resamples at every horizon) |
| Winner's-curse bound had selection been by F1 (mean positive part, max-other − AR-Ridge) | h=1: 0.0256; h=3: 0.1485; h=6: 0.2478; h=12: 0.5024 F1 points |

Reading: the procedure is wrong and the outcome, this time, is barely
affected **on the metric that was used to select** — because AR-Ridge
leads the next model by 0.051 mean test R² points (0.2927 vs Ridge
0.2418), far more than the bootstrap noise on the paired difference,
AR-Ridge is the argmax in all 5,000 resamples, so picking the max of
the six models overfits the test set by exactly nothing measurable
(winner's curse 0.0000), and the CV-selection headline differs from the
test-selection headline by 0.0000 points. Both facts must be stated
together: a 0.0000-point bound does not excuse test-based selection, it
only bounds its damage here. **But the bound is metric-specific, and on
the metric the paper's early-warning framing needs — drought-event F1 —
the selection is inverted: persistence beats AR-Ridge in 5,000 of 5,000
resamples at every horizon, and had the winner been selected by F1 the
winner's curse would be 0.026–0.502 F1 points.** The reported bootstrap
interval for h=3 R² [0.5718, 0.6162] is therefore optimistic by at most
~0.00 points on R² — negligible against the interval's own width, and
negligible against the 0.20-point 2026 lift and the 0.27-point
pooled-vs-within-year gap at h=6, which are the uncertainties that
actually matter for this headline. What the bound does *not* cover: the
selection among the six models is only one use of the test set — the 90%
gate, the demo's test rows, and this audit's own ablation comparisons
(including §10) also look at test, and each such look spends a little
more of the holdout.

### 16.3 The h=1 edge vs tree seed noise

The h=1 R² gap (AR-Ridge vs persistence) is 0.0032 on the full panels
and 0.0039 on the common rows (paired-bootstrap CI [0.0013, 0.0066],
Phase 5+6 §5.5) — statistically distinguishable from zero only because
the paired bootstrap uses the same test rows, not because the gap is
large. Against the seed noise of the model family it is small: the
XGBoost 5-seed range at h=1 is 0.0089 (sd 0.0033) and the RandomForest
range is 0.0037 (sd 0.0012), so the 0.0032 full-panel gap is **0.36× the
XGBoost seed range and 0.86× the RandomForest seed range**; the
0.0039 common-rows gap is 0.44× and 1.06× respectively. In other words,
re-seeding a competing tree model moves its h=1 R² by more than the
entire AR-Ridge lead over persistence. The gap vs Ridge (0.0048 full
panel, 0.0055 common rows) is exact, not seed-dependent — both are
deterministic — but it is still a 0.005-point gap on a 0.87-point
headline. The paper may claim "AR-Ridge has the best test R² of the six
fixed configurations at every horizon" and "significantly better than
Ridge at h=1/3/6", but must not present the h=1 R² edge over persistence
as a substantive modelling win: the substantive edge is at h=3 (+0.0332)
and h=6 (+0.1635), and the drought-detection edge does not exist at any
horizon.

### 16.4 What the 90% test gate cost (the real selection effect)

The gate (report §3.6/§4.3: kept models must clear 0.90 R² on the
held-out test) cost nothing in the kept-model decision — no model clears
0.90 at any horizon on test or on honest CV, so the gate retains the
best honest model and reports it as-is, exactly as the fallback
prescribes. But the gate's *framing* cost is real: it is evaluated on
the test set, so the gate itself is a second use of test data for a
decision, and it presents "90% not honestly reachable" as a property of
the task when it is a property of these six models on this panel (Phase
4 banned claim 16; §19, O-5/O-14). The honest correction (Phase 12) is
a validation split or CV-based selection, with the test set touched once
for the final report and the gate evaluated on validation — the design
in §17.

### 16.5 What the flaw costs the paper

The paper *can* present 0.8767 / 0.5942 as approximately unbiased
estimates of the selected model's R² performance — the winner's-curse
bound is 0.0000 points and the CV–test gap is small (0.0419 at h=1,
0.0298 at h=3). What it cannot present is (a) "AR-Ridge is the best
model" as an established result (on F1 persistence wins in 100% of
bootstrap resamples at every horizon; at h=12 persistence wins on R² in
65.5% of resamples); or (b) the 0.8767 as the product of a clean
selection procedure (it is the max of six models on the same set it is
reported on); or (c) the 30-feature set as the right feature set (its
own 8-feature ablation beats it at every horizon). The fix is the
design in §17.

## 17. Validation-split / nested-CV design (NOT executed — design only)

A design that would fix the test-based selection (M1), the unmeasured
within-year headline, the 2026 composition effect, the untested
feature groups, the missing held-out-province split, the unmeasured
index sensitivity and the missing calibration together, in one paragraph:
freeze the current time split (train < 2016, validation 2016–2020, test
≥ 2021) and carve the selection split out of train — fit on months up
to 2013, selection on 2014–2015 (two full years, ~3,600 AR-panel rows,
large enough for per-year and per-zone selection on both regimes) — then
run a 5-fold month-blocked TimeSeriesSplit CV on the fit set with
preprocessing refit inside every fold (fold boundaries at month ends,
fixing the within-month straddle, m1) and select by selection-set R²
(primary) with drought-event F1 as a co-primary (the winner must be
reported on both metrics, and any R² winner that loses on F1 to
persistence must carry that loss in the same sentence), never by test,
across the six current models plus a mandatory feature-group ablation arm
(8 SPI lags vs +NDVI vs +weather vs +dam, one group at a time, each at 3
seeds — the §10 finding must be re-won on the selection set, not on
test) and a mandatory held-out-province arm (a random 20% of the 75
provinces held out entirely, scored once, to measure province-level
generalisation); score every arm per year and per zone with bootstrap
CIs on the selection set, report pooled R² beside per-year R² and
within-year R² (year-demeaned baseline) so the 2026 composition effect
cannot recur silently, and run Diebold–Mariano tests on the
squared-error loss differences between the selected model and
persistence per horizon (with month-clustered standard errors, since
province errors within a month are correlated); recalibrate the selected
model on the selection set (linear recalibration of slope/intercept, fit
on selection) and report the calibration slope with a reliability
diagram, dropping any horizon whose slope is negative from the forecast
set; add an index-sensitivity arm (re-run the selected configuration on
SPEI-12, which the literature finds more suitable in Morocco's
arid/semi-arid regions) so the headline's sensitivity to the index
choice is measured rather than asserted; then refit the selected model
on fit + selection and evaluate *once* on the locked test set, reporting
R² (primary) and F1 (co-primary) with bootstrap CIs, the per-year,
per-zone and per-province tables, the within-year R², and calibration
from the stored probabilities, with the 90% gate evaluated on the
selection set rather than the test set and all models test-evaluated and
reported — and what this design does not fix is the severe-drought test
regime itself (needs a later, normal-regime cohort), the single-sample
scope (needs a second country's panel), and the 12-month problem itself
(needs a feature that predicts the change in SPI-12, which no arm here
supplies).

## 18. Open items (Phases 9+10; D66-* are new, others carried)

| # | Item | Owner phase |
|---|---|---|
| D66-1 | **Major — report.md headlines the staged CV (0.8757/0.6400/0.4652/0.0072) + "tight and stable" (Abstract/§4.4/§7).** Replace with the honest month-sorted CV (0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914) and state its instability (last fold collapses at every horizon). | Phase 12 / 22 |
| D66-2 | **Major — operational early-warning framing (title, §1, §5, §7) while drought-event F1 never beats persistence.** Delete "Early Warning" from the title; rewrite §1/§5/§7 as a benchmark; add an explicit not-a-decision-tool disclaimer. | Phase 12 / 22 |
| D66-3 | **Major — "61 gauge-validated non-arid provinces" headline framing is false (headlined numbers are all-75).** Resolve per Phase 4 §7.6: either headline the non-arid numbers (0.8819/0.5891/0.2979/−0.6863) or state the all-75 basis everywhere the 61-province framing appears. | Phase 12 / 22 |
| D66-4 | **Major — causal mediation wording (title "Causal Mediation", §1 "causal mediation test", Abstract "confirms").** Replace with the association wording: "the province-level association is strong; the national chain is not significant on n = 25 years"; re-read Link A coefficients at full precision before citation. | Phase 12 / 22 |
| D66-5 | **Major — test-based selection quantified (§16): winner's curse 0.0000 on mean R², but P(other beats AR-Ridge on F1) = 1.0000 at every horizon.** Implement the §17 design; re-crown the best model under CV/selection-set selection on both R² and F1. | Phase 12 |
| D66-6 | **Major — 2026 partial-year lift (new in this phase).** Pooled h=3 R² 0.5942 → 0.3900 excluding 2026; within-year h=6 R² 0.0466. Report per-year R² and within-year R² beside every pooled headline. | Phase 12 / 22 |
| D66-7 | **Major — h=12 must not be reported as a forecast (M4 carried; sharpened here).** Slope −0.85, predictions in [−0.30, +0.35] (sd 0.080), F1 0.0000, within-year R² −1.99. Report h=12 as a demonstrated failure (UNPREDICTABLE); recalibrate before quoting any h=12 output. | Phase 12 / 22 |
| D66-8 | **Major — data-fusion story inverted (m7 elevated).** The 22 non-SPI features hurt every model that uses them; the best model uses none of them. Qualify "Data-Fusion" in the title to the panel assembly; run the one-group-at-a-time ablation (§17). | Phase 12 / 22 |
| D66-9 | **Major — no hyperparameter tuning for any model (M5 carried).** Disclose as a limitation; do not claim the comparison identifies the best Ridge or gradient-boosting model, only the best of the six fixed configurations. | Phase 12 / 22 |
| D66-10 | Minor — train periods misstated (Abstract, §3.1, §3.4: "train 2001-2015", "panel from 2000-02, 24,075 rows"). Use the verified periods everywhere (full-feature 2000-05–2015; AR-Ridge 1992-12–2015; panel 32,250 rows from 1991-01). | Phase 12 / 22 |
| D66-11 | Minor — report §4.7 common-test-set AR-Ridge R²/F1 do not reproduce from the stored predictions (h=6 R² 0.2722 claimed vs 0.3070 recomputed; h=3 F1 0.6258 vs 0.6150; h=6 F1 0.3619 vs 0.4001). Replace with the recomputed values; verdict direction survives. | Phase 12 |
| D66-12 | Minor — h=1 edge 0.0032 R² smaller than the XGBoost seed range (0.0089) (M3 carried, quantified §16.3). Present the h=1 edge as marginal; lead with h=3 (+0.0332) and h=6 (+0.1635). | Phase 12 / 22 |
| D66-13 | Minor — "90% was not honestly reachable" unscoped in Abstract/§4.3 (scoped correctly only in §6). Scope to "on this panel with these six models". | Phase 12 / 22 |
| D66-14 | Minor — "AR-Ridge is the best model" unqualified in §4.3 (O-11). Qualify to "best test R² among the six fixed configurations, selected on test". | Phase 12 / 22 |
| D66-15 | Minor — demo 8/12 presented without an "illustrative only" label (§4.10; m5). Label it an anecdote; never quote it as evidence. | Phase 12 / 22 |
| D66-16 | Minor — CV "±" is the population std (NumPy ddof=0), convention unstated (m4). State the convention; prefer sample std. | Phase 12 / 22 |
| D66-17 | Minor — within-month straddle in the month-sorted CV (m1). Bounded at ≤ 0.009 for AR-Ridge; use month-blocked boundaries (§17). | Phase 12 |
| D66-18 | Info — report.md discloses persistence-best-F1 honestly in §4.3/§5 and never claims deep models were tested or gives water-management advice (positive findings, §2.2). Add the not-a-decision-tool disclaimer anyway, because "early warning" language invites misreading. | Phase 22 |
| D66-19 | Info — mediation Link A/Link B numbers and the null are stated honestly in §4.9/§6; the overreach is confined to title/abstract/§1 wording (D66-4). | Phase 12 / 22 |
| D66-20 | Info — per-province ranking is stable across horizons; the weakest provinces are the arid southern ones where drought is most common (Guelmim 0.4577, Assa-Zag 0.5297, Sidi Ifni 0.5626 at h=1). Carry the per-province table into the final paper. | Phase 12 / 22 |
| D66-21 | Info — LightGBM is exactly seed-invariant (sd 0.0000 at all 5 seeds, m3); any seed-stability claim for it is vacuous. | Phase 12 |
| OI-22 | Carried: Kaggle Code-tab live check (Phase 4 open item 1); resolve the 61-vs-75 headline framing (Phase 4 §7.6, now D66-3); ARIMA comparator arm; SPEI variant (now in §17 design); report §4.4/§7/abstract rewrite with the honest CV. | Phase 12 / 22 |
| OI-23 | Carried: gauge-validation recomputation is impossible (no gauge data on disk, P2-3); characterise the 6 zero-cropland provinces' exclusion from the full-feature panel; licence citation (DbCL + ODbL, P2-10). | Phase 12 / 22 |

## 19. Overreaching sentences in report.md — quoted verbatim with section numbers

Method: every sentence below was read in the on-disk
`backups/kaggle-original/66-morocco-drought/report.md` and is quoted
exactly; the "why it overreaches" column cites the phase record that
disproves or qualifies it. **19 sentences.**

**Positive findings first:** no water-management advice sentence, no
"deep models tested/failed" claim, and no "outperforms prior work" claim
appears anywhere in report.md — the Phase 4 banned claims 11 and 15
(advice wording) are absent from the body. The mediation null is stated
honestly in §4.9/§6, the persistence-best-F1 table is correct in §4.3,
and §6 scopes the 90% claim correctly ("on this panel with these
models"). The overreach is concentrated in the title, the abstract's
framing sentences, the staged CV in §4.4/§7, the 61-province framing,
and the early-warning feasibility sentences in §5/§7.

| # | report.md location | Verbatim sentence | Why it overreaches | Corrected wording |
|---|---|---|---|---|
| O-1 | Title | "Multi-Horizon SPI-12 Drought Early Warning for Morocco: A Data-Fusion Panel Benchmark with Causal Mediation" | Two banned claims in one title: "Early Warning" (Phase 4 banned claim 15 — no validated threshold, calibration, deployment; F1 never beats persistence) and "Causal Mediation" (banned claim 12 — Link B is an n=25 null). "Data-Fusion" is unqualified: the fusion adds no forecast skill (§10). | "Multi-Horizon SPI-12 Forecasting for Morocco: A Data-Fusion Panel Benchmark with a Rainfall–Vegetation–Yield Association Analysis" |
| O-2 | Abstract | "The dataset's own gauge validation fails in the arid zone, so headline metrics are reported on the 61 gauge-validated non-arid provinces and the 14 arid provinces are reported separately as a secondary trend-only evaluation." | False as written (Phase 4 banned claim 7): the headlined numbers (0.8767 etc.) are all-75-province numbers; non-arid-only is 0.8819 / 0.5891 / 0.2979 / −0.6863. "Gauge-validated" is not a verified property (P2-3). "Trend-only evaluation" is undefined — the arid zone is scored with the same metrics. | "The publisher's gauge validation fails in the arid zone, so results are reported separately for the 61 non-arid and 14 arid provinces; the headlined numbers are all-75-province numbers (0.8767 at 1 month), with the non-arid-only values (0.8819) beside them." |
| O-3 | Abstract | "Six models are compared on strictly time-blocked splits (train 2001-2015, validation 2016-2020, test 2021-2026) with a province-grouped spatial holdout." | "Train 2001-2015" is false for both panels (Phase 4 banned claim 17; P2-1): full-feature train is 2000-05–2015, AR-Ridge train is 1992-12–2015. | "Six models are compared on strictly time-blocked splits (AR-Ridge train 1992-12–2015; full-feature train 2000-05–2015; validation 2016-2020; test 2021-2026) with a province-grouped spatial holdout." |
| O-4 | Abstract | "A cross-fitted DoubleML-style mediation confirms a strong province-level rainfall-to-NDVI link (n = 23,850), but the national rain-to-NDVI-to-wheat-yield chain is not significant (indirect effect 7.18, 95% bootstrap confidence interval -2.89 to 16.79, n = 25 years)." | "Confirms" does causal work the evidence cannot do (Phase 4 banned claim 12): Link A is a partial-linear association with no instrument and no confounder set beyond fixed effects. The second half is honest. | "A cross-fitted DoubleML-style partial-linear model finds a strong province-level rainfall-to-NDVI association (n = 23,850), but the national rain-to-NDVI-to-wheat-yield chain is not significant (indirect effect 7.18, 95% bootstrap confidence interval -2.89 to 16.79, n = 25 years)." |
| O-5 | Abstract | "No model reaches R-squared 0.90 at any horizon, so the 90% target is reported as not honestly reachable." | "Not honestly reachable" is unscoped (Phase 4 banned claim 16): it holds on this panel with these six models only — no deep model and no ARIMA/SVR/wavelet hybrid was tested. §6 scopes it correctly; the abstract does not. | "No model reaches R-squared 0.90 at any horizon, so the 90% target is reported as not honestly reachable on this panel with these six models." |
| O-6 | §1 Introduction | "An early-warning system that can forecast drought several months ahead would let water managers, farmers and policymakers act before the deficit becomes a crisis." | Operational framing (Phase 4 banned claim 15): no validated threshold, calibration, deployment or advisory analysis exists, and the event detector loses to persistence at every horizon. Phrased as a hypothetical, it still frames the paper as early-warning work. | "A benchmark that forecasts SPI-12 several months ahead is a step toward drought monitoring; whether it can support water-management decisions is untested here, and no operational use is claimed." |
| O-7 | §1 Introduction | "the contribution of this paper is a fully audited, leakage-free, multi-horizon forecasting benchmark on it, plus a causal mediation test of the rainfall-vegetation-yield chain." | "Causal mediation test" is banned wording (Phase 4 banned claim 12); "fully audited" is contradicted by the audit itself (staged CV mislabel C-01, train-period misstatement P2-1, non-recomputable gauge validation P2-3). The leakage-free half is true (Phase 3, C-11). | "the contribution of this paper is a leakage-free, multi-horizon forecasting benchmark on it, plus an association analysis of the rainfall-vegetation-yield chain." |
| O-8 | §3.1 Data audit | "The modelling panel is the province-month panel from 2000-02 to 2026-10 (24,075 rows before lags), because NDVI starts in February 2000." | False (Phase 4 banned claim 17; P2-1): the panel is 32,250 rows from 1991-01; 24,075 is the NDVI row count, and the full-feature panel starts 2000-05 after lags. | "The modelling panel is the province-month panel from 1991-01 to 2026-10 (32,250 rainfall rows); the full-feature panel starts in 2000-05 (12,940 train rows) because NDVI starts in February 2000 and lags are required." |
| O-9 | §3.2 Arid-zone decision | "Because the publisher's gauge validation fails in the arid zone (Section 5.2), headline metrics are reported on the 61 non-arid provinces, the gauge-validated zone." | False as written (Phase 4 banned claim 7): the headlined numbers are all-75-province numbers. "Gauge-validated zone" presents the publisher's non-recomputable validation as a verified property (P2-3). | "Because the publisher's gauge validation fails in the arid zone (Section 5.2), results are reported separately for the 61 non-arid and 14 arid provinces; the headlined numbers are all-75-province numbers." |
| O-10 | §3.4 Splits | "Splits are time-blocked: train 2001-2015, validation 2016-2020, test 2021-01 to 2026-09." | "Train 2001-2015" is false for both panels (Phase 4 banned claim 17; P2-1). | "Splits are time-blocked: AR-Ridge train 1992-12–2015, full-feature train 2000-05–2015, validation 2016-2020, test 2021-01 to 2026-09." |
| O-11 | §4.3 Forecasting results | "AR-Ridge is the best model by mean test R-squared (0.2927) and wins on R-squared at every horizon." | "Best model" is unqualified (M1/M5): selection was by mean test R² (Phase 5+6 check 1 FAIL), all six models use fixed untuned settings, and on drought-event F1 AR-Ridge loses to persistence at every horizon (M2). | "AR-Ridge has the highest mean test R-squared (0.2927) among the six fixed configurations, and the highest test R-squared at every horizon; on drought-event F1 it loses to persistence at every horizon, and selection was by test R-squared in this version." |
| O-12 | §4.4 Cross-validation | "AR-Ridge 5-fold TimeSeriesSplit cross-validation on train only gives mean 0.8757 plus or minus 0.0048 at horizon 1 (folds 0.8774, 0.8783, 0.8763, 0.8800, 0.8663), 0.6400 plus or minus 0.0085 at horizon 3 (folds 0.6426, 0.6460, 0.6450, 0.6432, 0.6232), 0.4652 plus or minus 0.0129 at horizon 6 (folds 0.4708, 0.4626, 0.4836, 0.4651, 0.4438) and 0.0072 plus or minus 0.0051 at horizon 12 (folds 0.0084, 0.0126, 0.0114, 0.0054, -0.0018)." | The staged province-blocked CV (Phase 3, C-01; Phase 4 banned claim 1) quoted as a time-series CV. The honest month-sorted CV is 0.8347 ± 0.0643 / 0.5644 ± 0.1185 / 0.3276 ± 0.1371 / −0.2081 ± 0.1914. | "AR-Ridge 5-fold month-sorted TimeSeriesSplit cross-validation on train only gives mean 0.8347 plus or minus 0.0643 at horizon 1 (folds 0.8844, 0.8633, 0.8493, 0.8683, 0.7081), 0.5644 plus or minus 0.1185 at horizon 3, 0.3276 plus or minus 0.1371 at horizon 6 and -0.2081 plus or minus 0.1914 at horizon 12; the previously quoted 0.8757 / 0.6400 / 0.4652 / 0.0072 was a province-blocked CV mislabelled as TimeSeriesSplit." |
| O-13 | §4.4 Cross-validation | "The folds are tight and stable, in contrast to LightGBM: 0.7655 plus or minus 0.0755 at horizon 1, 0.3342 plus or minus 0.1635 at horizon 3, -0.2558 plus or minus 0.4154 at horizon 6 and -1.7938 plus or minus 1.2916 at horizon 12, with one horizon-12 fold at -4.0949." | "Tight and stable" is false for the honest CV (Phase 4 banned claim 1): the honest h=1 folds span 0.7081–0.8844 and the last fold collapses at every horizon; the LightGBM contrast numbers are the honest ones, so the contrast itself is built on the wrong AR-Ridge values. | "The folds are unstable: the last fold collapses at every horizon (0.7081 at 1 month, 0.3584 at 3 months, 0.0900 at 6 months, -0.1406 at 12 months), in contrast to LightGBM: 0.7655 plus or minus 0.0755 at horizon 1, 0.3342 plus or minus 0.1635 at horizon 3, -0.2558 plus or minus 0.4154 at horizon 6 and -1.7938 plus or minus 1.2916 at horizon 12, with one horizon-12 fold at -4.0949." |
| O-14 | §4.3 Forecasting results | "The 90% target is therefore reported as not honestly reachable." | Unscoped (Phase 4 banned claim 16; same fault as O-5, different section). | "The 90% target is therefore reported as not honestly reachable on this panel with these six models." |
| O-15 | §4.6 Zone results | "The headline non-arid zone (61 provinces) scores 0.8819 (RMSE 0.3321, n = 4,197) at horizon 1, 0.5891 (0.6238, n = 4,075) at horizon 3, 0.2979 (0.8249, n = 3,894) at horizon 6 and -0.6863 (1.3132, n = 3,528) at horizon 12." | "The headline non-arid zone" contradicts the abstract, where the headlined numbers are the all-75 values (0.8767 etc.); the zone numbers themselves are correct (Phase 5+6 §6.5). The framing, not the numbers, is wrong (Phase 4 banned claim 7). | "The non-arid zone (61 provinces) scores 0.8819 (RMSE 0.3321, n = 4,197) at horizon 1, 0.5891 (0.6238, n = 4,075) at horizon 3, 0.2979 (0.8249, n = 3,894) at horizon 6 and -0.6863 (1.3132, n = 3,528) at horizon 12; the headlined all-75-province values are 0.8767 / 0.5942 / 0.3194 / -0.6195." |
| O-16 | §4.7 Spatial holdout | "It still wins at every horizon on R-squared: 0.8781 versus LightGBM 0.8238 at horizon 1, 0.5825 versus 0.5426 at horizon 3, 0.2722 versus 0.0680 at horizon 6 and -0.6815 versus -0.7858 at horizon 12, with drought F1 0.8507, 0.6258, 0.3619 and 0.0000 against LightGBM 0.8247, 0.6026, 0.2323 and 0.0057." | The AR-Ridge common-test-set numbers do not reproduce from the stored predictions (new in this phase, §3.4/D66-11): recomputed 0.8774 / 0.5864 / 0.3070 / −0.6622 (R²) and 0.8504 / 0.6150 / 0.4001 / 0.0000 (F1). The verdict direction (AR-Ridge wins) survives; the h=6 R² is off by 0.035. | "It still wins at every horizon on R-squared: 0.8774 versus LightGBM 0.8238 at horizon 1, 0.5864 versus 0.5426 at horizon 3, 0.3070 versus 0.0680 at horizon 6 and -0.6622 versus -0.7858 at horizon 12, with drought F1 0.8504, 0.6150, 0.4001 and 0.0000 against LightGBM 0.8247, 0.6026, 0.2323 and 0.0057." |
| O-17 | §5 Discussion | "The practical reading is that a 1 to 3-month SPI-12 early warning is feasible with a transparent linear model (test R-squared 0.8767 and 0.5942), a 6-month warning is weak (0.3194), and a 12-month warning is not feasible from this panel." | "Early warning is feasible" without the persistence caveat (Phase 4 banned claim 14): at h=1 AR-Ridge beats persistence by 0.0032 R² and loses on drought-event F1 at every horizon; "feasible" is an operational word for a benchmark with no validated threshold. | "The practical reading is that a 1 to 3-month SPI-12 forecast is the strongest this panel supports with a transparent linear model (test R-squared 0.8767 and 0.5942) — though it beats the persistence rule by only 0.0032 R-squared at 1 month and never beats it on drought-event F1 — a 6-month forecast is weak (0.3194), and a 12-month forecast is not feasible from this panel." |
| O-18 | §7 Conclusion | "On the Morocco Drought and Water Observatory panel, multi-horizon SPI-12 forecasting is feasible at 1 and 3 months with a transparent autoregressive ridge model (test R-squared 0.8767 and 0.5942, cross-validation 0.8757 plus or minus 0.0048 and 0.6400 plus or minus 0.0085), weak at 6 months (0.3194) and infeasible at 12 months (all models negative)." | Two faults: the staged CV values (Phase 4 banned claim 1; O-12) and "feasible" without the persistence caveat (banned claim 14). | "On the Morocco Drought and Water Observatory panel, multi-horizon SPI-12 forecasting scores best at 1 and 3 months with a transparent autoregressive ridge model (test R-squared 0.8767 and 0.5942, honest cross-validation 0.8347 plus or minus 0.0643 and 0.5644 plus or minus 0.1185), though it never beats the persistence rule on drought-event F1; it is weak at 6 months (0.3194) and infeasible at 12 months (all models negative)." |
| O-19 | §7 Conclusion | "The arid zone's gauge-validation failure does not reduce forecast skill, but headline reporting is kept on the gauge-validated non-arid provinces with the arid zone reported separately." | The first half is true (arid R² ≥ non-arid at h=3/6/12); the second half restates the false 61-province headline framing (Phase 4 banned claim 7; O-2/O-9/O-15). | "The arid zone's gauge-validation failure does not reduce forecast skill, and results are reported for all 75 provinces with the arid and non-arid zones shown separately." |

## 20. Issue list (Phases 9+10)

### Critical (0)

None. No reported headline number is wrong (the test R²/F1 values
reproduce exactly from the stored predictions); no result is fabricated;
the staged CV is already fixed by the Phase 3 corrected notebook.

### Major (9)

| # | Issue | Evidence | Required action (Phase 12 / final paper) |
|---|---|---|---|
| D66-1 | **Report headlines the staged CV + "tight and stable".** Abstract/§4.4/§7 quote 0.8757/0.6400/0.4652/0.0072 as a time-series CV. | §19 O-12/O-13/O-18; Phase 3 C-01; Phase 4 banned claim 1 | Replace with the honest month-sorted CV (0.8347/0.5644/0.3276/−0.2081) and state its instability. |
| D66-2 | **Operational early-warning framing while F1 never beats persistence.** Title, §1, §5, §7. | §19 O-1/O-6/O-17/O-18; §3.1; Phase 4 banned claims 14–15 | Delete "Early Warning" from the title; rewrite as a benchmark; add a not-a-decision-tool disclaimer. |
| D66-3 | **"61 gauge-validated non-arid provinces" headline framing is false.** Headlined numbers are all-75. | §19 O-2/O-9/O-15/O-19; Phase 4 banned claim 7; P2-3 | Resolve per Phase 4 §7.6 (headline non-arid numbers or state the all-75 basis everywhere). |
| D66-4 | **Causal mediation wording.** Title, §1, Abstract "confirms". | §11; §19 O-1/O-4/O-7; Phase 4 banned claims 12–13 | Association wording only; re-read Link A at full precision before citation. |
| D66-5 | **Test-based selection quantified.** Winner's curse 0.0000 on mean R², but P(other beats AR-Ridge on F1) = 1.0000 at every horizon. | §16; M1/M2 carried | Implement the §17 design; select on CV/selection-set on both R² and F1. |
| D66-6 | **2026 partial-year lift (new).** Pooled h=3 R² 0.5942 → 0.3900 excluding 2026; within-year h=6 R² 0.0466. | §3.3; §13 | Report per-year R² and within-year R² beside every pooled headline. |
| D66-7 | **h=12 must not be reported as a forecast (M4 sharpened).** Slope −0.85; predictions in [−0.30, +0.35], sd 0.080; F1 0.0000; within-year R² −1.99. | §3.2; §15; §3.1 | Report h=12 as a demonstrated failure (UNPREDICTABLE); recalibrate before quoting any h=12 output. |
| D66-8 | **Data-fusion story inverted (m7 elevated to Major).** The 22 non-SPI features hurt every model that uses them; the best model uses none. | §10; Phase 5+6 §5.6 | Qualify "Data-Fusion" to the panel assembly; run the one-group-at-a-time ablation (§17). |
| D66-9 | **No hyperparameter tuning for any model (M5 carried).** | Phase 5+6 §5.8 | Disclose as a limitation; "best" means best of the six fixed configurations only. |

### Minor (8)

| # | Issue | Evidence |
|---|---|---|
| D66-10 | Train periods misstated (Abstract, §3.1, §3.4: "train 2001-2015"; "panel from 2000-02, 24,075 rows"). | §19 O-3/O-8/O-10; P2-1; Phase 4 banned claim 17 |
| D66-11 | Report §4.7 common-test-set AR-Ridge R²/F1 do not reproduce (h=6 R² 0.2722 claimed vs 0.3070 recomputed; h=3 F1 0.6258 vs 0.6150; h=6 F1 0.3619 vs 0.4001). Verdict direction survives. | §19 O-16; §3.4 (this phase, new) |
| D66-12 | h=1 edge 0.0032 R² smaller than the XGBoost seed range (0.0089) (M3 carried, quantified). | §16.3 |
| D66-13 | "90% was not honestly reachable" unscoped in Abstract/§4.3 (scoped correctly only in §6). | §19 O-5/O-14; Phase 4 banned claim 16 |
| D66-14 | "AR-Ridge is the best model" unqualified in §4.3. | §19 O-11; M1/M5 |
| D66-15 | Demo 8/12 presented without an "illustrative only" label (§4.10; m5). | §5 |
| D66-16 | CV "±" is the population std (NumPy ddof=0), convention unstated (m4). | Phase 5+6 §6.2 check 4 |
| D66-17 | Within-month straddle in the month-sorted CV, bounded at ≤ 0.009 for AR-Ridge (m1). | Phase 5+6 §6.2 check 4 |

### Info (4)

| # | Issue | Evidence |
|---|---|---|
| D66-18 | Positive: report.md discloses persistence-best-F1 honestly in §4.3/§5 and never claims deep models were tested or gives water-management advice. Add the not-a-decision-tool disclaimer anyway. | §2.2 |
| D66-19 | Positive: mediation Link A/Link B numbers and the null are stated honestly in §4.9/§6; the overreach is confined to title/abstract/§1 wording. | §11 |
| D66-20 | Per-province ranking is stable across horizons; weakest provinces are the arid southern ones where drought is most common. Carry the per-province table into the final paper. | §3.3 |
| D66-21 | LightGBM is exactly seed-invariant (sd 0.0000 at all 5 seeds, m3); any seed-stability claim for it is vacuous. | Phase 5+6 §5.7 |

**Issue count (Phases 9+10 only): 0 critical, 9 major, 8 minor, 4 info — 21 total.**

---

# Evidence index

All files under `~/workspace/master-research-audit/working/66/` (originals untouched; no notebook re-executed; no model refit):

| File | Contents |
|---|---|
| `phase9_10_domain_robustness.md` (this file) | Phases 9 + 10 report |
| `phase9_10_analysis.py` + `phase9_10_analysis.log` | Error analysis from the stored Phase 5+6 predictions; per-year/per-zone/per-province breakdowns; 2026-lift and within-year R²; common-test-set check; paired-bootstrap test-selection quantification (5,000 resamples, seed 42); h=1 edge vs seed noise; calibration recomputation |
| `phase9_10_results.json` | All computed numbers (headline verification, error-by-band, miss composition, h=12 ranges, per-zone/per-year/per-province tables, pooled-excl-2026, within-year R², common-test-set check, test-selection bootstrap, h=1 edge, calibration deciles) |

**Blockers:** none. **Open items carried forward:** the §17 validation design (validation-based selection on R² + F1, month-blocked CV, repeated seeds, per-year + within-year reporting, held-out-province arm, Diebold–Mariano tests, SPEI arm, recalibration); the 61-vs-75 headline framing (D66-3); the one-group-at-a-time feature ablation (D66-8); the Kaggle Code-tab live check (Phase 4 open item 1); the 19 overreaching sentences (§19) for the Phase 12 rewrite.
