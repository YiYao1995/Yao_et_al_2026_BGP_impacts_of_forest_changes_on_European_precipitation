# European land-cover experiments with COSMO-CLM2 and CLM5

These notebooks compare a control simulation with alternative land-cover experiments. They cover regional statistics, surface and atmospheric fields, and the decomposition of moisture flux convergence (MFC). The repository contains analysis code only. Model output, regional boundaries and generated figures are external.

## Notebook guide

The numbers organize topics. Each plotting notebook reads its own inputs.

- [01 · Moisture flux convergence and humidity advection](01_moisture_budget.ipynb)
- [02 · Land cover and regional area](02_land_use.ipynb)
- [03 · Leaf area index and surface roughness](03_surface_properties.ipynb)
- [04 · CLM5 water and energy flux maps](04_clm5_maps.ipynb)
- [05 · Regional precipitation and evapotranspiration](05_clm5_regions.ipynb)
- [06 · Precipitation and evapotranspiration](06_precipitation_et.ipynb)
- [07 · Convective precipitation](07_convective_precipitation.ipynb)
- [08 · Wind, vertical motion and specific humidity](08_pressure_levels.ipynb)
- [09 · Moisture flux convergence (MFC) maps](09_mfc_maps.ipynb)
- [10 · Regional MFC decomposition](10_mfc_regions.ipynb)

## Getting started

In a fresh Python environment, open a terminal in this directory and run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Dependencies are inferred from imports. The original package versions are unknown. Cartopy may download map features on first use. Install Liberation Serif to match the requested figure font.

Set the environment variable `LAND_CLIMATE_DATA` before starting Jupyter or edit the first code cell. The default is a local `data/` directory. Preserve the distinct directory names below. The notebooks specify the remaining subdirectories, filenames and NetCDF variables.

| Path under the data directory | Contents |
| --- | --- |
| `COSMO-CLM2-simulations/` | CLM5 reference grid and experiment output, including the control time mean for 2020–2024 |
| `for_archive/COSMO_CLM2_simulations/` | COSMO atmospheric fields, preprocessed pressure-level files and moisture-budget products |
| `for_archive/CLM_surfdata/` | CLM surface datasets and grid-cell areas |
| `regions/Metzger-2005_Env-stratification-Europe/enz_v8.shp` | European environmental zones with EnZ_name and matching shapefile sidecars |
| `topography/ATM_TOPO.nc` | Elevation for the land-cover analysis |

Run notebooks 02–10 from top to bottom with a fresh kernel for each. Some plots display inline only. Named PNG files are saved in the working directory and may replace earlier figures. Notebook 01 writes NetCDF products under the data directory.

## Reproduction notes

- **01** contains three independent sections. The MFC example processes 2046–2089 for all_forest versus control. Check GRID_REFERENCE, the available Numba threads and the year range before launching. The May 2040 map needs an existing file. The optional advection calculation needs OMEGA in Pa/s in the merged files or via OMEGA_FILE_TEMPLATE. Confirm the wind components follow the rotated grid axes.
- **05** keeps monthly and seasonal averages in separate arrays. The monthly precipitation figure uses control values followed by each experiment minus control, matching the later precipitation panels.
- **07** excludes monthly indices 24 through 35 before reshaping to 49 years. Confirm the dates against the input time coordinates. The winter sum uses December, January and February of the same indexed year.
- **08** uses the previously computed 925 hPa JJA humidity means for the combined plot. Check pressure-level indices against the input metadata.
- **09 and 10** require merged and remapped monthly files covering 2040–2089 for all four contrasts. Running 01 alone does not produce these inputs. The merge and remapping steps are external.

Many plots assume a 128 × 288 grid and 50 years of monthly data. Check dimensions, time alignment and units before applying the code to other runs.

## Validation

All code cells were syntax-checked. The regional monthly and seasonal averaging routines in 05 were checked with constant synthetic fields for five regions. The full workflow and figure values have not been verified against the original simulation data.
