# Note 01: THUP PureFrame — Mitigating High-Frequency Worm Artifacts in 4K Generative Upscaling via Dual-Scale Noise Gating and Striped O(N) Guided Filtering

[English](./01-pureframe-guided-grain-suppression.md) · [简体中文](./zh-CN/01-pureframe-guided-grain-suppression.md) · [Back to Index](../README.md)

## Abstract

When archival silver-halide film scans or high-ISO low-light photographs are processed through 4K/8K generative restoration models, stochastic coarse grain is frequently misinterpreted as micro-surface detail and amplified into dense, connected **"worm" or "maze" artifacts** across smooth skin and out-of-focus bokeh. A common heuristic—pre-downscaling inputs to `1024 px` before upscaling—degrades small anatomical features and causes coarse grain to clump into blotches. We present **THUP PureFrame**, a deterministic pure-TypeScript pre-filtering engine running at **up to 4.2 MP native pixels (zero pre-downscale blur)** inside `128 MB` edge isolates (`<= 52 MB` peak Worker heap via causal-halo horizontal striping with `0.0 px` seam error). A pre-resize native-pixel three-guard noise detector passes clean photographs through bit-for-bit untouched while gating a multi-pass $O(N)$ luminance-guided filter on grainy film. Across a 49-master production 4K benchmark, PureFrame cuts flat-zone high-frequency energy (`L20`) by **18.0%–56.9%**, reduces cheek worm-band FFT energy by **65%**, and shrinks 4K JPEG payload size by **4%–25%** while sharpening fine facial features, eyelashes, and lace.

![THUP PureFrame — 1950 Mother & Infant 1:1 4K Comparison (-56.9% flat-zone energy)](../assets/fig-01-pureframe-newborn-1950.jpg)

---

## 1. Failure Mode Analysis: Why 4K Generative Upscalers Create Worm Textures

Modern generative image models excel at synthesizing high-frequency textures from ambiguous low-level cues. On archival scans exhibiting strong stochastic silver-halide grain (especially 1880s–1970s cabinet cards and high-speed 35 mm negatives):

1. **Grain-to-Worm Amplification**: High-frequency pixel-to-pixel variance in flat midtones (cheeks, foreheads, infant skin, antique paper mounts, out-of-focus backgrounds) is hallucinated into directional ridges and labyrinthine micro-contours during 4K/8K synthesis (left panels above).
2. **Why VLM Pre-Analysis & Post-Resize Detectors Miss Grain**: Vision-language pre-analyzers ingest downsampled `1024–1600 px` JPEGs—and even a deterministic detector run *after* Triangle/bilinear downscaling on `>4.2 MP` museum scans loses `1–2 px` grain to interpolation averaging, causing false negatives.
3. **Why Naive Pre-Downscaling Fails**: Reducing input resolution to `1024 px` prior to 4K restoration (second column in Section 4 below) smears coarse grain into muddy skin blotches, softens eye details, and in low-contrast regions can erase tiny anatomical features outright.
4. **Why Gaussian Blur & Conventional NLM Underperform**: Isotropic Gaussian blur softens eyelashes, irises, lace, and knitwear; Non-Local Means (NLM) is computationally expensive in pure JS and frequently produces painterly flat patches ("oil-paint banding") across foreheads.

---

## 2. Method: Pre-Resize Native Noise Gating + 4.2 MP Causal-Halo Striped O(N) Guided Filter

THUP PureFrame runs deterministically in pure TypeScript with zero native bindings, zero WASM heap bloat, and zero extra LLM calls—ordered *after* 2D FFT periodic descreening ([Note 02](./02-edge-2d-fft-spectral-descreening.md)) so mechanical halftone screens and silk-paper weaves never falsely trigger stochastic grain suppression.

### 2.1 Pre-Resize Native-Pixel Three-Guard Detector
To prevent over-smoothing clean photographs or misclassifying fur, foliage, hair, or woven textiles as noise, `auto` mode requires all three independent guards to pass:

1. **Guard 1 — Resolution Floor (`longEdge >= 900 px`)**: Prevents a 9×9 spatial kernel from spanning entire facial features on low-resolution thumbnails (`360–500 px`).
2. **Guard 2 — Midtone Flat-Patch Residual (`midStd15`)**: Computes the residual between Rec.601 luminance and a separable 9×9 Gaussian blur ($\sigma = 2.2$), divides the image into `16×16` blocks, filters to **midtone blocks** (mean luminance $\in [35, 220]$, excluding clipped highlights and crushed shadows), and takes the **15th percentile** of block RMS residual. Because even detailed portraits contain ≥15% smooth midtone patches (skin, walls, sky, bokeh), the 15th percentile cleanly isolates the underlying noise floor while remaining immune to hair, fur, grass, and textiles.
3. **Guard 3 — Dual-Scale Immerkaer High-Frequency Gate**: Computes Immerkaer's fast 3×3 Laplacian noise estimator at native resolution ($\mathrm{imm}_1$) and at 2× area-downscaled resolution ($\mathrm{imm}_2$), taking:

