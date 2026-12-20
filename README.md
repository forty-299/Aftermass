# Aftermass

**Build a solar system. See what survives.**

Aftermass is a 2D space sandbox where you can smash planets together, light stars from gas, and see what happens when an asteroid gets too close to a black hole.

## Play

[**Download Aftermass 8.4 for Windows**](https://github.com/forty-299/Aftermass/raw/refs/heads/main/downloads/Aftermass-8.4-Windows-Launcher.zip) · [**Play the browser demo**](https://forty-299.github.io/Aftermass/?build=magma) · [**Join the official Discord**](https://discord.gg/bbkHZHqJu)

The full Windows game has 33 scenes and the complete toolset. The separate Magma browser demo has eight scenes and opens directly in a browser, including on iPhone. The [mobile pulsar playtest](https://forty-299.github.io/Aftermass/playtest/pulsar/) is a separate snapshot.

## New in the browser demo: Magma

Pick **Asteroid accretion** under Quick start and press **Run**. Eighteen cold rock asteroids can form an Earth-sized body with a molten center and cooler surface. No iron is added.

![Aftermass Magma gameplay: 18 cold asteroids at the start](media/magma-asteroids.jpg)

![Aftermass Magma gameplay: molten rock interior and cooler exterior after five simulated seconds](media/magma-cutaway.jpg)

To compare the same setup, open **Scene → Compaction heating** and switch it off. Gravity and impact heating still run; switching the setting restarts the experiment. In the default test, 452 of 990 rock grains melted after five simulated seconds with compaction heating on, versus zero with it off. The heat scale is a game index, not degrees.

## New in 8.4: Pulsar Orbit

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

**Windows:** Extract the full ZIP and open `Aftermass Launcher.exe`. If you already have Aftermass Launcher, open it and accept the 8.4 update when prompted. You can install an update when prompted, skip it, or play offline. The Windows app uses WebView2; if the window won’t open, you can still play the bundled `content/Aftermass.html` in your browser.

Aftermass is a playable prototype. Its particle physics are simplified for experiments and play, not scientific predictions.

Found a bug or made something weird? Share your build version and scene in the [Aftermass Discord](https://discord.gg/bbkHZHqJu).
