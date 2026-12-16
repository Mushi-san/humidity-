# Copilot Instructions

## Repository state

This repository is a small, dependency-free educational web app. `index.html` contains the app's structure, styles, and browser-side JavaScript; there is no framework or package/build setup.

## Build, test, and lint

No build, test, or lint commands are defined. Do not invent or assume package-manager or framework commands.

The app can be opened directly from `index.html`. Before choosing tooling for a new implementation, inspect the repository root and check for newly added dependency manifests and configuration files. If they exist, follow the commands declared by that tooling.

There is currently no single-test command or full-test command.

## Architecture

The app is a single static HTML page with embedded CSS and JavaScript. Header buttons switch between the simulator view and a basics/quiz view without navigating away. In the simulator, `update()` reads the temperature, humidity, and cooling controls and refreshes the values and SVG charts. The condition preview remains tied to the selected initial air conditions; the main chart is independently controlled by cooling interaction. The basics view contains concept cards, a three-question prerequisite quiz, and a five-question challenge that unlocks only after the basics quiz is cleared. Keep quiz completion and feedback logic synchronized with those question groups. The page has no external runtime dependencies or data services.

The calculation helpers use a Magnus approximation for saturation vapor pressure, convert it to saturation absolute humidity in g/m³, derive actual water-vapor amount from relative humidity, and calculate dew point. Keep the chart and teaching text synchronized with these values when changing the model.

## Repository conventions

- Keep the Markdown title in `README.md` as-is unless the project or repository purpose has been intentionally changed.
- Keep the app dependency-free and self-contained in `index.html` unless a requirement justifies introducing a build system.
- The interface copy is Japanese and the page declares `lang="ja"`; preserve Japanese labeling and accessible control names when changing the UI.
- Keep `.github/copilot-instructions.md` accurate as the app and its tooling evolve.
