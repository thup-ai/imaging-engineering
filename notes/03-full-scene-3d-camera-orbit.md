# Note 03: Decoupling Background Pixel-Lock Priors in Single-Image 3D Viewpoint Synthesis

[English](./03-full-scene-3d-camera-orbit.md) · [简体中文](./zh-CN/03-full-scene-3d-camera-orbit.md) · [Back to Index](../README.md)

## Abstract

Single-image 3D camera viewpoint synthesis using general-purpose multimodal diffusion editors frequently exhibits a characteristic failure mode: the foreground subject rotates to the target azimuth while the surrounding architectural background remains largely static—producing an unnatural "turntable" composition. Through nine rounds of controlled ablation across two distinct frontier diffusion architectures, we isolated the root cause to conflicting **layer-preservation priors** triggered by conventional editing terminology (notably `"frozen 3D scene"` and `"keep everything else unchanged"`), compounded by inverted 3D parallax sign conventions. Replacing static-editing framing with architecture-specific camera geometry compilation yields full-scene 3D architectural parallax and legible foreshortened lettering without LoRA adapters or explicit 3D mesh reconstruction.

![Single-image symmetrical 3D camera orbit triptych](../assets/fig-03-3d-triptych.jpg)

---

## 1. Failure Mode Analysis: The Background Pixel-Lock ("Turntable") Artifact

In naive viewpoint editing workflows, prompts often emphasize spatial invariance to stop the subject from deforming or spinning independently—for example:

- *"Everything in Image 1 is frozen in 3D space; nothing moves."*
- *"This is a photo to edit; maintain strict pixel fidelity and keep everything else as it is."*

Across controlled single-variable runs on a symmetrical classical museum hall (`0°` eye-level input, target `+45°` right orbit), we observed divergent behavior across model families:

![Controlled ablation: turntable background lock vs full-scene orbit](../assets/fig-03-turntable-vs-orbit.jpg)

1. **Layer-Preserving Editing Models (Model Family A)**: The model's training prior for localized image editing interprets `"frozen"`, `"nothing moves"`, `"photo to edit"`, and `"everything else stays as it is"` literally at the **2D pixel-layer level**. Consequently, the statue and marble pedestal rotate `+45°`, while ~98% of the vaulted ceiling, columns, gallery visitors, and window geometry remain locked to the original straight-on camera frustum (center panel above).
2. **Structured Instruction Models (Model Family B)**: Without explicit spatial ordering and negative orientation constraints, oblique camera moves frequently trigger **horizontal mirroring or left/right wall swaps** (placing original right-side windows onto the left wall to satisfy an oblique perspective cue).

---

## 2. Method: Signed 3D Parallax Decomposition & Family-Aware Geometry Compilation

Rather than maintaining a single monolithic prompt or fine-tuning task-specific LoRAs, our production viewpoint pipeline (**THUP 3D CAM**) separates **camera pose geometry** from **model-family instruction synthesis**:

### 2.1 Continuous Spherical Parameterization & Safety Bounds
User-controlled viewpoints are normalized into three continuous coordinates:
- **Azimuth** (`0°–359°`, mapped to signed symmetric angle `[-180°, +180°]` with a default `±90°` high-fidelity front-hemisphere guard to prevent hallucinated back-side geometry unless explicitly unlocked).
- **Elevation** (`-30°` low-angle to `+60°` high-angle three-point perspective).
- **Camera Distance** (`0.6×` close-up to `1.8×` wide-angle).

Azimuth space is partitioned into 10 directional zones (eliminating dead zones around subtle `±10°–20°` offsets) so parallax rules vary smoothly rather than snapping abruptly at `45°` boundaries.

### 2.2 Explicit 3D Parallax Sign Rules
When a camera orbits rightward around a centered subject (`+az°`, aiming back-left across the subject):
- Original **left-side environment** swings behind the subject into primary view.
- Original **distant rear vanishing point** shifts toward the **right** side of the frame (never left).
- Near **right-side foreground architecture** exits past the right frame border.
- Elevation shifts (`+el°` / `-el°`) couple vertical vanishing-point height and visible top/underside planes of the base and floor plane.

### 2.3 Architecture-Specific Compilation at Dispatch Time
Because multi-model failover can route a single user request across different model families, viewpoint instructions are compiled dynamically for the target model family immediately before dispatch:

| Target Architecture | Compilation Strategy | Key Constraint |
| :--- | :--- | :--- |
| **Model Family A** *(Layer-preserving prior)* | Concise full-scene re-shoot framing; explicitly forbids reusing the straight-on vanishing point. | **Zero pixel-lock tokens** (`frozen`, `nothing moves`, `photo to edit`, `keep everything else unchanged` strictly excluded). |
| **Model Family B** *(Structured instruction prior)* | Four-stage structured spatial specification (pose, ordered environment parallax steps, world-space invariants, hard negatives). | Explicit anti-mirroring and anti-turntable negative clauses to preserve physical left/right architecture. |

---

## 3. Controlled Evaluation

### 3.1 Single-Model Ablation (`+45° Azimuth / 0° Elevation`)
Using the identical underlying diffusion model and input photograph (`0°` reference), removing pixel-lock tokens and applying signed parallax compilation changed full-hall rotation from static-background failure (`~98%` locked hall) to coherent full-scene 3D orbit (right panel of Fig. 3.2)—while simultaneously cutting inference latency nearly in half (`112.7 s` → `54.5 s`, likely because the model no longer spends sampling capacity reconciling contradictory "rotate camera" vs. "freeze pixels" objectives).

### 3.2 Compound Elevation Cross-Model Stress Test (`-45° Azimuth / +30° Elevation`)
To verify three-point perspective and left/right spatial preservation under compound rotation + pitch, both compiled templates were evaluated at `-45°` azimuth and `+30°` elevated pitch:

![Cross-model compound elevation comparison at -45 deg azimuth and +30 deg pitch](../assets/fig-03-compound-elevation.jpg)

Both architectures preserve:
- **True three-point convergence** across ceiling coffers, tall arched windows, and marble floor tiles.
- **Physical room handedness** (arched windows remain strictly on the right wall; corridor colonnade recedes cleanly on the left).
- **Foreshortened surface typography** (`THUP.AI` bronze pedestal lettering remains crisp and geometrically consistent with the rotated marble plinth).

---

## 4. Production Integration

This viewpoint geometry engine powers the interactive 3D camera studio inside **[THUP.AI](https://thup.ai)**, paired with an on-demand interactive 3-track spherical rig (inspired by open-source multi-angle camera rig interfaces such as `ComfyUI-qwenmultiangle`) that renders live picture-in-picture frustum previews at 0% idle GPU overhead.

- **Try live**: [https://thup.ai](https://thup.ai)
- **Next Note**: [Note 04 — Breaking 1:1 Pixel-Grid Copy Inertia in High-Resolution Restoration](./04-grid-alignment-copy-inertia.md)
