# Aftermass Particle Lab 0.96

## Director

Orbit a particle impact from Wide through Rise to Limb. The camera keeps its current target, so you can follow a selected parcel or fragment during a take.

Press **C** or use the camera button to open Director. Drag to frame a view, scroll or pinch to zoom, then choose **Set** beside A, B or C. Drag the timeline to preview the move. **Glide** travels between the shots in 4, 8, 16 or 30 seconds. **Loop** plays the path back and forth.

**Clean take** starts at A with the controls hidden. Tap or press **H** to show them again. **Space** runs or pauses the simulation independently of the camera. **Esc** returns to the original view without rewinding the simulation. Custom shots last for the current scene in this tab. Use a screen recorder to save a video.

## Running the lab

The private lab at `/particle-lab` runs directly from `dist/particle-lab.html`. The HTML includes its own simulation, surface reconstruction and terrain generator. The root build script and JPEG maps serve the separate gravity sandbox. Keep them intact when updating the lab.

Run `node test-particle-lab.cjs` from the project root. The tests exercise the embedded solver and mesh workers, transition weights, terrain generation, impact heating, quiet planets, dry worlds and mass conservation. Use a WebGL browser to check shader compilation and motion.

## Surface and material behavior

- Independent initial water fractions control each world, rounded to whole equal-mass particles. Apply & reset replaces water with silicate or vice versa at fixed total mass. Starting layers are prescribed and then move freely.
- The terrain worker generates spherical fields for elevation, humidity, relief and cloud cover plus a crater field. Shader color depends on local liquid water, terrain, sunlight and heat damage. Vegetation is visual. Rotate terrain changes the longitude offset. The planet maps are fictional.
- Adjacent particles exchange thermal energy in equal and opposite amounts. Stored internal energy includes a simplified latent heat contribution. Normalized transition ranges are 0.061–0.108 for water vapor, 0.082–0.172 for silicate melt and 0.145–0.295 for iron melt. These are game parameters. The fluid solver has no solid fracture or calibrated planetary units.
- The water vapor fraction raises thermal pressure. Vapor still contributes mass, gravity and pressure. Only the condensed share contributes to the surface. Its complementary share is drawn as a plume at the same particle position and velocity. Silicate melt contributes to the glowing crust. The maximum accepted heat damage stays with each mapped parcel for the run, including after cooling.
- The two percentages under the scenario name describe all silicate and all water across the system. Surface damage in Live measurements is the average damage among initially mapped particles.
- The mesh uses a world-aligned grid. The debris pass samples its filtered density continuously and fades debris in as local support decreases. It never spawns extra simulation particles. Split compares a surface and its exact input snapshot. While playing a surface scene, the solver advances at most two steps between mesh jobs. The particle and gas views run independently of surface reconstruction.

## Data layout

The particle snapshot uses 12 floats per record. Slots 0–2 are position, 3–5 internal energy, density and material, 6 the original body, 7 the surviving map weight, 8 the melt or vapor fraction and 9–11 the initial radial direction. A companion array holds three velocity components per particle.

Surface vertices use 16 floats. The last three are heat, source mixture and liquid water share. The plume pass uses separate 12-float records for position, internal energy, vapor flag, material, opacity, phase, deterministic variation and velocity. These never feed back into the solver.

## Visual checks

1. In Equal worlds collide, leave both planets wet and press Play. Steam should form near contact. The lava front should spread into cooler terrain and erase local oceans and vegetation. Check that the plume can pass behind controls without clipping.
2. Pause and switch between Surface, Split and Particles. Drag the divider and check the same time and orientation on both sides. Check the particle cross section while rotating.
3. Set Starting water to zero and reset. Look for bare rock, zero water mass and no vapor. Switch back to a wet single planet and verify it keeps its surface in the quiet setup.
4. Switch to a gas scenario and check Play, Step, the energy audit and Reset. Verify the mobile controls in portrait and landscape.


## 0.6 — Collision mass workshop

Rocky collision scenes support a 50–95% primary mass share. The UI displays
the exact rounded particle split. Changing the ratio does not change total
system mass; equal-mass parcels are assigned to the two initial bodies.
Density-layered radii follow each body's material volumes. Uniform-seed radii
scale by cube root of mass relative to the original scene defaults. Existing
scenes retain their original defaults; gas-only and single-body scenes ignore
the ratio. Apply & reset commits changes; the preview is the requested count,
not a prediction of the collision outcome.

## 0.7 — Water composition workshop

Rocky pairs now have separate primary and impactor water sliders (0–35%).
Giant impact defaults to 25% / dry, equal worlds to 25% / 25%. A single
world only uses its primary slider. Changing composition replaces equal-mass
parcels at fixed total system mass; the density-based initial volume follows
material composition. Live measurements report the actual rounded water
fraction by origin, not a painted ocean fraction. Both surface and particle
views use the same initial water composition and transported liquid material.
A dry body can receive water from another body during simulation; the
origin readout describes material provenance, not the current geographic
distribution. As before, temperatures and units are simplified.

## 0.8 — Spin workshop

Set each starting body's signed angular rate in Physics & motion. The actual
initial particle velocities receive independent rotations around their own
body's center in the simulation x-y plane; spin is not a texture animation.
A single world ignores the impactor slider. A single previous solver spin
argument still rotates both bodies for backwards compatibility. Live
measurements show the signed total angular momentum around z, including
orbital motion, and internal angular momentum about each provenance
group's moving center of mass. After mixing, the latter tracks the angular
momentum of particles with the same initial origin, not rigid-body spin.
The normalized experimental solver is not a calibrated model of a real impact.


## 0.9 — Thermal workshop

Physics & motion now has independent primary and impactor starting energy
sliders for both rocky and gas collisions. The actual solver initializes
each parcel with the energy of its original body, so a hot impactor can
already contain molten rock and vapor before it touches a cooler world.
The default energy in each scenario is preserved; a legacy single solver
temperature still initializes both bodies identically. Single-body scenes
ignore the hidden impactor slider. Live measurements track mass-weighted
mean internal energy of each original material group (A / B), including
after their materials mix. These are normalized energy values, not Kelvin
or a direct temperature measurement. Apply & reset begins a new experiment.


## 0.10 — Origin tracing

Display → Particle view → Origin tracer (A / B) colors actual simulation
parcels by their immutable initial body identity: blue for the primary
and pink for the impactor. This is provenance, not temperature, gravity
or current membership of a newly formed body. It works in rocky and gas
scenes, with a single color for single-body scenes. The origin display
only changes the particle shader: it does not reset, move or merge any
particles. Split shows the ordinary, synchronized density surface on one
side and origin-colored particles on the other; terrain stays available in
Individual particles and Surface. Use Particle cross section to see the
interior of the merger.

## 0.11 — Slice Workshop

Enable Display → Particle cross section and drag Cut depth from 0% (all
parcels) through 50% (mid-depth) to 100% (all hidden by the cut). The plane
follows the camera direction and the actual snapshot's projected depth
extent, including drifting ejecta; the readout counts parcels retained by
the cut, not actual visible pixels. Split applies the cut only to the
particle side of the synchronized frame. This is a visual inspection tool,
not a simulation operation. It does not remove mass or change the solver.
The supplied Forty Studios logo is embedded in the offline HTML and stays
visible when tools are hidden. The entire translucent top-left logo rotates once per 60 seconds (stationary with reduced-motion preference).

## 0.12 — Collision Motion

