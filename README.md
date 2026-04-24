# Assignment: Web Mapping with Leaflet
## Worth: 60 Points

## Overview

**Leaflet** is the most widely used open-source JavaScript library for interactive web maps. Unlike desktop GIS (QGIS) or server-side tools (PostGIS, GeoServer), Leaflet runs entirely in the user's web browser — it renders map tiles, handles pan/zoom interactions, and displays data layers using JavaScript and HTML.

In this assignment you will build a complete three-tier GIS web application:

```
PostGIS (spatial database)
    ↓  spatial data
GeoServer (OGC web services — WMS)
    ↓  map images over HTTP
Leaflet (browser-side JavaScript map)
    ↓  interactive map in the user's browser
```

All three tiers run together in Docker containers coordinated by `docker compose`.

## Prerequisites

Before starting this assignment, the following must be complete:

- **PostGIS** running in Docker with the `arizona` OSM database (from Assignment 5-1)
- **GeoServer** running at `http://localhost:8280/geoserver` (from Assignment 6-0)
- **GeoServer workspace `osm`** with layers and an `osm:osm` Layer Group (from Assignment 6-2)
- **Docker network `gist415`** created
- Basic familiarity with HTML and JavaScript (links and examples are provided below)

> **If prerequisites are not met:** See [INITIALIZING.md](INITIALIZING.md) for setup instructions.

## Deliverables

Submit a Pull Request from a branch named `leaflet` → `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `screenshot-getting-started.png` | 10 pts | Browser screenshot of the customized `getting-started.html` |
| `docker-compose.yml` | 10 pts | Updated compose file with `leaflet` service added |
| `geoserver.html` | 20 pts | New HTML page showing your GeoServer WMS layer in Leaflet |
| `Dockerfile` | 10 pts | Updated Dockerfile that copies `geoserver.html` into the image |
| `docker-compose-geoserver-screenshot.png` | 10 pts | Browser screenshot showing the WMS layer served via docker compose |

---

## Assignment

### Step 1 — Getting Started with Leaflet

Read the Leaflet quick-start guide: [leafletjs.com/examples/quick-start/](https://leafletjs.com/examples/quick-start/)

A starter file is already included in this repository: [getting-started.html](getting-started.html)

Open it directly in your local browser (just double-click the file) and confirm you see an interactive map.

### Step 2 — Run Leaflet in Docker

A [Dockerfile](Dockerfile) is included that adds `getting-started.html` to an **nginx** web server. Nginx is a lightweight HTTP server — it serves your HTML files to the browser the same way a real web server would. This is how you move from "local file" to "proper web application."

Build the Docker image (replace `your_username` with your actual Docker Hub username):

```
docker build . -t your_username/leaflet-intro
```

Run the container, forwarding nginx's port 80 to port 8880 on your machine:

```
docker run -p 8880:80 --rm --name leaflet-intro your_username/leaflet-intro
```

Open [http://localhost:8880/getting-started.html](http://localhost:8880/getting-started.html) in your browser. You should see the same interactive map.

> **Why not just open the HTML file directly?** When we later add the GeoServer WMS layer, the browser's same-origin security policy requires requests to come from a proper HTTP server. Serving through nginx/Docker avoids these issues.

> **Important:** Any time you change `getting-started.html`, you must rebuild the Docker image and restart the container for the changes to take effect. Docker packages a snapshot of your files at build time.

### Step 3 — Customize the Map Location

The starter map is centered on Hawaii. Change the starting location to **Tucson, Arizona** (or any place you choose).

In `getting-started.html`, find the map initialization line:

```javascript
var map = new L.Map('map', { center: new L.LatLng(21.38, -157.8), zoom: 6, ... });
```

Update the coordinates. Tucson is approximately `32.22, -110.97`. Choose an appropriate zoom level (10–12 works well for a city view).

Rebuild and restart the container:

```
docker build . -t your_username/leaflet-intro
docker run -p 8880:80 --rm --name leaflet-intro your_username/leaflet-intro
```

Open [http://localhost:8880/getting-started.html](http://localhost:8880/getting-started.html) and verify the map opens centered on your chosen location.

**Deliverable:** Take a screenshot of the browser showing the customized map. Name it `screenshot-getting-started.png`.

### Step 4 — Add a GeoServer WMS Layer

Read the Leaflet WMS tutorial: [leafletjs.com/examples/wms/wms.html](https://leafletjs.com/examples/wms/wms.html)

#### 4a. Migrate Your docker-compose.yml

In this assignment we add a third container (`leaflet`) to the compose stack alongside PostGIS and GeoServer.

First, stop any containers from the previous assignment:

```
docker compose down
```

(Run this from the directory containing your previous `docker-compose.yml`, or use Docker Desktop to stop all containers.)

Copy the `docker-compose.yml` from Assignment 6-0 into this repository directory and update the volume paths if needed.

#### 4b. Create geoserver.html

Create a new file named `geoserver.html` in this directory. Start by copying the full contents of `getting-started.html` as a base.

After the lines that add the base OpenStreetMap tile layer, add these lines to overlay your GeoServer WMS layer:

```javascript
var wmsLayer = L.tileLayer.wms("http://localhost:8280/geoserver/osm/wms", {
    layers: 'osm:osm',
    format: 'image/png',
    transparent: true
});
map.addLayer(wmsLayer);
```

Save `geoserver.html` and open it directly in your browser (before containerizing) to verify the WMS layer loads on top of the base map.

> **Tip:** If the WMS layer does not appear, open your browser Developer Tools (F12) → **Console** tab to see error messages. Check that GeoServer is running at `localhost:8280` and that your `osm:osm` layer group exists.

#### 4c. Add geoserver.html to the Dockerfile

Edit the [Dockerfile](Dockerfile) and add a line to copy your new file into the nginx web root:

```dockerfile
COPY geoserver.html /usr/share/nginx/html/geoserver.html
```

Rebuild the image:

```
docker build . -t your_username/leaflet-intro
```

### Step 5 — Add Leaflet to Docker Compose

Add a `leaflet` service to your `docker-compose.yml`. Make sure the indentation matches the `postgis` and `geoserver` services:

```yaml
  leaflet:
    image: your_username/leaflet-intro
    container_name: leaflet
    ports:
      - "8880:80"
    depends_on:
      - geoserver
