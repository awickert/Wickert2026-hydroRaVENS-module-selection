# Wickert2026-hydroRaVENS-module-selection

hydroRaVENS process-module selection for the Cannon River near Red Wing, MN
(USGS 05355200) using an extended 1893–2024 forcing record assembled from
GHCN-Daily stations via the GRASS GIS addon pipeline (`v.in.ghcn` →
`v.interp.timeseries` → `db.out.hydroravens`).

## Purpose

This repository determines which process modules should be active in
hydroRaVENS for Cannon River calibrations.  The selected module set is then
used to configure **decadal calibration runs** (`Wickert2026-hydroRaVENS-decadal-optimization`),
which are the primary scientific output: testing whether hydrological parameters
(recession time scales, melt factors, exfiltration fractions) shift over
multi-decadal periods in response to land-use change and agricultural tile
drainage.

Module selection requires a long baseline record to distinguish genuine
structural improvements from overfitting artefacts.  The extended 1893–2024
forcing provides ~27,355 days of complete forcing + discharge — 4× the
1991–2011 record used in `Wickert2026-hydroRaVENS-model-design` — and spans
a wider range of climatic and land-use conditions.

The starting model structure is **Z07D** from the model-design repository:
3 reservoirs (soil → intermediate → deep), no frozen ground, k = 7 free
parameters, `recession_b_intermediate` fixed at 2.203 (Brutsaert-Nieber lower
envelope), `enforce_water_balance='global'`.  On the 1991–2011 period Z07D
achieved AIC = −14,896, KGE\_logKGE = 0.900.

## Forcing

| Property | Value |
|---|---|
| Source | GHCN-Daily via `v.in.ghcn` + `v.interp.timeseries` |
| Period | 1893-01-01 – 2024-12-31 |
| Stations | 27 (4 long-record NWS coops + CoCoRaHS network) |
| Complete forcing days | 44,417 (92%) |
| Complete forcing + discharge | 27,355 days (1909-07-01 – 2024-09-01) |
| Basin area | 3474.9 km² (from NLDI polygon) |
| Forcing file | `db.out.hydroravens/examples/cannon_river/cannon_forcing.csv` |

## Experiments

All experiments use EGO (300 initial samples) followed by pattern-search
refinement (200 evaluations), optimizing KGE\_logKGE on the full 1909–2024
record.  `enforce_water_balance='global'`, `spin_up_cycles=1`.

| Exp | Structure | k | Modules added | logKGE | AIC | Notes |
|-----|-----------|---|---------------|--------|-----|-------|
| A00 | 3-res (soil→inter→deep) | 7 | snowpack, rain\_on\_snow | 0.817 | −27,712 | Baseline on extended record; Z07D initial values |
| A01 | 2-res (soil→deep) | 5 | snowpack, rain\_on\_snow | −0.214 | +19,995 | **Failed** — intermediate reservoir structurally necessary |
| A02 | 3-res (soil→inter→deep) | 8 | + frozen\_ground | 0.822 | −28,404 | Best model; ΔAIC = −692 vs A00 |
| A03 | 3-res (soil→inter→deep) | 9 | + frozen\_ground + snow\_insulation | 0.811 | −26,574 | Worse than A02; insulation parameter unidentifiable |

## Key findings

### 1. Intermediate reservoir is structurally necessary (A01 vs A00)

A00 calibrated `f_exfiltration_intermediate ≈ 0.012`, indicating almost no
direct discharge from the intermediate zone; this suggested the reservoir might
be vestigial.  A01 removed it (2-reservoir model), but performance collapsed
completely: logKGE = −0.214, AIC = +19,995 (vs A00: logKGE = 0.817,
AIC = −27,712).  Even though intermediate contributes negligible direct
runoff, it plays an essential role as a hydraulic buffer between the fast
soil reservoir and the deep aquifer.  The intermediate reservoir is retained
in all subsequent experiments.

### 2. Frozen-ground physics improve the model (A02 vs A00)

