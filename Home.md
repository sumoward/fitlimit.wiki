# FitLimit — In-Browser Media Compressor Wiki

Welcome to the documentation Wiki for **FitLimit**, a Manifest V3 Chrome extension (built with **React 19**, **TypeScript**, **Vite**, **OffscreenCanvas**, and **WebCodecs**) that shrinks images, animated GIFs, and videos to fit target upload size limits **100% locally in your browser**—with zero server uploads.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — fast, privacy-first utilities inspired by OmaConvert.

> **Branch note:** The full extension implementation lives on the `main` branch of this repository (while `master` holds the initial `README.md`).

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — Prerequisites, `main` branch checkout, Vite build, Vitest suite, and loading unpacked in Chrome
- **[Architecture](Architecture)** — Compression engines (`imageCompressor`, `gifCompressor`, `videoCompressor`), binary-search solver, recipe parser, and Mermaid pipeline diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Presets (Discord, GitHub, Slack, Email), typed recipes, Side Panel batch queue, permissions, and privacy guarantees

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Binary-search byte-budget solvers, local WebCodecs/GIF pipelines, and testing media compression in-browser

## What Was Explored Here

- Fitting media to strict byte budgets using a binary-search quality/dimension solver (`src/engine/solver.ts`)
- Processing animated GIFs locally via `gifuct-js` + `gifenc` and videos via browser **WebCodecs** (`VideoEncoder`) + `mp4-muxer` / `webm-muxer`
- Building a drag-and-drop / `Ctrl+V` batch queue with before/after visual comparison and ZIP export (`jszip`) inside a Chrome Side Panel & popup