<p align="center">
  <b>English</b> | <a href="README_TH.md">ภาษาไทย</a>
</p>

# Ark Image Gen

**A lightweight Windows AI image generation & enhancement studio — 100% free local Vulkan rendering (no CUDA or PyTorch required), 5-stage local face/upscale pipeline, Cloud BYOK, 6-tool AI Chat bridge, and a fair 30-day trial with a One-Time `v1.x` Offline License (all `v1.x` updates included, no subscription).**

- **Latest Release (Windows 64-bit):** [Download `ArkImageGen`](https://github.com/Nightlance-Official/ark-image-gen/releases/latest)
- **Official Website:** [nightlance.pages.dev](https://nightlance.pages.dev) · [Plugin Hub (`#plugins`)](https://nightlance.pages.dev/#plugins)
- **Purchase License Key / Official Page:** [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial)
- **Companion Desktop Apps:** [Noah Ark AI Chat (Free Hub)](https://github.com/Nightlance-Official/noah-ark-ai-chat) · [Noah Ark Code Studio](https://github.com/Nightlance-Official/noah-ark-code-studio) · [Nightlance Downloader Pro](https://github.com/Nightlance-Official/nightlance-downloader)

---

## Screenshots

<img width="2880" height="1704" alt="ark en1" src="https://github.com/user-attachments/assets/85b6be2b-df99-41d6-a550-91ac4569bd87" />

<img width="2880" height="1704" alt="ark en2" src="https://github.com/user-attachments/assets/700e9a5a-d2e6-41ec-b817-d3745f6d6530" />

<img width="2880" height="1704" alt="ark en3" src="https://github.com/user-attachments/assets/fb04542e-f10c-43e3-b81d-6d920989aee8" />

---

## Why Ark Image Gen?

- **Local Vulkan Engine (Zero CUDA / Zero PyTorch Bloat):** Render and edit images locally for free via `stable-diffusion.cpp` (Vulkan) across NVIDIA, AMD, and Intel Arc discrete GPUs or iGPUs—releasing **100% of GPU VRAM** immediately after each task finishes.
- **Fair 30-Day Trial & One-Time `v1.x` Offline License:** Use every studio feature and plugin tool free for 30 days. If unactivated after 30 days, the app switches cleanly to **Read-Only mode** so your gallery, prompts, and generated images stay completely accessible. Unlock `v1.x` with a one-time Ed25519 **`v1.x` offline key** (all `v1.x` updates included, no monthly subscription; reinstalling Windows on the same motherboard/CPU continues to accept your key).
- **Local + Custom Server + Cloud BYOK in One Studio:** Combine free local rendering, private Google Colab / custom servers, and your own Cloud API keys (**OpenAI, Google Gemini, OpenRouter**) with upfront cost estimation before Cloud calls.

---

## Key Features

### 1. Five Generation Backends in One Interface
- **Local Free Rendering (`Vulkan`):** Supports modern diffusion architectures (including **FLUX**, **Z-Image**, SDXL, and SD families), low-RAM execution mode, and built-in **`.safetensors` to `.gguf` conversion** so you can reuse existing local model files (such as models from ComfyUI) without redownloading.
- **Custom Server / Google Colab:** Connect any OpenAI-compatible Images API endpoint for remote GPU rendering (supporting up to 2K output and transparent PNG backgrounds).
- **Cloud API Providers (BYOK):** Direct support for **OpenAI**, **Google Gemini**, and **OpenRouter**—featuring multi-reference image inputs, transparent PNG generation, live generation previews (OpenAI), and pre-run cost estimates.

### 2. Five-Stage Local Enhancement Pipeline (RGBA Alpha Preserved)
Run stages automatically in sequence or apply individual enhancements afterward to any Local or Cloud image while preserving full **RGBA transparent backgrounds**:
1. **Base Generation / Image Edit:** Direct text-to-image, image-to-image, and multi-reference composition.
2. **Face Detailer:** Automated local facial detection and detail restoration.
3. **5-Angle ONNX Face Swap & Face Lock:** Lightweight local ONNX face swapping/locking across multiple head angles without installing heavy Python/PyTorch environments.
4. **Local `2x` / `4x` Upscaling (`ESRGAN`):** Crisp local super-resolution (such as `4x-UltraSharp`) for both newly rendered and imported images.
5. **2x2 Tiled Hires Refine:** High-resolution tiled detail refinement designed to stay within modest GPU/iGPU VRAM budgets.

### 3. Two Creative Workflows & 3-Zone Desktop Studio
- **Direct Studio Mode:** Type prompts, paste (`Ctrl+V`) or attach reference images, and configure aspect ratio, resolution, and transparent backgrounds directly.
- **Iterative Chat-Edit Mode:** Refine images conversationally across multiple turns via **Local Ollama** (free) or Cloud LLMs—automatically unloading local LLM VRAM before rendering on your GPU.
- **3-Zone Workspace UX:** Searchable history gallery with automatic folder **Relink** if files move, large central canvas with an interactive **Before / After** comparison slider, elapsed render timer, one-click clipboard copy, live **English | ไทย** UI switching, Pure Black (`OLED #000000`) & Light (`#f5f7fa`) themes, and adjustable `11–18 pt` font sizing.

### 4. Six-Command Plugin Bridge for Noah Ark AI Chat
Ark Image Gen works standalone and also includes a companion plugin bridge (`{app}\plugin\ArkImageGen_Plugin.zip`, also attached on Releases) for [Noah Ark AI Chat](https://github.com/Nightlance-Official/noah-ark-ai-chat):
- Inspect local model/upscaler/face-swap readiness and room image attachments.
- Trigger free local image generation, refinement, `2x`/`4x` upscaling, and ONNX face swapping directly from chat rooms with inline image previews.
- Optional Cloud/Custom Server generation tool (**disabled by default**, requires explicit per-run confirmation, and caps output at max 2 images per call to prevent accidental credit spend).

---

## Local Engine & Model Setup (Important — Not Bundled in Installer)

To keep the installer lightweight (~120 MB), easy to update, and able to reuse your existing model folders (such as `ComfyUI\models\`) without duplicate multi-GB downloads, **AI models and external CLI engines are not bundled inside the installer**:

- **Cloud API / Custom Server Mode:** Ready immediately after installation—just enter your API Key or endpoint URL in **Settings**.
- **Free Local Mode (`Vulkan` · `$0.00`) — 2 Quick Steps:**
  1. **Download the Rendering Engine (`stable-diffusion.cpp`):** Grab the latest official release from [leejet/stable-diffusion.cpp Releases](https://github.com/leejet/stable-diffusion.cpp/releases). We recommend **`win-vulkan-x64`** (works out-of-the-box on NVIDIA, AMD, Intel Arc, and iGPUs with zero CUDA setup; advanced NVIDIA RTX users may optionally choose `win-cuda12-x64` + `cudart` DLLs). Extract the zip and point **Settings -> Local (Vulkan)** to `sd-cli.exe` *(place `sd-server.exe` in the same folder to accelerate `2x2` Tiled Refine automatically)*.
  2. **Point to Your AI Models:** Download models from Hugging Face / Civitai or point directly to your existing ComfyUI folders:
     - **Single-File Models (`SDXL` / `Pony` / `Illustrious` / `SD 1.5`):** Place a single `.safetensors` or `.gguf` checkpoint in your Models folder.
     - **Multi-Component Models (`Z-Image` / `Anima` / `FLUX` / `Qwen-Image`):** Select your Diffusion model + `VAE` + Text Encoder (`LLM` / `CLIP` / `T5`) in Settings.
  - **Optional Local Add-Ons (Download only if needed):** `ESRGAN` upscaler weights (`.pth`), `ONNX` face detection/swap/restoration models (`det_10g.onnx`, `w600k_r50.onnx`, `hyperswap_1a_256.onnx` / `inswapper_128.onnx`, optional `xseg` / `GPEN`), and [Ollama](https://ollama.com/) for free local Chat-Edit prompt assistance.

---

## Installation, Quick Start & `v1.x` Offline Activation

1. Download the latest **`ArkImageGen_Setup`** installer from the [Releases page](https://github.com/Nightlance-Official/ark-image-gen/releases/latest) and run the setup wizard (no separate Python installation required).
   > **Note on Windows SmartScreen:** Because this is an independent desktop release without a paid EV code-signing certificate, Windows may display a blue *"Windows protected your PC"* prompt on first run. Click **More info** -> **Run anyway** to proceed.
2. **Start Your 30-Day Free Trial:** Launch **Ark Image Gen** to use all local and Cloud studio features immediately for 30 days.
3. **Connecting to Noah Ark AI Chat (Optional):** Open **Noah Ark AI Chat -> Settings -> Plugins -> Install Plugin (`.zip`)** and select `ArkImageGen_Plugin.zip` inside your installation's `plugin\` folder (or downloaded from Releases).
4. **Activating a `v1.x` Offline License (All `v1.x` Updates Included, No Subscription):**
   - Open **License Activation** in the app, copy your **Machine ID** (`AIG-XXXX-XXXX-XXXX`), and message [Nightlance Official (Facebook)](https://www.facebook.com/NightlanceOfficial) to purchase a one-time `v1.x` license key.
   - Paste your received key to unlock `v1.x` with no expiration (all `v1.x` updates included) **100% offline** (reinstalling Windows on the same hardware continues to work with your existing key).
5. **Updating to a newer version:** Install the new `Setup` package directly over your existing installation. Your license key, gallery history, model paths, and settings are preserved automatically. *(Note: Only re-install the companion `.zip` plugin if a release explicitly adds new plugin commands or parameters.)*

### System Requirements
- **OS:** Windows 10 / Windows 11 (64-bit)
- **GPU (for Local Rendering):** Vulkan-capable NVIDIA, AMD, or Intel Arc GPU / iGPU (Cloud & Custom Server modes work on any PC without local GPU load)
- **RAM:** 8 GB minimum (16 GB+ recommended for local FLUX / modern diffusion models)

---

## License & Open Source Notices

Ark Image Gen is proprietary commercial software offering a 30-day evaluation period and one-time per-machine **`v1.x` offline licensing** (all `v1.x` updates included, no subscription).

This application dynamically links to **Qt for Python (PySide6)** and **Qt6** libraries licensed under the **GNU Lesser General Public License v3.0 (LGPLv3)**. All Qt/PySide6 shared libraries (`.dll` / `.pyd`) remain separate, replaceable files inside the installation directory in compliance with LGPLv3 Section 4(d)(1). Third-party open-source notices (including `ONNX Runtime`, `OpenCV`, and Python dependencies) are included in `THIRD-PARTY-LICENSES.txt` inside the installation directory.

---

## Contact & Support

- **Official Website:** https://nightlance.pages.dev
- **License Purchase & Official Page:** https://www.facebook.com/NightlanceOfficial
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/Nightlance-Official/ark-image-gen/issues)
