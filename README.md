# DeckWeather in the browser

**Open: https://crabminou.github.io/deckweather-web/**

DeckWeather is a radar and model-forecast viewer (HRRR, RRFS, RAP, GFS, ECMWF, ICON, NBM; radar, satellite,
alerts, point forecasts, soundings, marine). This repository holds only the built web version (a Godot 4.7
WebAssembly export) that GitHub Pages serves; the app's source is not here.

Works in current Chrome, Edge and Firefox, and Safari 16.4+ (WebGL 2 required). The web version is
single-threaded, so loading a model frame pauses the page briefly; the desktop/Steam Deck app decodes in the
background.

## Not available in the browser

- **NDBC buoys**: www.ndbc.noaa.gov does not allow cross-origin requests, so a web page cannot read it.
  Tide stations (NOAA CO-OPS) still load.
- **RRFS model**: its files come from NOAA NOMADS (nomads.ncep.noaa.gov), which does not allow cross-origin
  requests either. The RRFS chip is greyed out and says why.
- Downloaded model data is not kept between visits (only small answers are cached in the browser's storage).

## Data and attribution

- Map tiles © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL).
- Weather data by [Open-Meteo.com](https://open-meteo.com/), licensed
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); includes DWD ICON (Deutscher Wetterdienst) data
  served through Open-Meteo's open data on AWS.
- NOAA / National Weather Service: HRRR, RAP, GFS, NBM (NOAA Open Data Dissemination on AWS), NEXRAD Level III
  (Unidata), GOES imagery (via NASA GIBS), NWS alerts and zone forecasts (api.weather.gov), SPC outlooks and
  mesoscale discussions, CO-OPS tide predictions. US government works, public domain.
- Radar tiles and NEXRAD listings from the Iowa Environmental Mesonet (Iowa State University).
- ECMWF open data, © ECMWF, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Font: IBM Plex Mono, © IBM Corp., [SIL Open Font License 1.1](https://openfontlicense.org/) (`OFL.txt`).
  Symbol fallback (web only): subsets of DejaVu Sans (Bitstream Vera licence) and Noto Sans Symbols 2
  (© The Noto Project Authors, OFL 1.1), renamed "DW Symbols" (`DejaVu-LICENSE.txt`, `OFL-NotoSansSymbols2.txt`).
- Engine: [Godot Engine](https://godotengine.org/) (MIT): `GODOT-LICENSE.txt`, third-party notices in
  `GODOT-COPYRIGHT.txt`.

`build.txt` names the build. Each update is one new commit on `main`.
