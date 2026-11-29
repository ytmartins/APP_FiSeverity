# FiSeverity

![FiSeverity demo showing the July 2020 wildfire analysis, map, and burn severity legend](assets/proenca-a-nova-demo.gif)

FiSeverity is a Google Earth Engine tool for mapping wildfire burn severity from Sentinel-2 satellite imagery. It compares imagery from before and after a fire to show where the landscape changed most, helping GIS analysts and land managers prioritize areas for closer review.

[Explore the Portugal case study](docs/proenca-a-nova.md) · [Run in Earth Engine](docs/earth-engine-quickstart.md) · [Review the method and limitations](docs/methodology.md)

## Wildfire case study in Portugal

![Two Sentinel-2 maps showing the July and August 2020 burn scar and the official ICNF fire perimeter](assets/proenca-a-nova-dnbr.png)

The Sardeiras de Baixo wildfire burned **5,592 hectares** across three municipalities in July 2020, according to Portugal’s conservation and forestry institute (ICNF). The maps above show an independent Sentinel-2 comparison with the official fire perimeter. The [case study](docs/proenca-a-nova.md) includes the original FiSeverity demo, the dates and area used in the analysis, and the comparison results. [ICNF fire report](https://fogos.icnf.pt/download/REE/2020_002/REE_2020_002.pdf)

## What FiSeverity produces

- A burn severity map and pre- and post-fire imagery layers for a user-drawn area.
- An area-by-class chart and a summary in hectares.
- Google Drive exports for the continuous dNBR raster (GeoTIFF) and the study area (KML).

The [methodology](docs/methodology.md) explains how FiSeverity calculates the Differenced Normalized Burn Ratio (dNBR) and what to consider when interpreting the map and the chart.

## Run the tool

Open the [Earth Engine quickstart](docs/earth-engine-quickstart.md) to set up your project, run the script, and export results. Use [the English script](API-EN.js) or [the Portuguese script](API-PT.js).

## Repository guide

| Location | Contents |
| --- | --- |
| [`docs/`](docs/) | Quickstart, Portugal case study, and methodology |
| [`examples/`](examples/) | Study area for the Portugal case study (GeoJSON) |
| [`assets/`](assets/) | Interface screenshot, demo recording, and case-study maps |
| [`presentations/`](presentations/) | Talks and original presentation materials |
| [`CHANGELOG.md`](CHANGELOG.md) | Script and documentation history |

Developed by Yuri Tomaz Martins. The scripts credit Tianjia Liu for the dark basemap styling and UN-SPIDER for reference material used in the legend and legacy cloud masking.
