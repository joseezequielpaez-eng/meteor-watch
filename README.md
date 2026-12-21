# Meteor Watch

A small browser game. You sit in the cockpit of a starfighter that flies itself through a meteor field. You only control the crosshair: shoot the meteors before they hit your hull.

## Play

Open `index.html` in a browser (or run `python3 -m http.server` here and visit http://localhost:8000).

- **Aim:** mouse, arrow keys / WASD, or your finger
- **Fire:** click, tap, or hold Space
- **Points:** small meteor 30, medium 20, large 10 (large ones split into two small ones)
- Meteors that reach the ship damage the hull. At 0 hull, the game is over.

Everything is in one file, `index.html` (plain JavaScript and canvas, no dependencies). Tuning values such as speeds, points and damage are at the top of the script.