```

> **YAML note:** `container_name` uses an underscore. Indentation is critical in YAML — use spaces, not tabs, and match the indentation level of the other services.

Start the full stack:

```
docker compose up -d
```

Wait for GeoServer to finish starting (check `docker compose logs geoserver` if unsure), then open:

[http://localhost:8880/geoserver.html](http://localhost:8880/geoserver.html)

You should see your Leaflet map with the GeoServer WMS layer overlaid.

#### Updating the Leaflet Container

If you need to change `geoserver.html` after the stack is already running:

1. Edit your HTML file
2. Rebuild the image: `docker build . -t your_username/leaflet-intro`
3. Restart just the leaflet service: `docker compose up -d --force-recreate --no-deps leaflet`

This restarts only the leaflet container without touching postgis or geoserver.

**Deliverable:** Take a screenshot of the browser showing the WMS layer served through docker compose. Name it `docker-compose-geoserver-screenshot.png`.

---

## Submission

1. Add all five deliverable files to a branch named `leaflet`
2. Commit: `Add Leaflet web map with GeoServer WMS integration`
3. Push and open a Pull Request from `leaflet` → `master`
4. Do NOT merge — leave the PR open for instructor review

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| WMS layer is blank or tiles are gray | Confirm GeoServer is running and the `osm:osm` layer group exists. Open the Layer Preview in GeoServer to verify it renders |
| Browser shows CORS error for WMS | The WMS must be served from the same origin or GeoServer must have CORS enabled. Serving through nginx in the same docker compose stack avoids this |
| `docker compose up` fails with "port already in use" | A previous container is still running. Use `docker ps` and `docker rm -f CONTAINER_ID` to clean up |
| Changes to HTML not reflected in browser | You must rebuild the Docker image (`docker build`) and recreate the container after every HTML change |
| GeoServer container shows unhealthy | Give it 60–120 seconds to fully initialize. Check `docker compose logs geoserver` for errors |
| PostGIS data missing after restart | Verify the volume paths in `docker-compose.yml` point to the same directory as your previous assignment |
