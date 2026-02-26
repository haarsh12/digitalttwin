# Raster Data Files

This directory contains large raster files that are not included in the Git repository due to size constraints.

## Required Files:
- `B04.jp2` - Sentinel-2 Band 4 (Red) imagery
- `B08.jp2` - Sentinel-2 Band 8 (NIR) imagery  
- `N23E072.hgt` - SRTM Digital Elevation Model data

## How to obtain these files:

### Sentinel-2 Imagery (B04.jp2, B08.jp2):
1. Visit [Copernicus Open Access Hub](https://scihub.copernicus.eu/)
2. Search for Sentinel-2 imagery for your area of interest
3. Download the required bands (B04 and B08)

### SRTM DEM Data (N23E072.hgt):
1. Visit [USGS Earth Explorer](https://earthexplorer.usgs.gov/)
2. Search for SRTM 1 Arc-Second Global data
3. Download the tile covering your area (N23E072)

## Alternative: Download from project maintainer
Contact the project maintainer for access to the specific raster files used in this project.

## File Placement:
Place all downloaded files directly in this `rasters/` directory.
