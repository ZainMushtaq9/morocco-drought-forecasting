# Phase 2 — Dataset Authenticity & Quality Audit — Project 66: Morocco Drought and Water Observatory Panel

- **Date:** 8 Dec 2026 (audit run 8 Dec 2026, ~08:30–09:00 PKT)
- **Auditor:** Phase 2+3 worker (parent coordinator 0eb536b7)
- **Project folder:** `~/workspace/kaggle-original/66-morocco-drought/`
- **Dataset:** Kaggle `abdelkrimelayachi/morocco-drought-and-water-observatory-1991-2026` ("Morocco Drought & Water Observatory 1991-2026")
- **Method:** independent recomputation from disk with `working/66/phase2_audit.py`
  (stdlib + pandas + NumPy, ~10 s; no download — the 78 MB dataset was already on
  disk). Full numeric output: `working/66/phase2_audit_results.json`. The Kaggle
  dataset page was fetched live 8 Dec 2026 (08:29 UTC) and its text matches the
  on-disk `dataset-metadata.json` description verbatim. Licence terms checked
  against the Open Data Commons summaries (ODbL 1.0 / DbCL 1.0).
- **Verdict: PASS with Major findings — the dataset is authentic and its headline
  counts reproduce exactly, but two structural facts change how the results must
  be read.** (1) The modelled period is **not** 1991–2026: the full-feature panel
  trains on 2000-05–2015 and the AR-Ridge panel on 1992-12–2015, and the test set
  is a severe-drought regime (45.6–52.1% drought months vs 8.9–13.6% in train)
  (P2-1, P2-2). (2) The publisher's gauge validation — the reason the report
  restricts headline metrics to 61 non-arid provinces — **cannot be recomputed**:
  no gauge data are in the download, and the validation fails its own "every
  station" rule in the arid zone (P2-3). No fabrication was found in any dataset
  count: every file shape, every coverage claim and every recomputable validation
  number in the publisher's description reproduces exactly or within rounding
  (§1, §8).

## 1. Reproduction summary — every published count verified exactly

