# Orbital

A gravity-based arcade game built with HTML5 Canvas. Click to pulse gravity, pull asteroids into orbit, and build your planetary mass.

![Screenshot](screenshots/gameplay1.png)

## How to Play

- **Click/tap** to emit a gravity pulse — this pulls nearby asteroids toward your planet
- Catch asteroids in the **orbit ring** (dashed circle) to score points
- **Don't let them crash** into your planet — you have 3 lives

## Features

- 3 asteroid types: normal (1pt), small fast (2pt), golden rare (5pt)
- Combo chains — catch multiple asteroids in one pulse for bonus points
- Power-ups: Shield, Magnet, Slow-mo (dropped by golden asteroids)
- Comets — fast bright asteroids worth 3 points
- Asteroid waves every 15 points
- Progressive difficulty scaling
- Spaceships and UFOs flying across the scene
- Realistic planet with rotating banded texture, cloud layer, and day/night terminator
- Gravitational lensing — stars warp near the planet
- Particle explosions, floating score popups, screen shake
- Sound effects via Web Audio API
- High score saved to localStorage
- Game pauses when switching tabs

## Screenshots

![Gameplay](screenshots/gameplay2.png)

## Play

Open `index.html` in any modern browser. No build step or server required.

## Controls

| Input | Action |
|-------|--------|
| Click / Tap | Pulse gravity |
| Click on Game Over | Restart |
