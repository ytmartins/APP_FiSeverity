# Sardeiras de Baixo wildfire, Portugal

[Project overview](../README.md) · [Earth Engine quickstart](earth-engine-quickstart.md) · [Methodology](methodology.md)

The Sardeiras de Baixo wildfire started in Oleiros on 25 July 2020, spread to Sertã and Proença-a-Nova, and was extinguished on 29 July. Portugal's conservation and forestry institute (ICNF) reported **5,592 ha** burned across the three municipalities, including **466 ha** in Proença-a-Nova. The ICNF figures describe the reported fire extent. Use the Copernicus delineation to compare the location and shape of the burn scar. [ICNF report, sections 2 and 2.10](https://fogos.icnf.pt/download/REE/2020_002/REE_2020_002.pdf) · [Copernicus emergency mapping](https://mapping.emergency.copernicus.eu/activations/EMSR448/)

## Reproduce the workflow

1. **Locate the area.** Zoom to the area north of Proença-a-Nova. To center the app there directly, replace the `mapPanel.setCenter(...)` line in your copy with `mapPanel.setCenter(-7.94, 39.825, 12);` and click the Code Editor toolbar **Run**.
2. **Draw the area of interest.** Select **Draw** (**Desenhar**), trace the rectangle, and double-click to finish. The southwest corner is **39.750° N, 8.030° W**, and the northeast corner is **39.900° N, 7.850° W**. The [GeoJSON](../examples/proenca-a-nova-aoi.geojson) provides all four corners in longitude–latitude order. The rectangle covers the reported perimeter and surrounding land for comparison.
3. **Enter four dates** in `YYYY-MM-DD` format. Use the original demo for your first run. Draw the area again before running the second scenario if the first run cleared it.

   | Scenario | Pre-Fire start | Pre-Fire end | Post-Fire start | Post-Fire end |
   |---|---|---|---|---|
   | Reproduce the archived GIF | `2020-07-15` | `2020-07-20` | `2020-07-25` | `2020-07-30` |
   | Compare a scene acquired after extinguishment | `2020-07-15` | `2020-07-20` | `2020-07-30` | `2020-08-09` |

4. **Run and compare.** Click **Run** inside FiSeverity. In the map's layer list, inspect the Sentinel-2 imagery and the classified dNBR layer. Use the legend and chart to interpret the result, then compare the scar's location and shape with the Copernicus map.

The GIF's second date range begins on the ignition date and includes the Sentinel-2 acquisition of 28 July. The second scenario allows the acquisition of 2 August, after extinguishment. Earth Engine excludes the end date of each range. If either range contains no usable scenes, extend that range while keeping the first window before ignition and the second aligned with the scenario. [Earth Engine date filtering](https://developers.google.com/earth-engine/apidocs/ee-imagecollection-filterdate)

## Independent Sentinel-2 comparison

A separate 20 m calculation used Sentinel-2 bands B8 and B12 from tile `29TNE`, scene classification masking, and the ICNF perimeter for ANEPC occurrence `2020050017687`. Using 18 July as the baseline, median dNBR inside the perimeter was **0.677 on 28 July** and **0.719 on 2 August**, compared with **0.002 outside** on both dates. The figure shows continuous dNBR from that separate calculation. [Earth Search Sentinel-2 data](https://github.com/Element84/earth-search/blob/main/docs/collections/sentinel-2-l2a.md) · [ICNF 2020 burned-area layer](https://sigservices.icnf.pt/server/rest/services/BDG/areas_ardidas/MapServer/0)

![Two Sentinel-2 dNBR maps showing the July and August burn scar overlaid with the ICNF perimeter](../assets/proenca-a-nova-dnbr.png)

## Original FiSeverity demo

The archived recording shows the inputs, map, and burn severity legend for the July scenario.

![Original FiSeverity recording of the July 2020 scenario in Earth Engine](../assets/proenca-a-nova-demo.gif)
