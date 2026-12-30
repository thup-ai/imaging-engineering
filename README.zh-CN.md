<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/thup-hero-banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/thup-hero-banner-light.svg" />
    <img alt="THUP.AI — 影像工程技术笔记" src="./assets/thup-hero-banner-light.svg" width="100%" />
  </picture>
</p>

# THUP.AI 影像工程技术笔记

**来自 [THUP.AI](https://thup.ai) 档案级 4K/8K 老照片修复与单图 3D 视角合成生产管线的失效模式分析、确定性图像 DSP 算法与控制变量实测。**

[English](./README.md) · [简体中文](./README.zh-CN.md) · [在线体验 THUP.AI](https://thup.ai) · [修复案例馆](https://thup.ai/zh/gallery)

![THUP PureFrame — 1950 母婴老照片 1:1 4K 对比（平区异常纹理能量 -56.9%）](./assets/fig-01-pureframe-newborn-1950.jpg)

---

## 概述

将生成式图像 API 真正落地到档案级老照片修复与高精度视觉编辑时，会频繁遇到合成测试集极少暴露的系统性画质缺陷：

- 含粗银盐颗粒或高感暗部噪点的老照片直出 4K/8K 放大时，高频随机噪点会被连片放大成**蠕虫纹 / 迷宫纹**；而简单降分辨率预缩图又会抹掉细小五官与动物瞳孔（**技术笔记 01 — THUP PureFrame**）；
- 丝绸纹/蜂窝纹压纹相纸仅靠提示词难以去净，在进 AI 前采用确定性 **二维 FFT 频域陷波** 可同时实现严格 1:1 零构图飘移与更低推理耗时（**技术笔记 02**）；
- 在单图 3D 视角合成中，常规提示词极易导致前景主体像放在转盘上独自旋转，而背景大厅 98% 像素锁死（**背景像素锁定 / 转盘伪影**，**技术笔记 03**）；
- 无黑边满幅照片按 1:1 像素网格直传时，模型容易落入**像素网格直抄惯性**，将跨眼白划痕与印刷半色调网点原样复刻进输出（**技术笔记 04**）；
- 生成式输出的比例吸附与微小重排会导致前后对比滑块出现跳动重影，需要**色彩无关的亚像素边缘配准**（**技术笔记 05**）；
- 不同 4K 图像编辑模型在历史文字、岁月包浆与多人脸一致性上取舍迥异，需要**任务感知多模型路由**（**技术笔记 06**）。

本仓库按算法与工程含金量排布了 6 篇面向影像与工程从业者的实测技术笔记，所有结论均基于公有领域/CC0/CC-BY 馆藏原片的 1:1 局部对照与量化指标。

---

## 技术笔记目录

| 编号 | 专题 | 核心工程结论 | English | 简体中文 |
| :---: | :--- | :--- | :---: | :---: |
| **01** | **THUP PureFrame (v1.1)：4K 生成式放大蠕虫纹的抑制方法** | 缩放前原生像素门控（**v1.1** 新增暗部 Cb/Cr 彩噪与 `4×`+`8×8` 低码率放大 JPEG 块斑双补盲、`< 900 px` 小脸尺度自适应半径守卫，191 张档案图回归 **0/190 误触**）+ 纯 TS **4.2 MP 因果光环分带 $O(N)$ 引导滤波**（峰值 `<= 52 MB`、`0.0 px` 零接缝），5 张重颗粒档案 4K 平区高频下降 **18%–57%**（脸颊蠕虫频段 FFT **-65%**、4K 体积缩减 **4%–25%**）。 | [Read](./notes/01-pureframe-guided-grain-suppression.md) | [阅读](./notes/zh-CN/01-pureframe-guided-grain-suppression.md) |
| **02** | **128 MB 边缘隔离环境下的纯 TS 二维 FFT 频域去网点** | 2D 晶格双星检测（~15 ms）+ `R + iG` 复数通道打包（3 通道仅需 2 次 FFT，2048 px 峰值 <45 MB），在丝绸压纹相纸上显著优于留白蒙版去网点，零构图偏移且耗时降低 **28%**（70 s vs. 97 s）。 | [Read](./notes/02-edge-2d-fft-spectral-descreening.md) | [阅读](./notes/zh-CN/02-edge-2d-fft-spectral-descreening.md) |
| **03** | **单图 3D 视角合成中的背景像素锁定先验解耦** | 移除锁像素表述并按模型家族动态编译带符号 3D 视差几何，使同一扩散模型从“仅雕像旋转、大厅静止”跃升为完整建筑空间联动环绕。 | [Read](./notes/03-full-scene-3d-camera-orbit.md) | [阅读](./notes/zh-CN/03-full-scene-3d-camera-orbit.md) |
| **04** | **打破高分辨率图生图修复中的 1:1 像素网格直抄惯性** | 同模型同提示词对照实验证明：通过临时中性灰留白 + 二值蒙版打破 1:1 像素对齐，可彻底消除残留的跨眼白划痕与旧报纸半色调白点。 | [Read](./notes/04-grid-alignment-copy-inertia.md) | [阅读](./notes/zh-CN/04-grid-alignment-copy-inertia.md) |
| **05** | **面向生成式修复对比的色彩无关 Sobel 边缘金字塔配准** | 浏览器 Web Worker 纯 TS 边缘梯度金字塔 + 独立 XY 缩放细化 + NCC，可在黑白转彩色的剧烈亮度变化下约 150 ms 收敛至 ~1 px 精度。 | [Read](./notes/05-edge-pyramid-before-after-alignment.md) | [阅读](./notes/zh-CN/05-edge-pyramid-before-after-alignment.md) |
| **06** | **多模型 4K 档案级修复管线的保真度权衡评估** | 基于 1950 年代锈蚀繁体招牌与 10 人群像的 4K 同词对照，量化对比材质包浆保留、历史文字还原与群像保真度差异，说明任务感知路由的必要性。 | [Read](./notes/06-archival-fidelity-model-tradeoffs.md) | [阅读](./notes/zh-CN/06-archival-fidelity-model-tradeoffs.md) |

---

## 核心视觉实测精选

### 1. THUP PureFrame (v1.1)：1880s 肖像卡去斑（-56.2%）、暗部彩噪补盲与 191 图实测分布（[技术笔记 01](./notes/zh-CN/01-pureframe-guided-grain-suppression.md)）
![THUP PureFrame — 1880s 馆藏肖像卡 1:1 4K 对比](./assets/fig-01-pureframe-cabinet-1880s.jpg)

![PureFrame 四联 1:1 4K 眼神与针织细节对照](./assets/fig-01-pureframe-eyes-4way.jpg)

![THUP PureFrame v1.1 — 2005 烛光暗部彩噪补盲守卫 1:1 对照](./assets/fig-01-pureframe-v11-dark-chroma.jpg)

![THUP PureFrame v1.1 — 191 张生产档案图回归分布与尺度自适应守卫](./assets/fig-01-pureframe-v11-191-benchmark.jpg)

### 2. 纯 TS 2D FFT 频域去网点 vs. 留白蒙版提示词（[技术笔记 02](./notes/zh-CN/02-edge-2d-fft-spectral-descreening.md)）
![2D FFT 预处理单图 4K vs 7% 留白蒙版对比](./assets/fig-02-fft-vs-pad-4k.jpg)

### 3. 背景像素锁定翻车对照 vs. 整场 3D 摄像机环绕（[技术笔记 03](./notes/zh-CN/03-full-scene-3d-camera-orbit.md)）
![3D 摄像机转盘效应翻车 vs 全场景环绕修复](./assets/fig-03-turntable-vs-orbit.jpg)

### 4. 同模型同提示词打破 1:1 像素网格直抄惯性（[技术笔记 04](./notes/zh-CN/04-grid-alignment-copy-inertia.md)）
![1:1 直传 vs 7% 留白蒙版消除跨眼白划痕](./assets/fig-04-copy-lock-scratches.jpg)

---

## 开源主力仓库与内置引擎（MIT）

从上述生产管线中抽离的全部零依赖纯 TypeScript 基础引擎与 MCP 助手，统一集成在主力仓库 **[`thup-ai/thup-mcp`](https://github.com/thup-ai/thup-mcp)**（`@thup-ai/mcp`）：

- **[`@thup-ai/mcp`](https://github.com/thup-ai/thup-mcp)** — 面向 AGY / Claude Code / Cursor / Codex / DSH 的交互式老照片修复助手与 Agent Skill（完全免费宿主内置模式 + 前后滑动对比 + 可选 2K/4K 云端管线）。
- **`@thup-ai/mcp/spot-heal`** — 纯 TS 4K 污点修复画笔与仿制图章引擎（Telea FMM + Criminisi + 红黑 SOR 泊松融合，4K 下约 40 ms）。
- **`@thup-ai/mcp/align`** — 面向 AI 修图对比滑块的色彩无关亚像素边缘配准内核。
- **`@thup-ai/mcp/edge-io`** — 128 MB 边缘 Worker 零 OOM 流式提取 64 MB Base64 JSON 图像（支持自动丢弃 Gemini 思考草稿）与 <300 KB 4K PNG 蒙版流式互转。

---

## 创作者与媒体素材授权（CC BY 4.0）

欢迎视频博主、技术作者、评测媒体直接引用与二次剪辑 [`assets/`](./assets/) 下的 1:1 4K 对比图（**允许用于商业变现内容**），按 [CC BY 4.0](./LICENSE) 署名 **THUP.AI** 并附上 `https://thup.ai` 即可，无需额外申请授权。

## 样片授权与许可

本仓库所有历史测试样片均来自可核验的公有领域、CC0 1.0 或 CC BY 2.0 馆藏档案，或为 THUP.AI 原创测试渲染图，完整来源署名见 [ATTRIBUTIONS.md](./ATTRIBUTIONS.md)。

文档与配图采用 [CC BY 4.0](./LICENSE) 许可协议。欢迎访问 **[https://thup.ai](https://thup.ai)** 在线体验完整生产管线。
