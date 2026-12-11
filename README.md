# Synoptic-Dynamic Reanalysis: January 26–27, 1967 Chicago Blizzard

Synoptic-dynamic case study and diagnostic analysis of the **January 26–27, 1967 Chicago Blizzard** for **ATOC 4890/5890 (Synoptic Dynamic Meteorology)** at the University of Colorado Boulder. The study examines how pre-storm warmth and moisture, low-level cold-air wedging, upper-level jet-streak dynamics, 850-hPa frontogenesis, 700-hPa quasi-geostrophic (QG) forcing, TROWAL/occlusion structure, and Lake Michigan mesoscale enhancement combined to produce a historic 23.0-inch snowfall at Chicago O'Hare and severe urban impacts across northeastern Illinois and northwestern Indiana.

## Overview & Key Takeaways
- **Event & Impacts:** 23.0 inches of snow within 29 hours at O'Hare, 50–60 mph wind gusts, 10–12 ft snowdrifts, widespread transit/roadway gridlock (including Lake Shore Drive and rail/air/postal disruptions), and more than 60 fatalities following a 65°F high on January 24.
- **Four-Stage Evolution:**
  1. **Pre-Storm Warm & Moist Reservoir (1200–1800 UTC 24 Jan):** Southerly flow ahead of a Plains low and southeastern high advected warm, moist Gulf air into Illinois (`65°F`, `0.82 in.` PWAT at KPIA) prior to cold-frontal passage.
  2. **Cold Dome & Air-Mass Transition (0000 UTC 26 Jan):** Northeasterly low-level flow and cold-air wedging beneath an inversion established a sharp low-level cold dome over northern Illinois.
  3. **Jet Coupling, Frontogenesis & QG Ascent (0600–1800 UTC 26 Jan):** Upper-level jet-streak divergence, 850-hPa geostrophic/ageostrophic frontogenesis, and 700-hPa Q-vector convergence/QG forcing drove rapid cyclogenesis and strengthening ascent.
  4. **Occlusion, TROWAL & Wave 2 Snowfall (26–27 Jan):** Vertical stacking, a wrapping TROWAL/frontal overrunning zone along a Madison, WI–Chicago, IL–Indianapolis, IN NW–SE cross-section, sustained ~0.6 in. PWAT during Wave 2, and strong northeasterly Lake Michigan fetch prolonged heavy snow over Chicago.
- **1967 Forecasting & Model Context:** Contrasts the 1967 operational forecasting environment (reliance on barotropic and 3-level QG charts; early Shuman–Hovermale 6-layer primitive equation model with ~381 km grid spacing) with modern reanalysis diagnostics and real-time warning capabilities.

## Data & Sources
- **ERA5 Reanalysis:** ECMWF ERA5 pressure-level and single-level datasets (MSLP, 850/700/500-hPa fields, 1000–500-hPa thickness, column PWAT/TCWV, vertical velocity $\omega$, and frontogenesis/QG diagnostics), DOI: `10.24381/cds.bd0915c6`.
- **Upper-Air Soundings:** Peoria, IL (`KPIA`, Station 72532) Skew-T log-$p$ soundings via Plymouth State Weather Center (`raobplt-a.html`).

## Repository Contents
- `notebooks/` — Python/Jupyter notebooks (using `xarray`, `MetPy`, `Cartopy`, `matplotlib`, and `cdsapi` where applicable) for ERA5 retrieval, diagnostic calculations, and figure generation.
- `figures/` — Multi-panel figures and presentation graphics (Skew-Ts, synoptic/jet evolution, 850-hPa frontogenesis, 700-hPa Q-vectors/QG forcing, TROWAL cross-section, and PWAT time series).
- `report/` — Final ATOC 4890 case study report and presentation materials.

## Notes & Limitations
- Coarse reanalysis grid spacing smooths fine-scale mesoscale Lake Michigan banding and shoreline heat-flux enhancements, and QG diagnostics omit full ageostrophic/mesoscale feedbacks.
