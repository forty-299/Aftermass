# Aftermass 3D — Beta 0.41

[Play in your browser](https://forty-299.github.io/Aftermass/3d/) · [Aftermass 2D](https://forty-299.github.io/Aftermass/)

AFTERMASS 3D — Beta 0.41 / Frozen Steam
Open the HTML in a WebGL browser. Choose Simulations > Cold steam · ice deposition. A dry, frozen Earth-sized world starts with 0.2 bar of water vapor. Press Play; under Surface > Water phase, ice collects in low terrain. The readout reports total ice, cumulative atmospheric water changed to surface water and cumulative direct ice deposition.
The new cold extension deposits non-ocean atmospheric H2O directly into the tracked ice inventory when every modeled surface cell is below freezing and the global mean saturation threshold over ice is exceeded. It uses an approximate Clausius-Clapeyron curve anchored at the triple point and 2.834 MJ/kg sublimation latent heat. It transfers actual mass, retains prior ocean vapor and ice accounting, warms the surface unless a thermostat holds it; ice can subsequently melt in the existing phase model. A hydrostatic inventory and low-terrain geometry approximation, not atmospheric circulation, actual snow distribution or detailed local frost microphysics. Warm steam rain is unchanged.
Matched 12 simulated hours: 99.7% of initial atmospheric water deposited, pressure 0.2 bar to 59.94 Pa; 99.97% of newly deposited water remains ice, mean temperature rose 29.1 K. Thermostat held: 49.68 Pa and no added surface heat. Undersaturated control did not deposit. Mass and water ledger closed to numerical precision. 


## Asset attribution

SOURCE CREDITS
- Planetary texture maps by Solar System Scope / INOVE: https://www.solarsystemscope.com/textures/ , licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Map data based on NASA imagery, gap-filled and color-adjusted by the source; images recompressed and combined with dynamic shading here. Earth day and cloud, Mercury, Venus surface and atmosphere, Mars, Jupiter, Saturn, Uranus, Neptune and Sun.
- NASA Scientific Visualization Studio CGI Moon Kit, Ernie Wright and Noah Petro, LROC WAC mosaic and LOLA DEM: https://science.nasa.gov/svs/cgi-moon-kit/ . Moon elevation from 4 pixels/degree uint grid, converted from half-meter units with -10 km offset; globe sampled.
- Mars MGS MOLA MEGDR topography 4 pixels/degree, NASA PDS Geosciences Node: https://pds-geosciences.wustl.edu/missions/mgs/megdr.html . Signed big-endian elevation meters; grid shifted from 0..360 to -180..180, then sampled.
- Earth SRTM15 v2.7 (Tozer et al., 2019 DOI 10.1029/2019EA000658), Mercury MESSENGER USGS DEM (Becker et al. 2016), Venus Magellan relief (Sandwell 2012): 30 arcminute GMT remote grids from https://data.earthscope.org/archive/gmt/data/server/ ; scale and offset read from grid metadata, sampled in the game. Dataset descriptions https://www.generic-mapping-tools.org/remote-datasets/mercury-relief.html and https://www.generic-mapping-tools.org/remote-datasets/venus-relief.html .
- Earth prototype comparison: NASA Earth Observatory GEBCO topography and bathymetry; final Earth uses SRTM15 rather than brightness-derived elevations.
