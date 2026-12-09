# Track ISS

A single-page, WebGL International Space Station tracker.

**▶ Open it live: [hughesalex.github.io/TrackISS](https://hughesalex.github.io/TrackISS/index.html)** · [3D view](https://hughesalex.github.io/TrackISS/index.html?view=3d) · [2D map](https://hughesalex.github.io/TrackISS/index.html?view=2d)

![The ISS tracker's 3D globe with the ISS orbit and the details panel](docs/screenshot-3d.png)

![The 2D map with the next three orbits of the ISS](docs/screenshot-2d.png)

You can also open `index.html` locally in a modern browser; it needs an internet connection for its data and imagery. Add `?view=2d` or `?view=3d` to the address to choose the starting view.

## What it does

- **3D globe** with NASA Blue Marble imagery (8192 × 4096 where the GPU allows), VIIRS city lights on the night side, live cloud cover, an atmosphere and ocean sun-glint.
- **ISS position and orbit** from the latest TLE (CelesTrak, falling back to tle.ivanstanojevic.me), propagated with SGP4 (satellite.js). Data is cached and refreshed automatically every few hours.
- **2D map** (equirectangular) with the ground track of 1–10 future orbits, fading with each orbit, plus the previous orbit, ten-minute ticks and the ISS's visibility footprint. Scroll to zoom, drag to pan, double-click to reset.
- **Side panel** with position, speed, sunlight/shadow, β angle, mean orbital elements and TLE details.
- **Controls**: Now, Play/Pause, a time-warp slider that snaps to 0 (paused), ×1, ×10, 1 min/s, 10 min/s, 1 h/s and 1 day/s, forwards or backwards (Pause sets it to 0; Play resumes at ×1), 3D/2D, Follow, Clouds.
- **Live video** from NASA's two ISS streams (Earth view and Station cam) in a small window that can be enlarged. The stream IDs live in `ISS_STREAMS` in index.html; NASA restarts the streams now and then, so update them from [NASA's ISS live playlist](https://www.youtube.com/playlist?list=PL2aBZuCeDwlQMf6xMgQAUAY_nbHAgW5jz) if one stops playing. YouTube won't play embeds from a page opened as a local file, so use the live site or a local web server.
- **Set location**: type coordinates, use the device's location, choose from ~270 cities grouped by continent and country (with search), or pick a spot on the globe or map (the whole Earth is lit while picking).
- **Visible passes** page for the next 3/5/10 days: date and time, duration, estimated peak magnitude, highest elevation, a sky plot, and a visibility verdict from the Open-Meteo cloud forecast.

Keyboard: Space play/pause, N now, ←/→ time warp, 2/3 switch view, C clouds, V video, Esc cancel.

## Data sources

- Orbital elements: [CelesTrak](https://celestrak.org) (NORAD 25544)
- Imagery: [NASA GIBS](https://earthdata.nasa.gov/gibs) (Blue Marble Next Generation, VIIRS City Lights 2012); preview textures from the three-globe package
- Clouds: [clouds.matteason.co.uk](https://clouds.matteason.co.uk) (composited from weather satellites every few hours)
- Weather forecast: [Open-Meteo](https://open-meteo.com)
- Libraries (from jsDelivr): three.js 0.170, satellite.js 6
