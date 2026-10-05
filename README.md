# 🌬️🌧️🔥 Land Surface Model Variables Analysis — India (FLDAS)

> **Status: v2 (audited 2026-09-25).** This step was recalculated from raw data; details and reproduction checks are in [`AUDIT_2026-09-25.md`](AUDIT_2026-09-25.md) and `audit_2026-09-25/`.
> Features are 2001–2020 climatological levels plus Seasonal Kendall τ (BH-FDR, Sen slope); land-cover fractions come from the 2001 map; grid spacing is 1/120° (≈0.93 km).


**Notebook:** [`Land Surface Model Variables Analysis.ipynb`](Land%20Surface%20Model%20Variables%20Analysis.ipynb)

## Step 4: Climatic Variables + Land Cover — Biswas et al.-Aligned Feature Set — India (2000–2022)

> **Renumbered 2026-08-17**: this was "Step 6" before — moved to Step 4 since it's
> an independent preprocessing step that always ran before assembly/training,
> regardless of its old number (the previous numbering was a historical artifact
> of when this notebook was added to the project, not a reflection of execution
> order). No content or code changed, only the label.

**Extends:** FLDAS_NOAH01_C_GL_M.001 (Noah Land Surface Model, MERRA-2 + CHIRPS
forced), monthly, 0.1°, plus the ESA CCI/C3S LCCS land-cover archive.
**Data:** `FLDAS_NOAH01_C_GL_M.A<YYYYMM>.001.nc`, one file per month
**Study period:** 1 Nov 2000 – 15 Dec 2022 (266 months, complete series) —
matches Step 1 (fire), Step 2 (NDVI), Step 3 (LST) and Step 6 (integration,
renumbered 2026-08-19 from Step 5 to make room for Step 5 Terrain & Accessibility Analysis)
exactly, so every variable here is directly joinable on `(year, month)`
against those other steps' outputs.

### Why this step, and how

