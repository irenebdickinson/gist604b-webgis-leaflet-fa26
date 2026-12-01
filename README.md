# [California Areas of Interest – Interactive Web Map"]

**Student:** Irene Dickinson
**Course:** GIST 604B – Open Source GIS
**Module:** [Module # – WebGIS & Full-Stack Orchestration]
**University of Arizona**

## Project Description
This interactive web map shows major California cities, rivers, and protected natural areas. It was built with HTML, CSS, JavaScript, and Leaflet using public-domain Natural Earth data. The map combines point, line, and polygon layers on OpenStreetMap and Esri basemaps, and it is published with GitHub Pages so anyone can explore it in a browser.

🗺️ **[View the live map](https://irenebdickinson.github.io/gist604b-webgis-leaflet-fa26/)**

## Tools and Technologies
- **Leaflet.js**: interactive web mapping library
- **HTML / CSS / JavaScript**: page structure, styling, and map logic
- **GeoJSON** (WGS84, EPSG:4326): spatial data format
- **Natural Earth**: public-domain source data
- **OpenStreetMap & Esri**: basemaps
- **Node.js / npm**: local development server
- **GitHub Pages**: hosting and publishing

## What I Did
- Sourced public-domain city, river, and protected-area data from Natural Earth and prepared it as GeoJSON in WGS84 (EPSG:4326)
- Built the web page with HTML and CSS and wrote the map logic in JavaScript with Leaflet
- Added OpenStreetMap and Esri basemaps and styled each layer for clear visual hierarchy
- Added interactive features [e.g. popups with city names and populations, a layer control to switch basemaps and toggle layers, a legend]
- Tested locally with an npm development server and published the map with GitHub Pages

## Map Layers
| Layer | Type | Description |
|-------|------|-------------|
| Major Cities | Point | Major California cities |
| Rivers | Line | Major rivers in California |
| Protected Natural Areas | Polygon | Parks and protected natural areas in California |

**Data source:** [Natural Earth](https://www.naturalearthdata.com/) (public domain)
**Basemaps:** © OpenStreetMap contributors, © Esri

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
├── css/                                    # Map and page styling
├── data/                                   # GeoJSON layers (WGS84)
│   ├── California_Populated_Places.geojson
│   ├── California_Protected_Areas.geojson
│   └── California_Rivers.geojson
├── js/
│   └── map.js                              # Leaflet map logic
├── index.html                              # Main web page
├── package.json                            # npm dependencies and scripts
├── package-lock.json                       # Locked dependency versions
└── README.md
```