| Claim (dataset page / `dataset-metadata.json` / report) | Independent recomputation | Match |
|---|---|---|
| 9 files: provinces 75; rainfall 32,250; SPI 127,578; NDVI 24,075; weather 982,425; dam 8,398; reservoirs 26; crops 2,546; national 36 | Same shapes and column lists from disk (§2) | ✅ exact |
| Coverage: rainfall 1991-01→2026-10; SPI 1991-01→2026-10; NDVI 2000-02→2026-10; weather 1991-01-01→2026-11-11; dam 2000-01→2026-11; crops 2000→2024; national 1991→2026 | Same min/max per file (§2) | ✅ exact |
| 75 provinces, 12 regions; 2024 population 36,828,330; urban + rural = total in all 75 rows | Same; 0 failing rows | ✅ exact |
| SPI scales 1/3/6/12: 32,178 / 32,100 / 31,875 / 31,425 rows | Same counts (but see P2-7: scale 1 is 72 rows short of a full grid) | ✅ exact |
| SPI range −4.753 to 4.753, mean −0.0586, std 0.9988; 6 rows at −4.753, 1 at 4.753 | Same | ✅ exact |
| SPI-12: 419 months/province (1991-12→2026-10); drought (SPI<−1) 6,761/31,425 = 21.51%; extreme 726 = 2.31% | Same | ✅ exact |
| SPI-12 1991–2020 mean 0.000, std 1.001 (publisher) | Mean −0.000010, std 1.000035 (see §8: std differs by 0.001) | ⚠️ 0.001 off |
| Rainfall: 0 missing, 0 exact duplicates; rain 0–713.7 mm, mean 33.94; 2,107 zero rows (6.53%); pct_of_normal max 2,300% | Same | ✅ exact |
| pct_of_normal recomputes: 0 mismatches > 0.5 pp, max abs diff 0.05 pp | Same | ✅ exact |
| >500% rows: 334, of which 229 Jun–Aug, 274 normal < 10 mm, 60 normal ≥ 10 mm; largest normal 80.89 mm (Sidi Slimane, Jan 1996, 412.18 mm, 509.6%) | Same (see P2-8: the full notebook's print of this is false) | ✅ exact |
| WMO category labels: 46/127,578 mismatches, all at exact boundaries (−1.0, −1.5, −2.0) | Same (28 Near normal / 11 Severe / 7 Moderate) | ✅ exact |
| NDVI cropland missing 1,926 (8.0%) in exactly 6 provinces (Aousserd, Assa-Zag, Boujdour, Es-Semara, Tan-Tan, Tarfaya); all-land complete; no NDVI outside [−1, 1] | Same | ✅ exact |
| Weather: 0 missing, 0 duplicates; tmax < tmin 0 rows; precip < 0 0; et0 < 0 0; tmax −6.7–52.3 °C; tmin −18.3–35.8 °C; 7 rows tmin < −15 °C (Azilal, Ifrane) | Same | ✅ exact |
| Dam: 0 missing, 0 duplicates; reliable = 0 in 2,246 rows (26.7%); water never negative; pct_of_max ≤ 100 | Same | ✅ exact |
| Crops yield missing 8 rows, all Canary seed (2000–2007) | Same | ✅ exact |
| National: wheat missing 1991–1999 + 2025–2026 (11 yrs); ndvi_march missing 9 yrs; tmax/hot-days missing 2026 (1 each) | Same (report says "1991–1999 (11 years)" — see P2-9) | ✅ exact |
| Wheat 2024: 2,441,670 t (national) vs 2,441,670.47 t (crops) — publisher "identical to FAOSTAT" | Same | ✅ exact |
| National mean SPI-12 min −1.72 (Feb 2024), max 1.87 (Nov 2010); worst Decembers 2023 −1.49, 1992 −1.38, 2019 −1.35, 2020 −1.24, 2017 −1.15 | Same | ✅ exact |
| Correlations: rain-anom vs NDVI-anom r 0.4327 (n=24,075); SPI-12 vs NDVI r 0.1466; national SPI-12 vs dam surface r 0.0784 (n=322) | Same | ✅ exact |
| CHIRPS vs ERA5 national monthly correlation 0.92 (publisher) | **0.9169** recomputed independently from weather_daily precip vs rainfall_monthly (n=430 months) | ✅ exact (rounds to 0.92) |
| Arid provinces (<250 mm/yr): 14; annual normal min 44.4, median 396.0, max 1,000.5 mm/yr | Same list and values | ✅ exact |
| Panel/split replay: full-feature usable 21,819/21,681/21,476/21,062 (h=1/3/6/12); train 12,940, val 4,130, test 4,749/4,611/4,406/3,992; AR usable 30,382/30,232/30,009/29,559; train 20,729, val 4,490, test 5,163/5,013/4,790/4,340 | Same, every horizon, both feature sets (§5) | ✅ exact |

## 2. Source, organisation, and provenance

- **Source:** Kaggle dataset `abdelkrimelayachi/morocco-drought-and-water-observatory-1991-2026`,
  datasetId 13559445, updated 2026-11-21T22:50:16Z (per live page fetch 8 Dec 2026),
  title "Morocco Drought & Water Observatory 1991-2026", 13 views / 1,845 downloads
  at the time `dataset-metadata.json` was written. The live page text matches the
  on-disk description verbatim (files table, key columns, validation, sources).
- **Files on disk (10 files, 78 MB):** 9 CSVs + `dataset-metadata.json`. No licence
  file, no README, no gauge data, no per-pixel satellite data, no official
  dam fill-rate series. md5s recorded in `working/66/pre_run_md5.txt`.
- **Fused sources as stated:** CHIRPS v3 (rainfall/SPI), MODIS MOD13Q1 NDVI +
  ESA WorldCover (vegetation), Open-Meteo/ERA5 (daily weather), JRC Global Surface
  Water (Landsat 2000–2016) + Sentinel-2 NDWI (2017–) (dam surface), FAOSTAT
  (crops), HCP 2024 census (provinces/population), Morocco Ministry of Equipment
  and Water (reservoir fill-rate validation), NOAA GHCN-Daily (gauge validation),
  geoBoundaries (province outlines), OpenStreetMap (reservoir outlines).
  What can be checked from the files: the CHIRPS↔ERA5 correlation (0.9169 vs
  claimed 0.92, §1), the HCP population sum (exact), the FAOSTAT wheat figure
  (exact), the SPI-12 reference-period standardisation (§8). What **cannot** be
  checked from the files: the gauge validation (no gauge data), the Landsat vs
  Sentinel-2 lake correlation 0.997 (no per-satellite series — `dam_water_monthly`
  carries a single fused `water_km2` series), the reservoir-trend vs official
  fill-rate ordering (no official series), the SPI gamma fit on 1991–2020 (no
  fitted parameters or accumulated-rainfall columns are shipped — only the
  resulting SPI values), and the NDVI ≥50%-cropland pixel rule (no pixel data).
  The fused-source story is therefore **partly verifiable and internally
  consistent, but its three external validation legs rest on the publisher's
  word** (P2-3, P2-4).
- **No sampling:** the notebook uses the full download; no rows are sampled or
  held back. The only exclusions are structural (NDVI start, cropland missing,
  lag/target edges — §5).

## 3. Licence and permitted use — DbCL-1.0 (contents) + ODbL 1.0 (database)

- **On disk:** `dataset-metadata.json` `licenses` field = `[{"name": "DbCL-1.0"}]`.
  The description text in the same file (and on the live Kaggle page) says:
  "This derived database is released under the **Open Database License (ODbL 1.0)**."
  These are **complementary, not contradictory**: under the Open Data Commons
  scheme the ODbL governs the database as a whole and the DbCL governs its
  contents; DbCL §2.2 in turn requires compliance with the ODbL. The report
  cites only "DbCL-1.0" — the ODbL half should be cited alongside it (P2-10).
- **What it permits (ODbL 1.0 / DbCL 1.0 summaries, Open Data Commons):** share,
  create produced works from, and adapt the database, including commercial use;
  DbCL additionally permits sublicensing the contents. **Conditions:**
  attribution on any public use (in the manner specified, keeping notices
  intact); share-alike — any adapted database publicly used must be offered
  under the ODbL; keep-open — no DRM-only redistribution. Research use of the
  local copy, and publication of results/figures derived from it, is permitted
  with attribution; redistributing an adapted version of the data would trigger
  share-alike. The underlying sources carry their own terms (ERA5 via Open-Meteo
  CC BY 4.0; reservoir outlines © OpenStreetMap contributors, ODbL; CHIRPS,
  MODIS, JRC, Sentinel-2, FAOSTAT, HCP as credited in the description) and the
  publisher asks that the original providers be credited.
- **No licence conflict with this audit:** no data are redistributed; the audit
  works on the local copy only.

## 4. Target definition (SPI) and panel structure

- **Target:** SPI-12 (Standardised Precipitation Index, 12-month accumulation)
  at month *t+h*, *h* ∈ {1, 3, 6, 12}, per province. Drought event = target < −1
  (extreme ≤ −2). SPI is the publisher's precomputed column (`spi` at
  `spi_scale_months` = 12), stated to be a gamma fit on CHIRPS rainfall over
  1991–2020 by the WMO method. The fit itself cannot be recomputed from the
  files (no parameters shipped), but its fingerprint checks out: SPI-12 over
  1991–2020 has mean −0.000010 and std 1.000035 (n = 26,175), i.e. standardised
  as claimed (§8). SPI-1 over the same window is **not** standardised
  (mean 0.0376, std 0.9603) — a consequence of the missing July rows (P2-7);
  SPI-1 is a feature, not the target, so this does not touch the headline.