$$\mathrm{hf} = \max(\mathrm{imm}_1,\; 1.35 \cdot \mathrm{imm}_2) \ge 1.6$$

This catches both `1 px` fine electronic noise and `2–3 px` clumped silver-halide grain while rejecting clean out-of-focus photos.

**Pre-Resize Native Probe for `>4.2 MP` Archival Scans**: Whenever an uploaded scan exceeds `4.2 MP` (for example, `3650×2359` = `8.6 MP` in the 1880s cabinet portrait below), PureFrame crops a centered native-pixel `1600×1600` probe and runs `detectCoarseGrain()` **before** any working downscale. Clean museum scans short-circuit immediately with zero full-frame resizing and zero object-storage writes; grainy scans forward the unbiased native $\sigma$ into the guided filter.

Across a calibration set of 70+ archival photographs, clean and mildly noisy scans (`midStd15 < 3.6`) bypass PureFrame completely—**zero pixel modification and zero extra R2 writes**.

### 2.2 4.2 MP Zero-Downscale Striped O(N) Luminance-Guided Filter (`<= 52 MB` Peak Heap)
When triggered, PureFrame applies a multi-pass **luminance-guided filter** (He et al., 2010), where local linear smoothing acts only in regions whose luminance variance sits near the measured grain floor, while high-variance edges (eyelids, pupils, lace embroidery, teeth, typography) retain `1:1` sharpness:

- **Strict $O(N)$ complexity independent of kernel radius $r$**: Implemented via separable 1D box means using `Float64` horizontal prefix sums and a sequential `(r + 1)`-row vertical **ring buffer (~56 KB)** with zero 2D scratch arrays per box call.
- **4.2 MP Zero-Downscale Native Processing (`DENOISE_GRAIN_MAX_PIXELS = 4,200,000`)**: Standard 2K archival uploads (`2048×2048`) execute at **100% native resolution** with zero pre-downscale Triangle blur.
- **Causal-Halo Striped Multi-Pass Execution (`<= 2.0 MP` Strip Cap, `0.0 px` Seam)**: Full-frame 4.2 MP buffers (`4× Float32` scratch planes + RGBA) would push an isolate dangerously close to Cloudflare Workers' 128 MB hard limit. PureFrame automatically tiles images `> 2.0 MP` into horizontal strips capped at `2.0 MP` (`<= 52 MB` peak heap), reusing a single set of scratch typed arrays across strips. Because each guided-filter pass runs **two** sequential box means (first for local mean/variance/covariance, second for smoothed linear coefficients $a, b$), its exact spatial receptive field is $2r_i$. Padding every strip by the exact multi-pass causal halo:

$$\mathrm{pad} = 2 \sum_{i=1}^{m} r_i + 2$$

makes every inner output pixel **mathematically equivalent to full-frame execution** with **0.0 px seam discontinuity** across strip cuts (verified in automated 2.25 MP row-continuity tests).
- **Adaptive Tiers**: Moderate-to-heavy grain (`3.6 <= midStd15 < 4.8`) triggers a 2-pass Light Auto schedule (`r = 5, 4`); severe silver-halide grain (`midStd15 >= 4.8`) triggers a 3-pass Strong Auto schedule (`r = 6, 4, 3`). Users can also pick Light/Strong explicitly or disable PureFrame to preserve analog film grain.

---

## 3. Production Gallery-Wide Controlled 4K Evaluation (116 Renders / 49 Masters)

To verify real-world generalization beyond a single test photo, we screened our entire production gallery (**116 gallery renders** + **49 archival 4K masters**) by flat-zone high-frequency energy (`L20`, 20th-percentile local high-pass texture energy across flat regions) and 1:1 visual inspection:

- **Zero-False-Positive Confirmation**: 19 clean 4K archival masters exhibited natural, worm-free flat zones and required zero re-processing.
- **Single-Variable Controlled 4K Re-Run**: The **5 grainiest archival photographs** were re-executed through the **identical 4K generative route, identical prompt, and identical output resolution**, changing *only* the THUP PureFrame 4.2 MP pre-filter toggle:

