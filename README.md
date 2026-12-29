# 🌬️🌧️🔥 Step 4 — Climate Variables (FLDAS) and Land Cover

Part of the pipeline for **forest fire susceptibility mapping of India (2000–2022)**. This step supplies six of the 15
predictor variables of Biswas et al. (2025) — air temperature, specific humidity, soil moisture, precipitation, wind
speed and net longwave radiation — plus derived relative humidity and the 22-class land-cover fractions.

**Notebook:** [`Land Surface Model Variables Analysis.ipynb`](Land%20Surface%20Model%20Variables%20Analysis.ipynb)
**Kernel:** `firerisk-anaconda3` (Python 3.12.7) **Feeds:** Step 6 (integrated table) and the CDR-PINO monthly stack.

**Data:** FLDAS Noah Land Surface Model L4 Global Monthly 0.1° (MERRA-2 and CHIRPS forcing), `FLDAS_NOAH01_C_GL_M.A<YYYYMM>.001.nc`
(277 monthly files, ~120 MB each) and the ESA CCI / C3S LCCS land-cover archive. **Period:** 2000-11-01 to 2022-12-15
(266 months), joinable on `(year, month)` with every other step.

## Why these variables
Fuel moisture and fire weather are the proximate controls of fire occurrence: temperature and humidity set the vapour
pressure deficit, precipitation and soil moisture set fuel and soil wetness, wind drives spread, and net longwave
radiation tracks the surface energy balance and cloud cover. In the reference study specific humidity is the
third-most-important predictor (13.0 % importance / 15.0 % contribution).

| Reference-study predictor | Importance / contribution (%) | FLDAS variable |
|---|---:|---|
| Air temperature | 13.1 / 3.8 | `Tair_f_tavg` |
| Specific humidity | 13.0 / 15.0 | `Qair_f_tavg` |
| Soil moisture | 3.8 / 0.9 | `SoilMoi00_10cm_tavg` (0–10 cm headline layer) |
| Precipitation | 3.6 / 1.7 | `Rainf_f_tavg` × seconds per month (exact days) |
| Wind speed | 2.4 / 4.3 | `Wind_f_tavg` |
| Net longwave radiation | 1.8 / 0.6 | `Lwnet_tavg` |
| *Relative humidity (additional, derived)* | — | from `Qair`, `Tair`, `Psurf` with the Tetens saturation vapour pressure |

## Method (and why)
| Choice | Reason |
|---|---|
| Same FLDAS product as the reference study, native 0.1° (~11 km), cropped to India | source parity; FLDAS has global coverage and CHIRPS-corrected rainfall (McNally et al. 2017; Funk et al. 2015) |
| Bilinear reprojection onto the common 1/120° grid | one grid for every step; the effective resolution of these layers stays ≈ 11 km and is stated as such, not presented as 1 km information |
| Climatological level, 2001–2020 | a 20-year baseline inside the study period |
| Seasonal Kendall τ, seasonal Sen slope, Benjamini–Hochberg FDR (q < 0.05), row-tiled on GPU | monthly series are seasonal; Mann–Kendall is not valid; ~29,000 FLDAS cells need multiplicity control (Hirsch et al. 1982; Sen 1968; Benjamini & Hochberg 1995; Wilks 2016) |
| Relative humidity derived psychrometrically | an additional, physically meaningful dryness measure; specific humidity is also kept as its own per-pixel predictor |
| 22-class ESA CCI/C3S land cover (official Level-1 LCCS legend), per-cell fractional cover of each class from the **2001** map | land cover inside the 2000–2022 label window can encode the outcome (burned forest is reclassified in later epochs); the 2001 map precedes almost the whole window |

Anomaly means are not model features: against a 2001–2020 baseline they equal the residue of the 26 months outside the
baseline (identity error ≤ 4 × 10⁻⁵; the level's spatial SD is 40–431× larger).

**Features carried into Step 6:** 14 climate features (level + Seasonal Kendall τ for the 7 variables) and 22
land-cover features (21 class fractions + forest fraction).

## Results
28,813 FLDAS land cells (28,759 for the LSM-only variables). Full table: `FLDAS_Outputs/FLDAS_trend_summary.csv`.

| Variable | National mean level (2001–2020) | SK τ mean | FDR-significant ↑ | FDR-significant ↓ | Total |
|---|---:|---:|---:|---:|---:|
| Air temperature (K) | 296.11 | −0.040 | 2,368 | 7,620 | **9,988** |
| Specific humidity (kg/kg) | 0.01052 | +0.200 | 26,373 | 0 | **26,373** |
| Relative humidity (%) | 52.33 | +0.171 | 21,398 | 279 | **21,677** |
| Wind speed (m/s) | 4.478 | −0.062 | 2,756 | 12,566 | **15,322** |
| Precipitation (mm/month) | 94.35 | +0.073 | 6,617 | 770 | **7,387** |
| Net longwave radiation (W/m²) | −84.96 | +0.182 | 23,808 | 23 | **23,831** |
| Soil moisture (kg/m², column) | 26.37 | +0.164 | 21,390 | 210 | **21,600** |

India has become significantly more humid, with wetter soils and less negative net longwave radiation, over most of
the grid, while wind speed has fallen. Air temperature shows a real, mostly cooling trend at 9,988 cells.

## Outputs (`FLDAS_Outputs/`)
| File | Contents |
|---|---|
| `FLDAS_monthly_statistics_NDVI_aligned.csv` | monthly national means of the 7 variables + fire counts; join key `(year, month)` |
| `FLDAS_trend_summary.csv` | Seasonal Kendall summary and FDR-significant counts, 7 variables |
| `<Var>_level.tif` | 2001–2020 climatological level (air temperature, specific humidity, RH, wind, precipitation, net LW, soil moisture) |
| `SeasonalKendall_{tau,pvalue,qvalue_FDR,significant_FDR}_<Var>.tif`, `SeasonalSen_slope_per_year_<Var>.tif` | trend maps on the native FLDAS grid |
| `NDVI_Aligned_GeoTIFFs/` | the same layers on the common grid (consumed by Step 6) |
| `LandCover_22Class_Fractions_2001.tif`, `LandCover_22Class_NationalMeanFraction_2001.png` | 22-band land-cover fractions (2001 map) |
| `Fire_count_map.tif`, `FLDAS_Fire_Coincidence.png`, `FLDAS_Summary_Analysis*.png` | fire-count raster and summary plots |

`verification/` holds an independent recalculation of the trends and land-cover fractions from the raw data.

## How to run
Download the FLDAS monthly NetCDF files from NASA GES DISC (about 277 × 120 MB, not tracked) and the ESA CCI/C3S
land-cover archive, then:
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=firerisk-anaconda3 --ExecutePreprocessor.timeout=3600 "Land Surface Model Variables Analysis.ipynb"
```
It needs Step 1's fire-point file and Step 2's NDVI grid reference, read from their locations in the wider project.

## References
- Biswas, U., Mahato, S., & Joshi, P. K. (2025). *Environmental Science and Pollution Research*, 32(8), 4856–4878.
- McNally, A. et al. (2017). A land data assimilation system for sub-Saharan Africa food and water security
  applications. *Scientific Data*, 4, 170012.
- Funk, C. et al. (2015). The climate hazards infrared precipitation with stations (CHIRPS). *Scientific Data*, 2, 150066.
- Hirsch, Slack & Smith (1982), Sen (1968), Benjamini & Hochberg (1995), Wilks (2016).

## License
No license has been chosen yet for this repository's code. FLDAS and ESA CCI data are subject to their providers' terms.