- **Features (30, notebook cell 24):** current SPI at 1/3/6/12 months, SPI-12
  lags 1/3/6/12, rainfall % of normal + lags, 3- and 12-month rolling rainfall
  % (ending at *t*), NDVI all-land + cropland anomaly + lags, temperature /
  precipitation / ET0 sums + lags, national dam surface %, calendar month
  (sin/cos), annual normal rainfall, arid indicator. The AR-Ridge model uses
  only 8 SPI features (cell 25). All features are values at time *t* or
  earlier; every target is strictly in the future (leakage audit is Phase 3).
- **Structural property to keep in mind (not a defect):** SPI-12 at *t* and
  SPI-12 at *t+h* share 12−*h* months of rainfall by construction — the
  target partly overlaps the feature window for *h* < 12. This is inherent to
  SPI-12 forecasting and is exactly what the persistence baseline measures
  (persistence test R² 0.8735 at *h*=1). Phase 6 should state it explicitly.
- **Panel construction (notebook cell 23, replayed exactly in §5):** rainfall
  (32,250 province-months, 1991-01→2026-10) left-joined to pivoted SPI, NDVI,
  monthly-aggregated daily weather and national dam aggregates; lags by
  `groupby("province").shift(lag)`; rolling means ending at *t*; targets by
  `shift(-h)`. Panel = 32,250 rows × 76 columns. Key integrity: all 31,425
  SPI-12 keys and all 24,075 NDVI keys lie inside the rainfall keys (verified).