Live measurements now reports separation, relative speed and signed radial
speed of the mass-weighted centers of original parcels A and B, in normalized
simulation units. Negative radial motion means approaching; positive means
separating. The measurements use all three position and velocity components
from the same snapshot, including dispersed material after an impact. They
are not rigid-body positions, predicted orbits or measurements in km/s.
Single-body scenes hide the readout. Coincident centers have no defined radial
direction. These diagnostics do not modify particles or the solver.

## 0.13 — Contact Workshop

Live measurements reports the share of A and B parcels with at least one
neighbor of the other original body within the solver's smoothing radius h.
It also reports the count and share of unique SPH neighbor pairs spanning
different origins. Values come from the current accepted solver state,
not overlapping visual spheres. This is a local proximity measurement, not
proof of merging, chemical mixing or a bound remnant. Single-body scenes
hide it. The measurements do not change forces or thermal behavior.

## 0.14 — Rewind Workshop

Use the curved-arrow clock button next to Play. It pauses and restores
a recent actual solver checkpoint. The worker saves up to 48 checkpoints
at least 0.10 normalized simulation units apart, with exact double-precision
positions, velocities, internal energies, irreversible terrain heat damage,
time, accepted step count and energy-floor count. Derived forces, phase and
density are recomputed. Play continues from the restored state; newer history
is discarded, and resetting a scene clears its history. The current view
and camera are retained, with mesh reconstruction from the restored parcels.
This is bounded state history, not video playback or reverse integration.

## 0.15 — Material Follow

Display → Camera target follows the live center of all parcels, primary A
or impactor B, while retaining the user's zoom and viewing angle. It uses
the exact snapshot shown by the current particle, surface or split view,
so camera motion and the rendered material agree even when meshing lags.
Origins include dispersed ejecta after a collision; they are not newly
formed gravitationally bound bodies. Fit view returns to free tracking
and frames every parcel. Reset also returns to free view. Single-body
scenes disable the impactor choice. No physics state is changed.

## 0.16 — Material Phase Tracer

Display → Particle view → Material phase tracer visualizes each parcel’s
actual solver phase fraction. Brown rock transitions to orange as it melts;
silver iron becomes golden and blue condensed water becomes cyan vapor.
Intermediate colors represent partial phase transitions. The tracer uses
the same snapshot and immutable material identities as the surface and
works with Split and cross sections. This model does not have a distinct
ice phase; condensed water is not necessarily ice. Gas-only scenes hide
the tracer. Live measurements also reports mass-weighted molten iron, using
the same existing normalized phase law. No change to the thermal solver.

## 0.17 — Live Thermal Tool

Open Live heating & cooling, choose all parcels or the original material
group A/B, adjust the pulse size and press Heat + or Cool −. This pauses
and changes the selected parcels' stored internal energy at the current
simulation state, without changing positions, velocities, mass, or identity.
The action is capped at 0.25 per parcel, and does not move already hot/cold
parcels in the opposite direction at bounds 0.005 and 4.0. Pressure, phase
fractions and maximum mapped heat damage immediately follow the solver.
Cooling never restores previously damaged terrain. Resume to observe
actual expansion, compression or condensation. Exact applied energy is
reported and included in the energy audit; rewind restores intervention
accounting with earlier checkpoints, or reset to undo at initial time.
The labels use normalized game units, not Kelvin or joules.

## 0.18 — Live Approach Workshop

Open Live approach & separation in a two-group scene. Approach faster
reduces the radial relative velocity; Push apart increases it. Each
action pauses the solver and shifts original A and B velocities along
their instantaneous centroid separation, with unequal mass compensation
to conserve total linear and angular momentum. The relative change is
limited to 0.50 normalized units per action. Positions, internal energy,
composition and identity do not change; the applied kinetic work is
included in the energy audit alongside the thermal tool and rewinds with
the simulation. The groups include dispersed debris, not detected rigid
objects. Coincident centers and single-body scenes cannot be kicked.

## 0.19 — Live Spin Workshop

Open Live spin tool, select original material A or B, and apply Spin + or
Spin −. An angular impulse around the current group centroid and simulation
Z axis changes actual particle velocities, conserving linear momentum and
changing angular momentum by the applied torque. Per action, the maximum
rate change is 0.50 and maximum individual velocity change is 0.50 in
normalized units. The actual rate and angular momentum change appear in
the tool. The accumulated mechanical work (including radial interventions)
is included in the energy audit and restored by rewind. Original group
membership includes debris. No force is sustained automatically; resume
to observe motion under the existing fluid and gravity model. Single-body
scenes support A; B is disabled. Position, composition and internal energy
are untouched by the action.

## 0.20 — Faster Contacts

The SPH neighbor grid uses exact packed numerical cell keys in the
normal coordinate range, with an exact string-key fallback for far-flung
material. Coordinate storage is reused. The octree near-field kernel
accumulates its outer parcel acceleration in local scalars before writing
it back. Pair order, smoothing radius, force law, adaptive stepping,
resolution and render quality are unchanged. Matched seeded trajectories
are compared exactly against 0.19; far-distance fixtures check for
key collisions and missed or duplicate neighbors.

Matched Node benchmark (cloud CPU, median of 12 steps after 30 warm-up
steps, alternating order): 768 rocky 11.072 → 10.342 ms, gas 13.098 →
12.398 ms; 3,072 rocky 58.282 → 53.882 ms, gas 55.695 → 52.692 ms.
All four matched runs had bit-identical positions, velocities and internal
energies through 42 steps. Timing varies by hardware and excludes
rendering; this is not an FPS claim.

## 0.21 — First Contact Workshop

Arm Pause at next first contact, then play a two-group scenario. The
solver checks the actual count of cross-origin smoothing neighbors after
each accepted step, pausing immediately on a zero-to-positive transition
even if the visible surfaces have not reached each other. The displayed
time and pair count are the accepted state, not an estimated encounter.
The checkbox disarms at the event; play to continue or rewind and rearm
to inspect a different setup. If already touching, rearming waits for
separation and a new contact. Single-body scenes hide the control.
No force, integration, thermal or geometry change.

## 0.22 — Material Clump Scanner

Open Material clump scan and press Pause & scan clumps. It scans actual
accepted parcel positions and constructs the connected components of
the current SPH neighbor graph (separation less than smoothing radius).
Reports the number of distinct groups and isolated parcels, up to five
largest groups by actual mass share and their original A/B proportions.
Remaining groups and any excluded matter are counted separately. In
rocky scenes, exclude water parcels whose actual vapor fraction is at
least 50% to see what happens when vapor links are ignored. The threshold
is a diagnostic, not a physical phase or binding criterion; two bodies
connected by a tenuous bridge can appear as one clump. Reported scan time
identifies the snapshot, not a live classification. The scan changes no
forces, mass, temperature, velocity, geometry or state history.
## 0.23 — Faster Pressure

The fluid derivative now computes each parcel's pressure divided by
density squared once per evaluation, reusing the exact value in every
neighbor interaction. Thermal and total pressure retain their original
expressions, evaluation order and symmetric pair forces. The cache is
refreshed for each midpoint, final accepted state, intervention and
rewind. No approximate forces or larger time steps are introduced.

Matched cloud CPU Node benchmark (48 steps, median of 18 timed steps
after 30 warm-up steps, alternating execution): 3,072 rocky impact
43.535 to 41.007 ms per solver step (5.8% shorter), 3,072 gas collision
36.315 to 35.213 ms (3.0% shorter). At 768 parcels, differences were
within about 2%. All four matched runs were bit-identical in position,
velocity, temperature/internal energy, density, acceleration and
adaptive time step. These are solver timings, not guaranteed FPS.


