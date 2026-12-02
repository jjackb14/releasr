# Data sources

`terrain.bin` is built by `scripts/build-terrain.ts` from two NASA Earth Observatory images (NASA, public domain):

- Topography (GEBCO_08 elevation, grayscale, scaled 0-6400 m), 5400x2700:
  https://assets.science.nasa.gov/content/dam/science/esd/eo/images/bmng/topography/gebco_08_rev_elev_5400x2700.jpg
  (page: https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/topography-bathymetry-maps/)
- Blue Marble Next Generation w/ Topography, December 2004, 5400x2700:
  https://assets.science.nasa.gov/content/dam/science/esd/eo/images/bmng/bmng-topography/december/world.topo.200412.3x5400x2700.jpg
  (page: https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-topography/)

Imagery credit: NASA Earth Observatory. Formerly at visibleearth.nasa.gov/images/73934 and /73909.

`density.bin` (relative population weight for province density) is built by `scripts/build-density.ts` from NASA Black Marble 2016 night lights (NASA Earth Observatory, public domain), grayscale, 0.1 degree (3600x1800):
  https://assets.science.nasa.gov/content/dam/science/esd/eo/images/imagerecords/144000/144897/BlackMarble_2016_01deg_gray.jpg
  (page: https://science.nasa.gov/earth/earth-observatory/earth-at-night/maps/)

`rivers.json` (drawn on the map only, never saved) is built by `scripts/build-rivers.ts` from Natural Earth 1:50m Rivers + lake centerlines (public domain), GeoJSON from the Natural Earth repository:
  https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_rivers_lake_centerlines.geojson
  (page: https://www.naturalearthdata.com/downloads/50m-physical-vectors/50m-rivers-lake-centerlines/)
