# Autonomy in Deep Space — Rover Pathfinder Demo

By **Manuel Camorlinga** · CSUF Computer Science, May 2027

A single-page web demo of why planetary rovers need onboard autonomy.
Radio signals travel at light speed, but across interplanetary distances that
still means minutes to hours of one-way delay. If a rover encounters a hazard
and waits for Earth to process the error and send a correction, it may already
be lost.

## What it shows

The same randomized terrain is traversed twice, side by side:

- **Left — Onboard autonomy (instant):** the rover maps hazards locally and
  runs A* pathfinding onboard, like Perseverance's AutoNav. It plans and drives
  immediately.
- **Right — Earth control (20-minute one-way delay):** telemetry takes 20
  simulated minutes to reach Earth, and the command reply takes 20 more.
  Earth authorizes short drive segments (8 cells), then the rover must stop
  and ask again. The command queue is visualized live.

Terrain: rocks are impassable, slopes cost 3× to cross, craters cost 6×.
Both rovers use the identical A* search over that cost grid — the only
difference is *where* the decision happens.

Time is simulated and labeled as such: at 1× speed, 1 real second ≈ 2 mission
minutes. Use the speed slider to fast-forward.

## How to run

Open `index.html` in any modern browser. No build step, no dependencies,
no server required.

Controls: **New terrain** (randomize), **Start traverse / Pause**, **Reset**,
and a speed slider.

## Honest description

This is a teaching simulation, not flight software. Terrain is a random
grid, perception is perfect (the rover knows the full map), and the delay is
a fixed 20 simulated minutes rather than a real ephemeris calculation.
It was built with AI assistance as part of a creative project, based on
Manuel's "Autonomy in Deep Space: Solving Telemetry Latency" presentation
covering NASA JPL's AutoNav and AEGIS systems.
