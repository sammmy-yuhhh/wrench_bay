# Wrench Bay: Engine Repair Sim

A 3D garage game in the browser. Take work orders for a 2010 Mustang V6 4.0L, diagnose the fault with real shop tools (OBD-II scanner, multimeter, stethoscope, tire gauge, compression tester, jump box, charger), buy parts and swap them out bolt by bolt.

Live at https://wrench-bay.netlify.app

## Files

- `index.html` – the whole game (HTML, styles and game code)
- `snd/` – engine, tire and tool recordings, one file per car plus `fx.js`; who recorded them is in `snd/CREDITS.txt`
- `vendor/` – Three.js and its add-ons, loaded by the game
- `netlify.toml` – serves the folder as-is (no build step)

Pushing to `main` deploys the site on Netlify automatically.
