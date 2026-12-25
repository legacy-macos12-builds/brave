# Brave for macOS 12 Monterey

Independent Brave builds for Intel Macs (x86_64). The browser uses Metal when available and automatically selects ANGLE OpenGL on supported Macs without Metal.

[**Download Brave 1.101.68 / Chromium 159**](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.101.68-macos12-metal-opengl) · [All Brave releases](https://github.com/legacy-macos12-builds/brave/releases)

Brave 1.101.68 uses Chromium 159.0.8154.113 and requires macOS 12.7 or later. The previous 1.101.63 build supports macOS 12.0 through 12.6.

## Earlier Brave releases

- [1.101.63](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.101.63-macos12-metal-opengl) — Chromium 159, minimum macOS 12.0.

- [1.100.58](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.100.58-macos12-metal-opengl) — Chromium 158.

- [1.99.56](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.99.56-macos12-metal-opengl) — previous Chromium 157 build.

- [1.99.55](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.99.55-macos12-metal-opengl) — previous Chromium 157 build, validated with Metal and automatic OpenGL on GeForce 320M.

- [1.98.60-r2](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.98.60-r2-macos12-metal-opengl) — Chromium 156 with the native fullscreen input fix.

- [v1.98.60-macos12-metal-opengl](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.98.60-macos12-metal-opengl) — first Chromium 156 package, before the fullscreen input fix.

- [v1.97.59-macos12-metal-opengl](https://github.com/legacy-macos12-builds/brave/releases/tag/v1.97.59-macos12-metal-opengl) — Chromium 155, previous Metal/automatic OpenGL build with detailed GPU and synthetic performance validation.

- [v155.1.97.0-macos12-metal](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v155.1.97.0-macos12-metal) — v1.97.56 / Chromium 155.0.8059.40, original Metal baseline.
- [v155.1.97.0-macos12-opengl](https://github.com/amstel8/legacy-brave-electron-opengl/releases/tag/v155.1.97.0-macos12-opengl) — v1.97.56 with opt-in OpenGL and the New Tab backdrop fix. This older release requires selecting OpenGL manually on non-Metal Macs.

## Source changes and build recipe

[Brave 1.100.58 / Chromium 158 source recipe](recipes/brave-1.100.58/README.md) records the macOS 12 build, SDK and Rust/WebAssembly fixes.

The previous Chromium 156 patches, application order, pinned revisions and image-loading workaround are in [recipes/brave-1.98.60/](recipes/brave-1.98.60/README.md). Top-level `patches/` and [BUILD.md](docs/BUILD.md) retain the earlier Chromium 155 recipe; see [the Brave 1.101.63 recipe](recipes/brave-1.101.63/README.md) for the previous Chromium 159 build. Large upstream repositories are fetched from their pinned revisions. Electron has its own compatibility patches and SDK preparation recipe.

See the [previous Chromium 156 build details](docs/UNIFIED-1.98.60.md), [previous build validation](docs/UNIFIED-1.97.59.md) and [OpenGL validation history](docs/OPENGL.md). Upstream licenses continue to apply to all derived code and bundled resources.

## Related projects

[Electron](https://github.com/legacy-macos12-builds/electron), [Node.js](https://github.com/legacy-macos12-builds/node) · [Stay on Monterey](https://stayonmonterey.fyi/) · [Original combined repository](https://github.com/amstel8/legacy-brave-electron-opengl)
