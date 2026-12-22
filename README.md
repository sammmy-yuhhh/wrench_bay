# Wrench Bay: Engine Repair Sim

A 3D garage game in the browser. Take work orders on 23 cars, diagnose the fault with real shop tools (OBD-II scanner, multimeter, stethoscope, tire gauge, compression tester, jump box, charger), buy parts and swap them out bolt by bolt. Then road test the car, buy your own, tune it and race it.

The cars: 1957 Bel Air, 1963 Corvette Sting Ray, 1969 Camaro Z/28, 1970 Chevelle SS 454, 1970 Nova, C4 Corvette, Camaro SS, C8 Corvette ZR1, Silverado 1500, 2010 Mustang V6, Mustang II, Mustang GT3, F-150, Bronco, Firebird Trans Am, Stinger GT, E46 M3, Skyline GT-R (R34), S2000, MX-5 Miata, 911, 911 GT3 RS and Previa. The bodies are modeled from scratch and wear made-up badges; this is a fan project with no ties to any car maker.

Live at https://wrench-bay.netlify.app

## Files

- `index.html` – the whole game (HTML, styles and game code)
- `snd/` – engine, tire and tool recordings, one file per car plus `fx.js`; who recorded them is in `snd/CREDITS.txt`
- `vendor/` – Three.js and its add-ons, loaded by the game
- `netlify.toml` – serves the folder as-is (no build step)

Pushing to `main` deploys the site on Netlify automatically.
