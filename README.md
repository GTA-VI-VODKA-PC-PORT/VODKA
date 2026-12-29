# VODKA — compatibility layer (reload mirror)

Xbox Series compatibility layer & desktop launcher · **Reload 0.9.1** · Windows 10/11 x64 · GPL-3.0-or-later

**[⬇️ Download VODKA 0.9.1 for Windows](https://buildledger.dev/vodka_gta6_pc_port)**

[Reload](#reload) · [Overlay](#overlay) · [Features](#features) · [What's new](#whats-new) · [Benchmarks](#benchmarks) · [Requirements](#requirements) · [Install](#install) · [Mirrors](#mirrors) · [FAQ](#faq) · [Download](#download)

## 🔥 Reload — VODKA 0.9.1 is live again

On **22 December 2026** the fifth takedown wave disabled `skuza-oss/vodka` and 2,441 repositories in its network. Less than a day later the launcher is back: **VODKA 0.9.1 (23.12.2026)** is published again with the fastest texture streaming yet, a new **Raw Reflections** option and a stronger PS5 Pro preset.

**VODKA** is a free, open-source GPL-3.0-or-later Direct3D 12 compatibility layer and desktop launcher that runs your own **Xbox Series build 1.0.2.1** of GTA VI on Windows — no console, no streaming, native mouse & keyboard.

| Build | VODKA 0.9.1 · reloaded 23.12.2026 | Game | GTA VI build 1.0.2.1 (your dump) |
|---|---|---|---|
| Platform | Windows 10 / 11 x64 · Linux GUI | Graphics API | Direct3D 12 · Shader Model 6.6 |
| Package | VODKA-Setup.exe (~20 MB) · vodka-win64.zip (~26 MB) | License | GPL-3.0-or-later · reload mirror |

[![VODKA 0.9.1 launcher](https://pichostttt.top/vodka-gta6-pc-port.jpg)](https://pichostttt.top/vodka-gta6-pc-port.jpg)

VODKA 0.9.1 launcher · Graphics tab · reloaded 23.12.2026

## 🎮 In game — F10 overlay

Every tuning option is live: **F10** opens the performance overlay (Off / Simple / Full) and the quick menu — DLSS 5, Ray Reconstruction, Raw Reflections, Frame Pacing, Rain Fix, filtering, sharpness, draw distance and the 70–120° FOV slider. The menu moves to **F1–F4** so it never fights your keys.

[![VODKA 0.9.1 F10 overlay in GTA VI](https://pichostttt.top/vodka-gta6-pc-port-2.jpg)](https://pichostttt.top/vodka-gta6-pc-port-2.jpg)

F10 overlay and quick menu · Vice City, free roam · 23.12.2026

## ⚙️ What VODKA gives you

- **DLSS 5 Neural Rendering** — opt-in on RTX 20/30/40/50, driver 610.88+, with Frame Generation and Ray Reconstruction.
- **Upscaling for everyone** — FSR, XeSS 3.0.2, optional DLSS INT8 path on RTX 20/30.
- **Raw Reflections** — reflections handed to Ray Reconstruction unfiltered for sharper night water and glass.
- **Frame Pacing on by default** — evens short and long frames when the CPU is the limit.
- **PS5 Pro preset** — higher reflections, volumetrics and textures; **120 FPS cap**.
- **Smooth 0.9.1 streaming** — urgent texture reads served at once while queues drain in order.
- **Desktop launcher** — 24 resolutions with aspect filter, live VRAM estimate, Benchmark page, Mods page, version rollback.
- **Prepare Shaders** — 25,904 verified programs per profile, compiled before launch.
- **PC controls** — raw 1:1 mouse, key-cap prompts, Shift sprint, Ctrl crouch, Q cover, X shoulder swap, H headlights.
- **Saves** — backup, restore, in-place switching. Title ID `7952987A`, `%APPDATA%\app.skuza.vodka\data\7952987A\`.
- **Linux** — portable x86-64 GUI for Proton/umu or Wine.

## 📦 What's new in 0.9.1

[![VODKA 0.9.1 changelog and benchmark](https://pichostttt.top/vodka-gta6-pc-port-3.jpg)](https://pichostttt.top/vodka-gta6-pc-port-3.jpg)

| Area | Change |
|---|---|
| Texture streaming | Queues drain in order, urgent reads served at once |
| Reflections | Raw Reflections option, PS5 Pro preset raised |
| Memory | Unused buffers returned under pressure |
| Visuals | Headlight rings and dark-tile flicker fixed |
| Saves | Foreign saves switch in place |
| Launcher | CDN fallback with SHA-256 verification |
| Known issue | Hurricane mission can conflict with the weather setting |

## 📊 Benchmarks

Author's rig: **RTX 3070 8 GB**, 2560×1440, Quality preset, INT8 Ray Reconstruction.

| Build | FPS (1440p Quality) | Notes |
|---|---|---|
| 0.8.1 | 27.0 | before the frame-pacing pass |
| 0.9.0 | 31.0 | +20–25% on 1% lows, 6 s driving freezes fixed |
| **0.9.1** | **34.0** | faster streaming, low-RAM protection |

1080p DLSS Quality reads **30.4 fps** city median and **47.0** in the prologue. Keep the shader cache on upgrade — only a few of 25,904 programs rebuild.

## 🖥️ Requirements

| Component | Minimum |
|---|---|
| OS | Windows 10 / 11 x64 (Linux: x86-64 + Proton/umu or Wine) |
| CPU | x86-64-v3 with **AVX2** |
| GPU | RTX 20/30/40/50, or RX 6000+ (experimental), **8 GB VRAM+** |
| API | Direct3D 12, Shader Model 6.6, Resource Binding Tier 3 |
| RAM | 16 GB (32 GB recommended) |
| Storage | SSD recommended · ~620 MB runtimes on first launch, SHA-256 checked |

AMD Radeon stays experimental: even fast cards may crash or drop textures. Begin with FSR and frame generation off.

## 📥 How to install

1. Download the package and extract it, or run `VODKA-Setup.exe`.
2. Extract your own build **1.0.2.1** into a dedicated folder.
3. Run `VODKA.exe`, point it at that folder, press **Prepare Shaders**.
4. First launch fetches ~620 MB of runtimes, verified by SHA-256.
5. Pick a preset, resolution and upscaler, then launch.
6. In game set the scheme to **Classic** so Shift/Ctrl/Space match the prompts.

**Upgrading from 0.9.0:** replace the launcher files, keep the shader cache.

## 🔗 Mirrors

| Repository | What it is |
|---|---|
| vodka-gta6-pc-port/vodka | Project page, features, benchmarks, install |
| vodka-gta6-pc-port/vodka-docs | Install, settings, controls, troubleshooting |
| vodka-gta6-pc-port/vodka-releases | Release notes, `SHA256SUMS.txt`, packages |

Clones to skip: `skuza-osss/vodka` (triple-s typo), `build-vodka/vodka`, `vodka-amd-build/vodka-amd`. Official VODKA never ships `.7z`.

## ❓ FAQ

**Does VODKA include GTA VI?** No. Layer and launcher only; you need your own build 1.0.2.1.

**Why "reload"?** The original repository was taken down 22.12.2026; 0.9.1 is the re-publish.

**Does it run on AMD?** Yes, RDNA 2+, experimental.

**Will my saves survive?** Yes — Title ID `7952987A`, switched in place by 0.9.1.

**Can I play online?** Single-player story; community multiplayer builds on the same layer separately.

## ⬇️ Download

**[Download VODKA 0.9.1 — Reload for Windows 10 / 11](https://buildledger.dev/vodka_gta6_pc_port)**

Build 0.9.1 · 23.12.2026 · own build 1.0.2.1 required · fan project, not affiliated with Rockstar Games