| # | Archival Case | Source Size | PureFrame Tier (`σ`) | Baseline 4K (`L20`) | PureFrame 4K (`L20`) | Flat-Zone Energy Δ | 4K JPEG Payload Δ |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| **1** | `newborn-welcome-1950` *(CC0, 1950)* | `2048×1959` | `Auto -> Strong` (`5.19`) | `34.62` | **`14.93`** | **-56.9%** | `10.63 MB -> 7.97 MB` (**-25.0%**) |
| **2** | `historic-lettering` *(The Met CC0, 1880s–90s)* | `3650×2359` | `Light` (`4.20`) | `27.96` | **`12.24`** | **-56.2%** | `10.42 MB -> 8.39 MB` (**-19.5%**) |
| **3** | `sidewalk-teatime-1962` *(1962)* | `2048×2044` | `Auto -> Light` (`4.00`) | `31.40` | **`20.62`** | **-34.3%** | `10.54 MB -> 9.12 MB` (**-13.5%**) |
| **4** | `amsterdam-pigeons-1970` *(CC0, 1970)* | `2048×1355` | `Auto -> Strong` (`6.36`) | `24.38` | **`16.77`** | **-31.2%** | `10.82 MB -> 8.71 MB` (**-19.5%**) |
| **5** | `vancouver-chinatown-1949` *(VPL PD, 1949)* | `1590×2048` | `Auto -> Light` (`3.96`) | `22.97` | **`18.83`** | **-18.0%** | `9.16 MB -> 8.76 MB` (**-4.4%**) |

**Compression Side-Benefit**: Removing synthetic high-frequency worm ridges consistently reduces 4K JPEG payload size by **4%–25%** at identical quality settings—lowering edge egress bandwidth and archival storage while producing cleaner skin and sharper textiles.

### 3.1 Case 1 — 1950 Mother & Infant (`-56.9%` Flat-Zone Energy, `-25.0%` File Size)
See the hero 1:1 4K comparison at the top of this note: dense grain ridges across the mother's cheek, pillow, and infant hand clear cleanly while eyelashes, teeth, and delicate white embroidered lace become noticeably crisper.

### 3.2 Case 2 — 1880s–90s Cabinet Card Portrait (`-56.2%` Flat-Zone Energy, `8.6 MP` Source)
Tested on an `8.6 MP` (`3650×2359`) Metropolitan Museum CC0 scan exercising PureFrame's pre-resize native probe: mottled speckles across both faces, white dresses, backdrop, and antique paper mount vanish while facial likeness and woven carpet detail stay intact:

![THUP PureFrame — 1880s–90s Cabinet Card Portrait 1:1 4K Comparison](../assets/fig-01-pureframe-cabinet-1880s.jpg)

### 3.3 Case 5 — 1949 Street Portrait (`-18.0%` Flat-Zone Energy, Light Auto Tier)
On moderate-grain 1949 high-ISO street film (`σ = 3.96`), `Auto` automatically selects the lighter 2-pass tier—clearing cheek and hand grain while preserving eye catchlights, eyelashes, and teeth at 1:1 4K:

![THUP PureFrame — 1949 Street Portrait 1:1 4K Comparison](../assets/fig-01-pureframe-chinatown-1949.jpg)

---

## 4. Controlled 4-Way Ablation: Why Naive 1024 px Pre-Downscaling Fails

To isolate PureFrame's pre-filter from naive downscaling and prompt engineering, all four variants below were executed on the identical 4K generative route (`4992×3302` output) from the same CC0 archival photograph (`amsterdam-pigeons-1970`, raw `midStd15 = 6.34`).

### 4.1 Quantitative 4-Way Comparison

| Pipeline Variant | Pre-Filtered `midStd15` | Output Size | Flat-Zone High-Freq (`flat_lap_p25`) | Cheek Worm-Band FFT Energy | Visual Finding |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Baseline 4K (Raw 2048 px Input)** | `6.34` | 11.35 MB | `8.25` | `4170.1` | Dense worm/maze artifacts on skin & bokeh |
| **Naive Pre-Downscale (`1024 px -> 4K`)** | — | 8.41 MB | `3.10` | `1331.2` | Grain clumps into blotches; **pigeon eye disappears** |
| **PureFrame Pre-Filter Only** *(identical prompt)* | `0.49` | 8.22 MB | `3.19` (**-61%**) | `1474.8` (**-65%**) | Worm texture cleared; eyes, feathers & knitwear sharper |
| **PureFrame + Cooperative Denoise Prompt** | `0.37` | 7.71 MB | **`2.88` (-65%)** | **`1398.9` (-66%)** | Cleanest natural skin & creamy bokeh; 100% identity lock |

