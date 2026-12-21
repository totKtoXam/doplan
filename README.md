# doplan

Desktop application for **2D floor plans**, **photorealistic 3D visualization**, and **interior design** — built with Electron, React, PixiJS, and Three.js (WebGPU with WebGL2 fallback).

## Key Features

- **2D Floor Plan Editor**: Interactive PixiJS 8 drafting canvas with mitred wall joins, automatic planar room detection, openings (doors, windows), electrical layouts, kitchen presets, measurements, and multi-level `.doplan` project files.
- **Photorealistic 3D Interior Design**: Real-time 3D viewport powered by Three.js (`three/webgpu` & TSL shaders, with automatic WebGL2 fallback), procedural architecture and furniture generators, PBR materials, HDRI environment lighting, and post-processing.
- **CAD, Vector & Technical Documentation Export**:
  - **DXF** (`@tarikjabiri/dxf`) for CAD interoperability
  - **SVG**, high-resolution **Canvas**, and **PDF** (`jspdf`)
  - Automated **Bill of Materials (BOM)** (floor/wall areas, tile counts with waste, paint litres, wallpaper rolls, skirting lengths, openings, and furniture schedules)
  - Multi-sheet **technical project albums** (plans, elevations, fixture schedules, and annotations)
- **Photo-to-Plan (`PlanSpec`)**: Convert scanned floor plans, developer layouts, or dimensioned sketches into editable `.doplan` projects via the `PlanSpec` JSON schema, the `pnpm dp` CLI pipeline (perspective correction, deskewing, overlay diffing), or in-app Anthropic Claude integration.
- **Standalone 2D/3D Web Viewer**: Builds a self-contained read-only 2D + 3D web viewer (`out/viewer`) for publishing interactive projects to GitHub Pages.
- **On-Demand Asset Feeds (`doplan-assets`)**: Keeps the desktop installer lightweight by shipping a minimal core set of CC0 assets and downloading additional 3D models, PBR materials, and HDRIs on demand from prioritized feeds:
  - Built-in `doplan` mirror (`totKtoXam/doplan-assets` GitHub Releases, `feed-1`) with pre-optimized, SHA-256 verified zip packages
  - Built-in `upstream` sources (Poly Haven, ambientCG, Khronos glTF samples, Objaverse)
  - Custom HTTPS or local/LAN folder feeds for offline or office environments
- **glTF & Texture Optimization Pipeline**: Automated asset tooling using `@gltf-transform/*`, `meshoptimizer`, and `sharp` (mozjpeg) to prune/normalize glTF models, compress PBR texture maps according to channel semantics (color 4:2:0, normal & packed ORM/ARM 4:4:4, single-channel grayscale for roughness/AO/metalness), and build deterministic asset packs for CI releases.
- **Cross-Language UI & Auto-Updates**: Localized in English and Russian, packaged as Windows NSIS installer and portable executable via `electron-builder` with automatic updates through GitHub Releases (`electron-updater`).

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Desktop & Build** | Electron 45, electron-vite 6, Vite 8, electron-builder, electron-updater |
| **UI & State** | React 19, TypeScript 7, Tailwind CSS 4, Zustand 5, Immer 11, Lucide |
| **2D / 3D Graphics** | PixiJS 8, Three.js 0.187 (`three/webgpu`, TSL), `three-mesh-bvh`, `clipper2-ts`, `xatlas-web` |
| **Export & Asset Pipeline** | `@tarikjabiri/dxf`, `jspdf`, `@gltf-transform/*`, `meshoptimizer`, `sharp`, `fflate`, `zod` |
| **Testing & Quality** | Vitest 5, Biome 2, TypeScript strict mode |

## Architecture Overview

```text
src/
├── core/          # Pure TypeScript geometry kernel, room detection, BOM, PlanSpec, DXF/SVG/Canvas export, techproject
├── main/          # Electron main process: IPC, project I/O, asset feeds, GitHub sync/Pages publish, auto-updater
├── preload/       # Sandboxed preload bridge (window.doplan)
├── renderer/      # React UI, PixiJS 2D editor, Three.js 3D engine & procedural models, standalone web viewer
└── shared/        # Shared IPC contracts, project format schemas, feed/updater/GitHub types
tools/
├── assets/        # Asset fetcher, glTF/mozjpeg optimizer, feed mirror builder, deterministic CI pack/unpack
├── dp/            # Photo-to-plan CLI (image prep, perspective warp, PlanSpec validation/overlay/build)
├── ci/            # Release notes generator and build verification scripts
└── icons/         # Application icon generator
docs/              # Architecture contracts, asset feeds, photo-to-plan guide, and release workflow
```

The core geometry and export engine (`src/core`) has zero DOM, Node, or Three.js dependencies, allowing the same logic to power the Electron app, the standalone web viewer, the `dp` CLI, and Node-based Vitest suites.

## Getting Started

### Prerequisites

- **Node.js** 24+
- **pnpm** 10+ (`corepack enable` or `npm i -g pnpm`)

### Setup

```bash
# Install dependencies
pnpm install

# Fetch and optimize the bundled CC0 core assets into resources/assets/
pnpm assets:fetch
```

> **Note:** Heavy binary assets under `resources/assets/{models,materials,hdris}` are gitignored and fetched locally via `pnpm assets:fetch` (or unpacked from a release assets pack in CI).

## Commands

### Development & Verification

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the Electron app in development mode with HMR |
| `pnpm start` | Preview the built Electron app |
| `pnpm build` | Build the Electron app and standalone web viewer (`out/viewer`) |
| `pnpm build:viewer` | Build only the standalone read-only 2D/3D web viewer |
| `pnpm typecheck` | Run TypeScript type checking (`tsc --noEmit`) |
| `pnpm test` | Run unit and integration tests with Vitest |
| `pnpm dist` | Build and package Windows NSIS installer + portable executable into `release/` |

### Asset Pipeline & Feeds

| Command | Description |
| --- | --- |
| `pnpm assets:fetch` | Download bundled CC0 core assets, update `catalog.json`, and optimize textures |
| `pnpm assets:optimize` | Re-encode bundled JPEG PBR textures in place with mozjpeg (idempotent) |
| `pnpm assets:check` | Verify all bundled catalog assets and glTF dependencies exist with no unused files |
| `pnpm assets:mirror` | Build a deterministic on-demand asset feed (`index.json` + `.zip` entries) for `doplan-assets` or local hosting |
| `pnpm assets:pack` | Create a deterministic CI assets pack zip and update `tools/assets/pack.json` |
| `pnpm assets:unpack <zip>` | Verify SHA-256 and extract an assets pack into `resources/assets/` |

### Photo-to-Plan CLI

```bash
pnpm dp help
```

## Documentation

- [Architecture & Module Contracts](docs/ARCHITECTURE.md)
- [On-Demand Asset Feeds (`doplan-assets`)](docs/ASSET-FEEDS.md)
- [Photo-to-Plan Guide (RU)](docs/PHOTO_TO_PLAN.md)
- [Releasing & Assets Pack Workflow](docs/RELEASING.md)

## License

MIT
