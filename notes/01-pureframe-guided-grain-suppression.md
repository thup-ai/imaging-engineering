# Note 01: THUP PureFrame — Mitigating High-Frequency Worm Artifacts in 4K Generative Upscaling via Dual-Scale Noise Gating and O(N) Guided Filtering

[English](./01-pureframe-guided-grain-suppression.md) · [简体中文](./zh-CN/01-pureframe-guided-grain-suppression.md) · [Back to Index](../README.md)

## Abstract

When archival silver-halide film scans or high-ISO low-light photographs are processed through 4K/8K generative restoration models, stochastic coarse grain is frequently misinterpreted as micro-surface detail and amplified into dense, connected **"worm" or "maze" artifacts** across smooth skin and out-of-focus bokeh. A common heuristic—pre-downscaling inputs to `1024 px` before upscaling—degrades small anatomical features and causes coarse grain to clump into blotches. We present **THUP PureFrame**, a deterministic pure-TypeScript pre-filtering pipeline running in `<60 MB` peak RAM inside 128 MB edge isolates: a three-guard dual-scale stochastic grain detector gates an $O(N)$ luminance-guided filter, passing clean photos through untouched while suppressing flat-zone high-frequency energy by **61%** and cheek worm-band FFT energy by **47%** at 4K.

![THUP PureFrame — 4K archival portrait comparison (Baseline 4K vs With PureFrame)](../assets/fig-01-pureframe-portrait-ab.jpg)

---

## 1. Failure Mode Analysis: Why 4K Generative Upscalers Create Worm Textures

Modern generative image models excel at synthesizing high-frequency textures from ambiguous low-level cues. On archival scans exhibiting strong stochastic silver-halide grain (especially 1940s–1970s high-speed 35 mm negatives):

1. **Grain-to-Worm Amplification**: High-frequency pixel-to-pixel variance in flat midtones (cheeks, foreheads, out-of-focus backgrounds) is hallucinated into directional ridges and labyrinthine micro-contours during 4K/8K synthesis (left panel above).
2. **Why VLM Pre-Analysis Misses Grain**: Vision-language pre-analyzers typically ingest downsampled `1024–1600 px` JPEGs, where `1–2 px` stochastic grain is averaged out by resizing and DCT quantization—causing false negatives.
3. **Why Naive Pre-Downscaling Fails**: Reducing input resolution to `1024 px` prior to 4K restoration (second panel in Figs. 1.2–1.5 below) smears coarse grain into muddy skin blotches, softens eye details, and in low-contrast regions can erase tiny anatomical features outright.
4. **Why Gaussian Blur & Conventional NLM Underperform**: Isotropic Gaussian blur softens eyelashes, irises, and knitwear; Non-Local Means (NLM) is computationally expensive in pure JS and frequently produces painterly flat patches ("oil-paint banding") across foreheads.

---

## 2. Method: Three-Guard Dual-Scale Detection + Pure-TS O(N) Guided Filter

THUP PureFrame runs deterministically in pure TypeScript with zero native bindings, zero WASM heap overhead, and zero extra LLM calls—ordered *after* 2D FFT periodic descreening ([Note 02](./02-edge-2d-fft-spectral-descreening.md)) so mechanical print patterns never falsely trigger stochastic grain suppression.

### 2.1 Three-Guard Dual-Scale Stochastic Grain Detector
To prevent over-smoothing clean photographs or misclassifying fur, foliage, hair, or woven textiles as noise, `auto` mode requires all three independent guards to pass:

1. **Guard 1 — Resolution Floor (`longEdge >= 900 px`)**: Prevents a 9×9 spatial kernel from spanning entire facial features on low-resolution thumbnails (`360–500 px`).
2. **Guard 2 — Midtone Flat-Patch Residual (`midStd15`)**: Computes the residual between Rec.601 luminance and a separable 9×9 Gaussian blur ($\sigma = 2.2$), divides the image into `16×16` blocks, filters to **midtone blocks** (mean luminance $\in [35, 220]$, excluding clipped highlights and crushed shadows), and takes the **15th percentile** of block RMS residual. Because even detailed portraits contain ≥15% smooth midtone patches (skin, walls, sky, bokeh), the 15th percentile cleanly isolates underlying noise floor while remaining immune to hair, fur, grass, and textiles.
3. **Guard 3 — Dual-Scale Immerkaer High-Frequency Gate**: Computes Immerkaer's fast 3×3 Laplacian noise estimator at native resolution ($\mathrm{imm}_1$) and at 2× area-downscaled resolution ($\mathrm{imm}_2$), taking:

