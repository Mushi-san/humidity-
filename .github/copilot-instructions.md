# Copilot Instructions

## Repository state

This repository is a small, dependency-free educational web app. `index.html` contains the app's structure, styles, and browser-side JavaScript; there is no framework or package/build setup.

## Build, test, and lint

No build, test, or lint commands are defined. Do not invent or assume package-manager or framework commands.

The app can be opened directly from `index.html`. Before choosing tooling for a new implementation, inspect the repository root and check for newly added dependency manifests and configuration files. If they exist, follow the commands declared by that tooling.

There is currently no single-test command or full-test command.

Deployment is handled by `.github/workflows/static.yml`: pushes to `main` upload the repository root to GitHub Pages. No compiled output directory or pre-deployment build step is used.

## Architecture

The app is a single static HTML page with embedded CSS and JavaScript. Header buttons switch between the simulator view and a basics/quiz view without navigating away. In the simulator, `update()` reads the temperature, humidity, and cooling controls and refreshes the values and SVG charts. The condition preview remains tied to the selected initial air conditions; the main chart is independently controlled by cooling interaction. The basics view contains concept cards, a three-question prerequisite quiz, and a five-question challenge that unlocks only after the basics quiz is cleared. Keep quiz completion and feedback logic synchronized with those question groups. The page has no external runtime dependencies or data services.

The calculation helpers use a Magnus approximation for saturation vapor pressure, convert it to saturation absolute humidity in g/m³, derive actual water-vapor amount from relative humidity, and calculate dew point. Keep the chart and teaching text synchronized with these values when changing the model.

The chart uses SVG coordinate scaling rather than a DOM chart library. `drawSaturationCurve()`, `drawConditionChart()`, and `drawChart()` recreate SVG content, while `setCoolingFromChart()` translates pointer coordinates into the cooling range.

## Repository conventions

- Keep the Markdown title in `README.md` as-is unless the project or repository purpose has been intentionally changed.
- Keep the app dependency-free and self-contained in `index.html` unless a requirement justifies introducing a build system.
- The interface copy is Japanese and the page declares `lang="ja"`; preserve Japanese labeling and accessible control names when changing the UI.
- 説明は日本語で表示する。
- Keep control and quiz behavior in the existing embedded script. Quiz options use `data-answer`, `data-choice`, and `data-cleared`; the basic quiz unlocks `#challenge-section`, and all challenge questions unlock `#challenge-complete`.
- Preserve the relationship between initial conditions and cooling: changing temperature or humidity resets cooling to zero, while the cooling slider and chart dragging only change the cooled state.
- When changing values or chart ranges, keep `maxTemperature`, `maxVaporAmount`, chart viewBox dimensions, SVG scale functions, and displayed values consistent.
- Keep `.github/copilot-instructions.md` accurate as the app and its tooling evolve.
