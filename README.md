# Pigeon Rescue

A small browser game. You are a pigeon rescuer standing in a city plaza at dusk. Pigeons in need hop toward you across the plaza or flutter down from the rooftops. Move your cardboard box over them and scoop them up to keep them safe.

Play it at https://joseezequielpaez-eng.github.io/pigeon-rescue/ (once GitHub Pages is on), or open `index.html` via a local web server (`python3 -m http.server`, then http://localhost:8000).

- **Move the box:** mouse, arrow keys / WASD, or your finger
- **Scoop:** click, tap, or Space. A pigeon glows when it is close enough to reach.
- **Points:** 10 per pigeon, 20 for injured pigeons (the ones with a bandage, which limp in zigzags)
- If 5 pigeons slip past you, your shift is over.

The pigeon is Calimera, cut out from a photo (`calimera.png`). Everything else is in `index.html` (plain JavaScript and canvas, no dependencies). Tuning values such as speeds, points and the number of misses allowed are at the top of the script.
