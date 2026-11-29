# PPLT Shoreline Harvest Access: South County (browser map)

The full-size browser version of the shoreline harvest-access map, from Pawcatuck to North Kingstown, written for a general audience. It has an aerial base map with roads; colored areas for clams, seaweed, blue crab and rock crab; water depth; and open and closed shellfish water. Clicking the water gives the best public way in, with its route, and the locate button under the zoom buttons shows where you are. There are three tabs: **Shoreline access** (every public access place with parking), **My sites**, and **Closures**, which links to RIDEM's shellfish closures page and the 24-hour closure line. Everything loads from this folder. The only outside links are Google Maps, when someone clicks Directions, plus RIDEM, Connecticut and the data sources.

For phones, the Harvest Access app is the better fit: it adds GPS, a Nearby list and offline use. This version suits computers, big screens and embedding in a story map or web page.

## Put it online with GitHub Pages

1. Create a new **public** repository, for example `harvest-access-map`. Keep it separate from the phone app's repo.
2. Upload the contents of this folder (117 files, 44 MB), not the folder itself.
   - **Command line or GitHub Desktop:**
     ```
     cd harvest-access-map
     git init -b main
     git add .
     git commit -m "Harvest Access browser map"
     git remote add origin https://github.com/YOUR-ACCOUNT/harvest-access-map.git
     git push -u origin main
     ```
   - **In the browser:** choose *uploading an existing file* on the empty repo. The uploader takes 100 files at a time, so do two rounds: everything except `tiles` first (29 files), then the `tiles` folder (88 files). No file is over GitHub's 25 MB limit.
3. Open **Settings → Pages**, set Source to *Deploy from a branch*, pick `main` and `/ (root)`, and save.
4. In a minute or two it's live at `https://YOUR-ACCOUNT.github.io/harvest-access-map/`.

Keep the hidden `.nojekyll` file if you can; it tells GitHub to serve the files as they are. The site works without it.

## Embed it

- **ArcGIS StoryMaps:** add an *Embed* block and paste the Pages address.
- **Any web page:**
  ```html
  <iframe src="https://YOUR-ACCOUNT.github.io/harvest-access-map/" width="100%" height="760" style="border:0" allow="geolocation" title="PPLT Shoreline Harvest Access"></iframe>
  ```

The locate button needs `allow="geolocation"` on the iframe, as above. Browsers block location inside an embed that doesn't pass it through. When that happens, the button says so and links to the map in its own tab, where it works. The location stays on the visitor's device; the page never sends it anywhere.

## Sites

On claude.ai, "My sites" was a shared list that everyone with the page saw. GitHub has no shared list, so sites a visitor adds are saved in that visitor's browser only. To show PPLT's sites to everyone, list them in `data/sites.json` and commit:

```json
[
  {"name": "Bissel Cove", "lat": 41.5464, "lng": -71.4307, "note": "Park at the end of the road"},
  {"name": "Charlestown Breachway", "lat": 41.3605, "lng": -71.6408}
]
```

They show as the built-in list and as the only points on the map. Visitors can also import a KML or KMZ from Google My Maps, a Google Takeout CSV or GeoJSON from "My sites".

## What's in the folder

- `index.html`: the whole page: map, Shoreline access, My sites and Closures.
- `data/`: zones, depths, shellfish areas, shoreline ratings, the routing grid, the access inventory, beaches and built-in sites.
- `tiles/`: the leaf-off aerial map in sections (RIGIS March 2026, CT ECO 2023, USGS beyond both).
- `vendor/`: Leaflet, the TopoJSON client, JSZip and the two fonts.
- `icons/`: the browser tab icon.

## Notes

- Once Pages is on, anyone with the link can open it.
- Not for navigation. The map shows each shellfish area's usual status, not today's: the Closures tab sends people to RIDEM and the closure line before they harvest.
- Changes you commit show up within a few minutes; browsers can hold the old copy for up to 10.
