# Climate Variability and River Water Availability: Huveaune River

Author: Debojuti Roy â€” MScT Complex Systems Engineering, Centrale MÃ©diterranÃ©e (2026â€“2027).

## Research question
How are precipitation and temperature associated with daily discharge and low-flow occurrence at Roquevaire (2008â€“2025)? The project compares seasonal flow, same-day versus accumulated rainfall, rainfall lags, summer temperature, and annual low-flow frequency.

## Sources
- HydroPortail station: https://www.hydro.eaufrance.fr/stationhydro/Y441403001/fiche
- Hub'Eau hydrometry (daily mean discharge QmnJ): https://www.data.gouv.fr/dataservices/hubeau-hydrometrie
- Open-Meteo historical weather (ECMWF ERA5): https://open-meteo.com/en/docs/historical-weather-api

Data are downloaded as original JSON files into data/raw. The notebook uses cached raw files on subsequent runs and writes derived CSVs in data/processed and PNGs in figures. No API key is needed. See notebook for exact request parameters, units and data-quality rules.

## Reproduce in VS Code
Install Git, uv, VS Code and its Microsoft Python and Jupyter extensions. From the project root:
```powershell
uv sync
```
Open Huveaune_Analysis.ipynb in VS Code, choose the .venv Python kernel, restart the kernel, and run all cells. Alternatively, run `uv run jupyter lab` and open the notebook. On the first run, internet access is necessary if original JSON files are absent.

## Main findings

- 6,575 complete daily observations (2008â€“2025).
- Highest median discharge: March, 0.632 mÂ³/s.
- Lowest median discharge: August, 0.152 mÂ³/s.
- Cumulative rainfall showed a stronger association
  with discharge than same-day rainfall.
- Summer temperature was negatively associated
  with discharge.
- The highest low-flow frequency occurred in 2022
  (44.4%).
- No clear sustained increase in low-flow
  frequency was established.
  - Sensitivity analysis confirms that the main
  rainfall and temperature associations remain
  consistent after excluding doubtful measurements.
- All 162 reported low-flow days in 2022 were
  classified as doubtful, highlighting uncertainty
  in the annual low-flow assessment.

## Repository
https://github.com/roy7D/Huveaune-Water-Analysis


