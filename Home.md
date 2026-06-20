# HS2-Sandbox Wiki

Welcome to the official wiki for **[HS2-Sandbox](https://github.com/SuitIThub/HS2-Sandbox)** — a collection of **BepInEx 5 plugins** that extend **Chara Studio** in Illusion games.

## What is HS2-Sandbox?

HS2-Sandbox bundles Studio workflow tools: pose and animation libraries, automation, notes, search bars on long lists, finer character scaling, and practical UI helpers. Each feature can be installed **individually** as a module DLL, or (HS2 only) as a legacy **all-in-one** package.

## Supported games

| Game | Studio exe | Available modules |
|------|------------|-------------------|
| **Honey Select 2 (HS2)** | `StudioNEOV2.exe` | All 10 modules |
| **Koikatsu Sunshine (KKS)** | `CharaStudio.exe` | Pose Browser, Anim Browser |
| **Koikatsu (KK)** | `CharaStudio.exe` | Pose Browser, Anim Browser |

## Quick start

1. Check [Requirements](getting-started/Requirements) (BepInEx, HS2API/KKAPI/KKSAPI)
2. Follow [Installation](getting-started/Installation) — copy DLLs and icons to `BepInEx/plugins/`
3. Launch Studio — most modules appear as **icons on the left sidebar**
4. Open the module guide you need (see below)

> **Important:** Do **not** load `HS2SandboxPlugin.dll` (all-in-one) **and** split modules for the same feature. See [All-in-one vs split modules](getting-started/All-in-One-vs-Split-Modules).

## Module overview

Each plugin module has a **start page with a table of contents**. Detail pages end with **Navigation** links (`← Previous · Module home · Next →`) so you can read each guide cover to cover.

Wiki sources are grouped by folder: `getting-started/`, `hs2/`, `pose-browser/`, `anim-browser/`, `reference/`, `developers/`. Screenshots go in `images/pose-browser/` and `images/anim-browser/`.

### HS2 only

| Module | Description | Manual |
|--------|-------------|--------|
| **CopyScript** | Connection to an external CopyScript HTTP server | [CopyScript](hs2/CopyScript) |
| **Timeline** | Action timeline with run/pause/stop | [Timeline](hs2/Timeline) |
| **SearchBarManager** | Search fields on long Studio lists | [SearchBarManager](hs2/SearchBarManager) |
| **Son Scale** | Separate Son scaling (overall/length/girth) | [Son Scale](hs2/Son-Scale) |
| **Workspace Tree Lock** | Pin workspace rows with middle-click | [Workspace Tree Lock](hs2/Workspace-Tree-Lock) |
| **Notebook** | In-game notepad with auto-save | [Notebook](hs2/Notebook) |

### Multi-game (HS2 / KKS / KK)

| Module | Description | Manual |
|--------|-------------|--------|
| **Pose Browser** | Pose library under `UserData/studio/pose` | [Pose Browser](pose-browser/Home) · [screenshot checklist](images/SCREENSHOTS.md) |
| **Anim Browser** | Animation catalog with grouping and playback | [Anim Browser](anim-browser/Home) · [screenshot checklist](images/SCREENSHOTS.md) |

## More wiki pages

- [Supported games & DLL names](getting-started/Supported-Games-and-Modules)
- [Architecture & project layout](developers/Architecture)
- [Building from source](developers/Building-from-Source)
- [Configuration & data files](reference/Configuration-and-Data-Files)
- [Keyboard shortcuts](reference/Keyboard-Shortcuts)
- [Plugin compatibility](reference/Plugin-Compatibility) (HS2Wiki, Better Penetration, HS2Heelz, …)
- [Pose ZIP format](reference/Pose-ZIP-Format) (for modders)
- [Timeline commands (reference)](hs2/Timeline-Commands-Reference)
- [Troubleshooting](getting-started/Troubleshooting)
- [Contributing & CI/releases](developers/Contributing-and-CI)

## Downloads

Current versions and download URLs are in [`versions.json`](https://github.com/SuitIThub/HS2-Sandbox/blob/main/versions.json) and on the [Releases page](https://github.com/SuitIThub/HS2-Sandbox/releases).

## License

[Creative Commons BY 4.0](https://github.com/SuitIThub/HS2-Sandbox/blob/main/LICENSE) — original author: **Suit-Ji**.
