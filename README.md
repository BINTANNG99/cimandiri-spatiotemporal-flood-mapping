# Spatio-Temporal Flood Mapping and Analysis in the Cimandiri Watershed

A Sentinel-1 SAR backscatter thresholding approach using Otsu's algorithm and ESA WorldCover integration for flood mapping in the Cimandiri Watershed, Sukabumi.

## Project Status

**NEEDS_REVISION**

The main workflow is available, including data acquisition, change detection, thresholding, land-cover masking, flood-area estimation, visualization, and GeoTIFF export. However, sequential execution may fail because `binary_img_post` is referenced before it is initialized in several post-processing cells. The current raster alignment also relies on manual resizing and cropping.

## Objectives

- Compare Sentinel-1 SAR observations before and after the December 2024 flood event.
- Identify candidate flood-affected pixels using Otsu thresholding.
- Remove permanent water bodies using ESA WorldCover.
- Estimate the detected flood area in hectares.
- Export the final binary map as a GeoTIFF.

## Workflow

1. Define the Cimandiri Watershed as the area of interest.
2. Retrieve Sentinel-1 GRD imagery through Google Earth Engine.
3. Filter imagery by acquisition date, IW mode, ascending orbit, and VV/VH polarization.
4. Create median composites for the pre-flood and post-flood periods.
5. Apply focal-mean smoothing to reduce radar speckle.
6. Export Sentinel-1 and ESA WorldCover rasters to Google Drive.
7. Read the VH band and calculate multitemporal backscatter change.
8. Calculate an Otsu threshold and create a binary flood-candidate raster.
9. Mask permanent water bodies using ESA WorldCover class 80.
10. Estimate flood area and export the result as a GeoTIFF.

## Observation Periods

- Pre-flood: 20 November–1 December 2024.
- Post-flood: 1–9 December 2024.

## Technologies

- Python
- Google Colab
- Google Earth Engine
- Geemap
- Rasterio
- GeoPandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-image

## Repository Structure

```text
project-root/
├── .gitignore
├── README.md
├── requirements.txt
└── notebook/
    └── flood_mapping.ipynb
```

## Installation

```bash
pip install -r requirements.txt
```

## Required Data

The datasets are not included in this repository. Prepare the following files in Google Drive:

```text
DATA_PERCOBAAN/
├── Polygon_DAS_Cimandiri.shp
├── Polygon_DAS_Cimandiri.shx
├── Polygon_DAS_Cimandiri.dbf
├── Polygon_DAS_Cimandiri.prj
├── Image_S1_Before_Cimandiri.tif
├── Image_S1_After_Cimandiri.tif
└── Image_LC_ESA_Cimandiri.tif
```

Additional shapefile components such as `.cpg` or `.qmd` should also be included when available.

## Configuration

Replace the Google Cloud project placeholder:

```python
ee.Initialize(project='your-google-cloud-project-id')
```

Update `/content/drive/MyDrive/DATA_PERCOBAAN/` if the input data is stored in another Google Drive folder.

## Usage

1. Open `notebook/flood_mapping.ipynb` in Google Colab.
2. Mount Google Drive.
3. Authenticate Google Earth Engine.
4. Configure the Google Cloud project ID and input paths.
5. Verify that all raster and shapefile components are available.
6. Run the notebook cells in order.

## Known Issues

- `binary_img_post` is referenced before initialization in the experimental resize and crop cells.
- The Sentinel-1 raster and ESA WorldCover mask are not yet aligned through a consistent CRS, transform, extent, and resolution workflow.
- Manual resizing to `1000 × 1000` and array cropping may alter the spatial correspondence between pixels.
- The notebook must be revised and rerun from top to bottom before it can be considered finished.

## Expected Outputs

- Pre-flood and post-flood Sentinel-1 visualizations.
- Backscatter-change raster and histogram.
- Otsu threshold value.
- Binary flood-candidate map.
- Permanent-water-masked flood map.
- Flood-area estimate in hectares.
- GeoTIFF flood-mapping output.

## Merged experiments

Related experiments from earlier repositories were consolidated here. Each is preserved with its full commit history on its own branch:

- [`merged/cimandiri-flood-analysis`](https://github.com/BINTANNG99/cimandiri-spatiotemporal-flood-mapping/tree/merged/cimandiri-flood-analysis), formerly `BINTANNG99/cimandiri-flood-analysis`
- [`merged/monitoring-banjir-sukabumi`](https://github.com/BINTANNG99/cimandiri-spatiotemporal-flood-mapping/tree/merged/monitoring-banjir-sukabumi), formerly `BINTANNG99/monitoring-banjir-sukabumi`
