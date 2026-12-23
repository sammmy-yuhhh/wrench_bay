# Wrench Bay: Engine Repair Sim

A 3D garage game in the browser. Take work orders on 73 cars, diagnose the fault with real shop tools (OBD-II scanner, multimeter, stethoscope, tire gauge, compression tester, jump box, charger), buy parts and swap them out bolt by bolt. Then road test the car, buy your own, tune it and race it.

The cars, by make:

- **Chevrolet**: 1957 Bel Air, 1963 Corvette Sting Ray, 1964 Impala SS, 1969 Camaro Z/28, 1970 Chevelle SS 454, 1970 Nova, 1972 C10, 1987 Monte Carlo SS, C4 Corvette, Corvette Z06 (C7), Corvette ZR1 (C8), Camaro SS, Camaro ZL1, Silverado 1500, Colorado ZR2, Tahoe
- **Ford**: 1965 Mustang fastback, Mustang II, 2010 Mustang V6, Shelby GT500, Mustang Dark Horse, Mustang GT3, Ford GT, Focus RS, F-150, F-150 Raptor, Bronco, Crown Victoria
- **Dodge, Plymouth, Ram, Jeep**: 1968 Charger R/T, 1970 'Cuda, Challenger Hellcat, Charger Hellcat, Viper ACR, Ram TRX, Wrangler Rubicon
- **Cadillac, Pontiac**: CT5-V Blackwing, Firebird Trans Am
- **Toyota, Lexus**: Previa, 1986 Corolla AE86, 1994 Supra Turbo, GR Supra, GR86, Tacoma TRD Pro, LFA
- **Nissan**: Silvia S15, Skyline GT-R (R34), 350Z, GT-R (R35), Z
- **Honda, Acura**: S2000, Civic Type R, Integra Type R, 1991 NSX
- **Mazda, Subaru, Mitsubishi**: MX-5 Miata, WRX STI, Lancer Evolution X
- **Kia, Hyundai**: Stinger GT, Telluride, K5 GT, Elantra N
- **BMW**: 1988 M3 (E30), M3 (E46), M4, M5
- **Mercedes-Benz, Audi, Volkswagen**: AMG G63, AMG GT R, R8 V10, Golf GTI
- **Porsche, Ferrari, Lamborghini, McLaren**: 911, 911 GT3 RS, 458 Italia, Aventador, 720S

The bodies are modeled from scratch and wear made-up badges; this is a fan project with no ties to any car maker.

Live at https://wrench-bay.netlify.app

## Files

- `index.html` – the whole game (HTML, styles and game code)
- `snd/` – engine, tire and tool recordings, one file per car plus `fx.js`; who recorded them is in `snd/CREDITS.txt`
- `pics/` – cut-out pictures of the cars for the menus, one file per car
- `vendor/` – Three.js and its add-ons, loaded by the game
- `netlify.toml` – serves the folder as-is (no build step)

Pushing to `main` deploys the site on Netlify automatically.
