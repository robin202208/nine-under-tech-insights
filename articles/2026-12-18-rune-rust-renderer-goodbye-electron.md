# No Chromium, One Process: OpenCode Replaced Electron With a Rust Renderer Built to Be Inspected

> An AI coding agent's desktop app now runs on a self-written GPU UI framework: no Chromium at startup, ~40 MB CPU, one process — and every screen renderable headless so the agent can check its own work.

## What Happened

On December 17, OpenCode (from Anomaly) shipped v2.6.0: its desktop app rewritten from scratch in Rust on Rune, an open-source native UI framework the same company started in late October (now ~11,300 stars). The changelog claims up to 100× faster, as low as 40 MB CPU / 90 MB GPU in Task Manager, and installers up to 40% smaller. Chromium is no longer launched at startup.

The architecture change is the substance. Electron splits an app into a Node main process and one or more Chromium renderers joined by `ipcMain` and `contextBridge`. Rune runs one native process: handlers mutate `&mut State` directly on the UI thread, with no serialization boundary, no preload script and no channel registry. Rune's Electron migration guide maps the rest of the surface — shared-state multi-window, native menus, tray, file dialogs, power events, global shortcuts, and an Ed25519-signed auto-updater with binary deltas.

The renderer is custom as well. A single instanced 128-byte "uber-quad" pipeline draws rounded and squircle rects, analytic Gaussian shadows, Oklab gradients, vector paths, images and glyphs; Windfoil derives each glyph's coverage from its vector outline on the GPU; a zero-dependency layout engine implements Flexbox, CSS Grid and Block; springs retarget with exact position and velocity. Measured private working set on Windows 11 for a hello-floor window read 8 seconds after launch: 9.5 MB CPU-only, 22.2 MB (Intel Iris Xe) to 69.6 MB (RTX 3080 Ti) with a D3D12 window — where a bare frameworkless D3D12 frame already costs 5.4 and 60.2 MB. A browser pane still exists, but as an on-demand CEF sidecar that downloads 134–186 MB only if opened. The same app compiles to wasm32/WebGPU; the embedded web UI requires WebAssembly JSPI (Chrome/Edge 137+, Firefox 153+, Safari 27+).

## Why It Matters

Electron's process split exists because the renderer runs untrusted web content. Collapsing it deletes a class of bugs — serialization, preload injection, contextBridge leaks, IPC schema drift — and also deletes the sandbox: the app becomes one trust domain, as every native toolkit always was. That is why a coding-agent client, which already runs arbitrary shell commands, can accept the trade.

The stranger shift is in the framework's API. Debug builds always include headless tooling; a run uses the real renderer and layout engine on a deterministic virtual clock with no display server. `--snap` writes a PNG at a chosen time, `--tree` dumps elements, layout and drawn rects, styles and the accessibility tree, `--script` replays timestamped input, `--trace` records motion, `--video` renders frames. The README's instruction is explicit: hand the repo to your coding agent, start from `examples/hello`, and "check its own work headlessly."

And then the contrarian part. `opencode-rune` has no automated tests by policy — "Application code is truth, tests are a poor replica" — and its CI guardrail fails on the appearance of `#[test]`, mocks or snapshot files. The substitutes are a 111-story playground, offscreen renders, element-tree dumps and scripted replays. Verification becomes rendered evidence instead of assertions: an agent looks at the screen and the tree, not at a model of them. That is cheaper than maintaining tests, but it has no pass/fail ground truth and no memory once the agent moves on.

## Impact

For teams shipping desktop AI tools, Electron is no longer the only credible default. Rune is pre-release — pin a `dev` revision, expect 30-crate `0.0.0-dev.N` snapshots — so the realistic early adopters are teams already carrying pre-release dependencies, not the average product team.

For framework designers, "every app can run headless" looks like the export of a broader rule: a UI that cannot render offscreen and dump its tree is a UI an agent cannot verify. Expect inspection APIs to become framework features rather than test-harness afterthoughts.

For QA practice, the bet will be settled by the first silent regression: evidence-based checking is fast and legible to a model, but it verifies the frame in front of it, not the invariant behind it.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [OpenCode v2.6.0 — Goodbye Electron: Native desktop and web on Rune](https://opencode.ai/changelog/v2.6.0) | HN Discussion: [808 points, 471 comments](https://news.ycombinator.com/item?id=50936753)*