## 5. Split construction — time-based, replays exactly, but the two models train on different periods

- **Split rule (cell 24):** train = month < 2016-01-01; validation = 2016-01–2020-12;
  test = month ≥ 2021-01-01. Time-blocked, no year straddles the split, no
  random split, no province leakage across the time boundary (provinces appear
  in all three blocks, which is correct for a temporal forecast).
- **Replay (independent implementation, §1):** every usable/train/val/test count
  reproduces exactly for all 4 horizons × both feature sets.

| Panel | h | Usable | Train | Val | Test | Train months | Test months | Train prov | Test prov |
|---|---|---|---|---|---|---|---|---|---|
| Full 30 features | 1 | 21,819 | 12,940 | 4,130 | 4,749 | 2000-05–2015-12 | 2021-01–2026-09 | 69 | 69 |
| Full 30 features | 3 | 21,681 | 12,940 | 4,130 | 4,611 | 2000-05–2015-12 | 2021-01–2026-07 | 69 | 69 |
| Full 30 features | 6 | 21,476 | 12,940 | 4,130 | 4,406 | 2000-05–2015-12 | 2021-01–2026-04 | 69 | 69 |
| Full 30 features | 12 | 21,062 | 12,940 | 4,130 | 3,992 | 2000-05–2015-12 | 2021-01–2025-10 | 69 | 69 |
| AR 8 features | 1 | 30,382 | 20,729 | 4,490 | 5,163 | **1992-12–2015-12** | 2021-01–2026-09 | 75 | 75 |
| AR 8 features | 3 | 30,232 | 20,729 | 4,490 | 5,013 | **1992-12–2015-12** | 2021-01–2026-07 | 75 | 75 |
| AR 8 features | 6 | 30,009 | 20,729 | 4,490 | 4,790 | **1992-12–2015-12** | 2021-01–2026-04 | 75 | 75 |
| AR 8 features | 12 | 29,559 | 20,729 | 4,490 | 4,340 | **1992-12–2015-12** | 2021-01–2025-10 | 75 | 75 |

- **P2-1 (Major): the report's "train 2001–2015" is wrong for both panels.**
  The full-feature train starts **2000-05** (NDVI starts 2000-02; the 12-month
  rolling mean and lag-12 push the first usable month to May 2000) and the
  AR-Ridge train starts **1992-12** (SPI-12 available from 1991-12, lag-12).
  AR-Ridge therefore trains on **23 years** (1992–2015, 20,729 rows) while the
  full-feature models train on **15.7 years** (2000–2015, 12,940 rows) — 60%
  more training rows, including the 1990s droughts. The best-model comparison
  is partly a different-training-data comparison, not only a different-feature
  comparison. The original notebook's common-test-set check (cell 27) controls
  for the different *test* sets but not for the different *train* periods.
  Phase 5/6 should run AR-Ridge trained on the same 2000–2015 window as a
  sensitivity check. The report §3.3 statement "The modelling panel is the
  province-month panel from 2000-02 to 2026-10 (24,075 rows before lags)" is
  also wrong: the built panel has 32,250 rows from 1991-01 (24,075 is the NDVI
  row count, not the panel size).
- **P2-2 (Major): the test set is a different drought regime from train.**
  Drought share (target < −1) in the full-feature panel: train 8.9–9.9%,
  test **45.6% (h=1) rising to 52.1% (h=12)**; AR panel: train 13.5%,
  test 45.6–51.1%. The 2021–2026 test period contains the driest years on
  record (national mean SPI-12 −1.72 in Feb 2024). Test scores therefore
  measure skill in an extreme-drought regime, not average skill, and the
  drought-event F1s are computed on a drought-heavy test set (a 45% base rate
  flatters F1 relative to a 9% base rate). The report discloses the regime
  shift (§6 limitations); the drought-share numbers above should be stated
  wherever test F1 is quoted.
