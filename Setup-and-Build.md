# Setup and Build

> **Branch note:** The full extension codebase lives on the `main` branch (`master` currently holds only the initial `README.md`).

## Prerequisites

- **Node.js** & **npm**
- **Google Chrome** (with Manifest V3 Side Panel and WebCodecs support)

## Install, Test & Build

```bash
git checkout main
npm install
npm test          # Run Vitest unit tests (pipeline, recipeParser, solver)
npm run typecheck # Run tsc --noEmit
npm run build     # Run tsc --noEmit && vite build -> dist/
```

### Additional Scripts

- `npm run dev` — Start Vite dev server
- `npm run test:watch` — Run Vitest in watch mode

## Load Unpacked in Chrome

1. Run `npm run build` to generate the production bundle in `dist/`.
2. Open `chrome://extensions` in Chrome and enable **Developer mode** (top right).
3. Click **Load unpacked** and select the `dist/` directory.
4. Click the **FitLimit** toolbar icon to open the popup, or click **Side Panel ↗** for a persistent batch workspace.