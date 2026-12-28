# Note 04: Breaking 1:1 Pixel-Grid Copy Inertia in High-Resolution Image-to-Image Restoration

[English](./04-grid-alignment-copy-inertia.md) · [简体中文](./zh-CN/04-grid-alignment-copy-inertia.md) · [Back to Index](../README.md)

## Abstract

A perplexing failure mode in high-resolution image-to-image restoration occurs when a model that cleanly removes dust and scratches on bordered scans suddenly **copies blatant micro-defects (1–2 px scratches, white emulsion cracks, and halftone print dots) straight through** on full-bleed photographs—even under aggressive defect-removal prompts. Controlled single-variable experiments identify this behavior as **1:1 pixel-grid copy inertia**: when input and output coordinate grids align 1:1 without geometric resampling, high-resolution diffusion priors fall into a strong local identity-copy shortcut. Breaking grid alignment via temporary neutral border padding (`7%` per side) paired with a zero-WASM binary selection mask eliminates persistent cross-eye scratches and halftone pinholes under the exact same model and prompt.

![Controlled 1:1 macro ablation: direct full-bleed input vs grid-decoupled 7% pad and mask](../assets/fig-04-copy-lock-scratches.jpg)

---

## 1. Failure Mode Observation

During quality verification of 2K/4K archival restorations, we observed an unexpected asymmetry on the exact same diffusion endpoint and prompt:

- **Bordered Scans (with black negative rebate or album margin)**: Extracting and straightening the inner photo automatically cleared 7 out of 7 target defects—including tiny dark fibers on dark woodwork, dust specks on eyeglass lenses, and white emulsion chips.
- **Full-Bleed Borderless Scans (exact 1:1 pixel alignment)**: Feeding a clean-cropped photograph at native 1:1 alignment caused:
  1. A bright white horizontal scratch running directly across a subject's eyes to remain clearly visible after restoration (center column, top row above).
  2. Multiple `1–2 px` diagonal emulsion hairlines across out-of-focus cobblestones to persist verbatim (center column, bottom row above).
  3. Coarse halftone print screens on vintage newspaper scans to survive as peppered white pinholes (center panel below).

Iterating on prompt wording alone yielded negligible improvement—strongly indicating an **input-geometry conditioning mechanism** rather than a semantic instruction gap.

---

## 2. Mechanism & Controlled Ablation

High-resolution image-editing models are trained heavily on localized edit pairs where preserving unedited pixels at identical `(x, y)` coordinates is rewarded. When a full-bleed image enters the model with identical input/output aspect ratio and zero spatial transformation, attention/skip pathways anchor strongly to exact input pixel coordinates, causing fine linear scratches and repeating dot grids to bleed straight through as high-frequency "preserved texture."

### Controlled Single-Variable Test
Holding the **model endpoint, resolution tier, and restoration prompt completely identical**, we changed only the input geometry:

- **Control (1:1 Direct Full-Bleed)**: Single unpadded photograph.
- **Treatment (Grid-Decoupled Input)**: Add a temporary `7%` neutral light-gray outer margin (`RGB(218, 214, 206)`) around the photograph plus an aligned binary selection mask (generated in `<128 KB` RAM via scanline rasterization, open-sourced in [`@thup-ai/edge-genai-image-io`](https://github.com/thup-ai/edge-genai-image-io)), instructing the model to extract only the white-masked photograph cleanly to full frame.

| Defect Region | 1:1 Direct Input (Control) | Grid-Decoupled 7% Pad + Binary Mask |
| :--- | :--- | :--- |
| Large left-margin emulsion tear | Removed | Removed |
| Horizontal white scratch across eyes | **Persists** (clearly visible across lids & hair) | **100% eliminated** (natural eyelids, zero waxy smoothing) |
| Diagonal 1–2 px cobblestone hairlines | **Persists** across out-of-focus ground plane | **Cleared** cleanly across ground & background |
| Newspaper halftone dot screen & pinholes | **Persists** (white stipple across suits & faces) | **Cleared** into continuous photographic tone |

![Newspaper halftone copy-lock ablation](../assets/fig-04-copy-lock-halftone.jpg)

---

## 3. Production Guardrails & Trade-Offs

While temporary border padding + binary mask extraction effectively breaks pixel-grid copy inertia, blind application introduces subtle failure modes that must be guarded in production:

1. **Aspect-Ratio Native-Gap Guard (`<= 4%` log-ratio tolerance)**: If the source photo's aspect ratio deviates more than 4% from the target model's native aspect-ratio table (e.g., `2:1` panoramic strips), forcing mask extraction risks unwanted edge cropping. In those cases, the pipeline falls back cleanly to single-image mode or pre-cropped homography extraction.
2. **EXIF Orientation Alignment**: Storing binary masks in displayed orientation against an unrotated EXIF-flagged source (`Orientation 2–8`) causes `90°`/mirrored mask misalignment. We parse container EXIF headers without pixel decoding and map normalized polygon coordinates directly into stored pixel space before rasterizing the mask.
3. **Framing Drift vs. Spectral Descreening**: On subtle full-bleed photos whose sky/background tone closely matches the neutral padding color, mask extraction can occasionally expand borders by `3–5%`. For **periodic halftone and embossed paper prints**, we therefore upgraded our primary path to deterministic **2D FFT spectral pre-descreening** ([Note 02](./02-edge-2d-fft-spectral-descreening.md)), reserving mask extraction for perspective photo extraction and non-periodic copy-locked cases.

---

## 4. Production Integration

Grid-decoupled mask extraction, EXIF-aware coordinate mapping, and aspect-ratio safety guards run automatically inside **[THUP.AI](https://thup.ai)**'s photo extraction and restoration worker. The zero-WASM binary mask rasterizer used in this pipeline is open-sourced under MIT at [`@thup-ai/edge-genai-image-io`](https://github.com/thup-ai/edge-genai-image-io).

- **Try live**: [https://thup.ai](https://thup.ai)
- **Next Note**: [Note 05 — Color-Invariant Sub-Pixel Registration for Before/After Comparison](./05-edge-pyramid-before-after-alignment.md)