## 0.24 — Faster Deforming Surfaces

The density-mesh worker classifies each grid point once, reuses cell faces and
uses a precomputed ordered tetrahedron case table. Vertex reconstruction avoids
temporary coordinate arrays. This preserves the density threshold, triangle
order, normals, texture weights and debris exactly for the same snapshot. It
does not change the physics, resolution, particle count or material behavior.

## 0.25 — Material-specific Ejecta

Escaping condensed parcels retain their actual material and melt fraction in
the surface render. Cold silicate fragments are rough and brown, cool iron
is metallic gray, condensed water is blue, and increasing melt fraction
rounds and stretches the silhouette along current velocity. Vapor remains
its separate diffuse pass. These are visual representations of existing
parcels, not added particles or new forces. No physics or mesh change.

## 0.26 — Faster Material Fields

The density-mesh worker reuses each parcel's squared axis distances and
material attributes across all grid samples within its support. Rows
outside the spherical kernel are skipped. Nonzero contributions use the
same arithmetic order, density threshold, geometry and texture weights.
The solver and display shader are unchanged.

Matched cloud CPU tests used four identical snapshots per scene and count,
24 alternating timings with the outer three per side trimmed. In two
3,072-parcel equal-world trials the average mesh time fell 52.25 to 47.87 ms
and 65.25 to 60.12 ms (about 8%). Giant-impact timing varied between runs;
this is not a universal frame-rate guarantee. All matched outputs had
identical vertex data, indices, grid size and ejecta records.

## 0.27 — Core Composition

Set each original body's iron content independently in Physics & motion:
standard (17.6%), iron-free, 10%, 30% or 60%. Iron replaces silicate at
fixed total mass and water inventory. Density-spaced worlds use the same
reference-volume calculation to seed a smaller iron-rich body or a larger
iron-free body with no artificial metal core. Uniform spacing remains
available; custom fractions there are also rounded to equal-mass parcels.
The original standard initialization is unchanged. All parcels subsequently
move freely. The Live measurements panel reports actual iron fractions by
origin; material phase and temperature continue to be determined by the
solver. These are prescribed initial materials, not chemical reactions or
a calibrated model of Earth's interior.

## 0.28 — Impact Trials

Select Impact trial · Head-on or Impact trial · Grazing. Both load the
same 384 parcels, even mass split, 25% water in each world, standard iron
content, density-spaced layers, tree gravity, energy 0.045, speed 1.8 and
zero spin. Only the initial offset differs: 0.00 or 1.60. These presets
run the existing free fluid solver; the results are not scripted. All
settings remain editable. Apply & reset retains your edits; selecting
a trial reloads its comparison setup. Live measurements reports the
actual angle between relative velocity and the inward line between
original material centroids (0° directly inward, 90° tangent); it is
undefined once separating or there is no valid velocity/direction.
Pause at next first contact reports this angle at the actual detected
cross-origin neighbor event. It is not a local surface impact angle.

Matched 384-parcel tests at normalized time 1.680: head-on reached
100% rock melt and 100% water vapor, while grazing reached 0.4% rock melt
and 25.0% water vapor. The grazing trial had one connected group with
all parcels and two 180-parcel groups when vapor-dominated water was
excluded; that is connectivity, not proof of bound bodies. Browser
first-contact pauses occurred at 0.132 (0.0°) and 0.540 (51.8°).

## 0.29 — Particle Aftermath
- Rocky collisions enable optional normalized radiative loss after the first accepted cross-origin contact. A single rocky world can cool immediately. Density and vapor fraction estimate exposure; no extra particles, mass changes or direct momentum change. The legacy solver remains unchanged when cooling is off.
- The energy audit accounts for the cumulative radiated energy; rewind restores it and the accepted-contact state.
- The live aftermath readout samples every 0.25 simulation units. Condensed parcels are grouped with a shorter neighbor link (0.68 h); vapor-dominated parcels are counted separately. The largest clump, detached mass, normalized heat, rotation index and approximate two-body trajectories are derived from actual particle positions and velocities. A candidate is not a confirmed moon. The original one-smoothing-radius manual scan remains available.
- The live scan is optional, does not alter physics/particles, and can be disabled for performance.
- Tested with the existing full worker regression and test-particle-aftermath.cjs. Grazing trial in Chrome: 384 parcels, live temperature loss and detached material, pause and surface/particle view transitions. No stable moon claimed.

## 0.30 — Higher particle counts
- Added 6,144, 12,288, and 24,576 actual equal-mass SPH parcels. Previous mobile and desktop defaults remain. Highest setting is experimental and desktop recommended; CPU step time increases considerably.
- High-count neighbor lists reuse a growing Float64 buffer with identical pair ordering and distances. The original lower-count path remains available. Rewind keeps a bounded approximate 32 MiB parcel-state budget with longer sample intervals at high counts.
- Exact pair gravity is intentionally unavailable in the UI above 3,072; mutual octree remains the active gravity solver. The explicit energy audit is still exact and can take longer.
- Browser high-count smoke check: 24,576 parcels initialized, 48,036 initial surface triangles, progressed to t 0.006 with 48,132 triangles, mass 1, and switched to particle mode. Mobile physical testing not done.
- Solver capacity test advanced 6,144, 12,288 and 24,576 through first contact, verified finite real states, mass/momentum, mesh reconstruction and rewind. The 6,144 run was bit-identical to the old allocation strategy (138.8 vs 158.7 ms/step in this matched test); the largest contact step took about 620 ms in the cloud CPU, so it is not a real-time promise.

## 0.31 — Surface Quality
- Display → Surface quality switches between the existing detailed reconstruction and a coarser fast reconstruction without restarting or changing simulated particle count, material, position, heat, or momentum. Mesh and Split snapshots remain synchronized.
- Surface build time is displayed so players can distinguish the reconstruction cost from the physics step. The fast mode uses 1.45× grid spacing; detailed is still the default.
- Same-state automated checks at 384, 6,144 and 24,576 parcels verified less mesh geometry, finite attributes and unchanged input/state. The full worker regression passed.
- Browser preview at 6,144 particles: 31,588 detailed vs 15,180 fast triangles, 238 vs 142 ms reconstruction on the cloud test; switching quality did not reset t=0.000 and stepping, split, changing back, play and pause worked. This is a rendering benchmark, not a physics-speed or iPhone performance guarantee.

## 0.32 — Material Aftermath
- Impact aftermath now shows where each material resides: largest condensed
  clump, other condensed groups, or excluded vapor-dominated water.
- Percentages are of each material's actual equal-mass parcel inventory.
  They sum to 100% before rounding; missing materials display a dash.
  Water parcels at least half vapor count in the excluded column, not as
  exact vapor mass. Detached material is not necessarily escaping.
- The table follows the same sampled clump graph and time as the existing
  aftermath report, resets with the scene, and hides when tracking is off.
  It changes no forces, heat, or particle states.
- Browser verified a wet 384-parcel planet with all three materials in
  its main clump, tracking off/on, and head-on collision at t=0.648:
  iron/rock 100% in the largest clump, water 51% there and 49% excluded
  as vapor-dominated parcels. Full solver regression and material inventory
  conservation passed; no change to physics.

## 0.33 — Planet Texture Workshop
- Display → Primary / Impactor surface texture: Earthlike (unchanged default),
  Rust desert, Basalt, Lunar, Mineral strata, and Pale stone. Each nondefault
  profile combines the existing transported procedural height, moisture,
  roughness and crater fields with different spatial patterns and colors.