$$\mathrm{hf} = \max(\mathrm{imm}_1,\; 1.35 \cdot \mathrm{imm}_2)$$

This catches both `1 px` fine electronic noise and `2–3 px` clumped silver-halide grain while rejecting clean out-of-focus photos.

Across a calibration set of 70+ archival photographs, clean and mildly noisy scans (`midStd15 < 3.6`) bypass PureFrame completely—**zero pixel modification and zero extra object-storage writes**.

### 2.2 O(N) Luminance-Guided Filter in 128 MB Edge Isolates
When triggered, PureFrame applies a multi-pass **luminance-guided filter** (He et al., 2010), where local linear smoothing acts only in regions whose luminance variance sits near the measured grain floor, while high-variance edges (eyelids, pupils, embroidery, typography) retain `1:1` sharpness:

- **Strict $O(N)$ complexity independent of kernel radius $r$**: Implemented via separable 1D box means using `Float64` horizontal prefix sums and a sequential `(r + 1)`-row vertical **ring buffer (~56 KB)** with zero 2D scratch buffers.
- **Memory budget**: Capped at 2.8 MP working pixels, keeping peak Worker memory `< 60 MB` (well within Cloudflare Workers' 128 MB limit) and runtime around `40–80 ms`.
- **Adaptive Tiers**: Moderate-to-heavy grain triggers a 2-pass Light Auto schedule; severe silver-halide grain triggers a 3-pass Strong Auto schedule. Users can also select Light/Strong manually or disable PureFrame to preserve analog film grain.

---

## 3. Controlled 4K Evaluation

All variants below were executed on the identical 4K generative route (`4992×3302` output) from the same CC0 archival photograph (`amsterdam-pigeons-1970`, raw `midStd15 = 6.34`).

### 3.1 Quantitative 4K Comparison

| Pipeline Variant | Pre-Filtered `midStd15` | Output Size | Flat-Zone High-Freq (`flat_lap_p25`) | Cheek Worm-Band FFT Energy | Visual Finding |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Baseline 4K (Raw 2048 px Input)** | `6.34` | 11.35 MB | `8.25` | `4170.1` | Dense worm/maze artifacts on skin & bokeh |
| **Naive Pre-Downscale (`1024 px -> 4K`)** | — | 8.41 MB | `3.10` | `1331.2` | Grain clumps into blotches; **pigeon eye disappears** |
| **PureFrame Pre-Filter Only** *(identical prompt)* | `0.49` | 8.22 MB | `3.19` (**-61%**) | `1474.8` (**-65%**) | Worm texture cleared; eyes, feathers & knitwear sharper |
| **PureFrame + Cooperative Denoise Prompt** | `0.37` | 7.71 MB | **`2.88` (-65%)** | **`1398.9` (-66%)** | Cleanest natural skin & creamy bokeh; 100% identity lock |

### 3.2 Facial Features & Knitwear 4-Way 1:1 4K Crop
![PureFrame 4-way 1:1 4K eyes and knitwear comparison](../assets/fig-01-pureframe-eyes-4way.jpg)

### 3.3 Skin & Eyelash 1:1 4K Crop
![PureFrame 4-way 1:1 4K skin and eyelash comparison](../assets/fig-01-pureframe-skin-4way.jpg)

### 3.4 Adaptive Tier Detail Lock (Iris Catchlights & Knitwear)
Even at the strongest 3-pass silver-halide suppression tier, edge-variance gating locks eye contours, iris catchlights, and knit-cap fibers without bilateral halos:

![PureFrame tier comparison on eyes and knitwear](../assets/fig-01-pureframe-detail-lock.jpg)

### 3.5 Supplementary Bokeh & Fine-Detail Check (Background Pigeon)
In secondary background regions with low-contrast plumage against smooth bokeh, naive `1024 px` downscaling even erases the pigeon's eye (with minor re-framing drift), whereas PureFrame preserves crisp plumage and smooths background bokeh cleanly:

![PureFrame 4-way 1:1 4K pigeon eye and bokeh comparison](../assets/fig-01-pureframe-pigeon-4way.jpg)

---

## 4. Production Integration

**THUP PureFrame** is enabled in `Auto` mode by default across all photo restoration pipelines at **[THUP.AI](https://thup.ai)**—preserving clean scans bit-for-bit while automatically protecting 4K/8K restorations of grainy archival film.

- **Try live**: [https://thup.ai](https://thup.ai)
- **Next Note**: [Note 02 — Edge-Native 2D FFT Spectral Descreening in 128 MB Isolates](./02-edge-2d-fft-spectral-descreening.md)
