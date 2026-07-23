# Flood Detection Analysis Using Sentinel-1 SAR with Otsu Thresholding and ESA WorldCover Masking
A case study of the Cimandiri Watershed, Sukabumi, using Sentinel-1 SAR imagery from 2024.

## Project Status
**NEEDS_REVISION**
The main workflow has been implemented, but the raster masking process still requires revision. Several cells perform manual resizing and cropping to handle dimension differences between the flood-detection raster and ESA WorldCover data. The spatial dimensions and alignment must be made consistent before this project can be considered finished.

## Overview
This project analyzes potential flood-affected areas in the Cimandiri Watershed using Sentinel-1 Synthetic Aperture Radar imagery. Images captured before and after the flood event are compared using VH backscatter. Otsu thresholding separates potential flooded and non-flooded pixels, while permanent water bodies from ESA WorldCover are masked from the detection result.

## Methods
- Sentinel-1 SAR image acquisition
- VH polarization
- Median composite
- Speckle smoothing
- Multitemporal image comparison
- Otsu thresholding
- Binary flood classification
- ESA WorldCover permanent-water masking
- Flood-area estimation
- Raster visualization

## Requirements
- Python
- Google Colab
- Google Earth Engine account
- Google Cloud project
- Input data stored in Google Drive
Install the Python dependencies with:
```bash
pip install -r requirements.txt
```

## Required Data
The dataset is not included in this repository. Prepare the following files:
```text
YOUR_DATA_FOLDER/
├── AOI_Cimandiri.shp
├── AOI_Cimandiri.shx
├── AOI_Cimandiri.dbf
├── AOI_Cimandiri.prj
├── S1_Before.tif
├── S1_After.tif
└── LandCover_ESA.tif
```
Place the data in:
```text
/content/drive/MyDrive/YOUR_DATA_FOLDER/
```
Replace `YOUR_DATA_FOLDER` with the folder name in your Google Drive. Replace `YOUR_GOOGLE_CLOUD_PROJECT_ID` in the notebook with your Google Cloud project ID.

## Usage
1. Open `Analisis_Banjir_S1.ipynb` in Google Colab.
2. Upload the required data to Google Drive.
3. Replace the data-folder and Google Cloud project placeholders.
4. Authenticate Google Earth Engine.
5. Run the notebook cells in order.

## Known Issue
The ESA WorldCover mask and flood-detection raster may have different dimensions. The current notebook uses manual resizing and cropping, so the spatial resolution, extent, coordinate reference system, and raster alignment still need to be synchronized.
