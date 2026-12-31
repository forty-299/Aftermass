# Aftermass

**Build a solar system. See what survives.**

Two existing editions of the same space sandbox, plus an experimental 3D particle playtest. Choose the original 2D particle simulation, the mesh-based 3D planetary sandbox, or try the new particle physics.

[**Choose an edition**](https://forty-299.github.io/Aftermass/editions/) · [**Join the official Discord**](https://discord.gg/bbkHZHqJu)

## Director Edition

Press **C** or use the camera button to open Director. Drag to frame a view, scroll or pinch to zoom, then choose **Set** beside A, B or C. Drag the timeline to preview the move. **Glide** travels between the shots in 4, 8, 16 or 30 seconds. **Loop** plays the path back and forth.

**Clean take** starts at A with the controls hidden. Tap or press **H** to show them again. **Space** runs or pauses the simulation independently of the camera. **Esc** returns to the original view without rewinding the simulation. Custom shots last for the current scene in this tab. Use a screen recorder to save a video.

In Aftermass 2D, try Pulsar meets black hole. Shot B follows the pulsar core and C follows the black hole. Use Set to replace either shot with a fixed view.

## Render scale

Open View in Aftermass 2D, Display in Particle Lab, or Surface in Gravity Lab.

Leave the graphics profile and Render scale on Auto to start from the local calibration result. During play, two slow seconds lower the render scale one step. Six healthy seconds restore a step up to the calibrated limit. The lowest automatic scale is 60% before the pixel cap.

Low lag caps the scale at 72% and 1.1 million pixels. Balanced caps it at 86% and 2.1 million pixels. Full uses the graphics profile’s resolution. These choices are saved locally. A manual graphics profile disables automatic scaling. Fixed scale choices still apply. Simulation rules and the number of simulated objects stay the same.

## New: game-specific loading and device optimization

The Forty Studios logo sits inside a molten planet in 2D, between two rotating particle cubes in Particle Lab, and at the center of two orbits in Gravity Lab. The progress bars follow local graphics calibration stages. Each runs a short local rendering calibration and selects an appropriate display profile. The profiles adjust graphical work only; the simulation remains intact. The 2D test samples canvas drawing; Particle Lab times actual WebGL drawing and initial mesh construction; mesh 3D times the actual paused WebGL scene. No hardware identifiers or measured data are transmitted. Players may skip the test and adjust their settings manually; the result is a practical starting point, not a promise of zero lag.

## Aftermass 3D Particle Lab — Experimental 0.96 · Director

Orbit a particle impact from Wide through Rise to Limb. The camera keeps its current target, so you can follow a selected parcel or fragment during a take.

**Sideways Motion Chart (0.95):** Track a fragment and compare its sideways speed perpendicular to the direction toward or away from the largest clump. Calculated from the same accepted speed and radial motion measurements; missing scans stay blank. Physics and mesh workers are unchanged.

**Radial Motion Chart (0.94):** Track a fragment, then compare signed inward/outward motion over accepted debris scans. The zero-centered graph measures relative motion from the contemporaneous largest clump, not an orbit prediction. Both workers remain unchanged.

**Contact Readout Repair (0.93):** First-contact feedback now reports the recorded time as a past event once manual stepping advances beyond it; rearming, rewind and reset clear stale pause state. Physics and rendering workers stay unchanged.

**Display Synchronization Repair (0.92):** Switching display views while a physics command is still in progress no longer causes playback to hang waiting for an undisplayed surface. Fast reconstruction settings likewise queue correctly. The solver and surface workers are unchanged.

**Debris Tracking Control Repair (0.91):** The automatic debris tracking setting no longer gets lost during an asynchronous reset, step batch, rewind or thermal intervention. The physical solver and mesh workers are unchanged.

**Single-Step Contact Repair (0.90):** The Step button now captures and disarms an armed first contact at the exact accepted fluid-neighbor event, just like Play and ten-step advance. Physics, particles and surface reconstruction are unchanged.

**Local Phase Probe (0.89):** Nearby parcel measurement now reports continuous local molten rock, molten iron and water vapor fractions independently, including buried parcels in the sampled sphere. Material-specific coverage is shown and absent samples are unavailable. Solver and surface reconstruction unchanged.

**Faster Fit View (0.88):** Fit View now computes exactly the same camera framing for all parcels, including debris, with direct scalar projections. 576 matching camera comparisons; the 24,576-parcel CPU fit benchmark was approximately twice as fast. No physics or particle-count change.

**Local Thermal & Density Range (0.87):** The nearby-parcel probe now shows minimum/maximum specific thermal energy, mean solver density and density range with count coverage. These normalized readings share the existing cached snapshot. No solver or particle-count changes.

**Local Approach & Expansion (0.86):** Measure mean signed separation speed relative to a selected parcel and the shares of nearby parcels approaching, receding or neutral. Readings use the same cached displayed snapshot; no pressure or trajectory is inferred. Particle count and physics unchanged.

**Neighborhood Sphere (0.85):** See the exact perspective outline of the sampled three-dimensional neighborhood; its radius, material census and flow readings share the same snapshot. No particle count or physics changes.

**Recorded Motion Trails (0.84):** The selected parcel can show a cyan trail of up to 180 actual accepted positions. It respects the display frame, view, phase/origin filters and rewind. No physics or particle count changes.

**Velocity Arrows (0.83):** Select a parcel to visualize its actual instantaneous motion in Particles, Split and Surface. Toggle the gold arrow in the Particle probe; its bounded length is illustrative, not an orbit prediction.

**Local Flow Probe (0.82):** The selected neighborhood now reports mean parcel speed, bulk flow speed and mean speed relative to the selected parcel, from the same displayed velocity snapshot.

**Local Material Mixing (0.81):** Inspect a selected parcel’s nearby original-world and material shares, counts and mean thermal energy at an adjustable radius.

**Faster Material Cameras (0.80):** Faster material-follow center calculations maintain the exact camera target and phase weights without changing any particles or physics.

**Parcel History Cursor (0.79):** Inspect the exact stored thermal, density, velocity or melt/vapor readings and normalized position at any retained recorded moment without rewinding the actual simulation. Switch measurements or return to the latest sample.

**Follow Parcel Through Surface (0.78):** Select and follow a parcel in Particles, then switch to Split or Surface without losing its selection, camera, or history. A dashed marker identifies its projected center through the surface; the displayed readings use the mesh’s matching positions and velocities.

**Ten-Step Advance (0.77):** Advance up to ten adaptive physics steps while paused, stopping early at armed first contact. One final displayed solver frame; existing rewind history and all simulated particles are preserved.

**Exact Parcel Lookup (0.76):** Find an individual simulated particle by its ID, inspect and follow it, and retain its history when reselecting the same ID. Invalid IDs do not change selection.

**Phase Time Inspector (0.75):** Scrub recorded phase samples without altering the simulation, then return to live readings.

**Compare Origin Phases (0.74):** Overlay primary, impactor and combined molten rock, molten iron or water vapor on one chart, using the same actual solver samples.

**Origin Phase Timeline (0.73):** Readings → Phase timeline can chart the combined system, Primary A, or Impactor B separately. The existing sampled molten rock, molten iron, and water vapor fractions now retain original-body identity throughout collisions. Absent material is unavailable, and rewind discards later samples. No new solver work or change to particle counts.

**Faster Surface Ejecta (0.72):** The surface-rendering ejecta pass avoids density lookups for dense attached material or fully vaporized water that cannot produce a condensed speckle. Actual dense 768/6,144/24,576-parcel tests avoided roughly 80% of lookups with identical mesh and ejecta output. No parcel count, motion or physical state changes.

**Parcel Phase History (0.71):** The selected parcel history graphs the actual melt or vapor fraction on a fixed 0–100% axis, labels molten silicate, molten iron or water vapor, and reports latest and peak percentages. Gas parcels show unavailable rather than invented fractions. Rewind and CSV are unchanged.

**Faster Point Rendering (0.70):** Point and ejecta depth sorting skips redundant comparison work and copies all 12 parcel attributes with the same order. Near ties, cross-section projection, exact parcel identity, existing cache reuse and all particle counts are preserved.

**Parcel History (0.69):** Inspect an actual parcel and follow its thermal energy, density or speed through up to 180 accepted solver samples. The chart, peak readings and optional CSV preserve parcel identity; rewinding drops later points. No physics or particle count changes.

**Faster Parcel Picking (0.68):** Tapping a parcel with Inspect enabled uses an allocation-free candidate projection that respects the same origin, phase, cross-section, viewport and frontmost tie rules. The full particle count and solver are unchanged. The edition chooser also links 2D to the matching current version.

**Filtered Material Census (0.67):** Origin, majority-phase and cross-section filters report their combined matching parcel count and equal-mass share in the displayed frame. All parcels remain simulated.

**Faster Cross Sections (0.66):** Cross-section counts and the probe now share the point renderer's existing projections, and unchanged cuts reuse their results. Changing camera direction or simulation snapshot recalculates the cut. All simulated parcels remain intact; benchmarks isolate repeated cut queries, not overall frame rate.

**Original World Isolation (0.65):** Display → Isolate original world shows only the primary A or impactor B particles, including after collisions. Combines with phase filters and cross sections; the particle probe respects the selected origin. Split filters only the particle side; both worlds stay fully simulated.

**Grain Size Workshop (0.64):** Display → Particle display size changes visual grain diameter from 50–200% in Particles and Split without altering physics or the mesh. Default 100% preserves the prior look.

**Phase Isolation (0.63):** Display → Material phase tracer → Isolate material phase shows actual majority-phase rock, iron or water in Particles and the particle side of Split. At least 50% melt or vapor assigns that parcel to the corresponding phase. The probe selects only visible parcels. No physics or particle-count changes.

**Fragment Composition (0.62):** Ranked debris shows rock, iron and water shares and original A/B material fractions, with a color-coded composition bar derived from each actual scan. No changes to physics or particle counts.

**Fragment Orbit Clearance (0.61):** Ranked debris now reports the current approximate envelope gap and estimated closest approach using the existing two-body scan. Outbound unbound material is distinguished; values are normalized approximations, not exact contact predictions. Solver and particle counts unchanged.

**Fragment Motion Observatory (0.60):** Track a fragment and open Fragment evolution to chart its actual distance and speed relative to the current largest clump. Same-time scan samples only; radial velocity shows inward or outward motion. Gaps remain unmeasured. CSV and rewind supported; physics and particle counts unchanged.

**Faster Gravity Kernels (0.59):** Actual 24,576-particle collision physics-step times fell by 6–8% in matched isolated CPU tests. Both octree modes and exact pair gravity preserve previous accepted forces and particle state. No particle count, time step, mesh, or precision changes.

**Fragment Evolution Observatory (0.58):** Track original fragment parcels and compare their molten fractions, vapor, heat, spread and clump membership through time. Rewind clears future readings. Download the measured history as CSV. The physics and all particle counts are unchanged.

**Fragment Material Tracker (0.57):** Select Track F1–F4 in Impact aftermath to keep the original parcel IDs, even as fragments change rank, divide, melt, vaporize or merge. Follow the exact displayed mass center in any view, see a separate center marker, and inspect current heat, RMS spread, origin, composition, phase fractions and the latest accepted scan’s remnant/detached/vapor shares. Same-run rewind retains the selection; resetting clears it. No changes to gravity, collisions, surface reconstruction or particle counts.

**Debris Data Export (0.56):** Download the displayed accepted aftermath scan as CSV, including the largest body, ranked fragments, other condensed debris and vapor parcels. Includes actual measured counts, composition, heat, rotation and relative motion (normalized units). Aggregate counts reconcile to the full particle total. No solver changes.

**Fragment Focus (0.55):** Center and zoom on a sampled detached fragment from the aftermath panel, with the scan time shown. The camera remains free and no simulation state changes.

**Census Speed (0.54):** About 30% faster detailed fragment census at 24,576 parcels in matched CPU tests; all measurements and physical state exactly identical. Astra’s adaptive rendering is intact.

**Neighbor Search Speed (0.53):** 4–28% shorter fluid-neighbor search in matched tests, with exact results and every simulated parcel preserved. The current intro and graphics calibration remain intact.

Live 3D fluid parcels reconstruct continuous surfaces. Newly generated terrain, melting rock, vaporizing water, and a synchronized Split view show how a collision changes the materials. Adjust the primary body's share from 50% to 95% in rocky collisions while keeping total mass fixed; the displayed counts are the actual parcels assigned to each body. Set the primary and impactor water fractions independently from 0–35%; live measurements show the actual assigned water mass by original body. Set each body’s initial spin independently, including opposite rotation; the live angular momentum readouts follow actual particle velocities. Set the primary and impactor starting thermal energies independently to test a hot, already-molten world against a cooler one, with live energy by original material group. Use Origin tracer in the particle display to follow the blue primary and pink impactor material through a collision; Split compares the particle origins with synchronized terrain. The adjustable particle cross-section reveals any depth of the actual snapshot with a retained-parcel count; the user-supplied Forty Studios logo is now an unobtrusive animated watermark. Live measurements now reports actual A/B origin-centroid separation, relative speed and signed radial motion in normalized units. Live contact measurements show which parcels have a neighbor from the other original body and the percentage of cross-origin SPH neighbor pairs, rather than estimating contact from the rendered surface. Rewind returns the simulation to recent exact particle checkpoints, restoring motion, thermal energy and heat damage, and lets you replay from there. Display → Camera target can follow the moving center of the primary, impactor or all material in the synchronized rendered snapshot; Fit view returns to free camera. The material phase tracer colors actual fractions of molten silicate, molten iron and vaporized water on moving particles; live measurements also report molten iron. Live heating and cooling changes selected parcels’ actual internal energy during a run, with exact applied energy tracked by the audit and rewind. Live approach and separation changes actual relative velocity without restarting, conserving overall momentum and accounting for applied work. The live spin tool applies real angular motion to A or B around its current centroid without restarting, conserving linear momentum and tracking mechanical work. The 0.20 contact grid and near-field gravity computations reduce solver time without changing the matched particle trajectories or visual resolution. Arm Pause at next first contact to stop on the exact first accepted step with cross-origin fluid neighbors, then inspect, rewind or resume. Pause and scan connected material groups by actual neighboring parcels and their mass/origin shares, optionally excluding vapor-dominated water. This does not certify gravitationally bound bodies. The 0.23 pressure cache reduces repeated calculations; 3,072-parcel matched tests saw 3–6% shorter solver steps without changing results. The 0.24 mesh reconstruction takes 10–16% less time in matched 3,072-parcel collisions without changing the generated surfaces or debris. The 0.25 surface renderer differentiates escaping condensed water, iron and silicate and shows molten material as velocity-stretched droplets. This changes only visualization. The 0.26 density field cache preserves mesh and debris exactly; matched 3,072-parcel equal-world reconstructions were about 8% shorter. The 0.27 core composition controls let you independently choose iron-free, standard, low-metal or metal-rich worlds at fixed mass and water content; density spacing gives iron-rich bodies a smaller initial radius. Live measurements report actual iron by origin. The 0.28 head-on and grazing trials share the same mass, material and speed and differ only by offset; measured centroid approach angles appear in live measurements and on first-contact pause. At normalized t=1.680 head-on melted 100% of rock, grazing only 0.4%. 0.29 adds optional normalized radiative cooling and live condensed-debris measurements after impact; orbital candidates are estimates, not confirmed moons. 0.30 raises the experimental limit to 24,576 actual parcels, with lower defaults and bounded rewind memory. 0.31 adds an optional faster surface mesh while retaining every simulated particle and full physics. Choose Display → Surface quality; default detail is unchanged. The cloud browser test at 6,144 parcels reduced surface reconstruction from 238 to 142 ms at the same paused state. 0.32 adds a live per-material inventory for iron, rock and water showing the largest clump, detached condensed matter and vapor-dominated water parcels. These are sampled mass shares, not a claim of escape or exact vapor mass. 0.33 adds six independently selectable procedural surface profiles: Earthlike, Rust desert, Basalt, Lunar, Mineral and Pale stone. Both surface and particle views use transported terrain, without changing physics. 0.34 adds a live census of the four largest detached condensed fragments with actual mass and parcel counts, estimated fate, relative distance and speed, heat and rotation. 0.35 adds a short animated Forty Studios opening with skip and reduced-motion support. 0.36 introduces phase-weighted cameras that track iron, condensed water, vapor or molten rock in the displayed particle snapshot. 0.37 reuses existing particle and ejecta graphics buffers on camera-only redraws, without reducing the particle count or changing simulation physics. 0.38 optionally marks the four largest detached condensed clump centers in view, with sample time and rank. Markers are based on the existing scan, not persistent identities. This is an early non-calibrated experiment, not a replacement for either edition below.

Clump scans reuse the current accepted neighbor distances. An isolated 24,576-parcel scan benchmark averaged 58.42 → 14.83 ms with identical reports, rather than reducing quality or count. Automatic and manual scan timings are visible; this measures scan time, not FPS.

Phase Timeline graphs up to 120 recent solver samples of molten rock, molten iron and water vapor. The chart reflects measured fractions of each material, discards future observations after rewind, resets with the scenario, and is hidden for gas-only scenes.

Two matched spin trials now let you reverse only the impactor’s initial rotation and compare actual heating and debris. In one 384-parcel comparison at normalized t=1.68, molten silicate was 27.1% versus 77.6%; this is a model result for these settings, not a universal prediction.

Open **Phases by original world** to compare molten rock, molten iron and vaporized water separately for primary A and impactor B, including detached debris. The percentages are measured relative to the original body’s mass of each material. No physics or particle-count changes.

**Particle Probe:** pause in Particles mode, enable Inspect a parcel and tap near a particle center. Read its original body, material, normalized energy, density, speed and fractional phase. Step updates the same parcel and the visual cut excludes hidden centers. No physics changes.

**Parcel Camera:** select a particle with the probe, then Follow selected parcel to track its exact simulated position and material state during playback, step or rewind. Release or Fit view ends following. No physics or particle count changes.

**Heat Comparison:** choose cold or molten impactor presets with the same starting positions, velocities, mass, water, iron, gravity and cooling. Only B’s initial energy changes (0.045 → 0.300). At normalized t=1.680 the matched solver tests measured 24.2% versus 89.2% molten iron, with total mass conserved. This is a model outcome, not a real-world prediction.

**Follow Camera Reuse:** orbit and zoom around the exact displayed particle snapshot without repeating the mass-weighted camera center calculation. High-count tests at 6,144 and 24,576 parcels reused 217 centers with identical results; a new snapshot or changed target recalculates. No particles removed and no change to physics or visual quality.

**Particle Identity & Inspector Reuse:** distinct particle-cluster icon and visible version badge. Matching solver-backed readouts reused text and fragment rows: 80.5% fewer text setter calls and 90.9% fewer new fragment elements in a controlled 37-frame test, with identical shown results. No particle or physics changes.

**Moon Formation Workshop:** choose Moon formation · Proto-Earth & Theia. A differentiated 13% impactor hits at a grazing near-escape approach. In real 768-parcel solver tests a bound, iron-poor secondary naturally emerged from impact debris and completed more than two revolutions while retaining its original material and accreting more. The 384 and 1,536 resolution trials also formed orbiting fragments. This is an approximate low-resolution model, not an exact reconstruction; no satellite is scripted.

**High-Count Speed Mode:** Desktop and Experimental automatically choose a faster mutual octree with slightly less far-field precision and concurrent sampled surface reconstruction. The complete 12,288 or 24,576 particles remain simulated; choose precision gravity and Detailed surface to restore the original settings. Matched solver benchmarks measured 39–40% shorter steps; both counts conserved mass and passed actual contact and rewind tests. Lower-count Moon physics remains unchanged.

**Device Calibration:** Automatic startup uses the measured rendering and first surface-build times to choose display resolution and Fast or Detailed surface quality. All selected parcels remain simulated. Display → Device graphics profile offers manual control.

**Surface Kernel Speed:** Faster mesh-worker grid filtering and projection with identical geometry, textures and ejecta. Matched 12,288/24,576-parcel tests measured 15–20% shorter Fast surface builds, no solver or resolution changes.

[**Play Particle Lab**](https://forty-299.github.io/Aftermass/particle-lab/?build=0.96) · [**Download offline HTML ZIP**](https://github.com/forty-299/Aftermass/raw/refs/heads/main/downloads/Aftermass-3D-Particle-Lab.zip) · [Experimental notes and verification](particle-lab/README.md)

![Earlier 0.4 gameplay showing a particle-based planet after relaxation](media/particle-lab-stable.jpg)

## Aftermass 3D — Beta 0.48 · Director

Move from System to Overhead to Horizon. Choose the body or group to follow before you start the move.

A 3D space sandbox with deformable worlds, 49 scenarios, measured planet elevations and textures, stellar evolution, tidal disruption, simulated water and climate, surface sculpting, orbit planning and a local checkpoint. Latest update: regional terrain slope map and surface probe measurements reveal steepened terrain around impact craters and sculpted terrain without changing physics.

**Orbital Calibration:** A startup benchmark measures actual WebGL rendering and selects display resolution and distant mesh detail. Surface → Startup graphics profile offers manual controls. All scenarios, physics and textures are preserved.

**Smooth Orbits:** distinct globe icon, version badge and lower CPU rendering preparation by reusing per-frame lighting and eclipses. Matched mock-WebGL solar system preparation was 29.68 → 19.96 ms; compact binary 44.84 → 23.24 ms, with identical draw/upload geometry and body state. Includes 0.44 cooling fragments and collision aftermath. These are CPU measurements, not device FPS.

[**Play Aftermass 3D in your browser**](https://forty-299.github.io/Aftermass/3d/?build=0.48) · [**Download Aftermass 3D (offline HTML ZIP)**](https://github.com/forty-299/Aftermass/raw/refs/heads/main/downloads/Aftermass-3D.zip) · [3D notes and texture credits](3d/README.md)

Extract the ZIP and open the HTML in a WebGL-capable desktop browser. The hosted edition is optimized for mobile; phone-sized controls tested in Chromium, not on a physical iPhone. The simulation is a game approximation, not a scientific predictor.

![Aftermass 3D: mapped slopes of an asteroid impact crater](media/3d-terrain-survey.jpg)

![Aftermass 3D: water escaping a hot asteroid](media/3d-water-escape.jpg)

![Aftermass 3D: atmospheric water deposited as ice](media/3d-frozen-steam.jpg)

![Aftermass 3D: atmospheric steam and surface water](media/3d-steam-rain.jpg)

![Aftermass 3D: axial tilt and seasonal sunlight](media/3d-seasons.jpg)

## Aftermass 2D — v10.38 (original particle edition)

The original 2D cross-section sandbox remains available and now includes optimized terrain redrawing, Grain Camera and an animated Forty Studios opening. Smash planets together, ignite gas and experiment with particles, liquids and compact objects.

[**Download Aftermass 2D for Windows**](https://github.com/forty-299/Aftermass/raw/refs/heads/main/downloads/Aftermass-Magma-Windows.zip) · [**Play the 2D browser demo**](https://forty-299.github.io/Aftermass/?build=10.38)

The full Windows game has 36 scenes and the complete toolset. It opens directly and plays offline. The Magma browser demo has nine scenes and opens directly in a browser, including on iPhone. The [mobile pulsar playtest](https://forty-299.github.io/Aftermass/playtest/pulsar/) is a separate snapshot.

## Aftermass 2D update history

## Latest update · v10.38 Director

In Aftermass 2D, try Pulsar meets black hole. Shot B follows the pulsar core and C follows the black hole. Use Set to replace either shot with a fixed view.

## v10.37 Local Motion Spread

The cutaway Pan probe now measures mass-weighted RMS grain velocity relative to local bulk motion. A uniformly drifting region shows zero spread; opposing flows can show high spread even when their net speed is near zero. Read-only measurement in game units, not a temperature estimate. Existing phase, flow, origin and direction readings and physics are unchanged.

## v10.36 Escape Drag Repair

Escape cancels pending Move, Velocity and Spin edits without hiding the inspector or applying the edit when the pointer is released. The preview and selection are cleared; ordinary completed gestures, keyboard shortcuts and physics are unchanged.

## v10.35 Interrupted Drag Repair

An interrupted placement, velocity or spin gesture now removes its preview immediately, even when the simulation is paused. Losing focus also ends an active brush drag so material changes cannot continue unattended. Normal completed gestures and the physics solver are unchanged.

## v10.34 Manual Impact Pause Repair

The ordinary Step button now respects the ocean-impact first-impact pause, stopping at the exact first recorded solver collision instead of completing the remaining ticks in a nine-tick batch. Unarmed stepping and stepping after a recorded impact still advance nine ticks. Forces, materials and scene definitions are unchanged.

## v10.33 Touch Camera Repair

Two-finger zoom now releases automatic camera locks just like manual panning, preventing a followed black hole or disk body from snapping the view away from the touch midpoint. The pinned cutaway probe also clears when a pinch begins. Existing zoom limits, tools and physics remain unchanged.

## v10.32 Paused Readings Repair

A paused scene could draw a final frame inside the readout throttle window and never refresh the probe afterward, leaving readings from the previous camera or scene. Pending readouts now survive the frame, and the probe reads after camera rendering. Reset clears the pinned touch probe, label and measurement ring immediately. No solver, material physics or scene changes.

## v10.31 Stellar Halo Visibility

When a star's gas halo is entirely offscreen, skip its canvas gradient and, for binary stars, the associated heated-grain color scan. Visible halos retain their existing colors and blending. No particles, gravity or thermal behavior are changed.

## v10.30 Shockwave Render Culling

Supernova and kilonova shock flashes and wave rings skip canvas work when entirely offscreen, while the full ejecta scan still determines every wave sector. Reuses the frame projection and wave limit, preserving partially visible effects, ordering and simulation physics.

## v10.29 Stellar Glow Culling

When viewing stellar birth, collapse and merger effects, wholly offscreen optical glows no longer allocate gradients or draw rectangles. Partially visible halos are retained, including an antialiasing margin. The stellar-birth pass also reuses each visible core parcel’s optical calculation instead of computing it twice. This is rendering only: particles, thermal state, simulation and visible glow ordering are unchanged.

## v10.28 Local Origin Mixing

The material cutaway probe now reports the local mass share of existing origin tags, including Earth and Theia in their impact scenarios, ocean planets, added object IDs and loose grains. Up to three leading tags and the remainder are shown within the same measured probe radius. The values describe current tagged simulated grains, not chemical provenance after material loses individual identity. No new particles, physics changes or extra neighborhood scan.

## v10.27 Visual Material Probe

Open the material cutaway in Pan mode, tap or hover over material and choose a local probe radius. A cyan ring reveals the exact sampled neighborhood; a gold arrow shows its measured mass-weighted net flow direction. Opposing flows can cancel and a stationary neighborhood has no arrow. The arrow indicates direction only, not a speed scale or a prediction. The overlay uses the same sample as the local readings, works independently of adaptive canvas resolution and requires no extra simulation particles or terrain rendering.

## v10.26 Fast Starfield

Fast Graphics now caches its fixed starfield at the game's actual canvas resolution. Ordinary non-lensed frames reuse one background image instead of repainting all 145 stars and the background every frame. Black-hole lensing and detailed graphics remain dynamic. Resizing and graphics scale changes rebuild the cache. Simulation, particle count and material behavior are unchanged.

## v10.25 Material Fate History Inspector

Readings → Material Fate Lab now lets you scrub actual retained material samples, inspect the recorded phase composition and plot value, and return to the latest reading. A vertical chart cursor stays attached to the selected simulation tick through new samples; if the sample ages out of the 480-entry history it moves to the oldest retained sample. The map and live tracked-grain highlights remain at current time, not at a reconstructed past state. Selecting earlier samples does not change physics, recorded data or CSV exports.

## v10.24 Faster Orbital Trails

Orbital and debris trails now project their points using the same camera transform once per draw, instead of allocating a temporary pair of coordinates for every vertex. Normal Moon-orbit traces and black-hole flyby debris retain the same points, colors, opacity and trail limits. 372 exact drawing-command comparisons across both editions passed; live Moon orbit and asteroid-capture tests confirmed the traces while paused and advancing. This is a rendering optimization only: gravity, particles and recorded paths are unchanged.

## v10.23 Faster Low-Lag Terrain

The fallback terrain renderer (including Low lag and frozen material views) now reuses one material color vector per frame and skips unnecessary blending for pure rock pixels. Mixed ice/iron colors and phase transitions are unchanged. Pixel comparisons across normal, sharp, cutaway, frost and legacy views verified identical output. No changes to particle counts or simulation.

## v10.22 Lighter Terrain Buffers

The textured-terrain renderer allocates and clears only the fields used by the currently selected surface or cutaway. Ordinary shaded surfaces need eight of twelve raster channels; pure accreted-rock cutaways need only three. Switching modes initializes all required fields before drawing, including after resizing. Pixel comparisons covered repeated shaded, layered-cutaway and accreted-rock views; physical material, heat, particle counts and scene details are unchanged.

## v10.21 Local Phase Probe

Material cutaway now shows local mass shares for solid and molten rock/iron, water, ice, gases, plasma and other phases in the selected radius. The largest three phase groups are shown explicitly, with remaining phases grouped together. This uses the same phase definitions as the global material census and includes hidden/filter-isolated grains; black-hole markers are excluded as in the original probe. No particle or physics changes.

## v10.20 Flow Direction Probe

The cutaway probe now reports a screen-relative net-flow arrow and bearing plus alignment: mass-weighted bulk speed divided by mean grain speed. Opposing currents may cancel even if the grains are moving rapidly. Near-zero drift has no direction, and unmoving or unknown velocities are handled explicitly. The local scan, particle count, forces and scenes are unchanged.

## v10.19 Local Flow Probe

The Material cutaway probe now reports bulk motion (the magnitude of the mass-weighted mean velocity) and the mass-weighted mean individual grain speed, in simulation units per second. Opposing motion can produce a low bulk speed even while individual grains move quickly. Both readings use the selected local radius and existing particle velocities, with no extra particles or physics changes.

## v10.18 Faster Gravity Contours

Gravity-map rendering now classifies each potential-grid cell once, generating segments only for levels that cross it. Path coordinates, contour levels, ordering and physics remain identical. The gravity-field overlay uses fewer redundant checks, without changing the simulated grains or forces.

## v10.17 Local Thermal Probe

In material cutaway, point to a region in Pan mode and choose the 5, 10, 20 or 40 simulation-unit probe radius. Alongside its existing composition and mass readings, the tooltip now shows the sampled mass-weighted mean heat index and coldest-to-hottest range. The index is a game reading, not Kelvin. The tooltip stays within the viewport vertically. No physics or particle changes.

## v10.16 Faster Stellar Gas Shading

The luminous-gas raster now shares exact surface-granulation sine values across each row and column, rather than repeating the same work for every glowing pixel. This preserves the existing gas, plasma and star texture appearance and all simulated particles. No physics changes.

## v10.15 Faster Gravity-Lensed Skies

The sky renderer finds visible black holes directly in a single pass and stops at the existing twelve-lens limit. The same lens positions, radii, order and gravitational-lensing visuals are preserved; the particle simulation is unchanged.

## v10.14 Faster Grain Colors

Material cutaway reuses the existing precomputed species palette instead of parsing the same hexadecimal colors every time it renders condensed hydrogen, nitrogen, carbon dioxide or argon. Grain view also avoids allocating a second RGB array per ordinary grain. Temperature and phase-dependent colors, particle counts, simulation, and all scenes remain unchanged.

## v10.13 Local Composition Probe

View → Local probe radius now offers 5, 10, 20 and 40 simulation-unit sampling ranges. With Material cutaway enabled, hover or tap a grain in Pan mode to see local material mass percentages, the actual number of sampled grains and total mass. Sampling does not move, create or remove any material; the previous 10-unit default and cutaway focus behavior remain unchanged.

## v10.12 Faster Grain Inspection

Hover/tap probing selects the nearest visible grain or matching black-hole marker in one read-only pass, preserving the original marker priority, hit radius and tie behavior. The tooltip stays visible between matching readings and avoids unnecessary text, class and position changes. This reduces inspection work without lowering particle counts or changing physics, local composition readings, or the current scene.

## v10.11 Material Census Snapshots

Readings → Material census now shows each group's share of all simulated mass alongside its count and mass. Switch between material and phase, and export the displayed timestamped census as CSV (including zero-count categories). Counts include offscreen grains and jets. Mass uses game units. Export never advances or changes the simulation.

## v10.10 Faster Live Readings

The simulation readings now combine material totals and viscosity in one pass and avoid calculating speed, mean temperature and bond diagnostics that the panel never displays. Complete diagnostics remain available for tests. All displayed totals and the underlying simulation are unchanged; the improvement targets the CPU cost of the routine readings refresh.

## v10.9 Fragment Snapshot Export

Readings → Fragment Observatory → Scan now → Export sampled clumps (CSV). Save the exact displayed sample with world time/tick, whole-scene condensed and gas/plasma mass, detached mass, and detailed measurements for the largest six clumps: composition, mass share, orbital estimates, spin, temperature index and radius. Unresolved values are blank. Counts and mass totals include smaller clumps, even when they're not individually listed. Game units and approximate estimates are explicitly labeled; this is not a physically calibrated planetary measurement. Export does not advance time, rescan or change the world. Previous physics, rendering, and scenes are preserved.

## v10.8 Faster Fragment Observatory

Large scans now reuse the exact ordered neighboring-cell lists rather than repeating nine grid lookups for every grain. This avoids allocating a combined particle/jet list. Scans still report identical clump membership, masses, temperatures, spin, camera targets and bound/escape estimates. Small scenes retain the original neighborhood traversal; physics, particle counts, visual textures and all existing tools are unchanged. Benchmarks measure fragment-scanner work only, not whole-frame FPS.

## v10.7 Phase Share

View → Material phase view → Isolate phase now shows the selected phase’s live grain count, total mass and percentage of simulation mass, including offscreen grains and jets. This readout uses the same phase classifier as the renderer, updates from the existing throttled readings only while the controls are visible, and does not change simulation state. Tested live ocean vaporization and molten rock / iron in Earth–Theia.

## v10.6 Faster Gas Rendering

The detailed optical renderer now skips empty corners of non-tail gas kernels using conservative per-row bounds. The original exact coverage and optical accumulation remain, including a safety margin; stellar ejecta tails are untouched. Matched CPU kernel tests across 1,500 gas parcels produce exactly identical optical fields, with observed improvements in the kernel alone (not a whole-frame FPS claim). No changes to physics, particle counts, scene limits or phase filters.

## v10.5 Phase Isolation

View → Material phase view → Isolate phase. Show only liquid water, water vapor, molten rock, plasma or any other existing phase. Grains remain in the simulation, and the filter follows their actual state changes. Returning to the normal view restores all phases. No physics changes or particle reductions.

## v10.4 Fragment Spin
Open Readings → Fragment observatory after an impact. The six largest sampled clumps now show their net spin direction and estimated rate, mass-weighted RMS radius, and actual minimum and maximum grain heat index. The spin estimate is derived from the grains’ angular momentum relative to the clump center; it is not a rigid-body rotation or physical Kelvin temperature. Single grains have unresolved spin. No physics or particle-count changes.

## v10.3 Recent Orbit Distance

Launch an orbit, then open Readings → Orbit Tracker → Recent orbit distance. Chart the recorded center separation and its closest/farthest observed values from the existing trail, up to 960 recent samples. The graph uses actual measured trajectory data, not predicted periapsis or apoapsis. Irregular or disrupted bodies can make center tracking unreliable. No new simulation work or particle reductions are required; the chart only refreshes while visible and the recent trail changes.

## v10.2 Live Orbit Diagnostics

After launching a body, open Readings → Orbit Tracker → Live orbit diagnostics. See current radial and sideways velocity, approximate escape speed, and a binding estimate from the surviving original tracked grains. Positive radial speed means moving away; negative means approaching. The estimate uses two softened gravity centers and does not account for tides, disruption or other bodies; shared/missing centers and gravity-off are reported explicitly. No changes to simulation physics or particle counts.

## v10.1 Orbit Workshop

Tools → Place object → choose Orbit clockwise or counterclockwise → Orbit workshop. Enter a distance and bearing, vary sideways and radial speeds as percentages of the softened circular launch speed, then Preview (pause). The actual template mass and current inner-system mass determine the starting relative velocity. A bounded two-center trajectory predicts possible envelope contact, a finite path or a bound/escape energy estimate, shown in the chart and as a dashed line on the canvas. The line is only an estimate (multiple bodies, deformation and tides can change the live orbit). Preview never spawns anything or steps time. Launch planned body inserts the real particles only after a fresh check. Original automatic and click-to-launch circular orbits are unchanged; the existing physics solver, scenes and UI controls are preserved.

## v10.0 Material Fate Lab

Open **Readings → Material Fate Lab**, select one or two existing groups, and Start recording before impact. The lab follows the same original grain references even if their IDs or group assignments change. Compare the mass-weighted phase fractions, surviving original-grain mass and heat index, with optional cyan/amber sampled map markers, a live history plot and downloadable CSV. It tracks starting mass as a fixed tracer weight: a missing grain is no longer individually identifiable, not proof that its material disappeared. History keeps the latest 480 samples (one every 0.2 simulated seconds), and reset starts a fresh record. No changes to physics, particle counts, gas or stellar behavior. Browser ocean collision and full-game Earth–Theia trial tested; all 45 existing scene choices preserved.

## v9.9 Fragment Observatory

Open Readings → Fragment observatory in a grain-based scene. Scan the actual current connected clumps after impacts, including offscreen debris. The six largest samples show mass, grain count, heat/melt indexes, composition, and relative speed and separation. Estimated binding is an approximate two-body check, not a claim that a moon has formed. Gas/plasma are counted separately. Center on a sampled clump, or follow its original grains as they heat, split or merge; the camera releases on reset or manual pan. Optional live scanning is throttled and the default is manual, so hidden readings do not consume simulation time.

The gas-pressure pass now skips unused spatial-grid construction when no current particles or stellar outflows are gas. Matched 8,000-grain, gas-free CPU pressure-pass microbenchmarks were 33–84% faster; this is the pressure pass alone, not total frame rate. Exact old/new particle states matched through the tested collisions, accretion, gas clouds, pulsar outflows, orbits and 8,000-grain scenes. All nine demo and 36 full-edition scene choices remain.

## v9.8 Faster Detailed Interiors

The browser demo now calculates each grain’s detailed inner-core blend and material flags once per particle, matching the existing full-edition optimization. Both editions also reduce temporary array allocation in material color mixing. Density, heat and material weights are unchanged; physics is unchanged.

## v9.7 Faster Grain View

Grain rendering reuses the camera transform once per frame, avoids per-grain coordinate allocations, and preserves glowing edges while panning. No physics, material, particle-count, or scene changes.

## v9.6 Black-hole Lensing Speed

The background lens renderer now precomputes immutable star colors and brightness, and evaluates the selected lens distance only once. Twelve matched lensing configurations (mobile/desktop, fast/detailed, 1–12 lenses) produced identical drawing commands; CPU time in the largest test dropped 9–15%. This is an isolated renderer benchmark, not overall FPS. All particle physics and counts are unchanged, and Astra's centered intro and adaptive graphics remain intact. The demo and packaged game HTML were both exercised on Chrome, including a moving pulsar and black hole.

## v9.5 Gravity Contour Speed

The View → Gravity contours overlay packs mass coordinates, reuses squared grid-axis distances, and skips cells without contour crossings. Matched synthetic 8,000-grain tests reproduced every contour segment exactly and reduced overlay calculation CPU time by 66–86% across the tested viewport sizes. This is a rendering benchmark, not overall FPS. All simulation behavior, particle counts, scenes and Astra's molten-core intro are preserved. Both the browser demo and full game were tested with moving simulation bodies and the contour view enabled.

## v9.4 Molten Core Intro

A pulsing molten core and orbiting markers show the cross-section theme. Real startup graphics calibration, manual overrides and simulation behavior remain unchanged.

## v9.3 Startup Device Calibration

A new cutaway-themed loader tests the browser and automatically chooses rendering settings; manual graphics remain available. Existing gameplay and physics remain unchanged.

## v9.2 Cutaway Kernel Speed

The default material cutaway now bypasses the unused temperature raster and reuses row geometry per grain. Matched tests with 8,000 grains preserved rendered pixels, scan data, ejecta and upload bounds through 39 frames (including view and quality switches). Heat accumulation in the cutaway fell from over 22 million redundant raster writes to zero across those frames. Temperature visualization and shaded terrain still update normally; no particle, physics, resolution or scene count changes. Rendering CPU measurement only, not device FPS.

## v9.1 Terrain Shading Reuse

Fast graphics and fallback terrain reuse exact static mineral texture shading while temperature, density, lighting and grain motion continue updating. A matched 8,000-grain moving terrain test eliminated over 99% of repeated texture trigonometry after warmup with identical pixels and ejecta. No particles, resolution, scenarios or physics removed. This measures rendering work, not FPS.

## v9.0 Cutaway Identity & Gas Rendering

A distinct cross-section icon and visible header version badge. Gas drawing caches projection and skips spectral processing for wholly offscreen natural hydrogen. In matched synthetic 8,000-grain cutaway views, spectrum calculations fell from 8,000 to 80 with identical rendered pixels, opacity and uploads. The full game still has 36 scenes and demo nine. No physics or parcel count change.

## Terrain Color Culling

The original terrain renderer now derives cutaway colors only for kernels that intersect the visible raster and projects grains with cached frame coordinates. In a controlled 8,000-grain sparse view, material-color calculations fell from 6,000 to 60, while 14 comparison frames retained identical raster bytes, upload bounds and ejecta draw calls. No physics, grain count or graphical quality changes. This is a renderer-work measurement, not an FPS claim.

## Material Phase View

Open View → Material phase view. Each visible simulated grain and active stellar jet is colored by its actual phase using the same classification as the Phase Census: solid and molten rock/iron, ice, liquid water, other liquids, water vapor, rock vapor, other gas, plasma and compact remnants. Colors change as the material changes; the legend explains every category. Off-screen parcels remain simulated. Switch back to the ordinary cutaway or temperature view without resetting. No physics changes.

## Grain Trace Export

Tools → Actions → Trace, select a grain, run or step the experiment, and choose Export trace CSV. The last 180 sampled observations (one per six physics ticks, about 12 simulated seconds) include elapsed time, position, velocity, speed, heat, mass, material and phase in game units. Export is available even if the tracked grain was removed; selecting another grain or resetting clears it. Physics is unchanged.

## Thermal View Culling

Temperature view skips off-camera parcels that cannot overlap the screen, retaining a two-pixel edge margin, original particle draw order, colors and radii. Camera scale and center are computed once per frame, and active gas jets are drawn without copying the particle array. All particles remain in the simulation. Matched draw-call tests verify visible output and edge overlap while zooming and panning; this is not a measured frame-rate claim.

## Scene Library

Open Scene → Find an experiment to search by name or category across your edition’s existing scene list. Filter without restarting the current simulation, then click a result to load it. The selected experiment is marked current. All 36 full-game and nine demo scenarios remain available. No physics or scene changes.

## Phase Census

Readings → Material census → Group by Phase now reports mass and parcel counts for solid and molten rock/iron, ice/frost, liquid water, other liquids, water vapor, rock vapor, gas, plasma and compact remnants. Rock and iron melting follows the existing normalized heat thresholds. Tested the ocean impact at one simulated second: 21 water parcels (9.03 mass units) vaporized while total mass remained 755.2. In the full Earth–Theia trial 237 parcels (215.92 mass units) became molten by one second; total remained 1,536. No physics, particle count or scene changes.

## Material Census

Open Readings → Material census for actual parcel counts and mass in game units, grouped by material across the entire scene, including off-camera material and active ejecta. Water/rock vapor stay in their material categories; compact remnants and mixed stellar matter have separate rows. Unknown composition is labelled other/unlabelled rather than guessed. Updates only while open; no physics or scene-limit changes. Tested full Comet & atmosphere and demo pulsar flyby, including transfer of 1.9 mass units into 79 jet parcels with total mass 10,200 unchanged at one simulated second.

## Atmosphere Regions

Gas and plasma rendering now clears only the prior visible gas footprint, avoids copying the combined particle array when ejecta is present, and skips unused calculations in Fast graphics. In 13 controlled frames covering moving, disappearing and returning clouds, resize, grain view, hot ejecta and two detail modes, the rendered rasters and draw calls were identical; cleared pixels dropped from 1,560,560 to 208,910 per build (86.6% less). This is a synthetic canvas-work reduction, not a measured FPS gain. Particle physics and scene limits are unchanged.

## Thermal Trace
     
Choose Tools → Actions → Trace and select a real grain to see the recent heat curve and the lowest/highest normalized heat measured since selection. The curve samples every six physics ticks, up to 180 points (about 12 simulated seconds); range includes every tracked physics tick. Reset, Escape or a new selection clears the history. No changes to physics or particle counts.

## Terrain Regions

The simplified terrain renderer clears and uploads only the rectangular area covered by the previous or current surface rather than the whole view. Moving, panning, off-screen bodies, material cutaway toggles, frost and resize preserve the same output. In 13 controlled renderer frames the raster bytes and ejecta calls were identical while the number of uploaded pixels declined from 995,400 to 11,992; this is a sparse-scene transfer test, not a whole-game FPS claim. Tested the demo ocean impact and full layered Earth–Theia through actual contact at 0.67 s with Fast graphics on. No changes to particle physics, limits, tools or the detailed-lighting path.

## Grain Camera

Choose Tools → Actions → Trace and click a grain. Follow traced grain locks the camera onto that actual moving particle while the cyan motion trail and live readings continue. Release grain camera, pan manually, or return to another camera view to unlock it. Reset and lost particles clear the lock. Physics and scene limits are unchanged.

## Forty Studios Opening

Both 2D builds show the molten core in a short animated, skippable opening before the existing game menu. Reduced-motion support, no gameplay or scene changes.

## Motion Trace

Choose Trace and click a grain to see its actual speed, displacement from selection and elapsed simulated time. A cyan dashed trail follows recent positions (sampled every six physics ticks, limited to 180 samples); heat and phase changes remain visible. Esc or Reset clears tracking. The tracer does not change the solver, particle counts or time step.

## Precision Time

In **Scene → Simulated time to advance**, choose a single physics tick (1/90 simulated second) or 10 seconds, in addition to the previous 0.2, 1 and 5 second options. The panel displays the current simulation time, exact target and ticks remaining while advancing. Stop advancing pauses early; Reset clears the trial. The original timestep, physics and scene availability are unchanged. The full Forty Studios logo rotates slowly in the upper-left of the simulation with reduced-motion support, and is included in saved PNGs.

Browser verification: the demo reached tick 1, then tick 19 after 0.2 seconds, stopped a long advance early and reset to tick 0. The full game HTML reached tick 91 after one tick plus one second, and a blank trial reached exactly tick 900 at 10.000 simulated seconds. PNG export verified. The Windows package retains the original direct executable and WebView2 loader; native Windows launch was not re-tested.

## Optical Culling

In both editions, the radiation-screen solver now skips only material provably outside the outermost optical-depth bands before doing distance calculations. This reduces unnecessary work in wide, crowded sandboxes without changing the radiation or shielding model, the gravity solver or any particle state. In an isolated 8,000-grain wide-field benchmark, the same 250-screen calculation had median times of 101.85 to 70.10 ms for a pulsar and 58.40 to 21.10 ms for an ordinary stellar source. Every sampled transmission result was identical. These are screen-solver timings, not whole-game FPS.

## Live Stellar Aging

In **Stellar evolution lab → Scene → Lifetime fuel clock**, choose Normal, 10× or 100× aging without restarting the current simulation. This changes only the lifetime-fuel depletion rate while a star is sustaining fusion; heating, gravity, orbital time, measured contraction and the remnant classification remain governed by the same game model. Choosing a different scene and returning to the lab restores the normal clock; Reset preserves the selected rate.

In a paired experiment, two young blue main-sequence stars merged normally with all 546 original grains before two simulated seconds. With the normal clock, the merged star still had 94.26% fuel at twelve seconds. Changing to 100× at two seconds preserved every particle state at the instant of the change; fuel exhausted and the merged star contracted approximately 9%, leaving a neutron star by six seconds. A matched yellow-dwarf merger aged at 100× left a white dwarf by ten seconds, whereas the ordinary clock left it alive. These are simplified sandbox lifetime experiments, not calibrated astrophysical ages. Available in both the full Windows game and nine-scene browser demo.

## Stellar evolution browser demo

The browser demo now includes **Stellar evolution lab** in its quick-start menu and scene picker. Experiment with two stars merging, fuel exhaustion, white dwarfs, neutron stars, pulsars, core-collapse supernovae, black holes, and material falling back onto a newborn remnant. The same star mass, fuel, rotation and ejecta controls, live remnant readings, outflow tally and smooth fallback visualization are available in the demo. The other eight demo scenes remain available; the full Windows game still contains 36 scenes and the complete toolset. All nine demo scenes opened and advanced in a touch-sized Chromium browser test, and six matched stellar evolution trials reproduced the Windows solver's particle states and outcomes.

## Fallback Light

The full game now shows a short, continuous collapse transition when a newborn neutron star or pulsar gains enough returning mass to become a black hole. The last actual resolved compact-core positions supply a contracting, fading light echo while the black shadow becomes visible over 0.6 simulated seconds. Surrounding ejecta continue moving normally; the black hole's mass, capture radius, forces and formation time are unchanged. This is a visualization of collapse, not additional light-emitting matter. Fast graphics skips the transition, and thermal view continues to show real particle states.

Try **Stellar evolution lab → Scene** with two blue stars, 15% fuel, 0° approach, speed 200 and 50% supernova launch speed. The neutron star collapsed after 0.87 simulated seconds. The visual trace used all 19 surviving compact-core positions and disappeared after 0.6 seconds. Five matched simulation checkpoints through the transition had identical particle states and remnant mass ledgers to the previous build. Readings now also correctly distinguishes a falling-back pulsar from a neutron star. The full Windows build is updated; the limited browser demo is unchanged.

## Compact Fallback

Newly formed neutron stars and pulsars from stellar evolution can now gain mass from bound gas returning to their actual resolved surface grains. Gas must intersect the surface on an inward trajectory; a wide miss, unbound high-speed flyby, or outward-moving parcel is not accreted. The surface model uses the existing 4.3-unit gas/contact radius and a softened game-gravity binding estimate. Infall increases the mass and shifts the velocity of the live compact core, conserving mass and linear momentum. Relative impact energy is dissipated at the unresolved surface; intrinsic rotation and radiation from the accretion are not simulated. If the growing neutron star crosses the existing game-scale compact support limit of 4,500 mass units, it collapses into a black hole. Other matter and unaccreted ejecta remain in the sandbox. Placed compact objects and older standalone nova fixtures keep their existing mechanics.

Try **Stellar evolution lab → Scene → Supernova launch speed** (standard, 50%, 25%, or 200%). The same evolved blue-star pair (15% fuel, head-on at 200 u/s) initially made a neutron star at 0.33 seconds. With standard ejecta speed, seven original ejecta parcels returned to its surface, growing its mass past the support limit at 1.21 seconds. At half launch speed, eight had settled by 0.87 seconds and the core collapsed earlier. At double launch speed the same neutron star still held all 19 compact grains at ten seconds with four settled ejecta and no secondary collapse. An off-axis evolving blue-star pair produced a pulsar that remained a pulsar for ten seconds. **Readings → Stellar remnants** distinguishes actual ejecta settled on a core from matter swallowed by a black hole and records the fallback-driven collapse. Counts reconcile to original launch mass. These are simplified sandbox outcomes, not calibrated stellar evolution. The full Windows build and README are updated; the limited browser demo is unchanged.

## Nova Remnants

The full game now shows **Readings → Stellar remnants** after the latest nova or envelope-shedding event. It tracks the original ejected parcels (including ones outside the camera), their launch mass, the fraction swallowed by black holes, current surviving remnant mass, and the real RMS spread of remaining ejecta. It does not label far-away material as permanently escaped. A new event or Reset starts a fresh record. Solar wind and jet outflows are still counted separately; adding unrelated material to a newborn black hole grows it without counting that material as original nova ejecta.

In the Stellar evolution lab, a blue supergiant starting at 0.08% fuel collapsed into a black hole after 0.33 simulated seconds. Of 248 actual ejected grains, 154 fell back into the hole by five seconds, leaving 94 in the simulation. The black hole grew from 11,520 to 26,721 game mass units; about 62% of launched ejecta mass had been recaptured. At ten seconds, 193 of the 248 were swallowed. A matched evolved blue-star pair left a neutron star with 248 ejecta grains still present at ten seconds, while a depleted yellow dwarf left a white dwarf with an expanding nebula. These are measured sandbox outcomes, not calibrated astrophysical predictions. No forces, event thresholds, or particle states changed. The limited browser demo remains unchanged.

## Stable Stellar Mergers

In **Stellar evolution lab**, young stars can now actually become one surviving star rather than retaining two independent stellar identities inside the same mixed body. A merger requires prior real particle contact, closely overlapping centers, at least 55% local mixing relative to the smaller star's mass, low relative center velocity and a coarse game-gravity binding check for nine consecutive observations. Breaking those conditions resets the hold. The conversion changes the identity of the original live grains, not their positions, mass, velocities, temperatures or phases. Remaining fuel is mass-weighted, the progenitor mass estimate is combined, the existing heat targets are averaged, and cross-source pressure blends gradually into the internal-star pressure. Orbit selection and stellar fuel readings recognize the combined body.

In the standard young yellow-dwarf pair, all 404 grains were retained at merger after 1.87 simulated seconds and remained one star at five seconds. Two young blue stars merged after 1.93 seconds with all 546 grains; an off-axis yellow-dwarf encounter needed 3.60 seconds, while the wide blue-star flyby remained separate. The evolved massive pair still produced a supernova and neutron star rather than being forced to merge quietly. Exact before/after identity-change comparisons confirmed unchanged physical grain state. In a controlled late-life checkpoint, the actual merged blue star subsequently lost its fuel, contracted and produced a neutron star using the combined progenitor estimate. The limited eight-scene browser demo remains unchanged.

## Stellar Evolution

The full Windows game now has **Stellar evolution lab**. Choose a primary star, optional companion, remaining lifetime fuel, initial rotation, and approach speed or offset. Normal placed stellar objects also use finite lifetime fuel and can evolve in the sandbox; **Readings → Stellar lifetime fuel** reports their remaining fuel and latest outcome. The final-stage model does not simulate every stage of nuclear burning. After a supported star exhausts its fuel, fusion heating stops and gravity must produce measured contraction before a death event. A lower-mass star sheds a resolved gas envelope and leaves a cooling white dwarf rather than undergoing a core-collapse supernova. Massive progenitors can leave a neutron star, a rapidly rotating pulsar, or a black hole. The classification uses approximate progenitor mass categories, live retained mass and spin; these are game-scale thresholds, not predictions of real stellar evolution.

At 0.08% remaining lifetime fuel, the matched single yellow dwarf formed a white dwarf, the blue main-sequence star formed a neutron star (pulsar with rapid rotation), and the blue supergiant formed a black hole. Measured contraction precedes these events. Deep encounters between evolved massive stars can trigger collapse after actual energetic cross-star particle contacts and overlapping cores; young stars and misses are not automatically destroyed. In matched 15%-fuel trials, two blue stars formed a neutron star head-on or a pulsar in an off-axis deep impact, while a blue star plus blue giant formed a black hole. The 100%-fuel blue pair and wide miss produced no supernova during the same two-second trial. The outcome tests closed remnant plus ejecta mass and linear momentum to numerical precision at the event; existing wind and jet outflows remain separately accounted for.

In **Star ignition**, the live lifetime-fuel clock can be accelerated after ignition without resetting the simulation. The 5,000-mass cloud formed a star first, then exhausted its fuel with 500× aging and contracted into a white dwarf with a nebula. All 576 original hydrogen parcels were accounted for as transformed, not swallowed; the mass budget closed. This is simplified envelope shedding and core collapse, not a full stellar structure or nucleosynthesis calculation. The existing eight-scene browser demo remains unchanged; the new lab and lifetime controls are in the full game only. Scientific background: [NASA's Star Lifecycle](https://science.nasa.gov/mission/webb/star-lifecycle/).

## Buried Core Cooling

Ordinary rock and iron planets now use the same local contact-based thermal shielding approach previously used in the layered Earth–Theia scene. Buried grains lose heat more slowly; exposed grains retain the original cooling rate. The accreting-rock pressure and cooling model, gaseous phases and compact stars retain their existing cooling paths. No fixed hot core, new heat source or arbitrary planet radius. In the same five-second asteroid-ocean impact, original inner iron grains (initial radius under 12 u) retained a mean heat index of 0.512 instead of 0.500, with the same 931 grains and five water-vapor grains. Desktop packaged game content and touch browser demo reproduced this result and reset successfully. Heat is a normalized game index rather than Kelvin; this is a local insulation approximation, not a geological cooling-timescale model. Both editions include the change.

## Outflow Budget

In the full Windows game, open **Readings → Stellar outflows** after a star begins releasing wind or a pulsar emits jets. Separate live counts and mass totals show emitted parcels, active parcels, expired parcels, and parcels swallowed by black holes. Expiration after 1.4 simulated seconds is an existing performance simplification, not physical disappearance. In the Star and ice moon scene at five simulated seconds, 50 wind parcels (0.900 mass units) had been emitted: 16 remained and 34 had expired. In Pulsar meets black hole at one second, 90 jet parcels had been emitted, 79 remained and 11 were swallowed (0.264 mass units). Counts and mass reconcile exactly to floating-point tolerance. A corrected black-hole readout now distinguishes ordinary stellar wind from pulsar jets even when both are swallowed, and the pulsar capture denominator counts only jets. That correction also applies in the limited demo; the new full-game outflow panel is not added there. All eight matched scene particle and outflow states stayed identical after two seconds, excluding the corrected observational counters. No forces, emission, or lifetime changes.

## Stellar Shadows

Ordinary stars, white dwarfs and neutron stars now account for intervening material when heating nearby matter, not just pulsars. The lightweight columns begin at the luminous body's nominal surface rather than the center; denser foreground material attenuates the simplified radiative heating behind it. The actual wind and jet particles are unchanged. In a stationary yellow-dwarf experiment a rock screen reduced the target's radiative heating increment by about 58% compared with no screen; thin nitrogen barely attenuated it and dense nitrogen attenuated it considerably more. Matter behind the target had no effect. The desktop and touch Blank sim tests with a red dwarf and two asteroids reproduced the screening. In a one-second touch demo test (a red dwarf and an ice moon), 171/213 water grains were vapor rather than 177/213 before. In the full Star lab after two seconds, mean water heat changed from 0.537 to 0.515; impacts still heated the material, and all the water eventually vaporized in the five-second test. This is a coarse game-unit light/heat approximation, not calibrated radiative transfer. Both editions include this change. Pulsar-only, cold accretion, ocean, layered Theia, binary, ignition and black-hole test states stayed identical at two seconds.

## Pulsar Shadows

Dense matter between a pulsar and another object now attenuates the existing heat and wind. A lightweight angular/radial column model measures the mass actually in the way, so a rock shield or dense gas cloud can reduce exposure; material behind the receiving grain cannot shield it. No static protective ring, forced collision or change to jet particles. Try Blank sim: place a pulsar, two asteroids on opposite sides, and a third asteroid in the path of one. At 0.2 simulated seconds in the desktop test, the exposed asteroid reached a mean heat index of 0.151 while the screened asteroid remained at 0.107 (initial 0.105); before this update both reached about 0.166. The touch demo reproduced this outcome. In isolated tests a dense nitrogen screen reduced the wind kick more than a thin screen, while matter behind the target had no effect. This is a coarse game-unit opacity approximation, not measured astrophysical radiation transport. Both editions include the change; unrelated accretion, ocean, layered Theia, binary, ignition and black-hole orbit test states stayed identical at two seconds.

## Stellar Irradiation

Spawned particle-built stars can now absorb radiation and wind from other stars and pulsars instead of being immune to it. The source still cannot heat itself through this external-radiation path, and the wind acceleration of dense stellar parcels is reduced according to their mass. Radiation no longer cools grains already above its heating ceiling. In Blank sim, place a red dwarf and a pulsar near each other and advance one simulated second. In the matched desktop test the dwarf's mean heat index rose from 0.729 in the previous build to 0.887, with the side facing the pulsar hotter than the opposite side (0.938 versus 0.818). The touch demo also showed heating. This uses schematic game-unit irradiation and wind, not calibrated radiation transport. The separate binary-star, cold accretion, ocean, layered Theia, and capture regression states stayed identical after two seconds; the pulsar rift scene remained finite. Both editions include the fix.

## Solid Contact Heat Exchange

Ordinary contacts between unequal-mass solid grains now transfer sensible heat according to their actual masses, using an equal-specific-heat approximation. This complements the previous gas–rock correction. Local collision heating, phase thresholds and the dedicated water and layered Earth–Theia paths stay unchanged. In eight stationary contact fixtures, the old exchange could create or destroy up to 0.026775 mass-weighted heat units per contact; the new exchange conserved them to numerical precision. In the same five-second iron-asteroid ocean impact, the mean iron heat index changed from 0.402 to 0.390, mean rock from 0.480 to 0.474, and water-vapor grains from 33 to 35. This is normalized game heat, not Kelvin or joules; these are simulation results, not predictions. The six-asteroid accretion, binary star, layered Theia, and nitrogen-orbit regression cases kept their original particle states at two seconds. Both editions include this fix.

## Gas–Rock Heat Exchange

Gas transferring heat to rock now uses the masses of the two contacting parcels instead of a fixed 0.17 rock temperature multiplier. This uses the same equal-specific-heat approximation as the ocean solver. Heat exchange alone conserves mass-weighted temperature in eight unequal/equal-mass contact fixtures (within numerical precision); no change to collision forces, radiation, or phase thresholds. In the full thin-wall pressure chamber at 2 simulated seconds, 13 of 450 initially gaseous argon grains condensed rather than none previously, while the rock warmed more (mean heat index 0.1004 versus 0.0956). This is a normalized gameplay heat index, not joules or Kelvin. Unrelated ocean, cold asteroid accretion, and hydrogen-only stellar tests matched their previous particle states exactly. Both Windows and the limited browser demo have the corrected gas-contact heat exchange.

## Initial Cloud Heat

In the full Windows game, open **Star ignition → Scene → Initial hydrogen heat**. Start the same cloud cold (0.05), at its original heat (0.32), or hot (0.75). Mass, positions, and rotation are identical; ignition still depends on the existing gravity, gas collisions, pressure, cooling, and core thresholds. With 576 hydrogen grains, 5,000 mass, 82 u radius and 100% gravity, the cold cloud did not ignite within ten simulated seconds and had zero plasma grains; the original ignited at 1.87 seconds with 443 plasma grains at ten seconds; the hot cloud ignited at 0.87 seconds with 563 plasma grains. The original 900-tick particle state matched exactly. Heat is a normalized game index, not Kelvin; this is not a calibrated fusion model. The limited browser demo remains unchanged.

## Cloud Capture

In **Star ignition → Scene**, the original hydrogen cloud now reports the number of surviving and swallowed parcels. Once a black hole consumes gas, that gas can no longer contribute to the remaining cloud's light, drag selection, launch center, or subsequent outward-crossing measurements. The historical crossing counter uses the identity of each original parcel instead of a particle index that is reused after capture. In a matched two-second ignition followed by one second with the same black hole, the solver swallowed 369 of 576 parcels in both builds. The previous cloud references still included all 576; the corrected list contains exactly the 207 survivors. Actual mouse placement also passed with 91 swallowed and 485 remaining. No changes to gravity, capture boundary or thermal forces. The limited browser demo remains unchanged because Star ignition is a full-game scene.

## Cloud Rotation

In the full Windows game's **Star ignition → Scene**, choose the starting rotation of the same 576 warm hydrogen grains: still, original (0.024 rad/s), rotating (0.8 rad/s), or fast (2 rad/s). Only the initial tangential velocity changes; mass, positions and temperatures are identical. The existing solver determines collapse, heating and ignition. This is a game-scale angular momentum experiment, not a calibrated model of stellar fusion. In matched 5,000-mass, 82 u radius clouds at 100% gravity, the original and still setups ignited at 1.87 simulated seconds and remained lit at ten seconds. The 0.8 and 2 rad/s clouds had not ignited at ten seconds, with 182 and 23 plasma grains respectively, versus 443 for the original. Rotation reduced heating in these runs even though the gas contracted; this does not prove that the rotating clouds will never ignite. The original setting preserves previous behavior. The limited browser demo is unchanged, because Star ignition is a full-game scene.

## Hot Gas Rendering

The detailed gas renderer now uses a shorter optical-blending path for hot or ionized parcels without an ejecta tail. The gas shapes, colors, opacity, turbulence, and particle physics stay the same; jet and nova trails retain their existing noise-deformed path. In fixed-frame desktop Chromium tests the binary-star gas draw took a median 13.9 ms instead of 21.6 ms initially, and 13.8 ms instead of 21.5 ms at one simulated second. Both frames had identical rendered pixels. A collapsing cloud at two seconds took 27.75 ms instead of 42.8 ms. Cold gas and jet timings varied slightly; these are isolated gas draw times, not whole-game FPS. Both Windows and the existing browser demo include the renderer update.

## Impact Heat Budget

The first collision heat pulse in the full layered Earth–Theia challenge now distributes its existing energy budget across grains according to their mass and distance from contact, using an equal-specific-heat approximation. Previous temperature increments normalized by grain count rather than mass, so they could deposit too much or too little total mass-weighted heat. The Scene readout reports deposited and temperature-cap-clipped heat (0–1 heat index multiplied by mass, not joules). In the same heavy grazing trial, the first pulse requested 11.23 mass-weighted heat units and previously deposited 9.35; now it deposits 11.23. The centered trial requests 60.62, deposits 59.35, and clips 1.27 at the existing temperature ceiling. No extra heat is generated by static pressure; subsequent local impact heating, conduction and cooling are unchanged. The limited browser demo remains unchanged.

## Grouped Gravity

Ocean worlds and multi-body setups now reuse contiguous double-precision cell data for the grouped internal-gravity pass. Cell positions, masses, force order, softening and caps stay unchanged. In the desktop browser benchmark, 60 gravity passes on the 931-grain ocean scene took a median 18.45 ms versus 55.20 ms before; in the mobile-demo code the same test took 21.75 ms versus 48.55 ms. Three-world test setups also improved from 115.95 to 41.65 ms (full) and 98.15 to 40.65 ms (demo). These are isolated solver timings, not a claim about frame rate on every device. No particles removed or physics simplified; full Windows and limited browser demo both include this change.

## Contact Geometry

In the full Windows Earth–Theia challenges, **Scene → Matched approach** now records the measured first-contact time, relative center-of-mass speed, approach angle, and inward and tangential speed. The angle is measured from head-on using the original bodies' mass-weighted centers and velocities at the first cross-body grain contact; it is not the initial aim percentage or the local grain contact angle. In matched heavy layered trials launched at 145 u/s, centered aim reached contact at 161.0 u/s and 0.0°, half-width at 165.8 u/s and 29.9°, and near-edge + at 165.1 u/s and 53.2°. Gravity changes the trajectory before the impact. The measurement stays visible while the collision evolves and resets with the scene. No changes to forces or moon qualification. The browser demo remains unchanged.

## Matched Theia

In the full Windows Earth–Theia challenges, open **Scene → Matched approach** to choose a centered, half-width, or either near-edge approach. These set the starting offset to 0%, 50%, or ±85% of the combined starting radii (rounded to the nearest simulation unit) without changing the selected mass, speed, spin or gravity. The displayed percentage is an initial aim, not the final contact angle; gravity may bend the path. Each selection restarts the trial. No changes to the forces or moon qualification rules. In the layered heavy Theia test, centered aim produced no qualifying fragment in 20 simulated seconds; the half-width aim briefly produced a 1.57% mixed bound fragment. Neither confirmed a moon. The limited browser demo remains unchanged.

## Mass Heat Transfer

In the full Windows layered Earth–Theia challenge, conduction now transfers equal amounts of sensible heat between iron and rock grains, weighted by their actual masses (an equal-specific-heat approximation). The old equal temperature adjustment could create or destroy heat when their masses were different. In a controlled contact-only test with masses 2 and 1, the previous exchange lost 0.273 or gained 0.271 mass-weighted heat units depending on which was hotter; the new exchange conserved the total within numerical precision. Existing impact heating, cooling and temperature limits remain. In the same heavy Theia trial at 20 simulated seconds, the original mantle's heat index was 0.422 versus 0.379 in Interior Cooling. No confirmed moon in either run. This is not a calibrated thermodynamic model. The limited browser demo remains unchanged.

## Interior Cooling

In the full Windows layered Earth–Theia challenge, condensed rock and iron shield one another from direct cooling based on their current local contacts, not the starting layer or a target shape. Exposed grains cool at the previous rate; buried grains still exchange heat with neighboring grains and lose a small amount directly. This is a local thermal approximation, not a calibrated pressure/melting-point model. The Scene readout shows the mass-weighted heat indices of the surviving original Earth core, mantle and crust material (0–1 simulation units, not degrees). In matched heavy Theia trials at 20 simulated seconds, Earth's original inner core retained 0.434 versus 0.222 before, and mantle 0.379 versus 0.184. Neither trial confirmed a moon. The limited browser demo remains unchanged.

## Continuous Moon Orbit

In the full Windows Earth–Theia challenge, the orbit meter starts only after a separate bound fragment meets the existing mixed-material and mass criteria. Previous motion of an intact impactor does not count, and losing qualification clears that fragment's live progress. The Scene readout also shows how long it has qualified; the trial record keeps the best qualified sweep. No gravity, collision, heat or particle changes. The limited browser demo remains unchanged.

## Moon Trial Record

In the full Windows game's **Earth–Theia challenge → Scene**, the trial record now preserves the largest qualifying moon candidate's mass relative to the main remnant, and the greatest observed net orbital sweep, with their simulation times. It remains readable if the fragment is later lost. The live candidate and confirmed-moon requirements are unchanged; a temporary fragment is not a confirmed moon. Reset starts a fresh record. The limited browser demo remains unchanged.

## Theia Mass

In the full Windows game, **Earth–Theia challenge → Scene** now offers light (70 grains, 4.8% of starting combined mass), classic (140, 9.1%) and heavy (210, 13.1%) impactors. The same Earth has 1,396 grains. Theia's size comes from the number of real grains at the original spacing, not a painted radius. At the same relative collision speed the starting bulk velocity accounts for the new mass ratio. Moon qualification applies the existing 90% impactor-remnant limit to the chosen starting mass; a mixed bound fragment still needs over 1% of the main remnant's mass and a full orbit. No moon is guaranteed or spawned. The limited browser demo remains unchanged.

## Atmosphere Heat

In **Asteroid hits ocean → Scene**, choose supercooled, standard or hot gas for the planet's initial atmosphere. The same air grains start with identical positions, velocities, mass and gas species; only their initial heat changes. Condensation, evaporation and escape follow the existing simulation. At five simulated seconds with the same direct impact, 6 of the 180 starting nitrogen grains were liquid in the supercooled trial versus none in the standard and hot trials. The readout separates the original air into gas, liquid, solid, plasma and removed grains, even after black-hole capture. Available in Windows and browser demo.

## Frozen Ocean

In **Asteroid hits ocean → Scene**, start with a frozen sea, original liquid ocean or near-boiling liquid. All three have the same initial water grains, mass and positions; only initial phase and temperature change. The core, mantle and atmosphere retain their original state. Existing thermal and collision physics determine melting, vaporization and refreezing. The live scene tally shows the original ocean's current ice, liquid, vapor and removed counts. With the same 55-grain direct rock impact, the frozen sea started as 275 ice grains and reached 216 liquid plus 59 ice at five simulated seconds; the near-boiling sea had 18 vapor grains at the same time, compared with 3 in the original liquid setup. The same setting is available when placing a configurable ocean world. Available in Windows and browser demo where world placement is supported.

## Impactor Heat

In **Asteroid hits ocean → Scene**, choose a cold, warm solid or molten rock or iron impactor. The starting heat changes actual particle temperatures; mass, position and launch speed are unchanged. The existing solver determines whether the impactor holds together, cools, melts or heats the ocean. The original cold setup is still the default; comets stay icy. The first impactor's starting heat is shown in simulation units. In matched direct hits at five simulated seconds, the cold, warm and molten rock cases left 3, 14 and 23 original ocean water grains as vapor, respectively. Available in Windows and browser demo.

## Retained Matter

The asteroid accretion experiment now counts only released water and nitrogen that still exist in the simulation. A black hole swallowing those grains cannot leave them falsely marked as bound. The live readout and copied checkpoint separately report original released particles removed from the scene; if the rock clump disappears, the bound count becomes zero rather than hiding the result. No material is created or deleted by the readout. Available in Windows and browser demo.

## Larger Accretion

In **Asteroid accretion → Scene**, a new 60-asteroid cloud starts with 3,300 separate rock grains in 60 independent bodies. The opening camera zooms to fit the wider cloud. No spherical planet or iron core is inserted; gravitational gathering, collisions and heating still determine the shape. The existing 6, 18 and 36 options are unchanged. Large clouds may run slower. Available in Windows and browser demo.

## Nitrogen Belt

In **Asteroid breaks into orbit → Scene**, choose co-rotating or counter-rotating nitrogen, then a thin (72), standard (144) or dense (288) belt. The belt contains actual independently moving gas grains at the same orbital-speed calculation and starting temperature, not a rendered or scripted ring. Compare the number and mass of starting asteroid grains captured by the black hole, and track how much of the initial nitrogen belt is liquid or solid. Nitrogen is excluded from the asteroid tally. Standard preserves the original belt. Available in Windows and browser demo.

## Volatile Temperature

In **Asteroid accretion → Scene**, vary the initial release temperature of water vapor and nitrogen independently of launch speed. Select Near boiling, Standard or Very hot, then release the same 96 gas grains around a settled clump. They cool, condense, escape or remain bound using the existing physics. Standard preserves the original setup. The copied comparison result includes both starting heat indices, which are simulation units, not degrees. Available in Windows and browser demo.

## Gravity Cells

The shared-world gravity pass keeps cell coordinates and mass coefficients in contiguous double-precision scratch storage. It keeps the same forces, smoothing, caps and calculation order, without reducing particle counts. The separate grouped-body solver is unchanged. Available in Windows and browser demo.

## Faster Spawning

Repeated asteroid and planet placement and scene resets reuse a bounded cache of initial grain coordinates instead of generating and sorting the same lattice for every object. Bodies still get fresh independent particles, bonds, temperatures and velocities. No force, shape, grain count or rendering quality changes. Available in Windows and browser demo.

## Ocean Impactor Size

In **Asteroid hits ocean → Scene**, choose a small, standard or large impactor. The solver builds the selected rock, iron or comet body with approximately half, standard or double its original grain count, at the same grain spacing and material properties. The first impactor's actual grain count and simulation mass are displayed. Compare direct, grazing or missed shots with the existing water tally and impact clock. Reset starts a new comparison; Standard preserves the original body. Available in Windows and the browser demo.

## Asteroid Motion

In **Asteroid accretion → Scene**, set **Initial sideways motion** to Still, Gentle (40 u/s) or Fast (100 u/s). This resets the scene with the same starting asteroid positions and adds tangential velocity to the asteroid centers, not artificial spin or a scripted orbit. Watch whether the bodies combine, orbit or scatter under the normal solver. The copied retention result includes the starting motion. Available in Windows and the browser demo.

## Cold Gas Rendering

Non-emitting gas uses a smaller optical blending path, and gas buffers clear only the previously occupied area unless it is large. Stellar plasma, jets and nova ejecta keep the existing renderer. No gas behavior, temperature, velocity or particle geometry changes. Available in both Windows and the browser demo.

## Rock Cutaway Rendering

Detailed terrain rendering uses a shorter material blending path for pure accreting-rock cutaways. Mixed bodies continue to use the original path. The same particle geometry, lighting, shading and physics are retained. Available in Windows and the browser demo.

## Bound Tracer

In **Asteroid accretion → Scene**, release the warm sample and turn on **Highlight bound water and nitrogen**. Blue circles mark nearby bound water in any phase and gold diamonds mark nearby bound nitrogen. Escaping material is not outlined. The marker test is the same one used in the live count; the overlay does not change physics and is hidden in capture mode. Available in Windows and the browser demo.

## Longer Retention

In **Asteroid accretion → Scene**, run the usual 12-second checkpoint and then select **Continue to 24 s after release**. Compare both readouts on the same body without resetting. Either checkpoint can be copied with its own measurement time. This lets you test whether water and nitrogen remain bound beyond the first checkpoint; physics are unchanged. Available in Windows and the browser demo.

## Release Speed

In **Asteroid accretion → Scene**, set **Vapor & nitrogen release speed** to 50%, 100% (the original trial), or 200% before launching. The amount, temperatures, and starting positions are identical on a matched body; only the outward launch velocity changes. Reset and settle the same asteroid count to 10 seconds for a comparison. The copied 12-second result records which speed was used. Available in Windows and the browser demo.

## Clump Close-Up

In **Asteroid accretion → Scene**, select **Zoom to largest rock clump** once a clump has formed. The camera frames the live rock body instead of zooming to the scattered debris. It works while running or paused and does not change simulation time or physics. Use **View → Return to starting view** to zoom back out. Available in Windows and the browser demo.

## Share Trial Results

In **Asteroid accretion → Scene**, release the warm sample and advance to the 12-second checkpoint. **Copy 12-second result** gives you a plain-text summary of your setup and the water and nitrogen that stayed nearby and bound. If clipboard access is blocked, the text remains selectable. Nothing posts automatically. Available in Windows and the demo.

## Matched Retention Trials
     
In **Asteroid accretion → Scene**, choose an asteroid count and select **Settle to 10 simulated seconds** before releasing water vapor and nitrogen. Then select **Advance to 12 s after release**. Each trial shows the number of rock grains at release so you can tell whether you tested a single starting asteroid or a formed body. **Release early into forming clump** remains available for a different experiment.
     
## 12-second Retention Checkpoint

In **Asteroid accretion → Scene**, release warm water vapor and nitrogen, then choose **Advance to 12 s after release**. The game pauses exactly 12 simulated seconds after launch so you can compare different asteroid counts at the same age. The elapsed time remains visible. This changes playback, not physics.

## Natural Planet Formation

In **Asteroid accretion**, small clumps stay irregular. Heavier bodies can give way under their own weight and round out from live grains, with no target shape. Change the asteroid count in **Scene** and watch the axis ratio approach 100% as the body becomes rounder.

Once the rock settles, choose **Release warm water vapor + nitrogen** to compare the same 48 grains of each material. After 12 simulated seconds in the stock test, six asteroids kept 1 liquid water grain nearby and bound and no nitrogen. Eighteen kept 28 liquid grains and 1 nitrogen grain. Thirty-six kept 47 liquid grains and 25 nitrogen grains. These are game readouts of nearby particles below estimated escape speed, not permanent atmospheres or a universal size cutoff.

## Pause at Impact

In **Asteroid hits ocean → Scene**, turn on **Pause at first impact**. Run or Advance will stop on the first simulation step that records a collision. Press Run again to continue from that frame. A miss does not trigger the pause. Reset to try another shot. Available in Windows and the browser demo; off by default.

## Pulsar Jet Switch

In **Pulsar meets black hole**, set **Scene → Pulsar jets → No new jet particles** to stop emission without resetting the encounter. Previously emitted particles keep flying and can still be captured. Pulsar gravity, heating and the separate wind force stay active. Choose **Strong & steady** or **Classic** to resume. Available in the Windows game and browser demo.

## Ocean Impact Clock

Open **Asteroid hits ocean → Scene** to see when the first impact occurred and how many simulated seconds have passed since it. A miss shows no recorded impact. Reset to compare a clean run; launching another impactor in the same world keeps the first timestamp. Available in Windows and the browser demo. Physics are unchanged.

## Moon Challenge Tracker

In the full Windows game, open **Earth–Theia challenge → Scene** to see whether a bound moon candidate qualifies, its mass relative to the largest remnant, and how far it has traveled around that remnant. A confirmation records the time and mass when the candidate completes an orbit. The eight-scene browser demo does not include this challenge.

## Encounter Camera

Open **View** during **Pulsar meets black hole** to center either object without pausing, resetting, or changing zoom. Once the pulsar is swallowed, its button becomes unavailable. **Asteroid breaks into orbit** also has **Center black hole**. These shortcuts are available in both editions and in the full game's additional pulsar orbit and black-hole flyby scenes.

## Capture Tally

In **Asteroid breaks into orbit → Scene**, see how many of the original asteroid's grains the black hole swallowed and what percentage of its mass that represents. The tally excludes the nitrogen belt and any added material. Available in both editions; the full game also shows it in **Asteroid grazes black hole**.

## Ocean Tally

In **Asteroid hits ocean → Scene**, the live tally shows how many water grains rose beyond 80 game units from the core and how many later returned within 65 as liquid. Each grain counts once per column. Try **Direct**, **Graze**, and **Miss** with **Advance 5 simulated seconds** to compare the same point in each run. Available in the full game and browser demo.

## Starting View

Lost the scene while panning or zooming? Use **View → Return to starting view** to restore the original camera position and zoom without restarting or losing the live simulation. Available in the Windows game and browser demo.

## Precise Playback

In **Scene**, choose **0.2**, **1**, or **5 simulated seconds**, then press **Advance**. Aftermass pauses at the target time so you can inspect the same point in different runs. Available in Windows and the browser demo. Existing scenes and physics are unchanged.

## Ocean Observatory update

In both editions, open **Quick start → Asteroid hits ocean**. The scene opens paused so you can choose Direct, Graze, or Miss under **Scene** before pressing Run. The title screen now links directly to the official Discord so players can share what happened.

In the full Windows game, the ocean setup highlights the matching shot preset, and **View → Playback drawing → 30 FPS limit** reduces redraws without changing physics. The full game still starts directly without a launcher.

## New in Aftermass: Magma

Pick **Asteroid accretion** under Quick start in the browser demo or in the **Scene** panel in the full game, then press **Run**. Eighteen cold rock asteroids can form an Earth-sized body with a molten center and cooler surface. No iron is added.

![Aftermass Magma gameplay: 18 cold asteroids at the start](media/magma-asteroids.jpg)

![Aftermass Magma gameplay: molten rock interior and cooler exterior after five simulated seconds](media/magma-cutaway.jpg)

To compare the same setup, open **Scene → Compaction heating** and switch it off. Gravity and impact heating still run; switching the setting restarts the experiment. In the earlier Magma release, 452 of 990 rock grains melted after five simulated seconds with compaction heating on, versus zero with it off. The heat scale is a game index, not degrees.

## Pulsar Orbit

In the full game, try **Scene → Pulsar orbits a black hole**. At the default sideways speed, the pulsar completes a lap while the black hole captures plasma. Set the speed to zero to watch the pulsar fall in. This release also includes stronger jets with a Classic setting, black-hole lensing, and a material cutaway with close-up and inspection tools.

## Try this in either edition: Gas and Capture

In either edition, open **Scene → Asteroid breaks into orbit**. Keep the starting speed the same and run it twice: once with **Orbiting nitrogen → None**, then with **Same direction as asteroid**. Watch the cyan trails and compare how much debris the black hole captures.

| Experiment | What to try |
| --- | --- |
| Planet collisions | Watch impacts melt rock and throw debris into orbit. |
| Stellar collapse | See a star collapse into a neutron star, pulsar, or black hole in the built-in scenes. |
| Solar Sandbox | Compare the Sun and Earth at 100:1 diameter scale. |

## How to launch

**iPhone:** Open the browser demo and tap **Asteroid accretion** under Quick start.

**Windows:** Extract the full ZIP into a new folder and open `Aftermass.exe`. No separate launcher or updater is needed. Keep the supporting files in the same folder. The Windows app uses WebView2; if the window won’t open, you can still play the bundled `content/Aftermass.html` in your browser.

Aftermass is a playable prototype. Its particle physics are simplified for experiments and play, not scientific predictions.

Found a bug or made something weird? Share your build version and scene in the [Aftermass Discord](https://discord.gg/bbkHZHqJu).
