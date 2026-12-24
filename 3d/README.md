# Aftermass 3D — Beta 0.40

[Play in your browser](https://forty-299.github.io/Aftermass/3d/) · [Aftermass 2D](https://forty-299.github.io/Aftermass/)

AFTERMASS 3D — Beta 0.40 / Steam Rain
Open the HTML in a WebGL browser. Choose Simulations > Steam atmosphere · rainfall. A dry Earth-sized world starts with a two-bar water-vapor atmosphere and a warm surface. Play and use Surface > Water phase to see newly condensed water collect in low terrain. Water & living surface reports atmospheric water condensed, pressure and remaining non-ocean steam. A held surface-temperature control acts as an external heat sink.
The new warm-water condensation operator only converts atmospheric H2O not already accounted as ocean-origin vapor. Saturation uses the existing approximate Clausius-Clapeyron expression at global mean surface temperature, mixture mole fraction, and pressure feedback. The condensed mass transfers to the existing water inventory; terrain sea level re-solves, preserving previously tracked vapor and ice. Condensation releases modeled latent heat into the surface reservoir unless temperature is held. This is a global rain/collection approximation, not resolved clouds, rain droplets, transport or frost deposition; it skips below triple-point and above critical mean temperatures. The old local ocean phase model remains.
Matched 12 simulated hours: 34.9% of initial water remained condensed on the surface, atmospheric pressure fell from 2 bar to 1.302 bar, and mean added heat was 83.2 K. With temperature held, 97.4% remained condensed and pressure fell to 0.052 bar. Total body mass and total water including escaped H2O closed to numerical precision. Hot 500°C steam did not condense. Desktop and phone-sized playback and map UI, 47 presets finite GL0, matched 45-degree Theia impact unchanged, checkpoint round trip verified. Physical iPhone untested.


## Asset attribution

SOURCE CREDITS
- Planetary texture maps by Solar System Scope / INOVE: https://www.solarsystemscope.com/textures/ , licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Map data based on NASA imagery, gap-filled and color-adjusted by the source; images recompressed and combined with dynamic shading here. Earth day and cloud, Mercury, Venus surface and atmosphere, Mars, Jupiter, Saturn, Uranus, Neptune and Sun.
- NASA Scientific Visualization Studio CGI Moon Kit, Ernie Wright and Noah Petro, LROC WAC mosaic and LOLA DEM: https://science.nasa.gov/svs/cgi-moon-kit/ . Moon elevation from 4 pixels/degree uint grid, converted from half-meter units with -10 km offset; globe sampled.
- Mars MGS MOLA MEGDR topography 4 pixels/degree, NASA PDS Geosciences Node: https://pds-geosciences.wustl.edu/missions/mgs/megdr.html . Signed big-endian elevation meters; grid shifted from 0..360 to -180..180, then sampled.
- Earth SRTM15 v2.7 (Tozer et al., 2019 DOI 10.1029/2019EA000658), Mercury MESSENGER USGS DEM (Becker et al. 2016), Venus Magellan relief (Sandwell 2012): 30 arcminute GMT remote grids from https://data.earthscope.org/archive/gmt/data/server/ ; scale and offset read from grid metadata, sampled in the game. Dataset descriptions https://www.generic-mapping-tools.org/remote-datasets/mercury-relief.html and https://www.generic-mapping-tools.org/remote-datasets/venus-relief.html .
- Earth prototype comparison: NASA Earth Observatory GEBCO topography and bathymetry; final Earth uses SRTM15 rather than brightness-derived elevations.
