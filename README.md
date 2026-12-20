# Raindrop Rally

An endless survival game about a raindrop sliding across a vehicle window on a road trip through Malaysia, Thailand, Japan, the UK, Norway and the UAE.

**Play:** https://hyueee.github.io/droplet/

## How it plays
- Drag up or down to steer your drop. Hold **Cling** to stop.
- You dry out over time. Swallow droplets to stay alive, but get too heavy and you sink and steer badly. Ride through a silver splitter to cut yourself in half.
- Danger rises every 30s: spider webs, cicaks, bee swarms, then a human hand wiping the glass.
- Weather changes by country: monsoon storms with lightning, scorching sun, autumn leaves, fog, snow and sandstorms.
- Earn coins to buy jobs (Warrior, Healer, Ninja, Magician, Alchemist), each with a skill. Unlock rides by surviving longer: tuk-tuk, motorbike, city bus, sports car.

## Tech
A single `index.html`:
- **three.js (r128, from cdnjs)** renders the 3D world outside: road, traffic, buildings, lamps, weather.
- A custom glass shader blurs the scene like a camera focused on the window and refracts it through every drop, using a per-frame normal map of the water.
- Canvas 2D draws gameplay objects and UI. Sound is generated with the Web Audio API.
- Falls back to plain WebGL or Canvas 2D if three.js or WebGL is unavailable.

No build step. Open `index.html` in a browser, or serve the folder with any static host.