### 4.2 Full Portrait 1:1 4K A/B (`amsterdam-pigeons-1970`)
![THUP PureFrame — 4K archival portrait comparison (Baseline 4K vs With PureFrame)](../assets/fig-01-pureframe-portrait-ab.jpg)

### 4.3 Facial Features & Knitwear 4-Way 1:1 4K Crop
![PureFrame 4-way 1:1 4K eyes and knitwear comparison](../assets/fig-01-pureframe-eyes-4way.jpg)

### 4.4 Skin & Eyelash 1:1 4K Crop
![PureFrame 4-way 1:1 4K skin and eyelash comparison](../assets/fig-01-pureframe-skin-4way.jpg)

### 4.5 Adaptive Tier Detail Lock (Iris Catchlights & Knitwear)
Even at the strongest 3-pass silver-halide suppression tier, edge-variance gating locks eye contours, iris catchlights, and knit-cap fibers without bilateral halos:

![PureFrame tier comparison on eyes and knitwear](../assets/fig-01-pureframe-detail-lock.jpg)

### 4.6 Supplementary Bokeh & Fine-Detail Check (Background Pigeon)
In secondary background regions with low-contrast plumage against smooth bokeh, naive `1024 px` downscaling even erases the pigeon's eye (with minor re-framing drift), whereas PureFrame preserves crisp plumage and smooths background bokeh cleanly:

![PureFrame 4-way 1:1 4K pigeon eye and bokeh comparison](../assets/fig-01-pureframe-pigeon-4way.jpg)

---

## 5. Production Field Update (v1.1): Blind-Spot Guards, Small-Face Protection & Conservative Boundaries

Deploying v1.0 across real-world uploads and a **191-photo production archival regression suite** (`111` full-size scans `>= 900 px` + `80` thumbnails `< 900 px`) surfaced two distinct blind spots in the original midtone-only 1×/2× detector—along with a critical failure mode when explicit filtering is applied to low-resolution portraits.

### 5.1 Blind Spot A: Extreme Low-Light Dark-Shadow Chroma Speckle
In dim candlelight or night scenes where **≥30% of `16×16` blocks fall below luminance `45`**, early-digital high-ISO magenta/green chroma noise concentrates inside shadows (`Y <= 60`). Because v1.0 restricted `midStd15` to midtone blocks (`[35, 220]`), dark scenes such as a 2005 candlelight birthday portrait (`darkFrac = 0.72`, `midStd15 = 3.00 < 3.6`) slipped past the midtone gate despite heavy visible shadow speckle.

- **Guard 2B — Dark-Pixel Cb/Cr Immerkaer Gate**: Activated only when `longEdge >= 900`, `darkFrac >= 0.30`, and `hfScore >= 1.6`, measuring zero-allocation 3×3 Immerkaer chroma noise (`max(Cb, Cr)`) strictly over dark pixels (`Y <= 60`). Across clean dark/indoor archival photos, `darkChromaImm` stays at `0.00–0.27`, whereas genuine high-ISO candlelight noise hits `0.47+`. Calibrating `Light >= 0.42` / `Strong >= 0.75` leaves **>55% safety headroom** above every clean dark scene.

![THUP PureFrame v1.1 — Dark-Shadow Chroma Guard on 2005 Candlelight Portrait](../assets/fig-01-pureframe-v11-dark-chroma.jpg)

### 5.2 Blind Spot B: Upscaled Low-Bitrate JPEG Blockiness (`4×` Scale + `8×8` DCT Boundaries)
A second class of real uploads—vintage photos heavily compressed at low JPEG bitrate and later upscaled to `>= 900 px` (for example, `1440×1049` at just `169 KB`, `0.90 bpp`)—exhibits blotchy `3–5 px` clusters and `8×8` block boundaries while appearing artificially smooth at `1×`/`2×` pixel scale (`imm1 = 0.40`, `imm2 = 1.02`, `hfScore = 1.38 < 1.6`).

- **Guard 2C — Coarse-to-Fine Scale Ratio + `8×8` Block Boundary Gate**: Runs *only* when neither midtone nor dark-chroma triggered (`longEdge >= 900`). It computes a `4×` area-downscaled Immerkaer estimate ($\mathrm{imm}_4$) in `0.3 ms` and short-circuits clean scans immediately unless **all three** hold:

