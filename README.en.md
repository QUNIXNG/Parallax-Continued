# Parallax Continued — Simplified Chinese UI

A Simplified Chinese interface for Parallax Continued on Kerbal Space Program: the settings window, every parameter tooltip, the scatter and terrain editors, and the texture exporter are translated. **Rendering code is untouched.**

```text
Upstream: Gameslinx/Parallax-Continued
This fork: QUNIXNG/Parallax-Continued (UI localisation only)
Active:   automatically, when the game language is Simplified Chinese
```

Parallax Continued rebuilds KSP's terrain and ground scatter: planet surfaces become high-precision tessellated geometry, grass, rocks and trees appear, with matching clouds and lighting. It is among the heaviest visual mods in KSP for VRAM and CPU — which is exactly why its settings panel is so dense, and why a translation helps.

## What this fork adds

One language file, plus the few lines that make the UI read it:

| Content | Path |
|---|---|
| Chinese strings | `Mod Source/GameData/ParallaxContinued/Localization/zh-cn.cfg` (6,519 B) |
| English reference | `Mod Source/GameData/ParallaxContinued/Localization/en-us.cfg` (7,462 B) |
| UI wiring | six files under `Mod Source/Parallax/GUI/` |

Translated: the five settings groups (terrain shaders, scatter system, lighting, scaled space, visualisation) and all their parameter names; every parameter tooltip; the buttons and labels of the scatter editor, terrain editor, and texture exporter.

**Deliberately left in English** (translating them breaks the mod):

- shader keywords and property names — `AMBIENT_OCCLUSION`, `ADVANCED_BLENDING`, `_MaxTessellation`, `_Color`; they are arguments to `EnableKeyword`, `SetFloat`, `SetColor`
- config node and file names — `Scatter-Backup`, `-EXPORTED`, `-Exported.cfg`, `ParallaxGUIScroll`
- texture and prefab paths — `ParallaxContinued/Textures/*`

## Installation

Parallax Continued does not run alone; it needs **Kopernicus** (planet system framework) and **KSP Burst** (runtime for the Burst compiler).

Then drop the release contents into `GameData/`:

```
ParallaxContinued.zip       → extract into GameData/
StockTerrainTextures/       → stock planet textures
StockPlanetTextures/        → stock planet textures (high quality)
StockScatterTextures/       → scatter textures
LifelessEvePatch/           → optional, turns Eve into a lifeless world
```

Consider dropping the scaled-space texture resolution one step before the first run: most of this repository's 6.2 GB is those textures.

## Building from source

Identical to upstream: .NET SDK plus `KSPBuildTools` (1.1.1) and `Krafs.Publicizer` (2.2.1); project at `Mod Source/Parallax/Parallax.csproj`. The Publicizer config names private stock members (`PQ.PrecisePosition`, `PQS.cache`, `PQS.Mod_OnVertexBuildHeight`, and more) — a single missing entry fails the build.

The localisation adds one `using KSP.Localization;` and a number of `Localizer.Format("#PARALLAX_n")` calls, depending only on KSP's own `Assembly-CSharp.dll`.

## Following upstream

Changes live in six files under `Mod Source/Parallax/GUI/`; every other path matches upstream:

```bash
git remote add upstream https://github.com/Gameslinx/Parallax-Continued.git
git fetch upstream
git merge upstream/master     # conflicts normally stay inside those six GUI files
```

## Known limitations

- UI only — logs, errors, and comments in `ParallaxConfig.cfg` remain English.
- A parameter added upstream shows its English key name until the Chinese file catches up (it does not crash).
- If upstream renames a `#PARALLAX_*` key, the matching Chinese entry must be renamed too.

## Version

`zh-2026.11.29` — README rewrite and release (the UI translation ships with this fork's first commit). The repository carries no `.version` file (upstream sets `KSPBT_GenerateVersionFile=false` and keeps the version in `ConfigLoader.cs`), so this fork's releases are dated rather than pretending to be upstream version numbers.

## License

Code and assets belong to Parallax Continued's author [Gameslinx](https://github.com/Gameslinx) and its contributors. This fork adds a language file and UI wiring only, and carries no separate LICENSE — upstream terms apply.

Upstream: https://github.com/Gameslinx/Parallax-Continued
