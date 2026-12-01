# [California Areas of Interest – Interactive Web Map"]

**Student:** Irene Dickinson
**Course:** GIST 604B – Open Source GIS
**Module:** 6 –  WebGIS & Full-Stack Orchestration
**University of Arizona**

## Project Description
This project is an interactive web map built with HTML, CSS, JavaScript, and Leaflet. It shows [what the map is about, e.g. trails, water features, and protected areas in ___] using point, line, and polygon GeoJSON layers. The finished map is published with GitHub Pages so anyone can explore it in a browser.

## Tools and Technologies
- **Leaflet.js**: interactive web mapping library
- **HTML / CSS / JavaScript**: page structure, styling, and map logic
- **GeoJSON** (WGS84, EPSG:4326): spatial data format
- **Node.js / npm**: dependency management and local development server
- **GitHub Pages**: hosting and publishing
- [Basemap provider, e.g. OpenStreetMap]

## What I Did
- Prepared point, line, and polygon datasets and converted them to GeoJSON in WGS84 (EPSG:4326)
- Built a web map page with HTML and CSS and wrote the map logic in JavaScript with Leaflet
- Added a basemap and styled the GeoJSON layers [describe: custom colors, marker icons, line weights]
- Added interactive features [e.g. popups showing attribute data, a layer control to toggle layers, a legend]
- Tested locally with an npm development server and published the map with GitHub Pages

## Map Layers
| Layer | Type | Description |
|-------|------|-------------|
| [Layer name] | Point | [What it shows] |
| [Layer name] | Line | [What it shows] |
| [Layer name] | Polygon | [What it shows] |

## How to View / Run

**Live map:** https://irenebdickinson.github.io/gist604b-webgis-leaflet-fa26/

**Run locally:**
1. Install [Node.js](https://nodejs.org).
2. Clone the repository:
   ```bash
   git clone https://github.com/irenebdickinson/gist604b-webgis-leaflet-fa26.git
   cd gist604b-webgis-leaflet-fa26
   ```
3. Install dependencies and start the server:
   ```bash
   npm install
   npm start
   ```
4. Open http://localhost:8080 in your browser.

## Repository Structure
```
.
├── data/                       # GeoJSON layers (WGS84)
│   ├── [points].geojson
│   ├── [lines].geojson
│   └── [polygons].geojson
├── js/
│   └── [main].js               # Leaflet map logic
├── css/
│   └── [style].css             # Map and page styling
├── index.html                  # Main web page
├── package.json                # npm dependencies and scripts
├── package-lock.json           # Locked dependency versions
├── .gitignore
└── README.md
```
