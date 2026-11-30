# 🎞️ Frame Interpolation (FILM & RIFE) in Google Colab

This repository provides a streamlined, automated Google Colab notebook for AI video frame interpolation using **FILM** and **RIFE (v4.25 & v4.26)** models. Powered by a ComfyUI backend, it lets you boost video frame rates up to **16x** for smoother playback or create buttery-smooth slow-motion videos while preserving your original audio—completely free on a Google Colab T4 GPU.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=eMvU_WR--zY)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1dvLO9cv3tnL-gWRSWOVEhZj9FqLe7PTx?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/Frame-Interpolation-in-Google-Colab/blob/main/Frame_Interpolation_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/7FE3SV8NM8LFW)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages the complete ComfyUI video frame interpolation workflow into 3 simple cells:

1. **⚙️ Setup Environment**: Automatically installs the latest ComfyUI, `aria2`, `uv`, and `xformers` optimized for Google Colab T4 GPUs.
2. **📥 High-Speed Model Downloader (FILM & RIFE)**: Uses Aria2c to rapidly fetch your choice of 6 frame interpolation models from `Comfy-Org/frame_interpolation`:
   * **FILM:** `film_net_fp16.safetensors`
   * **RIFE v4.25:** `rife_v4.25.safetensors`, `rife_v4.25_heavy.safetensors`, `rife_v4.25_lite.safetensors`
   * **RIFE v4.26:** `rife_v4.26.safetensors`, `rife_v4.26_heavy.safetensors`
3. **🎬 High-FPS & Smooth Slow-Motion Interpolation**:
   * **Up to 16x Frame Multiplier:** Use the `MULTIPLIER` slider (`2` to `16`) to control how many new frames are generated.
   * **Dual Playback Modes (`ENABLE_FPS_MULTIPLIER`):**
     * **Checked (`True`):** Keeps normal video playback speed with higher, smoother FPS (e.g., 30 FPS → 60 FPS).
     * **Unchecked (`False`):** Keeps the original FPS to turn your footage into smooth slow motion.
   * **Broad Format Support & Smart Caching:** Upload `.mp4`, `.mov`, `.mkv`, `.webm`, `.avi`, or `.m4v` files, or uncheck `UPLOAD_NEW_VIDEO` to instantly re-run your last uploaded video with different settings.
   * **Audio Preservation & Export Controls:** Keeps the original audio track intact, supports custom formats (`auto`, `mp4`, `webm`) and codecs (`auto`, `h264`, `vp9`, `av1`), previews the finished video inline, and auto-downloads directly to your device.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and ensure **T4 GPU** is selected.
3. Run **Cell 1 (Setup Environment)** to install ComfyUI and all required packages.
4. Go to **Cell 2 (Download Model)**, select your preferred FILM or RIFE model from the `MODEL_NAME` dropdown, and click **Play**.
5. Go to **Cell 3 (Frame Interpolation)**:
   * Keep `UPLOAD_NEW_VIDEO` checked to upload a video file when prompted (or uncheck it to reuse your previously uploaded video).
   * Adjust `MULTIPLIER` (`2` = 2x frames, `4` = 4x frames, up to `16`).
   * Keep `ENABLE_FPS_MULTIPLIER` checked for higher-FPS normal speed, or uncheck it for smooth slow motion.
   * Leave `SAVE_FORMAT` and `SAVE_CODEC` on `auto` (or choose your preferred format) and keep `AUTO_DOWNLOAD` checked.
   * Click **Play**, select your video file, and wait for the interpolated video to display and download automatically!

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Frame Interpolation Models:** [Comfy-Org / frame_interpolation](https://huggingface.co/Comfy-Org/frame_interpolation)
* **Core Engine:** [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
