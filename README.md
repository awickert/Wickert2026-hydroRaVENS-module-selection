# Wickert2026-hydroRaVENS-extended-record

hydroRaVENS calibration for the Cannon River near Red Wing, MN (USGS 05355200)
using an extended 1893–2024 forcing record assembled from GHCN-Daily stations
via the GRASS GIS addon pipeline (`v.in.ghcn` → `v.interp.timeseries` →
`db.out.hydroravens`).

## Motivation

The prior calibration (`Wickert2026-hydroRaVENS-model-design`) used a 1991–2011
input file (~7,300 days). The extended forcing provides ~27,355 days of complete
forcing + discharge, giving 4× more data for parameter estimation and spanning
a wider range of climatic conditions (1909–2024).

## Canonical model

The starting structure is **Z07D** from the model-design repository:
3 reservoirs (soil → intermediate → deep), no frozen ground, k = 7 free
parameters, `recession_b_intermediate` fixed at 2.203 (Brutsaert-Nieber lower
envelope), `enforce_water_balance='global'`.

AIC = −14895.8, KGE\_logKGE = 0.900 on the 1991–2011 period.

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
    └── A00/   Z07D structure, Z07D best-fit as initial, full 1893-2024 record
```

## Running

```bash
cd cannon_river/experiments/A00
bash ../../run.sh v1
```

`run.sh` regenerates `dakota.in` from `params.yml`, cleans ephemeral files,
runs Dakota via the `dakota-env` conda environment, saves a best-fit plot,
and archives results to `runs/<timestamp>_v1/`.

## Dependencies

- [hydroRaVENS](https://github.com/MNiMORPH/hydroRaVENS) — `dakota-env` conda
- [Dakota](https://dakota.sandia.gov/) ≥ 6.18 — `dakota-env` conda