- Switch either world without resetting. Both Surface and individual particle
  rendering sample the same appearance at the same original material direction.
  Mixed-origin mesh vertices blend profiles. Diagnostics and cross sections
  retain their material colors. Water, cloud, heat and damage gates remain
  active; appearance does not change composition, forces or temperature.
- Profiles are fictional lithologies, not calibrated maps of real planets.
- Browser playtest: two wet 1,536-parcel worlds with Rust and Lunar surfaces,
  Basalt and Mineral in Split, and Pale stone and Earthlike in particle view.
  All texture changes preserved t=0.000; head-on collision reached 99% molten
  silicate and 99% vaporized water and showed the molten surface rather than
  retaining the unheated textures. Existing numerical regression passed.

## 0.34 — Fragment Census
- Impact aftermath lists the four largest detached condensed fragments at the
  current live scan, ranked by actual parcel mass. Each shows equal-mass parcel
  count, share of the whole system, mean heat, rotation index, and relative
  center distance and speed from the largest clump, plus its estimated fate.
- The display uses the existing sampled neighbor graph. Rankings can change;
  these are not persistent body IDs or guaranteed moons. Nothing changes
  particle states, forces, particle count or reconstruction.
- Verified a 384-parcel grazing trial in the browser: the largest departed
  group contained 187 parcels (48.7% total mass) at t≈5.28, with smaller
  groups listed separately; tracking off/on and reset passed. No app errors.
  Full solver regression and aftermath bookkeeping tests passed.

## 0.35 — Forty Studios Opening
- A short animated opening reveals the original Forty Studios logo and game title, then dismisses automatically. Skip intro / Escape / Enter continues immediately. Reduced-motion preference uses a brief static logo. No physics, saved settings or particle-count changes. Tested automatic dismissal, skip and existing gameplay controls in Chrome.

## 0.36 — Material Camera
- Display → Camera target can follow iron, condensed water, water vapor or molten rock. The camera uses the actual displayed particle snapshot (including mesh input in Surface/Split), weighted by the continuous material phase fraction. Missing material leaves the camera at its last position until that phase appears. Fit returns to free view. Gas-only scenarios hide material targets. No physics or particle count changes.

## 0.37 — Reusable Point Buffers
- Particle and debris rendering cache depth-sorted graphics data from the exact displayed snapshot and viewing direction. Zoom, color/texture changes and split-divider motion no longer repeat point sorting or GPU upload when the snapshot and viewing direction are unchanged. Moving simulations and orbit rotations refresh the buffers; preprojected depths avoid redundant comparator math. Live measurements shows cumulative point uploads and reuses since reset. No solver, counts, material states, quality or surface reconstruction changes.

## 0.38 — Fragment Markers
- Impact aftermath → Mark sampled fragments in view shows up to four ranked detached condensed clump centers with F1–F4 labels and the sampled simulation time. Uses the same scan and camera projection as the displayed frame, including Split. Places no markers behind the camera or outside the usable area; turning tracking off, cross section, reset or Hide UI hides markers. Rankings are per-scan, not persistent identities, and positions may lag the current frame by the scan interval. No physics or parcel count change.

## 0.39 — Spin Comparison
- Scenario → Spin trial · Same direction / Opposite directions starts two equal wet rocky worlds with identical deterministic parcel positions, composition, normalized initial energy, mass, approach speed (1.80), offset (1.00), gravity, cooling and particle count (384). The primary spin is +0.60 in both; only the impactor spin changes from +0.60 to −0.60. These are normalized game units, not a calibrated planetary spin rate.
- Both presets run the existing particle solver; the different collision and fragment trajectories are not scripted. Switching between them restores the matched starting controls. Editing these values and applying reset changes the scenario label to Custom rocky collision. The existing head-on/grazing trials and legacy scenarios remain available.
- At normalized t=1.68 in one 384-parcel comparison, the same-direction run had 27.1% of silicate molten and 78.6% of water vaporized; the reversed-impactor run had 77.6% molten silicate and 96.5% water vaporized. Both conserved total parcel mass; these results describe this setup only. Browser first-contact pause measured t=0.240 and t=0.228 respectively, reset and custom labels worked, and the original head-on settings were preserved.

## 0.40 — Phase Timeline
- Open Phase timeline to graph actual measured molten silicate, molten iron and vaporized water. Uses existing solver measurements (not delayed mesh input); latest observation per 0.06 normalized-time bin, up to 120 bins. Missing materials have no plotted line. No extra solver scan, no changed physics. Reset clears the chart, gas-only scenarios hide it, rewind removes future observations, and interventions at the same time replace the current sample.

## 0.41 — Faster Clump Scans
- Automatic aftermath and manual clump scans reuse the exact neighbor distances from the current accepted derivative, avoiding a duplicate spatial search. No change to group definitions, parcel count, force computation or integration. The general scan function still searches fresh when called directly without an accepted list. The automatic scan duration and manual scan duration are visible in the controls; these numbers measure the scan only, not FPS.
- In an isolated three-scan CPU benchmark on accepted layered worlds, the 6,144-parcel scan averaged 19.28 → 6.71 ms, and 24,576 averaged 58.42 → 14.83 ms, with identical full reports. Tested initial, impact, heating, spin, radial impulse and rewound states. Timing is hardware- and scene-dependent, not a whole-game frame-rate claim.

## 0.42 — World Phase Comparison

Open Phases by original world to compare the actual molten silicate, molten iron and vaporized water fractions separately for A and B. Totals use accepted solver phase weights and each original group's mass of that material (including detached debris). A dash indicates material is absent. Single planets show A only; gas-only scenes hide this panel. Heating, cooling, rewinding and resets update from the accepted solver state. Physics and global phase measurements are unchanged.

## 0.43 — Particle Probe

Pause and use Particle probe → Switch to Particles, enable Inspect a parcel, and tap near a visible projected parcel center. The readout gives its original body, material, current normalized specific energy, density, speed and the fractional melt/vapor phase where applicable. The indicator respects the particle cross-section. Selection is by nearest center within a 16 CSS-pixel tolerance (not a physical raycast); ties prefer the nearest camera depth. Step and rewind update the same parcel index while the current run exists. Reset and switching away clear the selection. Resuming without following clears it. Dragging still orbits. No physics changes.

## 0.44 — Parcel Camera

Pause in Particles, enable the probe, tap a parcel and click Follow selected parcel. The camera centers its exact position from every displayed solver snapshot during playback, step, rewind and live thermal edits. The readout and marker keep following that parcel index, even if it changes phase or leaves a remnant. The cut still controls marker visibility. Release parcel camera, Fit view, another camera target, reset or leaving Particles stops following. No physics changes or extra solver scans.

## 0.45 — Heat Comparison

Choose Heat trial · Cold impactor or Heat trial · Molten impactor. Both are the same 384-parcel equal-mass wet worlds (25% water on each), standard iron, speed 1.80, offset 0.60, zero spin, tree gravity and radiative cooling. Only impactor B’s initial normalized thermal energy changes from 0.045 to 0.300; A begins at 0.045 in both. The hot impactor has fully molten rock and iron and vaporized water initially by the existing model, not a scripted explosion. All parcels evolve from the same positions and velocities. Compare actual phases by original world, and adjust the controls to create a custom run.

At normalized t=1.680 in the matched 384-parcel solver run, the cold-impactor trial had 24.2% molten iron and the molten-impactor trial 89.2% molten iron; both retained total mass of 1. These are outcomes of this experimental setup, not physical predictions. Browser tests verified both presets at t0, actual first contact at t0.144, material phase readouts and the legacy head-on controls.

