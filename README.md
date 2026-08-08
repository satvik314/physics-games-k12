# ⚛ Physics Quest — physics games for K-12

Three interactive, browser-based games that teach physics by letting students *play with the laws* instead of reading about them. No installs, no build step, no dependencies — every game is a single self-contained HTML file.

**▶ Open [`index.html`](index.html) in any browser to start.**

## The games

| Game | Topic | What students learn |
|---|---|---|
| 🎯 [Projectile Playground](games/projectile-playground.html) | **Kinematics** | Projectile motion, velocity components (vₓ constant, v_y changing), gravity, the 45° max-range rule, wind as extra acceleration, leading a moving target |
| 🔥 [Particle Heat Lab](games/particle-heat-lab.html) | **Thermodynamics** | Kinetic theory (temperature = particle motion), states of matter, melting/boiling plateaus, **latent heat**, heat vs. temperature, gas pressure as molecular collisions |
| 🛰️ [Orbit Architect](games/orbit-architect.html) | **Gravitation** | Newton's law of universal gravitation (F = GMm/r²), orbits as perpetual free fall, circular orbit speed v = √(GM/r), Kepler's ellipses, gravity assists, three-body chaos |

## Design highlights

- **Real simulation, not animation** — every game integrates actual equations of motion each frame; the "Physics Console" panels show the live math.
- **Progressive missions** — 5–8 levels per game, each built around one misconception-busting idea (e.g. *"temperature refuses to rise while ice melts — where is the energy going?"*).
- **Multiple grade bands** — younger students play by intuition (drag, hold, aim); older students use the equations, predicted-path overlays, and live readouts.
- **Star ratings & scores** — fewer attempts → more stars, encouraging prediction over trial-and-error.
- **Keyboard + mouse + touch** — arrow keys / Space in Projectile Playground, H/C hold-to-heat in the Heat Lab, drag-to-slingshot in Orbit Architect, R to reset.

## Teacher notes

Each game's side panel states the target concept in one sentence, and every mission-complete dialog explains *why* what the student just did worked. Suggested classroom flow: let students free-play a level, then ask them to predict the next shot/temperature/orbit **before** acting.

## Tech

Vanilla HTML/CSS/JavaScript + Canvas 2D. No frameworks, no network calls — works offline and on school Chromebooks.