A00 without frozen ground calibrated PDD\_melt\_factor = 9.12 mm °C⁻¹ d⁻¹,
roughly twice the physically expected range (3–6 mm °C⁻¹ d⁻¹ for continental
snowpacks).  Adding the frozen-ground module in A02 reduced PDD to
7.86 mm °C⁻¹ d⁻¹ (still elevated, but improved) and improved both fit and
model complexity penalty: ΔAIC = −692, ΔlogKGE = +0.005.  The calibrated
frozen-ground threshold FDD\_thresh = 318 °C·day means infiltration is blocked
only after a substantial cold-season heat deficit, consistent with the clay-rich
soils of the Cannon River basin.

### 3. Snow-insulation parameter is not identifiable (A03 vs A02)

Adding `snow_insulation_k` (which attenuates ground-surface temperature
under a snowpack, T\_eff = T · exp(−k · SWE)) worsened performance:
ΔAIC = +1,830 vs A02.  The optimizer converged to physically implausible
values (k\_ins ≈ 0.009 mm⁻¹, nearly zero insulation; FDD\_thresh ≈ 1 °C·day,
essentially always-active frozen ground; τ\_intermediate jumping from ~10 to
~1,247 days).  The snow-insulation parameter is unidentifiable with the
current forcing dataset and model structure.  A03 is rejected.

### 4. Best-fit parameter summary (A02)

| Parameter | Value |
|-----------|-------|
| τ\_soil | 31,103 days (~85 yr) |
| τ\_intermediate | 10.5 days |
| τ\_deep | 5,899 days (~16 yr) |
| f\_exfilt\_soil | 0.666 |
| f\_exfilt\_intermediate | 0.012 |
| PDD\_melt\_factor | 7.86 mm °C⁻¹ d⁻¹ |
| FDD\_threshold | 318 °C·day |
| recession\_b\_soil | 5.49 |
| recession\_b\_intermediate | 2.203 (fixed) |
| BFI observed / modeled | 0.690 / 0.718 |

The extremely long τ\_soil (~85 yr) combined with near-zero f\_exfilt\_intermediate
means soil water predominantly recharges the intermediate zone, which in turn
passes most of its storage directly to the deep aquifer.  The deep reservoir
(τ ~16 yr) dominates baseflow.

### 5. Open question: elevated PDD

PDD = 7.86 mm °C⁻¹ d⁻¹ remains above the typical range for continental
snowpacks.  Possible explanations: systematic underestimation of snowfall in
the interpolated forcing, errors in rain/snow partitioning for early-record
stations, or missing physics (e.g., sublimation, blowing snow).  This warrants
further investigation before the model is used for snowmelt-sensitive projections.

## Repository layout

```
cannon_river/
├── cannon_config_1893_2024.yml   hydroRaVENS config template
├── driver.py                     Dakota driver (generic, reads params.yml)
├── run_driver.sh                 wrapper: calls driver.py in dakota-env
├── generate_dakota_in.py         generates dakota.in from params.yml
├── plot_best.py                  best-fit diagnostic plot
├── archive_run.sh                archives completed run to runs/<name>/
├── run.sh                        single-experiment entry point
└── experiments/
    ├── A00/   Z07D structure, extended 1893–2024 record, no frozen ground (k=7)  ⚠ best_fit.png cannot be regenerated: A00 predates the t_efold→t_recession rename and plot_best.py now expects the new column names
    ├── A01/   2-reservoir (soil→deep), extended record (k=5) — failed
    ├── A02/   Z07D + frozen_ground (k=8) — best model
    └── A03/   A02 + snow_insulation_k (k=9) — rejected
```

## Running

```bash
cd cannon_river/experiments/A02
bash ../../run.sh v1
```

`run.sh` regenerates `dakota.in` from `params.yml`, cleans ephemeral files,
runs Dakota via the `dakota-env` conda environment, saves a best-fit plot,
and archives results to `runs/<timestamp>_v1/`.

## Dependencies

- [hydroRaVENS](https://github.com/MNiMORPH/hydroRaVENS) — `dakota-env` conda
- [Dakota](https://dakota.sandia.gov/) ≥ 6.18 — `dakota-env` conda
