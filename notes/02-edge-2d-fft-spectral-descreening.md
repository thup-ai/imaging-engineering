# Note 02: Edge-Native 2D FFT Spectral Descreening for Halftone and Embossed Paper Prints in 128 MB Isolates

[English](./02-edge-2d-fft-spectral-descreening.md) · [简体中文](./zh-CN/02-edge-2d-fft-spectral-descreening.md) · [Back to Index](../README.md)

## Abstract

Vintage 1960s–1980s family prints frequently exhibit periodic **embossed silk, honeycomb, or linen photo-paper textures** as well as mechanical **halftone printing screens**. Prompt-only descreening suffers from 1:1 pixel copy-lock ([Note 04](./04-grid-alignment-copy-inertia.md)), while pad-and-mask workarounds still leave faint residual grid echoes, incur framing drift, and increase inference latency. We built a deterministic, zero-dependency **pure-TypeScript 2D FFT detector and spectral notch filter** that executes inside a 128 MB Cloudflare Worker isolate (`<45 MB` peak RAM at `2048×2048`). By pairing **2D lattice twin-star verification** with **`R + iG` complex channel packing** (2 transforms for 3 RGB channels), pre-descreening eliminates embossed weave mathematically before single-image 4K restoration—achieving cleaner macro skin, exact 1:1 framing, and **28% lower end-to-end latency** (`70 s` vs. `97 s`).

![2D FFT log-magnitude spectrum and pre-AI descreening result on 1970s embossed silk paper](../assets/fig-02-fft-spectrum-dsp.jpg)

---

## 1. Limitations of Generative-Only Descreening

Even when copy-lock inertia is mitigated via `7%` padding and binary mask extraction, embossed silk-paper textures remain challenging for diffusion models alone:

- Regular diamond/honeycomb embossing spans the entire frequency band of skin pores, eyeglass frames, and fabric weave.
- Without pre-filtering, the generative model must simultaneously infer the periodic carrier lattice and reconstruct portrait micro-detail—often leaving subtle residual stippling in dark backgrounds and clothing (left panel of Fig. 2.2 below) while introducing minor border crops.
- Conversely, running heavy OpenCV/NumPy Python pipelines requires separate GPU/container infrastructure outside a serverless edge architecture.

---

## 2. Method: Pure-TS 2D Lattice Detection & Complex-Packed Spectral Notch

### 2.1 Fast 2D-Lattice Twin-Star Detection (~15–20 ms, ~2 MB RAM)
Running full-image 2D FFT on every upload would waste CPU on normal continuous-tone photographs. We first inspect a single Hann-windowed center tile (`512×512`, or `256×256` on smaller scans):

1. Compute centered log-magnitude spectrum $\log(1 + |F(u, v)|)$ and subtract a local separable box-mean background to obtain local peak prominence and standardized $z$-score.
2. Ignore near-DC frequencies and strict horizontal/vertical axes (`|fx| < 0.03` or `|fy| < 0.03`), focusing on off-axis frequencies $\sqrt{f_x^2 + f_y^2} \in [0.06, 0.48]$.
3. **2D Lattice Twin-Star Check**: A genuine halftone screen or embossed paper weave produces **paired harmonic stars**—every strong off-axis star at $(f_x, f_y)$ has a mirror-symmetric companion $(-f_x, f_y)$ or a $90^\circ$-orthogonal companion $(-f_y, f_x)$ (clearly visible in Fig. 2.1 left). Taking $z_{2\mathrm{D}} = \min(z(f_x, f_y), \max(z_{\mathrm{mirror}}, z_{90^\circ}))$ naturally rejects:
   - Smooth archival portraits and stochastic film grain (no narrowband spikes).
   - **1D periodic textures** such as striped shirts, wooden fences, blinds, and wall paneling (peaks along only one axis, zero twin-star companion).
   - Coarse low-frequency wallpaper patterns.

### 2.2 `R + iG` Complex Channel Packing (33% Compute & Memory Reduction)
A classic obstacle to running full-color `2048×2048` 2D FFT inside a 128 MB V8 isolate is running three separate complex forward + inverse transforms (for R, G, and B). Because our spectral notch mask $M(u, v)$ is **real-valued and even-symmetric** ($M(u, v) = M(-u, -v)$), its spatial-domain impulse response $m$ is purely real. By linearity of the Fourier transform:

$$\mathrm{IFFT}\big(M \cdot \mathrm{FFT}(R + i G)\big) = (m * R) + i\,(m * G)$$

We pack the **Red channel into the real buffer** and the **Green channel into the imaginary buffer**, recovering both filtered channels in a single 2D FFT + IFFT pair, followed by one real-input pass for Blue:
- **3 RGB channels require only 2 forward + 2 inverse 2D FFTs**.
- Input images are reflect-padded to powers of two (capped at `2048×2048`), keeping peak Worker heap **`< 45 MB`**.
- Fewer than **1%** of frequency bins are notched (strictly around the verified lattice harmonic spikes), preserving eyes, eyeglasses, hair, and clothing seams at exact 1:1 geometry.

---

## 3. Controlled 4K Evaluation

On a heavily embossed 1970s silk-paper family portrait (`backyard-reunion-1975`), we compared our prior best generative-only descreen pipeline (`7%` padding + binary mask + explicit descreen prompt) against **2D FFT pre-descreening + plain single-image 4K restoration** on the identical model endpoint:

![4K macro comparison: 7% pad+mask (97s) vs 2D FFT pre-descreen + single-image 4K (70s)](../assets/fig-02-fft-vs-pad-4k.jpg)

| Metric | 7% Pad + Binary Mask + Descreen Prompt | Pure-TS 2D FFT Pre-Descreen + Single-Image 4K |
| :--- | :--- | :--- |
| Residual embossed weave (macro inspection) | Faint periodic grid echo in foliage, faces & dark shirts | **Eliminated cleanly** into continuous photographic grain |
| Framing geometry | Minor border expansion / crop drift | **Exact 1:1 framing preservation** |
| End-to-end 4K inference latency | `97 s` | **`70 s` (-28%)** |
| Edge Worker peak memory | `< 20 MB` | **`< 45 MB`** (safe within 128 MB isolate) |

Combining classic Fourier signal processing with generative restoration directly outperforms prompt engineering alone: removing the periodic carrier mathematically frees the generative model to focus purely on optical sharpness, color accuracy, and facial detail.

---

## 4. Production Integration

Deterministic 2D FFT lattice detection and spectral descreening run automatically at the edge inside **[THUP.AI](https://thup.ai)** ahead of **THUP PureFrame** ([Note 01](./01-pureframe-guided-grain-suppression.md)), ensuring zero interference between periodic paper patterns and stochastic grain estimation.

- **Try live**: [https://thup.ai](https://thup.ai)
- **Next Note**: [Note 03 — Decoupling Background Pixel-Lock Priors in Single-Image 3D Viewpoint Synthesis](./03-full-scene-3d-camera-orbit.md)
