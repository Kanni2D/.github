<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/banner-dark.png?v=2" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/banner-light.png?v=2" />
  <img src="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/banner-dark.png?v=2" width="100%" alt="Kanni2D — 2D Rigging, Deformation, Physics3 & Animation Studio" />
</picture>

<br/>

[![Website](https://img.shields.io/badge/Website-kanni2d.com-FF6B2B?style=for-the-badge)](https://kanni2d.com/)
[![Rust 2024](https://img.shields.io/badge/Built%20with-Rust%202024%20%C2%B7%20wgpu-3D87E8?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Cubism Compat](https://img.shields.io/badge/Format%20Standard-Cubism%203.0%E2%80%935.3-10B981?style=for-the-badge)](#supported-formats)
[![Platforms](https://img.shields.io/badge/Platforms-Win%20%C2%B7%20macOS%20%C2%B7%20Linux%20%C2%B7%20Android-8B5CF6?style=for-the-badge)](#platforms--ecosystem)

<br/>

<img src="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/newlyk_live.gif" width="380" alt="Kanni2D Live Physics3 & Deformation Engine" />

*Layered 2D artwork rigged and evaluated natively in **Kanni2D** — hierarchical Warp &amp; Rotation Deformers, 11 Glue seams, 88 BlendShapes, 30 real-time Physics3 pendulum chains, and Lanczos3 Texture Atlases rendered on `wgpu`.*

</div>

---

## About Kanni2D

**Kanni2D** builds a next-generation, clean-room **Rust** ecosystem for **2D rigging, deformation, physics simulation, timeline animation, live VTuber tracking, and interactive Desktop Pets** — engineered for full interoperability with **Live2D Cubism 3.0–5.3** (`.cmo3`, `.can3`, `.cmp3`, `.cabr`, `.moc3`) and **VTube Studio**.

- **Zero external runtime dependencies** — no Java Runtime, no proprietary DLLs/JARs; ships as fast native binaries on **Windows, macOS, Linux, and Android**.
- **Bit-accurate clean-room runtime** — continuously verified against differential frame oracles across `.moc3` v1–v6 (Cubism SDK 3.0–5.3), including 90 blend-mode combinations, nested offscreen buffers, clipping/inverted masks, Glue weights, BlendShape constraints, and GPU ArtPaths.
- **Complete studio workflow** — PSD/PSB import & rig-preserving re-import, Mesh Edit & Auto-Mesh, Bicubic Warp & Rotation Deformers, Dope Sheet & Graph Editor, MotionSync lip-sync, AI auto-rigging (`tract-onnx`), VTube Studio API, and per-pixel transparent Always-on-Top Desktop Pet mode.

---

## Editions: Community vs. Pro

| Capability | **Kanni2D Community** | **Kanni2D Pro** |
|---|---|---|
| Source & License | **Open-Source** (`MIT / Apache-2.0`) · Free | **Closed-Source** · Commercial Binary Release |
| Activation | None required | License Key / Account / 42-Day Trial / Offline `.klic` / Floating |
| Texture Atlas | 1 page, up to `2048×2048 px` | **Unlimited pages, up to `16384×16384 px`** |
| Parts / ArtMeshes / Deformers | `50` / `100` / `50 Warp + 20 Rot` | **Unlimited** |
| Parameters & Keyforms | `30` params, `3` keys/param | **Unlimited** |
| BlendShapes & Weight Constraints | — | **Full Support** |
| Form Animation & MotionSync3 | — | **Included** |
| AI Auto-Deformer & Auto-Face | — | **Included** |
| Video, GIF & PNG Sequence Export | Still PNG (`≤ 1280×720`) | **Full Video / GIF / Sequence Export** |

---

## Official Kanni2D SDK Ecosystem (19 Repositories)

All Kanni2D SDKs share a single deterministic clean-room Rust evaluation core ([`KanniCoreSDK`](https://github.com/Kanni2D/KanniCoreSDK)) compiled to **C99/C++17 ABI**, **WebAssembly**, and **JNI**:

| Category | Repositories |
|---|---|
| **Core & Format Specs** | [`KanniCoreSDK`](https://github.com/Kanni2D/KanniCoreSDK) (Rust → C ABI / WASM / JNI) · [`KanniSpecs`](https://github.com/Kanni2D/KanniSpecs) (Format Specs, JSON Schemas & Validator) |
| **Web & Cocos (TypeScript)** | [`KanniWebFramework`](https://github.com/Kanni2D/KanniWebFramework) · [`KanniWebSamples`](https://github.com/Kanni2D/KanniWebSamples) · [`KanniWebMotionSyncComponents`](https://github.com/Kanni2D/KanniWebMotionSyncComponents) · [`KanniCocosCreatorComponents`](https://github.com/Kanni2D/KanniCocosCreatorComponents) |
| **Native C++ (CMake)** | [`KanniNativeFramework`](https://github.com/Kanni2D/KanniNativeFramework) · [`KanniNativeSamples`](https://github.com/Kanni2D/KanniNativeSamples) · [`KanniNativeMotionSyncComponents`](https://github.com/Kanni2D/KanniNativeMotionSyncComponents) |
| **Unity & Unreal Engine 5** | [`KanniUnityComponents`](https://github.com/Kanni2D/KanniUnityComponents) (`com.kanni2d.sdk`) · [`KanniUnityMotionSyncComponents`](https://github.com/Kanni2D/KanniUnityMotionSyncComponents) · [`KanniUnrealEngineComponents`](https://github.com/Kanni2D/KanniUnrealEngineComponents) (`Kanni2D.uplugin`) |
| **Java / Kotlin / Android** | [`KanniJavaFramework`](https://github.com/Kanni2D/KanniJavaFramework) · [`KanniJavaSamples`](https://github.com/Kanni2D/KanniJavaSamples) · [`KanniAndroidLiveWallpaper`](https://github.com/Kanni2D/KanniAndroidLiveWallpaper) |
| **Live VTuber APIs & Tools** | [`KanniLivePluginAPI`](https://github.com/Kanni2D/KanniLivePluginAPI) · [`KanniLiveScriptAPI`](https://github.com/Kanni2D/KanniLiveScriptAPI) · [`KanniViewer`](https://github.com/Kanni2D/KanniViewer) · [`KanniPhotographyApp`](https://github.com/Kanni2D/KanniPhotographyApp) |

---

## Platforms & Ecosystem

| Component | Description | Platforms |
|---|---|---|
| **Kanni2D Editor** | Full 4-workspace 2D rigging & animation studio (`Modeling`, `Animation`, `Form Animation`, `Tracking`) with 1:1 Cubism palette ergonomics and Studio Light / Dark themes | Windows · macOS · Linux · Android |
| **Kanni2D Core & Render** | Safe Rust runtime (`kanni-math`, `kanni-formats`, `kanni-core`, `kanni-anim`, `kanni-render`) with `wgpu` / WGSL rendering and CLI pipeline (`kanni-cli`) | Cross-platform Rust (`2024` Edition) |
| **Kanni2D AI** | Pure-Rust ONNX inference (`kanni-ai` / `tract-onnx`) for automatic deformer classification, face XY / 4-corner synthesis, and 478-point webcam face tracking | CPU / Cross-platform |
| **Kanni2D Pet** | Standalone transparent Always-on-Top Desktop Pet & Android floating overlay with live Physics3, breathing, cursor gaze, and interactive gestures | Windows · macOS · Linux · Android |

---

## Studio Interface Showcase

<div align="center">
  <img src="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/editor_modeling_light.png" width="100%" alt="Kanni2D Studio Light Modeling Workspace" />
</div>

<table>
<tr>
<td width="50%">
<b>Studio Dark — Modeling Workspace</b><br/>
<img src="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/editor_dark_pro.png" width="100%" alt="Kanni2D Studio Dark Modeling" />
</td>
<td width="50%">
<b>Animation — Dope Sheet &amp; Graph Editor</b><br/>
<img src="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/editor_dark_anim.png" width="100%" alt="Kanni2D Animation Workspace" />
</td>
</tr>
<tr>
<td width="50%">
<b>Texture Atlas Editor (<code>1024px – 16384px</code>)</b><br/>
<img src="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/editor_atlas_uv.png" width="100%" alt="Kanni2D Texture Atlas Editor" />
</td>
<td width="50%">
<b>Physics3 Pendulums &amp; Live Tracking</b><br/>
<img src="https://raw.githubusercontent.com/Kanni2D/.github/main/assets/editor_physics.png" width="100%" alt="Kanni2D Physics3 Editor" />
</td>
</tr>
</table>

---

## Supported Formats

| Category | Formats |
|---|---|
| **Authoring Projects** | `.cmo3` (Model), `.can3` (Animation), `.cmp3` (Part Template), `.cabr` (ArtPath Brush) |
| **Runtime Models & Rigs** | `.moc3` (v3.0–v5.3 / v1–v6), `.model3.json`, `.cdi3.json`, `.physics3.json`, `.pose3.json`, `.exp3.json`, `.motion3.json`, `.mtn`, `.motionsync3.json`, `.userdata3.json` |
| **Artwork & Streaming** | `.psd` / `.psb` (8/16-bit layered import & re-import), `.vtube.json` (VTube Studio), PNG / GIF / Sprite Sheets |

---

<div align="center">

[**kanni2d.com**](https://kanni2d.com/) · [**Security Policy**](https://github.com/Kanni2D/.github/blob/main/SECURITY.md) · [**Contributing**](https://github.com/Kanni2D/.github/blob/main/CONTRIBUTING.md) · [**Code of Conduct**](https://github.com/Kanni2D/.github/blob/main/CODE_OF_CONDUCT.md)

<sub>Kanni2D is an independent clean-room project and is not affiliated with or endorsed by Live2D Inc.</sub>

</div>