## 0.46 — Follow Camera Reuse

Camera-only redraws now reuse the last mass-weighted center computed for the exact immutable displayed particle snapshot and selected follow mode. A new worker or surface snapshot, different material/origin, or reset invalidates that cache. Missing-material results are cached too, and the camera receives a separate copy so manual camera movement cannot modify the cached center. Parcel follow remains direct indexing. The Live measurements panel reports center scans and reused calculations. No change to particle counts, physics, surface reconstruction, or camera target.

## 0.47 — Particle Identity / Inspector Reuse

A dedicated dark navy icon with cyan, violet and amber particles identifies this edition in the browser tab and beside its title. The title has a visible v0.47 build badge. The existing Forty Studios animated opening and watermark remain.

Live measurement values only write to the DOM when the formatted text or visibility actually changes. The detached-fragment census keeps its existing rows while the sample's ranked fragments change and removes only surplus rows, rather than replacing every row with each worker frame. A matched 37-frame solver-backed test from a real grazing impact, including repeated reports, changes, disappearing fragments, gas and reset, displayed the same text, hidden states, and row contents as 0.46. Instrumented DOM setter calls fell from 1,785 to 348 (80.5% fewer), element creations from 396 to 36 (90.9% fewer), and visibility setters from 367 to 24. These are measured interface operations, not a claimed whole-game frame-rate improvement. Physics, particle counts, simulation time, and surface reconstruction remain unchanged.

## 0.48 — Moon Formation Workshop

Open Scenario → **Moon formation · Proto-Earth & Theia**. Press Play. The 768-parcel initial condition contains exactly two differentiated rocky fluid worlds, no third body. The proto-Earth holds 87% and Theia 13% of total mass; both are dry with 30% iron and 70% silicate by mass. Both have prograde spin +0.50, initial normalized energy 0.045, approach speed 0.80, offset 1.30, mutual octree gravity and radiative cooling enabled. The fast surface option and live fragment markers are enabled for the trial; use Particles view for quicker simulated progress and Fit view if debris moves outside the camera. Press Apply & reset for a repeat. Adjusting the settings produces a custom collision.

