# AI & Agent Lessons Learned (FitLimit)

This page records what we learned about working with AI and autonomous coding agents while building **FitLimit** (`sumoward/fitlimit`).

## How AI & Agents Interacted with Local Media Compression & WebCodecs

- **Binary-search solving (`src/engine/solver.ts`) is cleanly testable:** Abstracting the quality/dimension binary search away from concrete browser encoders let agents unit-test convergence, byte-budget guarantees, and failure bounds in Vitest without needing GPU codecs.
- **Zero-upload privacy drives clear architectural boundaries:** Running image (`OffscreenCanvas`), GIF (`gifuct-js` + `gifenc`), and video (`WebCodecs` `VideoEncoder` + `mp4-muxer`/`webm-muxer`) pipelines 100% locally in Chrome Side Panel/Popup avoided backend infrastructure and kept user media strictly on-device.
- **Typed recipes + presets reduce UI complexity:** Expressing platform limits (Discord, GitHub, Slack, Email) and user-typed recipes through one parser made batch queues predictable and easy to extend.

## Verification Boundaries

- **Vitest solver/parser tests vs. browser WebCodecs hardware variance:** Unit tests validate recipe parsing and binary-search logic, while real `VideoEncoder` codec availability, memory pressure on large GIFs/videos, and before/after visual quality require real Chrome testing.

## Practical Takeaways

- **Inject encoder functions into optimization loops:** Keeping the byte-budget solver pure lets you test edge cases without real video transcodes.
- **Test extreme inputs early:** Large animated GIFs and high-bitrate videos quickly expose memory limits inside Chrome Side Panels.
- **Prefer declarative presets over hardcoded UI branches:** Adding a new platform limit should be a one-line data change.
