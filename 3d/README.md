# Aftermass 3D — Beta 0.42

[Play in your browser](https://forty-299.github.io/Aftermass/3d/) · [Aftermass 2D](https://forty-299.github.io/Aftermass/)

AFTERMASS 3D — Beta 0.42 / Water Escape
Open Simulations > Water escape · hot asteroid. A small, warm asteroid begins with a water inventory split between surface water and atmospheric steam. Watch its atmosphere escape and its remaining water boil into the thinly bound atmosphere. Surface shows cumulative water vapor lost to space.
Fixed an inventory remapping error: atmospheric escape and stellar wind stripping now debit only the escaping steam, rather than inadvertently condensing some of the remainder when the sea level is recomputed. Existing liquid and ice survive the immediate remap. Thermal phase transitions still act separately. The readout counts water vapor lost through thermal escape and stellar wind, not all collision-related loss. 
In the new preset, approximately 96.0% of the original water entered the escaped-gas ledger over six simulated hours. Pressure dropped from 2.34 to 0.11 bar. Total water and body-plus-escaped mass were conserved to numerical precision. Isolated 50% wind stripping left condensed water and ice unchanged within floating-point remapping tolerance. These are simplified game models, not atmospheric escape predictions.


## Asset attribution

SOURCE CREDITS
- Planetary texture maps by Solar System Scope / INOVE: https://www.solarsystemscope.com/textures/ , licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Map data based on NASA imagery, gap-filled and color-adjusted by the source; images recompressed and combined with dynamic shading here. Earth day and cloud, Mercury, Venus surface and atmosphere, Mars, Jupiter, Saturn, Uranus, Neptune and Sun.
- NASA Scientific Visualization Studio CGI Moon Kit, Ernie Wright and Noah Petro, LROC WAC mosaic and LOLA DEM: https://science.nasa.gov/svs/cgi-moon-kit/ . Moon elevation from 4 pixels/degree uint grid, converted from half-meter units with -10 km offset; globe sampled.
- Mars MGS MOLA MEGDR topography 4 pixels/degree, NASA PDS Geosciences Node: https://pds-geosciences.wustl.edu/missions/mgs/megdr.html . Signed big-endian elevation meters; grid shifted from 0..360 to -180..180, then sampled.
- Earth SRTM15 v2.7 (Tozer et al., 2019 DOI 10.1029/2019EA000658), Mercury MESSENGER USGS DEM (Becker et al. 2016), Venus Magellan relief (Sandwell 2012): 30 arcminute GMT remote grids from https://data.earthscope.org/archive/gmt/data/server/ ; scale and offset read from grid metadata, sampled in the game. Dataset descriptions https://www.generic-mapping-tools.org/remote-datasets/mercury-relief.html and https://www.generic-mapping-tools.org/remote-datasets/venus-relief.html .
- Earth prototype comparison: NASA Earth Observatory GEBCO topography and bathymetry; final Earth uses SRTM15 rather than brightness-derived elevations.
