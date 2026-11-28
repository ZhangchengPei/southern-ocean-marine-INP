# Southern Ocean marine INP parameterization: analysis and plotting notebooks

This repository contains the Jupyter notebooks used for data analysis and visualization in the preprint:

**Pei et al. (2026), _Implementing Marine Aerosol Ice Nucleation Parametrizations in the Unified Model: Mitigating the Cloud Radiative Bias During a Case Study Over the Southern Ocean_.**  
Preprint: https://doi.org/10.5194/egusphere-2026-3541

The study evaluates four ice-nucleating particle (INP) parameterizations (C86, V21, W15, and M18) in a regional Unified Model (UM RAL3.2) configuration with CASIM cloud microphysics and GLOMAP-mode aerosols. The simulations are compared with observations from the CAPRICORN-2 campaign during January–February 2018, with a focus on shallow post-frontal and deep frontal cloud regimes.

## Notebook contents

| Notebook | Main analysis |
| --- | --- |
| `Ship_location_CAPRICORN2.ipynb` | Ship track and model-domain map |
| `Meteorology.ipynb` | Meteorological conditions and comparisons |
| `INP.ipynb` | INP concentration analysis and comparisons |
| `SSA_PMOA.ipynb` | Sea-spray and marine organic aerosol diagnostics |
| `EMCC_cloud_phase.ipynb` | Cloud phase classification visualization |
| `cloud_hydrometeor.ipynb` | Hydrometeor mass distributions |
| `LWP_IWP.ipynb` | Liquid and ice water path comparisons |
| `Radiosonde.ipynb` | Vertical temperature and humidity profiles |
| `SW_LW.ipynb` | Surface shortwave and longwave radiation comparisons |

## Data availability

The model-output datasets for the four configurations are available separately on Zenodo:

https://doi.org/10.5281/zenodo.20637823

These notebooks may also require CAPRICORN-2 observations and other external datasets (such as ERA5, MODIS, and NSIDC products), which are not included in this code repository. See the preprint's data availability statement for data sources.

## Using the notebooks

1. Download or clone this repository and download the required model outputs and observational datasets from their sources.
2. Open the notebooks in a Python environment with Jupyter support.
3. Review and update input paths and any file-specific variable names before running. The original analyses were developed using data paths on the Australian NCI Gadi system, so these paths will not work unchanged on other computers.
4. Run the relevant notebook cells in order to reproduce or adapt the analyses.

The notebooks are shared for transparency and reuse. They are not packaged as a fully automated, one-command reproduction workflow; successful execution depends on the input datasets, file structure, and installed Python packages.

## Citation

If you use this code in research, please cite the associated preprint: https://doi.org/10.5194/egusphere-2026-3541

For the corresponding model data, please also cite the Zenodo record: https://doi.org/10.5281/zenodo.20637823