These five climatic variables — air temperature, specific humidity, precipitation,
near-surface wind speed, and net longwave radiation — aren't an arbitrary FLDAS
subset: they're standard fuel-dryness/fire-weather proxies in the wildfire literature
(e.g. the Canadian Fire Weather Index's temperature/humidity/wind/precipitation inputs,
Van Wagner 1987; the U.S. National Fire Danger Rating System's similar predictor set),
and they're exactly Biswas et al.'s own Table 3 climatic-group predictors, so using
them keeps this project's feature set directly comparable to the reference study rather
than substituting a different climatic proxy set. Soil moisture (a Biswas et al.
biophysical-group predictor) is a direct fuel-moisture measurement rather than a proxy
for one, so it's carried alongside the five for the same reason. Land cover is bundled
into this same notebook — rather than its own step — because it comes from the same
underlying NASA/ESA raster-processing toolchain (crop-to-India, reproject-to-NDVI-grid)
already built here, and because both this step's climatic layers and land cover need to
land on the shared NDVI grid before Step 6 can join anything; splitting land cover into
a ninth step would duplicate that reprojection machinery for no methodological benefit.
FDR correction matters here because per-pixel trend significance is tested
independently at ~29,000 pixels per variable — at an uncorrected p<0.05 threshold,
roughly 1,450 of those tests are expected to appear "significant" by chance alone even
if no real trend exists anywhere, which is exactly what happened to air temperature (636
raw-significant pixels collapsing to 0 after correction); Benjamini-Hochberg FDR
(Wilks 2006) is the standard climate-science fix for this multiple-testing problem, and
applying it here keeps trend claims honest at the same rigor as Steps 2 (NDVI) and 3
(LST). The output — `FLDAS_monthly_statistics_NDVI_aligned.csv` keyed on `(year, month)`
plus the per-variable level/trend/significance GeoTIFFs and the 22-band land-cover
fraction stack, all pre-reprojected onto the NDVI grid — is what lets Step 6 merge this
step's contribution straight into the integrated pixel table with a plain
`merge(..., on=['year','month'])` and a handful of `rasterio` reads, no reprojection
logic of its own.

### Biswas et al. variable coverage

> **Corrected 2026-08-18**: this table previously claimed Biswas et al. use an
> "11-variable" set with burned area as the sole gap. That was wrong on two counts,
> verified by direct extraction from the user's own copy of the paper: (1) their
> actual MaxEnt model (Table 3) uses **15 predictor variables**, not 11; (2) fire
> points, land cover, and burned area — previously counted here as three of the
> "11" — are **not** Table 3 predictors at all. Fire points are the response
> variable (what's being predicted, in both their study and this project); land
> cover is a forest-masking *input* used to filter fire points, not a model
> predictor; burned area is a Table 2 dataset used elsewhere in their paper, never
> a Table 3 predictor. Split below into what's actually comparable.

**Actual Table 3 MaxEnt predictors this notebook targets** (NDVI and LST Day/Night
are covered elsewhere, not repeated here):

| # | Biswas et al. variable | Importance % / Contribution % | Source | Status |
|---|---|---:|---|---|
| 1 | Air Temperature (K) | 13.1 / 3.8 | `Tair_f_tavg` | Covered |
| 2 | Specific Humidity (kg/kg) | 13.0 / 15.0 | `Qair_f_tavg` | **Fully covered per-pixel** (used internally to derive RH); has its own level/Seasonal-Kendall-trend/NDVI-grid treatment, added *alongside* RH (not replacing it) so both can be compared empirically downstream |
| 3 | Soil Moisture (kg/m²) | 3.8 / 0.9 | `SoilMoi*_tavg` (4 depth layers) | Covered — surface (0-10cm) as the headline layer, full 0-200cm profile as a bonus |
| 4 | Precipitation (mm/h) | 3.6 / 1.7 | `Rainf_f_tavg` × 3600 | Covered |
| 5 | Near-surface Wind Speed (m/s) | 2.4 / 4.3 | `Wind_f_tavg` | Covered |
| 6 | Net LW Radiation (W/m²) | 1.8 / 0.6 | `Lwnet_tavg` | Covered |
| 7 | **Distance to Roads** | 5.7 / 2.6 | OpenStreetMap (2022) | Closed by Step 5b (`Distance_Roads_Railways_Waterways_Analysis/`), not this step |
| 8 | **Distance to Railways** | 4.6 / 4.9 | OpenStreetMap (2022) | Closed by Step 5b, not this step |
| 9 | **Distance to Waterways** | 0.5 / 1.7 | OpenStreetMap (2022) | Closed by Step 5b, not this step |
| 10 | **Slope (°)** | 5.6 / 16.7 | DEM-derived | Closed by Step 5a (`Terrain_Elevation_Slope_Aspect_Analysis/`), not this step |
| 11 | **Aspect (°)** | 1.7 / 3.8 | DEM-derived | Closed by Step 5a, not this step |
| 12 | **Elevation (m)** | 2.4 / 2.0 | DEM-derived | Closed by Step 5a, not this step |

Plus NDVI (Step 2, 22.3/28.4%) and LST day/night (Step 3, 9.6/4.5% and 10.1/8.9%) —
**this step covers 9 of the real 15 predictors** (the six others were genuinely
missing when this table was first written 2026-08-18, but are **no longer a
pipeline-wide gap**: Step 5a/5b closed all six — the distance-to-infrastructure
and topographic variables above, combined 10.8% + 9.7% = 20.5% of Biswas et al.'s
total model contribution — on 2026-08-18/19, wired into Step 6/7 on 2026-08-20.
The pipeline as a whole is at **15/15 predictor parity**; this notebook's own
scope remains the 9 climatic/biophysical/land-cover variables above (the table's
"Status" column now points to Step 5a/5b for the other six rather than calling
them missing).

**Supporting datasets this notebook also carries, not Table 3 predictors in either
study**:

| Dataset | Source | Status | Role in Biswas et al. |
|---|---|---|---|
| Fire Points (CSV) | Step 1 archive | Carried over (fire coincidence check) | Response variable — what the model predicts, not an input |
| Land Cover (22 classes) | ESA CCI/C3S LCCS, reclassified to the 22 base LCCS parent codes | Covered | Used to build the forest-only fire-point mask (same role in this project's Step 1), not a Table 3 predictor |
| Burned Area | — | **Not available in this project** — no MODIS MCD64A1/FireCCI/GABAM archive present | A Table 2 dataset in their paper, but never appears in their Table 3 predictor list — was never actually a predictor gap |
| Relative Humidity (%) | Derived (Clausius-Clapeyron) | Bonus | Not in Biswas et al. at all, kept since it's a byproduct of #1/#2 above — kept as its own full-treatment feature, not superseded by specific humidity now also getting the same treatment |

### Comparison against Biswas et al. (2025)

Same underlying source, three genuine methodological additions beyond what their
Table 3 pipeline does with it:

- **Resolution.** Both studies pull the same FLDAS NOAH01_C_GL_M monthly product at its
  native 0.1° (~11 km) grid. Biswas et al. rasterize it (and every other predictor) to a
  uniform 0.25° for MaxEnt input. This project instead reprojects (bilinear) onto the
  shared 1/120° (~0.93 km) NDVI analysis grid used pipeline-wide — a working resolution
  roughly 2.5× finer than their 0.25° grid, though the FLDAS layers' own ~11 km
  *effective* resolution is unchanged by that reprojection (stated explicitly above, not
  a claim of genuine 1 km sub-grid detail).
- **Temporal-trend and significance testing.** Biswas et al.'s Table 3 predictors are
  static per-pixel monthly-mean values with no anomaly, trend, or significance treatment
  described for any of the six variables this step covers. This step instead computes a
  2001–2020 climatological levels, Seasonal Kendall τ with Sen slope,
  and Benjamini-Hochberg FDR-corrected trend significance for all seven variables it
  carries (six Table 3 predictors plus bonus RH) — a rigor level their raw-value MaxEnt
  input structurally cannot provide, since a static mean has no notion of "is this trend
  real or multiple-testing noise."
- **Land-cover granularity.** Biswas et al. use ESA CCI/C3S land cover only once, as a
  binary forest/non-forest mask to filter fire points (their Table 2, not a Table 3
  predictor). This step instead reclassifies the same source archive into the full
  22-class Level-1 LCCS legend (verified 2026-08-09 as the official legend) and computes
  per-pixel fractional cover of every class, joinable on `(year, month)` — a
  vegetation-composition feature set with no equivalent in their paper at all (see
  `Step7_LandCover_Feature_Selection_Rationale.md` for how Step 6/7 actually use it and
  what it contributes to the trained model).

### What this step delivers

| # | Metric | Notes |
|---|---|---|
| 1–6 | Climatological level, Seasonal Kendall trend + BH-FDR significance, Sen slope | Same treatment as wind/precip/RH for every new variable (specific humidity's own spatial treatment completed 2026-08-22 — see note above) |
| 7 | Fire coincidence | Are fire-affected pixel-months drier / windier / lower-humidity / lower-soil-moisture? |
| 8 | NDVI-grid reprojection | `rasterio.warp.reproject`, bilinear (FLDAS 0.1° → NDVI grid 1/120° is upsampling) |
| 9 | Land cover 22-class fractions | Per-pixel fractional cover of each ESA CCI LCCS base class, area-averaged onto the NDVI grid |

Note: bilinear interpolation does not recover genuine sub-grid detail; FLDAS-derived
features carry ~11km effective spatial resolution despite being stored on the 1km
analysis grid, and should not be read as independent 1km observations.

### Design notes

- FLDAS is natively monthly (one file = one month already), unlike MODIS
  LST's 8-day composites, so there's no multi-observation-per-month
  aggregation step — each file is read, cropped to an India bounding box,
  and stacked directly.
- FLDAS is global at 0.1° with `Y` ascending (south→north); cropped to an
  India bounding box and flipped to north-up so its affine transform follows
  the same raster convention as the project's other layers.
- GPU-accelerated where it matters: CuPy runs a row-tiled (memory-bounded)
  Seasonal Kendall trend test on the monthly arrays, with auto-fallback to CPU
  (NumPy) if no CUDA device is found. The trend test also computes a
  two-sided normal-approximation p-value (erf-based, same formula as Step
  2/NDVI and Step 3/LST), so trend significance is reported consistently
  across all three steps.

### How to run

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace "Land Surface Model Variables Analysis.ipynb"
# or open it in Jupyter/VS Code and run all cells top to bottom
```

Requires the raw FLDAS monthly `.nc` archive in this folder (not tracked in
git — see `download_fldas_missing.py`) and Step 1's fire-point CSV.

### Getting the raw data

The 277 monthly `.nc` files (~32 GB total, ~120 MB each) are not tracked in
this repo. [`download_fldas_missing.py`](download_fldas_missing.py) fills in
any gaps against the GES DISC subset manifest already in this folder
(`subset_FLDAS_NOAH01_C_GL_M_001_*.txt`):

```bash
python download_fldas_missing.py --dry-run   # show what's missing
python download_fldas_missing.py             # download it
```

Requires a free NASA Earthdata Login with the "NASA GESDISC DATA ARCHIVE"
application authorized, and a `_netrc` file with those credentials (see the
script's docstring for exact setup).

## Results — v2 (notebook rerun 2026-09-25)

The notebook was corrected and re-executed end-to-end over 2000-11-01 → 2022-12-15
(266 months) on 28,813 FLDAS land pixels (28,759 for the LSM-only variables). Every count
below matches the independent audit recalculation exactly
(`audit_2026-09-25/results/R2_report.json`). The full table is `FLDAS_Outputs/FLDAS_trend_summary.csv`.

**What changed:**
- **Features.** The model features are now the 2001–2020 **climatological levels**
  (`*_level_on_NDVI_grid.tif`) and the **Seasonal Kendall τ** (`SeasonalKendall_tau_*_on_NDVI_grid.tif`).
  Anomaly means were rejected as degenerate (identity error ≤ 4×10⁻⁵; the level's spatial SD is 40–431× theirs) and are not produced.
- **Trend test.** Seasonal Kendall (Hirsch et al. 1982) + BH-FDR (α = 0.05) + seasonal Sen
  slope is used for trends, because Mann–Kendall is invalid on seasonal monthly series.
- **Land cover.** The 22 land-cover fractions come from the **2001** map
  (`LandCover_22Class_Fractions_2001.tif`), before the label window. 

| Variable | National mean level (2001–2020) | SK τ mean | FDR-significant ↑ | FDR-significant ↓ | Total FDR-significant |
|---|---:|---:|---:|---:|---:|
| Air temperature (K) | 296.11 | −0.040 | 2,368 | 7,620 | **9,988** |
| Specific humidity (kg/kg) | 0.01052 | +0.200 | 26,373 | 0 | **26,373** |
| Relative humidity (%) | 52.33 | +0.171 | 21,398 | 279 | **21,677** |
| Wind speed (m/s) | 4.478 | −0.062 | 2,756 | 12,566 | **15,322** |
| Precipitation (mm/month) | 94.35 | +0.073 | 6,617 | 770 | **7,387** |
| Net longwave radiation (W/m²) | −84.96 | +0.182 | 23,808 | 23 | **23,831** |
| Soil moisture (kg/m², column) | 26.37 | +0.164 | 21,390 | 210 | **21,600** |

Reading: India has become significantly more humid, with wetter soils and less negative net
longwave radiation, over most of the grid, while wind speed has fallen. Air temperature
shows a real, mostly cooling trend at 9,988 pixels. 

### Outputs (`FLDAS_Outputs/`)

| File | Contents |
|---|---|
| `FLDAS_monthly_statistics_NDVI_aligned.csv` | Monthly national means of the 7 climatic variables + fire counts; join key `(year, month)` |
| `FLDAS_trend_summary.csv` | Seasonal Kendall τ summary, 7 variables, with BH-FDR-corrected significance counts |
| `<Var>_level.tif` | 2001–2020 climatological level (air temp, specific humidity, RH, wind, precip, net LW radiation, soil moisture) |
| `SeasonalKendall_{tau,pvalue,qvalue_FDR,significant_FDR}_<Var>.tif`, `SeasonalSen_slope_per_year_<Var>.tif` | Trend maps on the native FLDAS grid |
| `NDVI_Aligned_GeoTIFFs/` | The same layers bilinearly reprojected onto the NDVI grid (consumed by Step 6) |
| `LandCover_22Class_Fractions_2001.tif`, `LandCover_22Class_NationalMeanFraction_2001.png` | 22-band land-cover fractions (2001 map) and national mean fractions |
| `Fire_count_map.tif`, `FLDAS_Fire_Coincidence.png`, `FLDAS_Summary_Analysis*.png` | Fire-count raster and summary plots |

All 15 Biswas et al. (2025) predictor groups are covered across the pipeline; this step supplies the climatic variables (air temperature, specific humidity, wind speed, precipitation, soil moisture, net LW radiation) plus relative humidity and the land-cover fractions. Terrain and accessibility come from Steps 5a/5b.

## Citation

- Biswas, S. et al. (2025). *[see notebook header for full reference]*

## License

No license has been chosen yet for this repository's code. FLDAS data is
produced by NASA GSFC and is subject to NASA/GES DISC data-use terms. ESA
CCI/C3S land-cover data is subject to Copernicus data-use terms.