- **Provinces dropped from the full-feature panel:** exactly the 6 zero-cropland
  Saharan provinces (Aousserd, Assa-Zag, Boujdour, Es-Semara, Tan-Tan, Tarfaya)
  — because `ndvi_cropland_anomaly` is structurally missing for them and the
  panel uses `dropna` on all 30 features. 69 provinces remain. The AR panel
  keeps all 75. This is disclosed and handled by the common-set check.
- **Test end months shrink with horizon** (h=1 → 2026-09, h=3 → 2026-07,
  h=6 → 2026-04, h=12 → 2025-10) because targets beyond 2026-10 do not exist.
  Correct behaviour, not data loss.

## 6. Missing values, duplicates, corruption, outliers

| File | Missing | Exact duplicates | Key duplicates | Physical impossibilities |
|---|---|---|---|---|
| provinces.csv | 0 | 0 | 0 | lat 22.07–35.76, lon −14.45–−2.04 (Morocco incl. Sahara ✓); 2 rows rural_2024 = 0 (fully urban provinces — plausible, not an error) |
| rainfall_monthly.csv | 0 | 0 | 0 (province, month) | rain < 0: 0; grid complete 75 × 430 |
| drought_spi_monthly.csv | 0 (values present) | 0 | 0 | SPI bounded ±4.753 (gamma-fit clipping at ~±4.75; only 7 rows at the bound) |
| vegetation_ndvi_monthly.csv | 3,852 (cropland 1,926 + anomaly 1,926) | 0 | 0 | NDVI outside [−1, 1]: 0 |
| weather_daily.csv | 0 | 0 | 0 (province, date) | tmax < tmin: 0; precip < 0: 0; et0 < 0: 0; grid complete 75 × 13,099 days |
| dam_water_monthly.csv | 0 | 0 | 0 | water < 0: 0; pct > 100: 0; grid complete 26 × 323 months |
| reservoirs.csv | 0 | 0 | 0 | — |
| crops_yearly.csv | 8 (yield only) | 0 | 0 | — |
| national_yearly.csv | 32 cells (wheat 11, ndvi_march 9, tmax/hot-days 1 each — see §1) | 0 | 0 | — |

- **No corrupt rows, no exact duplicates, no dropped outliers anywhere** — the
  report's "zero corrupt, duplicate or outlier rows dropped" reproduces.
- **Outliers kept and disclosed (verified):** 713.7 mm month (Ouezzane, Dec 1996,
  wettest year on record, national rain 167.4% in 1996); 334 rows with
  pct_of_normal > 500% (see §1 breakdown); 7 rows tmin < −15 °C (Azilal, Ifrane).
  All are real extremes or tiny-normal arithmetic, not errors.
- **Missingness that matters:** (a) NDVI cropland structural missing — 6 provinces
  × 321 months, handled by dropping those provinces from the full-feature panel
  (§5); (b) national wheat/NDVI gaps — only used by the small-n mediation
  (Link B, n = 25 years), not by the forecast models; (c) SPI-1 July gaps (P2-7).

## 7. Class distribution and imbalance (drought-event framing)

| Set (h=1, full panel) | Rows | Drought (target < −1) | Share |
|---|---|---|---|
| Train (2000-05–2015) | 12,940 | 1,152 | 8.9% |
| Validation (2016–2020) | 4,130 | 1,351 | 32.7% |
| Test (2021–2026) | 4,749 | 2,167 | 45.6% |
| All SPI-12 months (1991–2026) | 31,425 | 6,761 | 21.5% |
| Extreme drought (≤ −2) | 31,425 | 726 | 2.3% |

- The event rate is regime-dependent (P2-2), not a fixed class imbalance: 21.5%
  overall, 8.9% in train, 45.6% in test. A drought-event F1 must always be
  quoted with its split's base rate.