These broad initial conditions are informed by published Moon-origin models (Mars-sized impactor, oblique impact near mutual escape speed, and differentiated silicate/iron interiors): [Canup, Lunar-forming impacts](https://pmc.ncbi.nlm.nih.gov/articles/PMC4128262/) and [On the origin of Earth's Moon](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2016JE005098). At 768 particles the actual first cross-origin contact occurred at normalized t=1.008, with center approach angle 43.08° and relative speed 0.949 in normalized units (the point-mass mutual escape speed at that separation is approximately 0.934). These are model units and a measured first-neighbor approach angle, not calibrated real-world collision velocities or angles.

A bounded grid of near-escape oblique impacts and alternative rotating/grazing approaches was tested in the real solver. This chosen preset emerged from the search because it formed a connected, iron-poor, gravitationally bound secondary at multiple particle counts. The original impactor first merged into/dispersed within the primary, and subsequently a smaller secondary separated and orbited. Its mass grew by retaining and collecting existing particles. Nothing is teleported, spawned, or set to a predetermined orbit; the existing SPH and gravity code remain unchanged.

Measured examples, rounded:
- 384 particles: from t=28 through t=159, the same seven silicate parcels remained the largest detached fragment, representing 1.82% total mass. It traveled 402° around the primary; estimated periapsis remained at least 1.30 times the measured collision clearance, with negative orbital energy.
- 768 particles: from t=28 through t=149, all twelve initial secondary parcels were retained; it grew to as many as seventeen (16 from Theia and 1 from proto-Earth), 1.56–2.21% total mass, and traveled 880° about the primary. Iron stayed between 0% and 5.9% by mass; the final 16-parcel fragment was entirely silicate. Its estimated periapsis/clearance ratio stayed above 1.65 and orbital energy negative. Its relative kinetic plus softened internal gravitational potential energy stayed negative.
- 1,536 particles: at t=86, the secondary contained 31 parcels (2.02% total mass), including one iron parcel (3.2% iron by mass). It had traveled 360° following t=28 and retained all 30 starting secondary parcels, with measured periapsis/clearance ratio above 1.83. The same physical settings are available at this resolution via the count selector; results vary because SPH resolution changes the model.

The measured orbits are approximate and the coalesced object is a low-resolution Moon-like remnant, not an accurate reproduction of Earth's Moon. Its mass is on the order of one lunar mass, but somewhat larger than the actual Moon's ~1.2% share of Earth–Moon mass. The small sampled iron fraction is not a precise estimate of lunar core mass. Scientific immediate-satellite simulations use millions of particles and a much more sophisticated equation of state, and physically correct lunar disk accretion may take far longer than this simulation: [Kegerreis et al., Immediate Origin of the Moon as a Post-impact Satellite](https://iopscience.iop.org/article/10.3847/2041-8213/ac8d96). This game uses normalized thermodynamics, softened gravity, approximate radiative loss and connectivity-based fragment scans; no physical unit or exact Roche limit is implied. The existing 24,576-parcel setting remains available, but the trial outcome is not guaranteed at untested resolutions.

Run `node test-particle-moon.cjs` for the selected scenario control regression, actual first contact, mass conservation, initial coalescence, fragment membership, negative internal mechanical energy, negative relative orbital energy, periapsis clearance and a measured full revolution. Set `MOON_EXTENDED=1` for slower 384/1,536-resolution checks in addition to the 768-particle default.

## 0.49 — High-Count Speed Mode

Selecting 12,288 Desktop or 24,576 Experimental from a lower particle count automatically selects **Fast octree · high particle counts** and **Fast reconstruction**. All selected particles remain active in the SPH solver. The faster gravity option uses the mutual force-preserving octree with a wider far-field acceptance threshold (0.95 instead of 0.70); close leaf interactions are still direct, and the SPH kernel and pressure/heat terms retain their mathematical form using faster polynomial evaluation. Choose **Mutual octree · precision** in Physics & motion before Apply & reset to use the original gravity calculation. At lower counts, including the default Moon workshop, the original settings and arithmetic remain unchanged.

At 12,288 and 24,576 particles the Fast surface can now reconstruct concurrently with simulation instead of pausing physics for every displayed mesh. It presents complete matched snapshots (not mixed-time surfaces and particles), skips older visual frames as needed, and catches up to the paused solver state. Choose Detailed surface to synchronize every mesh again. The Particles view remains the lightest display.

On one matched CPU benchmark, median solver step time fell from 159.0 to 97.2 ms at 12,288 particles (39%) and from 345.0 to 206.8 ms at 24,576 particles (40%). The initial fast gravity acceleration RMS difference relative to the original mutual octree was approximately 3.2–3.3%; this is an explicitly approximate option, not identical trajectories. Both high-count trials reached real contact, retained mass 1, conserved linear momentum to within 2e-13 in normalized units, and rewound to the exact accepted snapshot. The standard 768-particle Moon setup matches v0.48 exactly through 120 accepted steps. Actual Chrome playback and split view used the full requested counts. These timings are local CPU measurements, not guaranteed frame rates or performance on every machine.

## 0.50 — Surface Kernel Speed

The surface worker reuses world-grid axis coordinates, avoids per-parcel temporary bounds/color arrays and alternates the same Float32 filter passes instead of copying every intermediate grid. This does not change the solver, parcel count, mesh detail level, textures or ejecta. Both Fast and Detailed reconstruction produced exactly matching vertex, index and ejecta buffers against 0.49 for 768, 6,144, 12,288 and 24,576-particle moving wet-world snapshots. On a matched CPU benchmark at 12,288/24,576, Fast reconstruction was approximately 15–20% shorter and Detailed approximately 6–18% shorter across repeated sessions. Actual device results vary; these are mesh-worker timings, not guaranteed FPS. No additional loss of gravity precision.


## 0.51 — Device Rendering Calibration

The redesigned startup screen shows a cloud of 48 lightweight, differently timed decorative particles assembling around the full Forty Studios logo; reduced-motion mode shows the settled cloud without animation. The screen prepares the paused lab, waits for its actual initial particle/surface snapshot and measures real WebGL rendering. Two warm-up renders are followed by four timed renders with GPU completion; the median render cost, frame interval and reported first surface-worker time choose a display profile. The test runs locally with no device identity collection or network dependency, and adds no solver steps. It times this starting scene, not a guarantee of future performance on every device or high-particle-count scene.

- **Smooth:** up to 1× device-pixel-ratio rendering with Fast reconstruction.
- **Balanced:** up to 1.25× rendering with Detailed reconstruction.
- **Detail:** up to 1.75× rendering with Detailed reconstruction.

A visible progress indicator reports preparation, warm-up and measured renders. Skip immediately for Balanced; unavailable/background/overlong tests use Balanced after a 3.2-second asynchronous deadline, with a short ready message. In **Simulation controls → Display → Device graphics profile**, select Automatic (the last startup result), Smooth, Balanced or Detail. Surface quality can also be overridden directly. Profiles do not reset the scene, change the simulation count or gravity accuracy, or alter the phase/terrain solver. DPR-only changes preserve the camera. All particle-count options up to 24,576 remain available. Existing explicit scenario and high-count presets are preserved; the manual surface quality override takes priority during the session.

Run `node test-particle-calibration.cjs` for the classification, lifecycle and manual settings regressions. Both inline solver and surface-worker scripts are byte-identical to 0.50. The profile is remeasured on each page load and is an estimate, not an FPS guarantee.

## 0.52 — Particle Collision Opening

The lab's themed introduction now shows two dotted material cubes colliding and releasing a small cloud of stylized debris before reassembling into a 3D cube with the official Forty Studios logo on its front face. The animation is decorative CSS, not a solver event, and does not depend on shader compilation or additional simulated particles. The normal opening allows time for the roughly 2.18-second animation to complete alongside actual device calibration; Skip still enters immediately, and reduced-motion displays the assembled cube with no extra animation delay.

The 0.51 renderer measurements, profiles, timeout, manual override and full simulation particle count are unchanged. The solver and surface worker are byte-identical to the previous release.


The independently revised 0.52 intro now uses animated particle streams and rotating cubes surrounding the full centered logo, and displays calibration progress as a percentage.

## 0.54 — Census Speed

The live measurements reuse each parcel's center-distance calculation, and the detailed clump scanner avoids allocating relative position and velocity arrays for every parcel. Matched tests at 768, 6,144, 12,288 and 24,576 parcels produce exactly the same measurements, clump inventories, debris classifications and particle state. At 24,576 parcels the detailed clump scan was about 30% faster, with the measurement pass about 36% faster in the matched CPU test. These are individual diagnostic timings, not overall FPS. Physics, particle counts, Astra's current intro and adaptive render scaling remain unchanged.

## 0.53 — Neighbor Search Speed

The SPH neighbor search caches one parcel’s position per cell pair and writes accepted high-count pairs directly to its reusable buffer. It retains the exact existing distance arithmetic, order of accepted pairs, pressure, heat, gravity and all actual particles. In a matched CPU test, median neighbor-search time fell from 1.47 to 1.06 ms at 768 parcels, from 7.35 to 6.39 ms at 6,144, from 14.68 to 12.01 ms at 12,288, and from 39.87 to 38.07 ms at 24,576. These measurements are for the neighbor-search portion only, not total frame rate. Matched particle positions, velocities, temperature and neighbor lists were exactly equal. The revised Forty Studios logo/particle-stream intro is preserved.



## 0.55 — Fragment Focus

Each detached fragment row offers a one-shot camera focus on its last sampled center and extent, using the current viewport aspect ratio. The timestamp remains visible because ranked fragments are not persistent identities. No solver, parcel count, physics or surface changes. Fit view returns to the whole system.


## 0.56 — Debris data export

Impact aftermath → Download debris CSV saves the displayed accepted scan (not a new simulation or predicted outcome). It includes the remnant, up to four ranked fragments, remaining condensed debris and vapor-dominated parcels, with counts and system mass fractions. Individual clumps include their measured origin, composition, center, relative distance/speed, heat, rotation and estimated fate. Aggregate rows omit measurements that are not known. Units are normalized. The exported counts sum to the original parcel count; disabling tracking or resetting disables download. No simulation, surface, or particle-count changes.

## 0.57 — Fragment Material Tracker

Impact aftermath → Track F1–F4 follows immutable original parcel identities even as fragments divide, melt, vaporize or change rank. The camera is synchronized with the displayed geometry, and the independently timestamped clump scan shows overlap with the current remnant and detached groups.

## 0.58 — Fragment Evolution Observatory

Track F1–F4 in Impact aftermath, then open Fragment evolution. Four chart modes track molten rock/iron and vaporized water, largest-clump/debris/vapor membership, mean normalized thermal energy and RMS spread. Thermal/shape records use accepted solver snapshots, with the latest snapshot in each 0.12 simulation-time bucket; membership uses separately timestamped accepted scans. Each series is bounded to 240 samples. A largest-clump designation can switch between similarly sized bodies and is not proof of merging. Missing materials are blank. The CSV separates frame and scan records; each scan's mass fractions sum to one. Rewind drops future observations; restart clears only the history and reset clears tracking. No simulation equations, mesh reconstruction, particle counts or intro graphics changed.

## 0.59 — Faster Gravity Kernels

The mutual octree now partitions particle offsets into reusable typed arrays instead of allocating a separate parcel list for every leaf. Stable partitioning preserves the previous center-of-mass summation order, child order, near/far acceptance decisions and pairwise force arithmetic. Exact-pair gravity reuses the first parcel's position and accumulator. No particles, interactions, steps, or precision modes are removed. The mesh worker and all thermal/phase/aftermath systems are unchanged.

Matched solver tests verify exact positions, velocities, densities, forces, heat, contact graphs and rewind through actual impacts, including 24,576 parcels and both octree precision choices. In isolated 24,576-parcel contact-stage CPU tests, median complete physics-step time was 248.3→233.1 ms in Fast octree (6.1% shorter) and 407.9→377.0 ms in Mutual octree (7.6% shorter). This measures complete solver steps on the test computer, not overall frame rate or guaranteed mobile performance.

## 0.60 — Fragment Motion Observatory

Track a detached fragment in Impact aftermath, open Fragment evolution, and choose Distance from remnant or Relative speed. The selected original parcel IDs stay fixed. These observations use the actual accepted position and velocity arrays at the same timestamp as the largest-clump scan, never a stale remnant center paired with a later frame. Radial velocity distinguishes inward/outward motion; distances and speeds are normalized. Missing data remains blank and long observation gaps break the chart. CSV includes distance, speed and radial velocity in scan rows; rewind removes future records and restart clears history. Largest-clump identity may switch and an outward reading is not proof of escape. No changes to particle counts, solver, gravity precision or mesh reconstruction.

## 0.61 — Fragment Orbit Clearance

Each ranked fragment now reports the current separation of its approximate outer
envelope from the remnant and the existing two-body estimate of closest center
distance. Orbit clearance subtracts both clump extents and half the kernel
radius, matching the existing return-candidate criterion. It is approximate:
extended deforming clumps and third bodies can change the result. Outgoing
unbound material has no future closest pass in this model; gravity-off and
overlapping-center estimates are unavailable. No solver changes, new particles,
or invented trajectory samples. Run test-fragment-clearance.cjs to verify an
actual grazing collision, geometry, missing data, and unchanged state.

## 0.62 — Fragment Composition

Each ranked detached clump displays its actual iron, rock and water shares, optional other material, a color-coded composition strip, and original A/B mass shares. Mass percentages refer to the clump’s equal-mass parcels, not the system or phase fractions; the scan excludes vapor-dominated water parcels. The existing ranks can change, and tracking retains immutable parcel IDs. No changes to gravity, fluid physics, mesh, or particle count.

## 0.63 — Phase Isolation

Choose Display → Particle view → Material phase tracer → Isolate material phase. The shader shows only the selected majority-phase category, in Particles or the particle side of Split. At least 50% melt/vapor assigns that parcel to the molten/vapor category. The continuous colors remain intact. The paused parcel probe selects only visible parcels and identifies a tracked parcel that later changes phase and becomes hidden. The filter resets when you leave phase view. No solver or surface-mesh changes; all particles continue interacting. Changing the filter does not invalidate point sorting or upload a new buffer.

## 0.64 — Grain Size Workshop
Display → Particle display size adjusts the rendered point diameter from 50–200% (100% preserves the prior display). Works in Particles and the particle side of Split alongside phase isolation and cross sections. Surface meshes, parcel identities, counts, physics and the probe's nearest-center rule are unchanged. The shader uniform changes without repacking the particle buffer.

## 0.65 — Original World Isolation

Display → Isolate original world lets you show only primary A or impactor B parcels in Particles and the particle side of Split. The selection is based on immutable original parcel identity, even when materials mix, detach or change phase. Combine with Material phase tracer and cross sections. Both worlds remain fully simulated; ordinary Surface view is unfiltered. The probe ignores hidden origin parcels. No physics, particle count, or surface change.


## 0.66 — Faster Cross Sections

The particle view now calculates the visible cut using the exact double-precision depths already produced by the point sorter. Repeated queries for the same immutable displayed snapshot, viewing direction and slider setting reuse its result; a new snapshot or camera direction invalidates it. Changing cut depth reuses the projected depths and bounds. The paused probe shares the same cut as the shader; identical cut labels are not rewritten. All parcels and physics remain unchanged. Tests compare exact planes and visible counts including empty data, both endpoints, direction changes and new frames. The timing benchmark isolates repeated cut queries at 24,576 parcels; this is not a whole-frame FPS measurement.

## 0.67 — Filtered Material Census

With origin isolation, majority-phase isolation or a cross section active, Display now reports matching parcel count and equal-mass fraction from the actual rendered snapshot. Filters combine, including in Split, and the count is before viewport clipping or occlusion. The solver still includes every hidden parcel. A snapshot-and-filter cache avoids repeated scans while zooming or inspecting, and cut-only counts reuse the cut cache. All physics and terrain are unchanged.

## 0.68 — Faster Parcel Picking

The point probe now computes the exact same nearest visible projected center without per-candidate projection objects or closures. Origin, phase, cut and viewport filtering and nearest/frontmost tie rules are unchanged. This affects inspection on click only; no simulation, surface, particle count or frame-rate claims.

## 0.69 — Parcel History

Select a particle in the probe. The selected parcel keeps up to 180 accepted solver readings of energy, density, speed, position and phase. The chart switches measurement without changing the simulation. Rewind replaces equal-time and removes later samples; reset or clearing selection discards the record. Export includes normalized data and explicit material/origin codes. This is not a real-world thermodynamic measurement.

## 0.70 — Faster Point Rendering

Point and ejecta sorting uses a conservative frame-wide depth tolerance to skip unnecessary comparison work. Near ties preserve the existing subtraction-first comparator; all 12 attributes are copied in the same ordering. Camera moves and new snapshots retain every parcel. No solver, material, cut, color, surface or snapshot count change.

## 0.71 — Parcel Phase History

Selected parcel history now graphs the actual molten silicate, molten iron or water vapor fraction from the same accepted snapshots, on a fixed 0–100% axis. Gas parcels do not report an invented phase fraction. The latest and peak percentages update with the selected measurement; rewind removes future samples as before. Existing CSV phase fractions stay normalized (0–1), with no format or physics changes.

## 0.72 — Faster Surface Ejecta

When drawing the reconstructed surface, the ejecta pass now skips trilinear density lookups for dense attached parcels and entirely vaporized water, which cannot contribute condensed speckles. Every eligible parcel retains the original density weighting, vapor opacity and ordering. Tests compare exact mesh vertices, indices and ejecta arrays in Fast and Standard reconstruction at 768, 6,144 and 24,576 parcels. The number of density samples fell by roughly 80% in these dense test scenes; all particles and physical integration remain intact.

## 0.73 — Origin Phase Timeline

Open Readings → Phase timeline and choose the combined system, Primary A, or Impactor B. The bounded chart records the solver's mass-weighted molten rock, molten iron and vaporized water fractions for each original material group, including after collisions mix them. Switching views uses retained samples, with absent materials shown as unavailable and future samples discarded upon rewind. No new scans, forces, or parcel state changes.

## 0.74 — Compare Origin Phases

Phase timeline now overlays Primary A, Impactor B and the combined measured mass fraction for molten rock, molten iron, or vaporized water. Distinct solid, dashed and dotted lines plus labeled readings make comparisons possible without switching back and forth. Dry/absent materials remain unavailable, single-body scenes hide comparison options, and rewind trims the same bounded history. No particle, physics, or surface changes.

## 0.75 — Phase Time Inspector

Scrub the bounded phase timeline to inspect actual recorded solver samples, including original-world comparisons, without pausing or rewinding the running physics. A vertical cursor marks the selected time. Return to latest restores live readings. Expired samples move to the oldest retained sample; rewinding before the selected time returns to live. Reset clears the cursor. No solver or particle changes.


## 0.76 — Exact Parcel Lookup

In Particle probe, enable inspection, pause in Particles, and enter a one-based parcel ID. Find selects that actual parcel from the displayed snapshot, including parcels that are obscured by the surface or outside the current cut. The existing probe reports why a selected parcel is not visible through the current filters. Follow selected parcel centers the camera without changing its state. Selecting the same parcel preserves its history; invalid IDs leave the existing selection unchanged. Reset clears the selection; IDs identify particles only within the current run. All particles and physics remain unchanged.


## 0.77 — Ten-Step Advance

When paused, Advance 10 physics steps runs up to ten actual adaptive solver steps and stops. If first-contact pause is armed, the batch stops exactly on the first accepted transition to a cross-origin fluid neighbor. It publishes a single final solver snapshot and records rewind states at the existing interval; charts therefore sample the final accepted frame, not interpolated states. The UI displays the actual number of steps and normalized time. The interface disables additional physics actions while this bounded job is running; reset safely supersedes a pending batch. The original one-step button and continuous playback are unchanged. No particle counts, integration formulas, forces or material rules changed.


## 0.78 — Follow Parcel Through Surface

Select a parcel while paused in Particles, then use Follow selected parcel and switch to Split or Surface. The selection, camera and bounded history persist across these views. The readout uses the same particle snapshot and matching velocity array that generated the displayed mesh, including when Fast mode shows an older surface. Dashed projected markers identify the actual selected parcel center even if it is buried behind the visible surface; filters and cut still hide excluded parcels. Selecting by tap or ID still requires paused Particles. Clear and reset behave as before. No worker, particle count, force, or mesh-generation changes.


## 0.79 — Parcel History Cursor

Inspect an actual retained parcel snapshot with the history slider, including its normalized position and selected measurement. The graph cursor stays on the selected recorded timestamp across later samples, clamps when old samples expire, and returns to live if rewind discards that future moment. Return to latest resumes following live values. Neither the selected moment nor changing measurement alters the solver or camera; the latest/peak chart and CSV are unchanged.


## 0.80 — Faster Material Cameras

Material-follow cameras now evaluate the fixed selection once per displayed snapshot, using unweighted coordinate accumulation for entire bodies and iron and exact fractional weights for molten rock, liquid water and vapor. The new path preserves exact centers, missing-material behavior and all parcel states. Reusing a displayed snapshot still avoids rescanning. This is a camera-only optimization, not a physics speed or particle-count change.


## 0.81 — Local Material Mixing

Select a parcel and optionally measure all nearby parcels within an adjustable normalized spherical radius. The inspector reports actual counts, original-world shares, material shares and mean thermal energy from the displayed snapshot. Hidden/filter-excluded particles still count; camera movement does not rescan an unchanged snapshot. Proximity is not proof of physical or chemical mixing. No physics or particle-count changes.

## 0.82 — Local Flow Probe

Particle probe → Measure nearby parcels now reports mean individual parcel speed, magnitude of bulk velocity, and mean speed relative to the selected parcel. The readings use the matching displayed velocity snapshot, the existing spherical neighborhood and normalized game units. Counter-flow can yield near-zero bulk speed while relative speeds remain high. Invalid/missing velocities are excluded and coverage is shown; absent selected velocity makes only relative speed unavailable. The cache includes the velocity snapshot identity, including Split/Surface and rewind. No forces, integration, particle counts, or materials changed.


## 0.83 — Velocity arrows

The selected parcel can now display a gold arrow for its instantaneous perspective-projected velocity. This reads the actual matching displayed snapshot in Particles, Split and Surface, supports follow and rewind, and hides when the selected parcel is filtered, offscreen, stationary, or has no screen-plane motion. The arrow length is visually bounded and is not a trajectory forecast. Toggle Show velocity arrow in the Particle probe. All solver and surface workers remain unchanged.


## 0.84 — Recorded Motion Trails

Enable Show recorded motion trail in the Particle probe to see the selected parcel’s accepted positions as cyan dashes. At most 180 samples are retained. The trail follows the current camera and display view, breaks at offscreen, cross-section, or filtered samples, and never shows solver samples newer than the displayed mesh frame. Rewind truncates history; reset or a different parcel clears the old path. Follow the selected parcel during playback to keep the path visible. This is sampled travel history rather than a prediction. No solver, surface worker, particle count or physical state changed.

## 0.85 — Neighborhood Sphere

Particle probe → Measure nearby parcels now shows the sampled sphere's exact perspective silhouette as an optional violet outline. The outline follows the selected parcel, camera and normalized radius; it shares the existing displayed snapshot with the material counts and flow reading. It includes filtered or buried parcels conceptually even when they are not drawn. The outline hides when the center is filtered, outside the visible cut/view, or the sphere approaches the camera's near plane. This adds no particle scans, solver changes or particle-count changes.


## 0.86 — Local Approach & Expansion

The optional nearby-parcel probe reports the mean instantaneous signed rate of separation from the selected parcel, in normalized units per second, and the percentage of measured neighbors approaching, receding or neutral (absolute radial speed at most 1e-6). This projects relative velocity onto the pair separation direction, so sideways motion does not masquerade as approach. The selected parcel itself, coincident centers and invalid velocities are excluded; coverage is shown. These are kinematic readings, not pressure, a calibrated physical divergence or a future trajectory. They use the same displayed snapshot and existing cached neighborhood scan. Solver, surface worker, particle count and history are unchanged.


## 0.87 — Local Thermal & Density Range

Measure nearby parcels now shows minimum and maximum specific thermal energy, average local solver density and density range, with count coverage. Compare hot impact material with a cooler interior and identify density contrast without changing any material. Readings are unweighted parcel diagnostics from the displayed snapshot, in normalized game units, not Kelvin or physical density units. Missing or invalid samples are excluded; the existing cached scan is reused. Solver, surface worker and particle counts are unchanged.

## 0.88 — Faster Fit View

Fit View and initial framing now calculate the same perspective bounds using direct scalar projections. All parcels, including distant ejecta, are still included. In 576 comparisons of actual solver snapshots across 384–24,576 parcels (including distant fragments and portrait/landscape viewports), camera target and distance matched the preceding build exactly. The 24,576-parcel CPU fit benchmark was approximately twice as fast; this is not a claim about overall framerate. Solver, surface reconstruction, particle count and camera behavior are unchanged.


## 0.89 — Local Phase Probe

The nearby-parcel measurement shows the mean molten fraction of local silicate and iron and the vapor fraction of local water, independently. It reads continuous phase fractions from the displayed snapshot and includes hidden parcels inside the same sphere. The denominator is the measured parcels of that material, not all nearby parcels; absent or invalid measurements show an em dash and coverage counts. This distinguishes a hot impact pocket from a cool interior without changing any particle, solver calculation or surface reconstruction.

## 0.90 — Single-Step Contact Repair

The single-step button now uses the same accepted first-contact event as Play and ten-step advance. An armed contact is captured and disarmed at the exact step where cross-origin neighbors first appear, instead of silently passing that event. No integration, particle count, gravity or reconstructed surface changes.

## 0.91 — Debris Tracking Control Repair

Toggling automatic debris tracking while a reset, bounded step, rewind or other intervention is pending now sends the setting to the active worker generation instead of discarding it. The worker receives commands in order and the final scan matches the checkbox. The simulation and mesh workers are byte-identical.

## 0.92 — Display Synchronization Repair

Changing Surface, Split or Particles while a worker operation is still preparing a frame now queues its display synchronization preference for that generation. Surface-to-Particles can no longer leave the solver waiting for a surface that will never be built. High-count Fast reconstruction changes likewise arrive during pending operations. No changes to the physical or surface reconstruction workers.

## 0.93 — Contact Readout Repair

The first-contact message now follows accepted simulation time. After a manual step or bounded advance moves beyond the recorded contact, it reports the captured event as historical, not an active pause at an outdated time. Re-arming, reset and rewind clear the old capture state. The solver and surface workers are unchanged.

## 0.94 — Radial Motion Chart

Tracked fragments now have a signed radial-motion history: above zero means the selected original parcels are moving away from the contemporaneous largest clump; below zero means moving toward it. The zero-centered plot uses the same accepted scan timestamps and measured velocities already exported in the CSV; no invented points across missing samples or long gaps. Largest-clump identity may change, so this is an observation, not a moon-formation or escape prediction. Solver and mesh workers are unchanged.

## 0.95 — Sideways Motion Chart

Tracked fragments can chart tangential (sideways) speed relative to the contemporaneous largest clump. This is the non-negative component perpendicular to their center separation, derived from the same scan’s measured speed and radial motion. Coincident centers, invalid data and long scan gaps remain unmeasured. Relative speed and radial velocity in the unchanged CSV are sufficient to reproduce this chart. It is an observation, not an orbit or moon-formation prediction. Solver and mesh workers are unchanged.
