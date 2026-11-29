# Burn severity methodology

[Project overview](../README.md) · [Portugal case study](proenca-a-nova.md)

1. For each date range, FiSeverity filters the harmonized Sentinel-2 Level-2A surface reflectance collection by date, study area, and scene cloud cover below 20%. It masks saturated or defective pixels, cloud shadows, medium- and high-probability clouds, and cirrus using Scene Classification Layer classes 1, 3, 8, 9, and 10. The script mosaics the filtered images and clips them to the study area. [Sentinel-2 data catalog](https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2_SR_HARMONIZED)
2. The script calculates the Normalized Burn Ratio (NBR) for each mosaic from the near-infrared band `B8` and shortwave-infrared band `B12`. The calculation is `(B8 - B12) / (B8 + B12)`.
3. FiSeverity subtracts post-fire NBR from pre-fire NBR and multiplies the difference by 1,000. It uses the scaled values in the classified display and exports the scaled continuous raster as GeoTIFF.

## Interpreting the outputs

- The map represents satellite-observed change. For decisions that depend on exact class areas, review the input imagery and compare results with official mapping or field observations.
- The chart and console summary use a requested analysis scale of 30 m. The GeoTIFF export requests 20 m. The map and area calculations use different threshold definitions, so pixels near class boundaries can be assigned differently.
- The Portugal case study compares an independent dNBR calculation with the official ICNF perimeter. The [changelog](../CHANGELOG.md) records the checks performed on the current scripts and the pending live Code Editor verification.
