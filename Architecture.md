# Architecture

FitLimit keeps all media decoding, resizing, quantization, and muxing in-browser under `src/engine/`, driving both the Popup and Side Panel React 19 UI without external network requests.

## Compression Pipeline

```mermaid
flowchart TD
    UI["React 19 UI (src/ui/App.tsx — Drag/Drop, Ctrl+V, Queue, PreviewModal)"] --> PIPE["src/engine/pipeline.ts + recipeParser.ts"]
    PIPE --> SOLV["src/engine/solver.ts (Binary-Search Size Solver)"]
    PIPE -->|Images| IMG["src/engine/imageCompressor.ts (OffscreenCanvas / Canvas)"]
    PIPE -->|Animated GIFs| GIF["src/engine/gifCompressor.ts (gifuct-js + gifenc)"]
    PIPE -->|Videos| VID["src/engine/videoCompressor.ts (WebCodecs + mp4-muxer / webm-muxer / MediaRecorder)"]
    SOLV --> IMG
    SOLV --> GIF
    PIPE --> OUT["Download · Clipboard · JSZip Batch Export"]
    BG["src/background.ts"] --> UI
```

## Directory Breakdown (`main` branch)

| Path | Responsibility |
| --- | --- |
| `public/manifest.json` | MV3 manifest (`v0.1.0`, `sidePanel`, `storage`, strict CSP with `wasm-unsafe-eval`, no host permissions) |
| `src/engine/pipeline.ts`, `solver.ts` | Orchestrates media routing and binary-search quality/dimension/tier solving to meet target byte size |
| `src/engine/imageCompressor.ts` | Local PNG, JPG, WebP, BMP, and AVIF compression via `OffscreenCanvas` / Canvas with automatic dimension-scaling fallback |
| `src/engine/gifCompressor.ts` | GIF frame decoding (`gifuct-js`), shared-palette quantization (`gifenc`), frame stride adjustment, and size solving |
| `src/engine/videoCompressor.ts` | MP4, WebM, and MOV compression via WebCodecs (`VideoEncoder` H.264 / VP9 / VP8) + `mp4-muxer` / `webm-muxer`, with `MediaRecorder` fallback |
| `src/engine/presets.ts`, `recipeParser.ts`, `types.ts` | Platform target presets and parser for OmaConvert-style text recipes |
| `src/ui/` (`App.tsx`, `PreviewModal.tsx`, `fileUtils.ts`, `main.tsx`, `styles.css`) | Drag-and-drop / folder / clipboard UI, batch queue, before/after split-slider comparison, and `jszip` batch export |
| `src/background.ts` | MV3 service worker |
| `tests/` (`pipeline.test.ts`, `recipeParser.test.ts`, `solver.test.ts`) | Vitest unit test suites |