# Raindrop Rally

An endless survival game about a raindrop sliding across a vehicle window on a 13-stop road trip across Malaysia: KLCC, Little India Brickfields, Batu Caves, Genting Highlands, the PLUS highway, Ipoh, Cameron Highlands, a kampung padi field, the Kuala Selangor fireflies, the Penang Bridge, George Town, Melaka and Putrajaya.

**Play:** https://hyueee.github.io/droplet/

## How it plays
- Drag up or down to steer your drop. Hold **Cling** to stop.
- You dry out over time. Swallow droplets to stay alive, but get too heavy and you sink and steer badly. Ride through a silver splitter to cut yourself in half.
- Danger rises every 30s: spider webs, cicaks, bee swarms, then a human hand wiping the glass.
- Hazards come from where you are: thunderstorms and truck spray on the highway, flies near food stalls (Little India, George Town, Jonker Street), bees at the Cameron farms, bats in Ipoh, mosquitoes at the firefly river, monkeys grabbing the glass at Batu Caves, hands at city traffic lights, crosswinds on the Penang Bridge.
- Landmarks along the way: Petronas Twin Towers and KL Tower, the golden statue and rainbow stairs of Batu Caves, Genting cable cars, a toll plaza, Tudor houses and tea rows, the Penang Bridge pylons, a clan house, Melaka's Red Square and the pink mosque of Putrajaya.
- Tap **Snap** (or press P) to save or share a photo of your ride.
- Earn coins to buy jobs (Warrior, Healer, Ninja, Magician, Alchemist), each with a skill. Unlock rides by surviving longer: tuk-tuk, motorbike, city bus, sports car.

## Tech
A single `index.html`:
- **three.js (r128, from cdnjs)** renders the 3D world outside: road, traffic, buildings, lamps, weather.
- A custom glass shader blurs the scene like a camera focused on the window and refracts it through every drop, using a per-frame normal map of the water, then adds bloom, filmic tone mapping, colour grading and a vignette.
- Reflective metal and glass use an environment map generated from the sky.
- Canvas 2D draws gameplay objects and UI. Sound is generated with the Web Audio API.
- Falls back to plain WebGL or Canvas 2D if three.js or WebGL is unavailable.

No build step. Open `index.html` in a browser, or serve the folder with any static host.

## Credits
Creature and pickup art on the window (bees, flies, spiders, webs, cicak, monkey, bats, mosquitoes, leaves, umbrella, bugs, hand) comes from Microsoft's [Fluent UI Emoji](https://github.com/microsoft/fluentui-emoji), MIT licence (see `img/LICENSE-fluentui-emoji.txt`).

## Creature skills
Every window creature is a real-time 3D model (legs, wings and tongues are animated) and each one has a move. A red **!** and a dashed line warn you before it fires.
- **Spider:** spits a web glob along the line. If it misses, it leaves a fresh web on the glass.
- **Fly:** locks on, then dive-bombs you for a big sip.
- **Mosquito (firefly river):** latches on and drinks until you wiggle it off.
- **Cicak:** stops, aims, then snaps its tongue out and pulls you in.
- **Cockroach (city food streets):** takes off and flies straight at you.
- **Bee swarm:** stops, then dashes at you in a straight line.
- **Bats (Ipoh caves):** send out a sonar ring that flips your controls if it touches you.

## Mobile controls & leaderboard
- **Phone:** a joystick on the left steers, Shake (tap fast) breaks you out of webs, swarms and mosquitoes, and Cling holds you in place. Hits make the phone buzz.
- **Leaderboard:** the Ranks tab. In the Claude artifact it's shared with everyone who plays (one best score per player, with an editable name). On GitHub Pages it keeps your top rides on this device.

## Car feel
- **Cabin:** the glass sits in a car door, with a headliner, pillars, a seatbelt, a chrome strip, an armrest with window switches, a door handle, and a speaker that pulses with the beat.
- **Rain:** the window starts dry. Rain builds up gradually and drops splash as they land. Each weather spell lasts 25–50 seconds, and you get a warning before it changes.
- **Radio:** the 📻 button switches stations: Hype FM (tense beats), Santai FM (lo-fi), Borak FM (DJ talk) and off. The DJ and the passengers (an aunty, an uncle and a kid) chat and laugh about what's happening. Voices use your device's built-in speech, and there's also rain on the glass and an engine hum.
- **More creatures:** dragonflies (padi fields, tea, river, lake) hover, then zip at you. Moths (KL at night, Genting, Ipoh, the firefly river) are drawn to your drop and leave dust on it until you shake them off.

## Look: retro spy noir
The whole game uses a 1970s spy-title / noir graphic-novel style:
- **Shading:** two tones only, a flat lit colour and a solid black shadow with a halftone edge, plus ink outlines (inverted hull).
- **Palette:** scarlet, warm ivory, old gold and ink, with deep-red and wine accents. Each stop gets its own flat sky field, and any object that matches the sky switches to ivory or gold so it stays visible.
- **Rain:** drops are ivory with an ink rim, and each has a deep-red offset silhouette.
- **Effects:** 24 fps film grain, a black-and-white inversion on lightning, and diagonal black and scarlet mattes when you reach a new stop.
- **Music:** Noir FM, a 132 BPM big-band swing (walking bass, swing ride, brass stabs). It speeds up as the danger rises.
