# Playtest Notes — Pocket Powerup Racer — Milestone 2 (Prototype)

## Verified (headless)

`node game/tests/smoke.js` — 20/20 PASS: data completeness
(1 events, 1 tracks, 4 cars, 8 power-ups),
track construction, title->select->race->results lifecycle,
player physics, pickups, every power-up firing, collisions,
AI driving, and an 18,000-frame stability run.

## Manual play notes

- Open `game/index.html`; Enter advances menus, arrows
  select, Enter confirms, Escape backs out.
- Throttle/steer/brake with arrows or WASD; Space/X/J fires
  the most recently collected power-up (inventory holds 2).
- Off-track driving slows the car; nitro grants speed +
  brief invulnerability; shield blocks two hits then expires;
  mines arm after 0.5 s.
- Race ends when the player completes the event's laps (or
  after a 300 s timeout); results show position, time, fans.

## Milestone context

Four vehicles (Corvane M9 Tuned, Corvane M9 Drift, Tarn Orbit RS Race, Bison Charger-8) ran with first-pass power-up mechanics and no results/goals system.
