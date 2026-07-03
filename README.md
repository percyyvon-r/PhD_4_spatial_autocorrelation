# Spatial Autocorrelation Study

This repository contains code, data, and notebooks for studying spatial autocorrelation in land surface temperature (LST) and SUHII data across different grid resolutions.

## Repository structure

- `data/`
  - `csv/`
  - `dbf/`
  - `raster/`
  - `shapefile/`
- `notebook/`
  - `scale_spatial_autocorrelation.ipynb`
  - `scripts/`
- `output/`
  - `figures/`
  - `tables/`
- `scripts/`
- `requirements.txt`

## Setup

1. Create a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Install ArcGIS Pro / ArcPy support:

- This project uses `arcpy` for geospatial processing.
- `arcpy` is typically available through ArcGIS Pro or ArcGIS Desktop Python environments.

## Usage

- Open `notebook/scale_spatial_autocorrelation.ipynb` in Jupyter Lab or Jupyter Notebook.
- Review the `notebook/scripts/` and root `scripts/` files for geospatial data preparation and analysis steps.

## Workflow

1. Create spatial fishnet grids at 210 m through 1260 m resolution using ArcPy.
2. Compute zonal statistics from LST rasters by fishnet grid using `ZonalStatisticsAsTable`.
3. Join the resulting `.dbf` tables to matching fishnet shapefiles using common `Id` fields.
4. Select land-only features by intersecting grid cells with the study area boundary and marking them with an `aoi` field.
5. Explore and analyze scale-dependent spatial autocorrelation in the notebook.

## Notes

- The project uses spatial data stored in `data/` and outputs results to `output/`.
- The `.venv` directory is excluded from version control.

## License

This repository does not include a license file. Add one if you intend to share or publish the code.