- Zone split (SPI-12): non-arid drought share 22.0% (extreme 2.1%), arid 19.4%
  (extreme 3.2%); SPI-12 std 1.0291 non-arid vs 1.0153 arid — statistically
  near-identical, supporting the report's "well-behaved in arid provinces" line
  for the *values*, even though the gauge *validation* fails there (P2-3).

## 8. Publisher validation claims — what reproduces and what cannot be checked

| Publisher claim | Recomputed | Status |
|---|---|---|
| Province list + population 36,828,330 (HCP 2024) | Exact | ✅ |
| Wheat 2024 = 2,441,670 t (FAOSTAT) | Exact (2,441,670 vs 2,441,670.47) | ✅ |
| CHIRPS vs ERA5 national monthly correlation 0.92 | 0.9169 (n=430) | ✅ |
| SPI-12 1991–2020 mean 0.000, std 1.001 | Mean −0.000010, **std 1.000035** | ⚠️ std off by 0.001 (rounding or a slightly different window/method; immaterial but the "1.001" should not be quoted to 3 dp) |
| Lake surfaces Landsat vs Sentinel-2, corr 0.997, totals within 1.3% | No per-satellite series on disk | ❌ not checkable |
| Reservoir trend vs official fill rates, same order Feb 2024 < Jan 2026 < May 2026 | No official series on disk | ❌ not checkable |
| Completeness: "75 provinces every month and every day, no negative rain, no duplicates" | True except SPI-1 (P2-7) | ⚠️ see P2-7 |
| Gauge validation (NOAA GHCN-Daily, 11 stations, 1,932 station-months) | No gauge data on disk | ❌ not checkable (P2-3) |

