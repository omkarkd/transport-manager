# Transport Manager

A browser bus-network game. Enter a UK postcode, set up a depot, draw bus lines and run buses on a real map.

Play online: https://omkarkd.github.io/transport-manager/

Map views: Street (OpenStreetMap), Satellite (Esri World Imagery), Terrain (OpenTopoMap), Light and Dark (CARTO). Postcode lookups use postcodes.io.

## How to play

1. Pick a play mode and enter a UK postcode.
2. Click inside the red square to place your bus depot.
3. Press **New line**, click stops on the map, then **Finish line**.
4. Press **Buy bus** and assign it to a line.
5. Use **Map view** to switch between street, satellite, terrain, light and dark maps.

## Built with

- **Plain JavaScript, HTML and CSS in a single file**: no framework, no build step, no dependencies.
- **Custom slippy-map renderer**: draws map tiles itself (OpenStreetMap, Esri, OpenTopoMap, CARTO) on a canvas, with pan and zoom.
- **postcodes.io API** to turn UK postcodes into coordinates.
- **`requestAnimationFrame` game loop** for bus movement, and **`localStorage`** to save progress.
- Hosted free on **GitHub Pages**.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Also in this repo

- [Data Lab Tycoon: Story Mode](data-lab-tycoon/) — an IT infrastructure tycoon story game.
