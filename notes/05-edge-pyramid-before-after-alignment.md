# Note 05: Color-Invariant Sub-Pixel Registration for Generative Before/After Comparison via Sobel Edge Pyramids

[English](./05-edge-pyramid-before-after-alignment.md) · [简体中文](./zh-CN/05-edge-pyramid-before-after-alignment.md) · [Back to Index](../README.md)

## Abstract

Before/after comparison sliders are the primary quality inspection interface in AI photo restoration. However, generative image endpoints routinely snap outputs to discrete native aspect ratios or introduce slight translations and anisotropic stretches (`1–5%`), causing split-screen comparisons to visibly jump across the divider. We describe the zero-dependency, browser-native registration kernel used in production at **THUP.AI**—now open-sourced under MIT as **[`@thup-ai/before-after-align`](https://github.com/thup-ai/before-after-align)**—which aligns monochrome-to-color restored images to within `~1 px` in `~100–200 ms` inside a Web Worker with zero server compute.

![Sub-pixel alignment verification: interleaved bands and 50/50 center-seam face split](../assets/fig-05-subpixel-alignment.jpg)

---

## 1. Failure Mode: Why Standard Sliders Jump on Generative Outputs

Standard comparison slider components (`img-comparison-slider`, `react-compare-slider`, etc.) render two stacked images fitted identically into the viewport box. When comparing an original archival scan against a generative restoration:

1. **Discrete Aspect-Ratio Quantization**: Many image APIs support only 10–14 fixed ratios (e.g., `3:2`, `4:3`, `16:9`, `21:9`). A `1.56:1` scan returned at `1.49:1` exhibits both horizontal compression and vertical elongation (~3.6% anisotropic stretch); naive `object-fit: contain` leaves double-edge ghosting across faces.
2. **Intensity & Color Non-Invariance**: Restoring a faded sepia or monochrome photograph into full daylight color completely alters pixel RGB values and luminance histograms, breaking pixel-difference (MSE/SAD) alignment methods.

---

## 2. Method: Sobel Edge-Magnitude Pyramids + Residual Scale Debiasing

The registration kernel operates solely on normalized grayscale edge structures so colorization, exposure recovery, and stain removal do not disturb correlation peaks:

1. **Structural Feature Extraction**: Convert RGBA buffers to Rec.709 luminance (compositing alpha over white), apply 3×3 smoothing to damp film grain, and extract Sobel gradient magnitude $\sqrt{G_x^2 + G_y^2}$.
2. **Coarse Pyramid Initialization**: Build multi-resolution image pyramids down to `48 px` minimum edge. Evaluate Normalized Cross-Correlation (NCC) across scale `0.6×–1.6×` and translation `±40%`, retaining the top 4 spatially diverse seeds.
3. **Coarse-to-Fine Anisotropic Refinement**: Across each pyramid level up to `1024 px`, pattern search optimizes `x`, `y`, independent `width`/`height` scale, and isotropic zoom down to a `0.25 px` step size.
4. **Scale-Matched Residual Pass**: When `original` and `result` have different scales, their Sobel edges have slightly different stroke widths, biasing direct scale estimates by `~0.3%`. Resampling `result` into `original` coordinates via the current estimate and running up to 3 residual edge-correlation passes removes this bias and converges to `< 1.5 px` corner error.
5. **Confidence & Identity Gating**: Outputs with `NCC < 0.35` or `< 60%` overlap return `confident: false` so callers safely fall back to `containPlacement`. Near-unity alignments (`|dx|, |dy| < 0.0015`, `|dw|, |dh| < 0.003`) snap cleanly to exact identity to avoid unnecessary sub-pixel browser resampling blur.

---

## 3. Visual Verification

Below is a full-resolution `50/50` split verification across a 4K B&W-to-color restoration from the Library of Congress FSA/OWI archive—notice the continuous horizontal porch steps, eyeglass frames, and striped socks across the exact vertical center seam:

![4K archival restoration 50/50 sub-pixel seam verification](../assets/fig-05-4k-seam-split.jpg)

---

## 4. Open-Source Release & Production Integration

This algorithm has zero DOM dependencies and zero npm runtime dependencies. It is published under the MIT License for direct use with any before/after comparison UI:

- **Open-Source Package**: **[`github.com/thup-ai/before-after-align`](https://github.com/thup-ai/before-after-align)**
- **Live Interactive Workspace**: **[https://thup.ai](https://thup.ai)**
- **Next Note**: [Note 06 — Evaluating Archival Fidelity Across Multi-Model 4K Restoration Pipelines](./06-archival-fidelity-model-tradeoffs.md)
