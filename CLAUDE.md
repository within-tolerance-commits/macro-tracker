# Project notes: Macro Tracker web app

Read this before changing anything. The owner is new to coding. Explain changes in plain English.

## What this is
- A single-page, offline-capable web app (PWA) for tracking food energy (kJ), macros, exercise and weight: `index.html` (all HTML, CSS and JS, no libraries, no build step), `sw.js` (service worker), `manifest.webmanifest`, `icons/`.
- To be hosted on GitHub Pages from `main`, root folder (repo must be public for free Pages).
- Used on an Android phone, installed to the home screen, often offline.
- Units: kg, g, kJ (display can switch to Cal). Internal: kJ, grams (or mL) and nutrients per 100 g/mL.

## Principles
1. **No crowd-sourced food data.** The library holds only foods the owner adds: from a label, or from USDA FoodData Central (lab data, Foundation + SR Legacy; Branded only if ticked). USDA results are always reviewed in the food editor before saving.
2. **The built-in self-check must pass.** `selfCheck()` checks the burn formula, age, unit conversion, label → per-100 g and recipe maths against worked examples. Add a check for any new calculation.
3. Warnings stay visible and plain. Food entry checks energy against macros (17/37/17/8 kJ per g) to catch per-serve vs per-100 g and kJ vs Cal mix-ups.
4. Keep the "estimates only, not medical advice" notice.

## Energy burn model
- Resting burn: Mifflin-St Jeor (kcal) = 10·kg + 6.25·cm − 5·age + k, with k = +5 (male), −161 (female), −78 (average of the two).
- Sex options: Male, Female, Non-binary / another identity, Prefer not to say. The last two choose the formula (male, female or average; default average).
- Exercise modes (per person): `garmin`: burn = resting + Garmin's daily **Active** calories (entered manually). `workouts`: burn = resting × activity level + workouts entered.
- Override: a person can set their own daily burn figure (resting burn in Garmin mode, pre-workout burn in workouts mode).
- Goal: kg/week, converted at 7,700 kcal (≈32,217 kJ) per kg.
- Progress totals count only completed days with food logged.
- Today shows a continuous bar of the % of energy from protein, fat and carbs (17/37/17 kJ per g, whole numbers adding to 100). From v1.1.0.

## Data (localStorage `mt.v1`; preview copies use `mt.preview`)
- `foods`, `recipes` (shared by all people), `people`, `logs[personId][date] = {entries, exercise}`, `weights[personId]`, `recent`, `settings`. `schema` number for migrations.
- Log entries keep a copy of the food's per-100 g figures, so editing or deleting a food never changes past days.
- Nutrients are listed in `NUTRIENTS`; to track a new one, add a line there. Old foods show it as unknown.
- **Saved data must survive updates.** If the shape changes, bump `SCHEMA` and migrate in `migrate()`. Never drop data. Unreadable data is kept under another key, never deleted.
- Backup export/import (JSON). Import keeps the replaced data under `mt.v1.beforeImport`.
- Recipe sharing (from v1.2.0): plain text, a readable recipe then one line `MT-RECIPE:` + base64 JSON (`{app, kind:"recipe", v:1, recipe:{name, servings, cookedWeight, notes, items:[{amount, food:{name, brand, unit, per100, serving}}]}}`). Shared via the phone's Share menu, Copy, or a .txt file. Import validates every value (`parseShared`), shows a preview, reuses identical foods already in the library, and adds the rest as new foods (`source: "import"`; " (imported)" added to the name if it clashes). If `v` changes, keep reading v1.
- `selfCheck()` runs at the end of the script (after every function and constant exists); a crash inside it counts as a failure.

## How to work on it
- Work on a branch named for the version (e.g. `v1.1.0`). Never commit straight to `main`. The owner says "merge" after checking.
- On every release: bump `VERSION` in `sw.js`, `APP_VERSION` and `#appVersion` in `index.html` to the same number.
- Add any new file the app needs to `FILES` in `sw.js`.
- Test in Playwright at phone size (412 px wide): self-check passes, logging food/recipes/exercise works, units toggle, no console errors, offline reload works. Mock USDA with `page.route` (the API host isn't reachable from the build environment).

## Future ideas (owner)
- Barcode scanning (Open Food Facts, figures checked before saving).
- Automatic Garmin data (would need an Android app wrapper + Health Connect).