$$\mathrm{imm}_4 \ge 2.8, \qquad \frac{\mathrm{imm}_4}{\max(\mathrm{imm}_1,\; 0.25)} \ge 5.0, \qquad \mathrm{blkR} = \max(\mathrm{hBlkR},\; \mathrm{vBlkR}) \ge 1.25$$

where $\mathrm{hBlkR}$ and $\mathrm{vBlkR}$ measure the mean luminance gradient across `8×8` block boundaries (`x mod 8 == 7`, `y mod 8 == 7`) divided by interior gradients (escalating to `Strong` at `blkR >= 1.30` and `imm4 >= 3.0`). Across all 191 real archival inputs, this guard isolates the upscaled low-bitrate outlier (`ratio = 8.05×`, `blkR = 1.309`, `imm4 = 3.22` — **+76% margin** above the highest clean scan at `4.58×`) with **0 / 190 false positives**.

### 5.3 Scale-Adaptive Radius Guard (`< 900 px`): Preventing Pre-Upscale Facial Drift
While `Auto` already skips `< 900 px` thumbnails, explicit user overrides (`Light` / `Strong`) originally applied the full `>= 900 px` kernel (`r = 6, 4, 3`, a `13×13 px` spatial window over 3 passes). Controlled testing on a `380×277` portrait crop revealed a severe failure mode: when a face spans only ~55 px, a `13×13 px` window bridges entire eyelids, eyebrows, and mouth corners—flattening micro-anatomy before 4K synthesis and forcing the generative model to hallucinate altered facial identity. Re-running the **identical `Strong` filter** on the full `1440×1049` scan (`14.3×` larger facial area) eliminated all noise while locking exact facial likeness (`<= 0.26 px` sub-pixel pupil shift).

PureFrame v1.1 therefore enforces a **Scale-Adaptive Radius Guard** on `< 900 px` working inputs:

$$s = \mathrm{clamp}\!\left(\frac{\max(W, H)}{900},\; 0.35,\; 1.0\right), \qquad r_{\mathrm{eff}} = \max\!\bigl(1,\; \mathrm{round}(r \cdot s)\bigr)$$

capping `Strong` at 2 passes and clamping $\sigma \le 5.5$ (`4.2` for `Light`) below `900 px`, while leaving all `>= 900 px` restorations **bit-for-bit unchanged**.

### 5.4 191-Photo Regression Summary & Why We Refuse Aggressive Global Filtering

![THUP PureFrame v1.1 — 191-Photo Production Regression & Scale-Adaptive Guards](../assets/fig-01-pureframe-v11-191-benchmark.jpg)

| Corpus Subset | Count | Auto Triggered | Breakdown / Outcome |
| :--- | :---: | :---: | :--- |
| **Full-Size Archival Scans (`>= 900 px`)** | `111` | **`33` (`29.7%`)** | `31` Midtone Grain + `1` Dark-Shadow Chroma + `1` Upscaled JPEG Block; **`78` (`70.3%`) skipped bit-for-bit** |
| **Thumbnails & Small Crops (`< 900 px`)** | `80` | **`0` (`0.0%`)** | `100%` protected by resolution floor in `Auto`; explicit modes route through Scale-Adaptive Radius Guard |
| **Combined Production Corpus** | **`191`** | **`33`** | **`0 / 190` blind-spot false positives** · `0.3 ms` clean fast-path · `0` extra AI or storage calls |

**Why PureFrame stays conservative rather than filtering every photo**: Pre-filtering before 4K synthesis is a double-edged sword. Inspecting the borderline scans intentionally skipped just below threshold (`midStd15 = 3.1–3.6`) reveals weathered street signage typography, small-face group portraits, and fine-striped fabrics. Aggressively lowering thresholds to chase "cleaner" flat zones risks softening small faces (inducing generative identity drift), blurring historical lettering, and flattening delicate textiles. In archival restoration, **identity and detail fidelity always outrank smoothness**.

---

## 6. Production Integration

**THUP PureFrame v1.1** is enabled in `Auto` mode by default across all photo restoration pipelines at **[THUP.AI](https://thup.ai)**—preserving clean scans bit-for-bit while automatically protecting 4K/8K restorations of grainy archival film, dark high-ISO scenes, and heavily compressed upscaled JPEGs.

- **Try live**: [https://thup.ai](https://thup.ai)
- **Next Note**: [Note 02 — Edge-Native 2D FFT Spectral Descreening in 128 MB Isolates](./02-edge-2d-fft-spectral-descreening.md)
