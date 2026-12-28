# Note 06: Evaluating Archival Fidelity Across Multi-Model 4K Restoration Pipelines: Typography, Surface Patina, and Group Likeness

[English](./06-archival-fidelity-model-tradeoffs.md) · [简体中文](./zh-CN/06-archival-fidelity-model-tradeoffs.md) · [Back to Index](../README.md)

## Abstract

Synthetic image-generation leaderboards rarely capture what matters in archival photo restoration: whether a model preserves weathered historical typography without inventing strokes, maintains multi-subject facial identity across 10-person group portraits, and avoids repainting authentic patina into glossy synthetic surfaces. We present controlled 4K side-by-side evaluations across three frontier multimodal image-editing model profiles using identical restoration instructions on two demanding archival photographs, illustrating why **task-aware multi-model routing** outperforms relying on a single monolithic model.

![Controlled 4K archival typography and patina comparison across three model profiles](../assets/fig-06-archival-typography.jpg)

---

## 1. Evaluation Protocol

To isolate intrinsic model behavior rather than prompt variance, all three frontier model profiles received the **exact same input image and byte-identical restoration prompt** targeting 4K output:

- **Test Case A (Historical Typography & Architectural Patina)**: 1950s Taiwan street shop archive photograph containing rusted tin signage with traditional Chinese characters (`菸酒`, `食鹽`, `郵票代售處`, serial number `高佳商 07041`), weathered timber eaves, dark interior shadow detail, and three foreground subjects.
- **Test Case B (Dense Multi-Subject Group Portrait)**: 1970s 10-person outdoor family photograph (pre-descreened via 2D FFT per [Note 02](./02-edge-2d-fft-spectral-descreening.md)) evaluating simultaneous facial identity preservation, dental/eye clarity, and highlight roll-off on white cotton clothing.

---

## 2. Empirical Trade-Off Analysis

### 2.1 Historical Typography & Material Authenticity (Fig. 6.1)

| Dimension | Model Profile A *(Archival Primary)* | Model Profile B *(Soft Reconstruction)* | Model Profile C *(Heavy Re-Synthesis)* |
| :--- | :--- | :--- | :--- |
| **Traditional Typography** | Preserves weathered brush strokes & fine registration digits (`高佳商 07041`, `郵票代售處`) cleanly. | Introduces character stroke drift (`郵票` partially garbled) and softer edge acuity. | Renders crisp glyphs, but **repaints rusted vintage metal into a brand-new glossy green sign**, losing historical authenticity. |
| **Architectural Patina** | Retains aged stucco stains, timber grain, and natural shadow density. | Mild contrast flattening and turquoise color cast on scooter/metalwork. | Strong denoising/re-synthesis produces an overly polished, modernized aesthetic. |
| **Native 4K Detail Density** | Highest native pixel density across background wicker baskets & distant brickwork. | High pixel count but softer per-pixel micro-contrast. | Lower effective native output resolution; subtle smoothing of distant faces. |

### 2.2 Multi-Subject Group Portrait Likeness (Fig. 6.2)

![Controlled 4K 10-subject group portrait likeness comparison](../assets/fig-06-archival-group-faces.jpg)

Across 10 simultaneous faces under bright outdoor contrast:
- **Model Profile A** maintains natural 1970s photographic tonal roll-off across white shirts while keeping individual facial proportions, eyeglasses, and hair texture distinct across both foreground and rear subjects.
- **Model Profile B** clips skin and white-shirt highlights while softening eye/lip definition on smaller background faces.
- **Model Profile C** shifts toward a warmer modern color grade and applies subtle facial homogenization that slightly softens distinctive vintage likeness cues.

---

## 3. Architectural Implication: Task-Aware Multi-Model Routing

No single frontier image model dominates every editing task:
- **Archival restoration, weathered signage, and multi-face fidelity** favor high-resolution, patina-preserving models (**Profile A**) paired with deterministic pre-filters (**PureFrame** and **2D FFT**).
- **Heavy structural outpainting, creative object replacement, or fallback when one provider family hits latency spikes or false-positive safety blocks** benefits from cross-family failover with architecture-specific prompt compilation (as demonstrated for 3D camera orbit in [Note 03](./03-full-scene-3d-camera-orbit.md)) and hedged multi-route scheduling.

At **[THUP.AI](https://thup.ai)**, we evaluate every routing pool continuously on real archival stress cases through a 1:1 production simulation harness—routing each restoration or edit automatically to the model family best matched to its visual task while running deterministic DSP and streaming edge I/O ([`@thup-ai/edge-genai-image-io`](https://github.com/thup-ai/edge-genai-image-io)) cleanly inside 128 MB isolates.

---

- **Explore 50+ Real Archival Restorations**: [https://thup.ai/en/gallery](https://thup.ai/en/gallery)
- **Back to Repository Index**: [README.md](../README.md)