- **P2-3 (Major): the gauge validation cannot be recomputed, and it fails its own
  "every station" rule.** The publisher's table shows the semi-arid/humid zone
  passing SPI-12 (median 0.905, lowest 0.73 Oujda, agreement 84%) but the arid
  zone failing (median 0.75, lowest 0.45 Midelt); monthly rain and hydrological
  years also fail the "every station" rule even in the semi-arid/humid zone
  (lowest 0.57 Oujda monthly; 0.51 Oujda years). The report's decision to report
  headline metrics on the 61 non-arid provinces rests entirely on this
  non-recomputable validation. Two further cautions: (a) the four named
  weak-gauge stations sit in *non-arid* provinces by the 250 mm/yr rule
  (Essaouira 319.5, Marrakech 267.9, Midelt 331.9, Ouarzazate 386.1 mm/yr) —
  station point climate ≠ province area average, so the zone split does not
  isolate the weak stations; (b) only ~40% of station-months are complete
  enough to compare (publisher's own note), so the validation itself is
  thin. The arid/non-arid headline split must be presented as a
  publisher-validation-based judgement, not as a verified property of the data.
- **P2-4 (Minor): two of the four external validation legs are not checkable.**
  The Landsat/Sentinel-2 lake comparison and the official fill-rate ordering
  have no counterpart series in the download. They are plausible (the fused dam
  series is complete and well-formed) but unverified; the report already flags
  the gauge leg and should flag these two the same way.

## 9. Findings register (Phase 2)

| # | Severity | Finding | Evidence |
|---|---|---|---|
| P2-1 | **Major** | Train periods differ by model and are misstated: full-feature train 2000-05–2015, AR-Ridge train 1992-12–2015 (23 yrs, 60% more rows). Report "train 2001–2015" is wrong for both; report §3.3 "panel 2000-02, 24,075 rows" is wrong (panel is 32,250 rows from 1991-01). | §5 |
| P2-2 | **Major** | Test set is a severe-drought regime: drought share 45.6–52.1% in test vs 8.9–13.6% in train. Test R²/F1 measure extreme-regime skill, not average skill; F1 base rates must be quoted. | §5, §7 |
| P2-3 | **Major** | Gauge validation (the basis for the 61-province headline restriction) cannot be recomputed — no gauge data on disk — and fails its own "every station" rule in the arid zone (and for monthly rain/years in the semi-arid zone). The 4 weak stations sit in non-arid provinces. | §8 |
| P2-4 | **Minor** | Landsat vs Sentinel-2 lake correlation (0.997) and official fill-rate ordering are not checkable — no per-satellite or official series on disk. | §2, §8 |
| P2-5 | **Minor** | SPI gamma fit (1991–2020) cannot be recomputed — no fitted parameters or accumulated-rainfall columns shipped; only the resulting SPI values. Fingerprint (mean ≈ 0, std ≈ 1) checks out. | §4, §8 |
| P2-6 | **Minor** | NDVI ≥50%-cropland pixel rule and anomaly baseline (2000–2026 monthly means) cannot be checked — no pixel data on disk. | §2 |
| P2-7 | **Minor** | SPI-1 is 72 rows short of a full grid: every July, 1991–2026, for Casablanca and Inezgane-Aït Melloul (presumably zero-rain Julys where the gamma fit is undefined — "left empty where the method is not valid"). The notebook prints the scale counts but never flags the shortfall, and the publisher's "75 provinces every month" completeness claim is not literally true for SPI-1. The 72 gaps also drop those province-months from the full-feature panel via `dropna`. | §1 |
| P2-8 | **Minor** | Full notebook cell 21 prints a false summary of the >500% rows ("all are dry-summer months with monthly normal below 0.1 mm") — only 29/334 have normal < 0.1 mm and only 229/334 are Jun–Aug; 60 have normal ≥ 10 mm. The original notebook's cell 21 computes the correct breakdown. Fixed in the corrected notebook (Phase 3, C-02). | §1 |
| P2-9 | **Minor** | Report §4.1: "National yearly wheat is missing 1991-1999 (11 years)" — 1991–1999 is 9 years; the 11 missing years are 1991–1999 plus 2025–2026. Wording fix for Phase 12/22. | §1 |
| P2-10 | **Minor** | Licence citation is incomplete: report cites DbCL-1.0 only; the database itself is released under ODbL 1.0 (description text + live page). Cite both; attribution to the original providers is required. | §3 |
| P2-11 | **Info** | All headline dataset counts reproduce exactly (shapes, coverage, population, wheat, correlations, EDA numbers, split counts). No fabrication or arithmetic error in the dataset counts. | §1 |
| P2-12 | **Info** | SPI-12 reference-period std is 1.000, not the publisher's 1.001 (Δ 0.001). Immaterial; do not quote to 3 dp. | §8 |
| P2-13 | **Info** | SPI-12 at *t* and at *t+h* share 12−*h* rainfall months by construction — the persistence baseline is the honest measure of this overlap, not a leakage artefact. State it in Phase 6. | §4 |
| P2-14 | **Info** | Data run past the "up to 2026-10" label: weather_daily to 2026-11-11, dam_water to 2026-11, national 2026 row is a partial year (end 2026-10, rain 133.0%). The modelled test set ends 2026-09 (h=1) because targets stop at 2026-10. | §1, §5 |
| P2-15 | **Info** | 2 provinces have rural_2024 = 0 (fully urban). Plausible; not an error. | §6 |

## 10. Open items for later phases

1. Phase 5/6: run AR-Ridge trained on the same 2000–2015 window as the full-feature
   models (P2-1) — how much of its lead is the longer training period?
2. Phase 6: state the test/train drought-share gap (P2-2) with every test F1; add
   per-year test breakdowns (the 2021–2026 regime is not homogeneous).
3. Phase 8/12/22: correct report §3.3/§3.4 train periods (2000-05 / 1992-12),
   the panel size (32,250 rows), the wheat-missing-years wording (P2-9), the
   licence citation (P2-10), and present the arid/non-arid headline split as a
   publisher-validation judgement (P2-3); flag the two non-checkable validation
   legs (P2-4) the way the gauge leg is flagged.
4. Phase 4: the gauge-validation failure is a property of the *dataset*, not of
   this paper — but any novelty claim resting on "gauge-validated provinces"
   inherits the non-recomputability (P2-3).
5. Phase 12/22: do not quote SPI-12 reference std as 1.001 (P2-12); note the
   SPI-1 July gaps (P2-7) in the data description.

---
*Phase 2 complete. All numbers above are recomputed from disk in this audit
(`phase2_audit.py`, `phase2_audit_results.json`); stored CSVs and the publisher's
page were used only as comparison targets, never as the source of a claimed number.
The Kaggle page was fetched live 8 Dec 2026 and matches the on-disk metadata.*
