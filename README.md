# Bangkok floods 2026

**Where the water stayed after the heavy rain of September 2026, and why: the flood defences, not the height of the land and not the rain.**

Two 3D pages of the water that stood in and around Bangkok after the rain of 24 to 28 September 2026, built from Sentinel-1 satellite radar, bare-earth heights and four rain datasets: one as 3D terrain with two street-level views, one on a 3D globe.

- **3D terrain and street views:** https://likrentai.github.io/bkflood/
- **3D globe:** https://likrentai.github.io/bkflood/cesium.html
- **Case study:** https://likrentai.github.io/bkflood/case-study.html ([PDF](docs/case-study.pdf))

![2 October 2026: standing water east of the King's dike, on the 3D globe](docs/images/cs_lead.jpg)

## What we found

Height alone does not explain where the water stayed: open land 2.5 to 3 m above sea level flooded most often (18%), and the lowest land flooded less. At the same height (0 to 3 m), eastern Bangkok flooded 13.4% of its open land and western Bangkok 0.2%. The east did get a little more rain (6 to 31% more, depending on the source), but where both sides had the same rain the gap stays (east 11.5 to 14.1%, west 0.0 to 0.2%). The line that decided is the King's dike: within 5 km of it, 4.0% of the open land outside flooded against 0.9% inside, with the same rain, and further out into the floodway the share rises to 23 to 28% while the ground gets higher. Details and limits are in the case study.

## How it is built

| Notebook | What it does |
|---|---|
| 00feasibilitycheck | Finds the radar passes over Bangkok, the hourly rain and how flat the city is. |
| 01s1downloadandflood | Downloads every Sentinel-1 pass from 1 September to 20 October 2026 and maps new water on open land. |
| 02floodcleanandelevation | Removes rivers, ponds and specks; adds land cover, bare-earth height and districts; compares flooding with height, and east with west. |
| 03webdata | Makes the files for the pages: heights, ground picture, water timing, rain and labels. |
| 04streetdata | Builds the two street-level spots (Min Buri, Bang Kapi): ground, buildings with heights, the illustrated street water. |
| 05streetcontext | Adds building use, roads, canals, landmarks and named areas to the street views. |
| 06rainanddike | Checks the rain from four sources, traces the King's dike and compares the two sides. |
| 07casestudy | Redraws the case study charts. |

The 3D terrain page (docs/index.html, also docs/floodmap.html) uses deck.gl with a TerrainLayer for the ground. The globe (docs/cesium.html) uses CesiumJS 1.146 with the project's own heights; its Cesium ion token only works on likrentai.github.io and localhost:8000, so paste your own token to run it elsewhere (without one it falls back to Esri World Imagery).

To run the notebooks: create a Python 3 virtual environment and `pip install -r requirements.txt`. The downloads (radar, land cover, FABDEM tiles, building heights, Overture extracts, rain) are not in this repository; each notebook says where its inputs come from and caches them in data/. To view the pages locally, run `python -m http.server 8000` inside docs and open http://localhost:8000/.

## Data and credits

- **Radar:** Copernicus Sentinel-1 data 2026, radiometric terrain corrected (sentinel-1-rtc), via Microsoft Planetary Computer.
- **Land cover:** ESA WorldCover 2021, CC BY 4.0.
- **Bare-earth heights:** FABDEM V1-2, University of Bristol and Fathom, CC BY-NC-SA 4.0.
- **Rain:** Open-Meteo (ERA5 from the Copernicus Climate Change Service; ECMWF IFS); CHIRPS v3 daily, Climate Hazards Center, UC Santa Barbara.
- **Boundaries:** geoBoundaries.
- **Buildings, roads, canals and places:** Overture Maps Foundation (including OpenStreetMap contributors, ODbL).
- **Building heights:** GHS-BUILT-H 2018, European Commission Joint Research Centre, CC BY 4.0.
- **Globe imagery:** Bing Maps via Cesium ion.
- **King's dike route:** Bangkok Metropolitan Administration, Drainage and Sewerage Department, flood prevention plan 2024 (2567); purpose: Royal Development Projects Board.
- **Event reports and background:** Nation Thailand, Bangkok Post, The Star, JICA, UNESCAP.

This is an independent project, not affiliated with or endorsed by any of the sources.

## Licence

Code (notebooks and the HTML pages): MIT, see LICENSE. The processed data in docs/data are derived from the sources above and remain under their terms; the heights (terrain.png and the street ground files) are derived from FABDEM and so are for non-commercial use (CC BY-NC-SA 4.0). Fonts in docs/fonts (Bricolage Grotesque, Newsreader): SIL Open Font License.

Lik Ren Tai, December 2026
