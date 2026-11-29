# Run FiSeverity in Google Earth Engine

[Project overview](../README.md) · [Portugal case study](proenca-a-nova.md)

You need a Google account with access to a registered Google Cloud project with the Earth Engine API enabled. [Earth Engine access setup](https://developers.google.com/earth-engine/guides/access)

1. Open the [Earth Engine Code Editor](https://code.earthengine.google.com/), sign in, and select your registered Cloud project.
2. Open the [English script](../API-EN.js) or the [Portuguese script](../API-PT.js) on GitHub. Use **Copy raw file** to copy the complete script.
3. In the Code Editor’s **Scripts** tab, create a new file in a repository under **Owner**. Paste the script into the editor, save it as `FiSeverity`, and click **Run** in the Code Editor toolbar. [Code Editor guide](https://developers.google.com/earth-engine/guides/playground)
4. In the FiSeverity panel, click **Draw** (**Desenhar** in Portuguese), outline the study area, and double-click to finish. Enter the pre- and post-fire date ranges in `YYYY-MM-DD` format. Earth Engine includes the start date and excludes the end date. [Earth Engine date filtering](https://developers.google.com/earth-engine/apidocs/ee-imagecollection-filterdate)
5. Click **Run** (**Executar** in Portuguese) inside FiSeverity. Use the map’s layer list to inspect the imagery and classified dNBR. The [Portugal case study](proenca-a-nova.md) provides sample coordinates and dates.

## Export results

In the Code Editor’s **Tasks** tab, start the exports you need. Both save to Google Drive.

| Task | Output |
| --- | --- |
| `Export_dNBR` | GeoTIFF with continuous dNBR values scaled by 1,000, at a requested 20 m export scale |
| `Export_AOI` | KML with the study-area boundary you drew |

## Troubleshooting

**The dark basemap module fails to load.** Request read access to `users/yurigaufrrj/packages:darkMap.js` or switch to the built-in hybrid basemap in your copy. Delete the line beginning `var baseMap = require(` and replace both occurrences of `mapPanel.setOptions("Dark", { Dark: baseMap.darkTheme });` with `mapPanel.setOptions("HYBRID");`. Save the script and click **Run** in the Code Editor toolbar. [Earth Engine basemap options](https://developers.google.com/earth-engine/apidocs/ui-map-setoptions)

**A date range contains no usable imagery.** Widen the affected range while keeping it on the appropriate side of the event. Scene coverage and clouds can limit the available imagery.

**A second run requires a new drawing.** FiSeverity clears the editable geometry after processing. Select **Draw** again to enter the study area.
