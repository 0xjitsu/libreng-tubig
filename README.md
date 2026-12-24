<div align="center">

# 💧 Libreng Tubig · Free water, toilets and shade

**A free map of Metro Manila showing drinking water, public toilets and covered shelters for commuters, walkers and delivery riders.**


[![Open the live app](https://img.shields.io/badge/open-live_map-2f81f7?style=for-the-badge&labelColor=0d1117)](https://libreng-tubig.vercel.app)
<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square&labelColor=0d1117)](LICENSE)
[![Data](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&labelColor=0d1117)](https://www.openstreetmap.org)
[![Map](https://img.shields.io/badge/MapLibre_GL-396CB2?style=flat-square&labelColor=0d1117)](https://maplibre.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&labelColor=0d1117)](https://vitejs.dev)
[![Public good](https://img.shields.io/badge/public--good-0b7d70?style=flat-square&labelColor=0d1117)](#-how-to-use)
[![English and Tagalog](https://img.shields.io/badge/EN_%2F_Tagalog-f0a500?style=flat-square&labelColor=0d1117)](#-how-to-use)

[▶️ Preview](#preview) · [📸 Screenshots](#-screenshots) · [🚀 How to Use](#-how-to-use) · [🤖 For AI Agents](#-for-ai-agents)

</div>

<a id="preview"></a>

## ▶️ Preview

<div align="center">

<img src="docs/media/showcase.gif" width="800" alt="Animated tour of the Libreng Tubig map: water, toilet and shelter layers, filters and spot details.">

</div>

## 📸 Screenshots

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/media/desktop.jpg" alt="The Libreng Tubig map of Metro Manila with clustered water, toilet and shelter pins and the layers panel."></td>
    <td align="center" width="50%"><img src="docs/media/mobile.jpg" width="240" alt="Libreng Tubig on a phone."></td>
  </tr>
  <tr>
    <td align="center"><b>🗺️ Find water, toilets, shade</b><br><sub>Three toggleable layers with clustering and a legend.</sub></td>
    <td align="center"><b>📱 Handy on the street</b><br><sub>Use your location to find the nearest spot, with directions.</sub></td>
  </tr>
</table>

---

## Libreng Tubig

**Free water, toilets and shade.** A free, public-good map of Metro Manila showing drinking water, public toilets and covered shelters, for commuters, walkers and delivery riders. Live at https://libreng-tubig.vercel.app

- MapLibre GL map with three toggleable layers (water, toilets, shelter), clustering and a legend
- Popups with name, fee, opening hours, wheelchair, access, changing table, unisex/male/female, bottle refill, covered, plus **Directions** and **Edit on OpenStreetMap**
- Filters: free only (`fee=no` or unknown), wheelchair accessible, open now (hides only spots whose `opening_hours` parse as closed; unparseable hours count as unknown)
- "Use my location": nearest water, toilet and shelter with distance and walking time. **This is straight-line distance (walking time assumes about 80 m/min), not a routed walk.** A clear message is shown when location is denied
- "Add a missing spot" opens the OpenStreetMap editor at the current map view
- English / Tagalog toggle
- No API keys, no paid services, no runtime Overpass calls

## Data

- Source: [OpenStreetMap](https://www.openstreetmap.org) via the [Overpass API](https://overpass-api.de), prebaked into static GeoJSON in `public/data/` (`water`, `toilets`, `shelter`, plus `meta.json`).
- Tags: `amenity=drinking_water`, `amenity=water_point`, any other feature with `drinking_water=yes`, `amenity=toilets`, `amenity=shelter`. Nodes, ways and relations are included (as their centre point).
- Water is split in the app (`src/classify.ts`): **Public water tap** is `amenity=drinking_water` with no `fee=yes`, no `access=customers|permit` and no refill-shop-style name. Everything else (restaurants, shops, offices, `water_point`, paid, customers-only, refill stations) is **Refill or ask inside**, hidden by default. Spots with `access=private|no` are never shown. The name heuristic is a guess; fix wrong ones in OSM.
- Area: a **bounding box** around the National Capital Region (`14.35,120.90` to `14.78,121.15`), not the exact admin boundary, so a few spots just outside the NCR border (e.g. in Rizal or Cavite) may appear. The box is defined in `scripts/lib.mjs`.
- Fetch date: shown in the page footer and stored in `public/data/meta.json`. Current data was fetched **2026-11-02**.

### Refresh the data

```sh
npm run fetch-data     # node scripts/fetch-osm.mjs; retries and rotates Overpass mirrors
npm run build && npm run smoke
git add public/data && git commit -m "Refresh OSM data"
```

## Attribution and licences

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [ODbL](https://opendatacommons.org/licenses/odbl/). The GeoJSON in `public/data/` is a derived database and stays under ODbL.
- Base map tiles and style: [OpenFreeMap](https://openfreemap.org) (free, no key; map data from OpenStreetMap, schema by OpenMapTiles). Please respect their [terms](https://openfreemap.org/tos/) and keep the attribution.
- Code: MIT (see `LICENSE`).

## Development

```sh
npm install
npm run dev        # Vite dev server
npm run lint       # tsc type-check + syntax checks of scripts
npm run build      # type-check + vite build -> dist/
npm run smoke      # validates dist/: OG/Twitter tags, preview.mp4 (<5 MB, MP4/H.264), GeoJSON (valid, non-empty, inside NCR bbox)
scripts/check-live.sh https://libreng-tubig.vercel.app   # same tag/video checks against a deployed URL
```

Deployed on Vercel as a static site (`vercel.json`: `outputDirectory: dist`, `buildCommand: npm run build`).

### Link-preview video

`public/og/preview.mp4` (1200×630, H.264, 7 s, ~1 MB) and `public/og/preview.png` are rendered from the real app by `scripts/render-preview.mjs` (headless Chromium + ffmpeg; it uses `playwright-core` and `CHROME_PATH` or `/usr/bin/chromium`). Re-render after visual changes with `npm run build && node scripts/render-preview.mjs`. `public/og/player.html` is the Twitter player page. The preview tags use the absolute base `https://libreng-tubig.vercel.app` in `index.html`.

## Add a missing spot

Open **Add a missing spot** in the app (or go to https://www.openstreetmap.org/edit), click *Add point*, choose the preset *Drinking water*, *Toilets* or *Shelter*, fill in what you know (`fee`, `opening_hours`, `wheelchair`) and save. New spots appear here after the next data refresh.

## Limitations

- **OSM coverage has gaps**: absence of a pin does not mean there is no fountain, toilet or shelter nearby.
- **Water potability is not verified.** `drinking_water=yes` and the `drinking_water` amenity are community-tagged; check signage, and when unsure, treat the water as non-potable.
- **Opening hours may be stale**, and the "open now" filter understands only simple `opening_hours` values (day ranges, times, `off`, `24/7`), evaluated in Manila time. Anything else is "unknown" and stays visible.
- Many toilets and shelters have no name or no fee/access tags; "free only" keeps unknown-fee spots.
- Distances are straight-line, not routes.
- Data is a static snapshot, not live.

## Support

Donate: https://github.com/sponsors/0xjitsu <!-- TODO: placeholder until the account is chosen. In the app, set DONATE_URL in src/main.ts to an empty string to hide the link. -->

## License

MIT

## 🚀 How to Use

### ⚡ Quick Start

```bash
git clone https://github.com/0xjitsu/libreng-tubig.git
cd libreng-tubig
npm install
npm run dev        # Vite dev server
```
Or just open the live map: https://libreng-tubig.vercel.app

### 🧭 Workflows

1. 🧭 **Move around the map** and toggle the water, toilets and shelter layers.
2. 🚰 **Filter** for known free spots, wheelchair accessible spots, or spots open now.
3. 📍 **Tap a pin** for details (fee, hours, wheelchair, bottle refill) plus **Directions** and **Edit on OpenStreetMap**.
4. ➕ **Add a missing spot** to open the OpenStreetMap editor at the current view.

## 🤖 For AI Agents

- Start with this README, especially **Data**, **Attribution and licences** and **Limitations**.
- Static GeoJSON lives in `public/data/`; refresh it with `npm run fetch-data` (see **Refresh the data**). The GeoJSON is ODbL.
- Checks: `npm run lint`, `npm run build`, `npm run smoke`.
- README media lives in `docs/media/` (showcase GIF and screenshots).

<div align="center">

**Free water, toilets and shade, mapped. 💧**

Made by [Berna Misa](https://github.com/0xjitsu)

</div>
