# Aftermass 3D — Beta 0.48

[Play in your browser](https://forty-299.github.io/Aftermass/3d/) · [Aftermass 2D](https://forty-299.github.io/Aftermass/)

## Beta 0.48 / Director

Move from System to Overhead to Horizon. Choose the body or group to follow before you start the move.

Press **C** or use the camera button to open Director. Drag to frame a view, scroll or pinch to zoom, then choose **Set** beside A, B or C. Drag the timeline to preview the move. **Glide** travels between the shots in 4, 8, 16 or 30 seconds. **Loop** plays the path back and forth.

**Clean take** starts at A with the controls hidden. Tap or press **H** to show them again. **Space** runs or pauses the simulation independently of the camera. **Esc** returns to the original view without rewinding the simulation. Custom shots last for the current scene in this tab. Use a screen recorder to save a video.

## Beta 0.47 / Studio Cube

The opening now reveals a dimensional six-face cube with the unchanged official Forty Studios logo on its front, illuminated teal top and side panels and a subtle orbital glow. The cube turns toward the viewer over 1.72 seconds while the actual WebGL calibration runs. A completed result stays visible during the short opening; skip and reduced-motion do not impose the animation delay. All gameplay, rendering-profile choices, maps and physics are unchanged.

## Beta 0.46 / Orbital Calibration

A new Forty Studios orbital opening measures up to six draws of the real paused WebGL scene, excluding the warm-up from the median and synchronizing queued drawing during the test. On-screen progress and the chosen profile reflect completed measurements; a short deadline, hidden-tab fallback and skip button prevent an indefinite startup. The benchmark is local, not a GPU identity check. Auto selects Performance, Balanced or High detail to adjust framebuffer resolution and distant adaptive mesh detail. Surface → Startup graphics profile allows a manual, locally saved override, while your existing adaptive mesh and display FPS settings stay separate. Physics grid, body material/temperature, scene data, maps, and simulation time are unchanged. A startup test is only a snapshot, not a zero-lag or FPS guarantee.

## Beta 0.45 / Smooth Orbits

A distinct teal orbital globe icon and visible version badge identify this mesh edition. Reuses render-frame lighting, eclipse and body orientation calculations across transparent layers, caches background shader locations, and streams line geometry without temporary flattened arrays. All geometry uploads and physics behaviors remain unchanged. The measured result is lower CPU preparation time, not a claim about GPU FPS or iPhone speed. The tested 0.44 aftermath features also reach the public edition: retained fragments, radiative cooling, secondary interactions and debris accounting.

## Beta 0.43 / Terrain Survey
Surface > Terrain slope displays real regional steepness from the simulation's underlying elevation, crater and indentation fields, independent of exaggerated display relief. Probe surface now reports slope in degrees, sampling distance in kilometers and signed impact/sculpt relief. Dark blue is flat, teal is gentle, yellow is steeper, red is steepest. The map includes submerged terrain and excludes global tidal/rotational shape and the height of water; the coarse physics grid cannot resolve local cliffs.
Test: the Asteroid impact scene's largest sampled terrain slope rose from 0.426° to 1.505° in two simulated hours. Matched before/after physics with the map on/off and against Beta 0.42 were identical. Analytic flat sphere, smooth ramp, pole and longitude seam tests passed. All 49 scenes start and advance; desktop and mobile-sized actual probe taps passed. No physical iPhone test.


## Asset attribution

SOURCE CREDITS
- Planetary texture maps by Solar System Scope / INOVE: https://www.solarsystemscope.com/textures/ , licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Map data based on NASA imagery, gap-filled and color-adjusted by the source; images recompressed and combined with dynamic shading here. Earth day and cloud, Mercury, Venus surface and atmosphere, Mars, Jupiter, Saturn, Uranus, Neptune and Sun.
- NASA Scientific Visualization Studio CGI Moon Kit, Ernie Wright and Noah Petro, LROC WAC mosaic and LOLA DEM: https://science.nasa.gov/svs/cgi-moon-kit/ . Moon elevation from 4 pixels/degree uint grid, converted from half-meter units with -10 km offset; globe sampled.
- Mars MGS MOLA MEGDR topography 4 pixels/degree, NASA PDS Geosciences Node: https://pds-geosciences.wustl.edu/missions/mgs/megdr.html . Signed big-endian elevation meters; grid shifted from 0..360 to -180..180, then sampled.
- Earth SRTM15 v2.7 (Tozer et al., 2019 DOI 10.1029/2019EA000658), Mercury MESSENGER USGS DEM (Becker et al. 2016), Venus Magellan relief (Sandwell 2012): 30 arcminute GMT remote grids from https://data.earthscope.org/archive/gmt/data/server/ ; scale and offset read from grid metadata, sampled in the game. Dataset descriptions https://www.generic-mapping-tools.org/remote-datasets/mercury-relief.html and https://www.generic-mapping-tools.org/remote-datasets/venus-relief.html .
- Earth prototype comparison: NASA Earth Observatory GEBCO topography and bathymetry; final Earth uses SRTM15 rather than brightness-derived elevations.
