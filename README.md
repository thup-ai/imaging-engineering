<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/thup-hero-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/thup-hero-banner-light.svg" />
    <img alt="THUP.AI — Imaging Engineering Notes" src="./assets/thup-hero-banner-light.svg" width="100%" />
  </picture>
</p>

# THUP.AI Imaging Engineering Notes

**Empirical failure-mode analyses, deterministic DSP methods, and controlled ablations from building archival-grade 4K/8K photo restoration and single-image 3D viewpoint synthesis at [THUP.AI](https://thup.ai).**

[English](./README.md) · [简体中文](./README.zh-CN.md) · [Try THUP.AI Live](https://thup.ai) · [Restoration Gallery](https://thup.ai/en/gallery)

![THUP PureFrame — 1950 Mother & Infant 1:1 4K Comparison (-56.9% flat-zone energy)](./assets/fig-01-pureframe-newborn-1950.jpg)

---

## Overview

Shipping generative image APIs on real archival photographs exposes visual failure modes that rarely appear in synthetic benchmarks:

- Upscaling grainy high-ISO vintage film to 4K/8K amplifies silver-halide noise into dense **worm/maze textures** across skin and bokeh—while naive pre-downscaling destroys fine anatomical detail (**Note 01 — THUP PureFrame**).
- Embossed silk and honeycomb paper prints resist prompt-based descreening and benefit dramatically from deterministic **2D FFT spectral notch filtering** prior to generative restoration (**Note 02**).
- Asking a diffusion image editor for a `+45°` camera orbit frequently rotates the foreground subject while locking 98% of the background in place (**background pixel-lock / "turntable" artifact**, **Note 03**).
- Full-bleed scans fed at exact 1:1 grid alignment trigger **pixel-grid copy inertia**, copying prominent scratches and halftone print screens straight into restored outputs (**Note 04**).
- Discrete aspect-ratio snapping and subtle diffusion re-framing cause before/after comparison sliders to jump unless aligned with **color-invariant edge registration** (**Note 05**).
- Frontier 4K models exhibit sharp trade-offs across historical typography, weathered patina, and multi-subject facial likeness, motivating **task-aware multi-model routing** (**Note 06**).

This repository documents six controlled imaging engineering studies—ordered by algorithmic and empirical depth—each backed by raw 1:1 crops, quantitative metrics, and production trade-offs verified on public-domain archival samples.

---

## Technical Notes Index

| # | Study | Key Technical Finding | English | 简体中文 |
| :---: | :--- | :--- | :---: | :---: |
| **01** | **THUP PureFrame (v1.1): Mitigating High-Frequency Worm Artifacts in 4K Generative Upscaling** | Pre-resize native-pixel noise gating (**v1.1**: + dark-shadow Cb/Cr & `4×`+`8×8` upscaled JPEG blind-spot guards, `< 900 px` scale-adaptive radius guard, **0/190 false positives** across 191 scans) + pure-TS **4.2 MP causal-halo striped $O(N)$ guided filter** (`<= 52 MB` peak RAM, `0.0 px` strip seam) cuts flat-zone high-frequency energy by **18%–57%** (cheek worm FFT **-65%**, JPEG size **-4% to -25%**). | [Read](./notes/01-pureframe-guided-grain-suppression.md) | [阅读](./notes/zh-CN/01-pureframe-guided-grain-suppression.md) |
| **02** | **Edge-Native 2D FFT Spectral Descreening for Halftone and Embossed Paper Prints** | 2D lattice twin-star detection (~15 ms) + `R + iG` complex channel packing (2 FFTs for 3 RGB channels, <45 MB RAM at 2048 px) outperforms prompt/mask descreening on 1970s silk paper with exact 1:1 framing and **28% lower latency** (70 s vs. 97 s). | [Read](./notes/02-edge-2d-fft-spectral-descreening.md) | [阅读](./notes/zh-CN/02-edge-2d-fft-spectral-descreening.md) |
| **03** | **Decoupling Background Pixel-Lock Priors in Single-Image 3D Viewpoint Synthesis** | Eliminating "frozen scene" pixel-lock phrasing & compiling family-specific signed 3D parallax geometry turns a static-background turntable failure into full-scene architectural orbit across distinct model families. | [Read](./notes/03-full-scene-3d-camera-orbit.md) | [阅读](./notes/zh-CN/03-full-scene-3d-camera-orbit.md) |
| **04** | **Breaking 1:1 Pixel-Grid Copy Inertia in High-Resolution Image-to-Image Restoration** | Controlled full-bleed ablations prove that decoupling 1:1 pixel-grid alignment via temporary neutral border padding + binary mask extraction resolves persistent cross-eye scratches and newspaper halftone pinholes under an identical model and prompt. | [Read](./notes/04-grid-alignment-copy-inertia.md) | [阅读](./notes/zh-CN/04-grid-alignment-copy-inertia.md) |
| **05** | **Color-Invariant Sub-Pixel Registration for Generative Before/After Comparison** | Browser Web Worker Sobel edge-magnitude pyramid + anisotropic scale refinement + NCC converges within ~1 px in ~150 ms across B&W-to-color restoration shifts. | [Read](./notes/05-edge-pyramid-before-after-alignment.md) | [阅读](./notes/zh-CN/05-edge-pyramid-before-after-alignment.md) |
| **06** | **Evaluating Archival Fidelity Across Multi-Model 4K Restoration Pipelines** | Controlled 4K comparisons on weathered 1950s typography and 10-subject group portraits illustrate surface patina vs. synthetic repainting trade-offs motivating task-aware multi-model routing. | [Read](./notes/06-archival-fidelity-model-tradeoffs.md) | [阅读](./notes/zh-CN/06-archival-fidelity-model-tradeoffs.md) |

---

## Visual Highlights

### 1. THUP PureFrame (v1.1): 1880s Cabinet Portrait (-56.2%), Dark-Shadow Chroma Guard & 191-Photo Benchmark ([Note 01](./notes/01-pureframe-guided-grain-suppression.md))
![THUP PureFrame — 1880s–90s Cabinet Card Portrait 1:1 4K Comparison](./assets/fig-01-pureframe-cabinet-1880s.jpg)

![PureFrame 4-way 1:1 4K eyes and knitwear crop](./assets/fig-01-pureframe-eyes-4way.jpg)

![THUP PureFrame v1.1 — Dark-Shadow Chroma Guard on 2005 Candlelight Portrait](./assets/fig-01-pureframe-v11-dark-chroma.jpg)

![THUP PureFrame v1.1 — 191-Photo Production Regression & Scale-Adaptive Guards](./assets/fig-01-pureframe-v11-191-benchmark.jpg)

### 2. Pure-TS 2D FFT Spectral Descreening vs. Pad+Mask Prompting ([Note 02](./notes/02-edge-2d-fft-spectral-descreening.md))
![2D FFT pre-descreen vs pad and mask at 4K](./assets/fig-02-fft-vs-pad-4k.jpg)

### 3. Background Pixel-Lock Failure vs. Full-Scene 3D Camera Orbit ([Note 03](./notes/03-full-scene-3d-camera-orbit.md))
![3D camera turntable bug vs full-scene orbit](./assets/fig-03-turntable-vs-orbit.jpg)

### 4. Breaking 1:1 Pixel-Grid Copy Inertia on Identical Model & Prompt ([Note 04](./notes/04-grid-alignment-copy-inertia.md))
![1:1 direct input vs grid-decoupled input on cross-eye scratch](./assets/fig-04-copy-lock-scratches.jpg)

---

## Flagship Open-Source Repository & Bundled Engines (MIT)

All production TypeScript modules extracted from these pipelines live together in our flagship repository **[`thup-ai/thup-mcp`](https://github.com/thup-ai/thup-mcp)** (`@thup-ai/mcp`, zero runtime dependencies):

- **[`@thup-ai/mcp`](https://github.com/thup-ai/thup-mcp)** — Interactive Photo Restoration MCP server & Agent Skill for AGY, Claude Code, Cursor, Codex & DSH (Free Host-Native Mode + Before/After slider + optional 2K/4K cloud pipeline).
- **`@thup-ai/mcp/spot-heal`** — Pure-TS 4K Spot Healing Brush & Clone Stamp engine (Telea FMM + Criminisi exemplar + warm-started Red-Black SOR Poisson, ~40 ms at 4K).
- **`@thup-ai/mcp/align`** — Pure-TS Sobel edge-pyramid sub-pixel registration for before/after comparison UIs.
- **`@thup-ai/mcp/edge-io`** — Zero-buffering Base64 JSON stream extraction (with automatic Gemini thinking-draft discard) and <300 KB streaming 4K PNG mask transcoding for 128 MB edge workers.

---

## Creator & Media Kit (CC BY 4.0)

Making a video, tutorial, benchmark article, or social thread about AI photo restoration or **THUP PureFrame**? You are welcome to reuse, crop, and edit any 1:1 comparison figure in [`assets/`](./assets/)—including in monetized content—under [CC BY 4.0](./LICENSE). Simply credit **THUP.AI** and link `https://thup.ai`; no separate permission is needed.

## Archival Image Attributions & License

All archival test photographs in this repository are Public Domain, CC0 1.0, or CC BY 2.0 museum/archive scans, or original THUP.AI studio test renders. Full provenance and credit lines are documented in [ATTRIBUTIONS.md](./ATTRIBUTIONS.md).

Documentation and figures are released under [CC BY 4.0](./LICENSE). Experience the full production restoration and 3D viewpoint workspace at **[https://thup.ai](https://thup.ai)**.
