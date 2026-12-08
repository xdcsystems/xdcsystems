### `xdcsystems` — Systems C++17/20 Architect · Real-Time Embedded, Media & Edge AI

Hands-on systems engineer & technical lead (teams up to 11 engineers) building deterministic low-latency C++, autonomous local-first hardware ecosystems, cross-platform graphics/video engines, and AI-governed C++ delivery pipelines.

---

### Flagship Open-Source Systems

#### 1. [`light`](https://github.com/xdcsystems/light) — Autonomous Local-First Smart Home Ecosystem (*"Butler"*)
A 100% offline, zero-cloud, serverless DIY smart-home prototype (first iteration: adaptive lighting) intentionally engineered across **three distinct hardware tiers** to benchmark both engineering complexity and real BOM cost:
- **Tier 1 — Real-Time MCU (`light_sensor/`):** ESP32 (ESP-IDF 6.0.2) + BH1750 ambient light node (POSIX/Stub testable), strictly **zero dynamic/static allocation and zero raw pointers**.
- **Tier 2 — Router-Resident Hub (`light_control/`):** Runs directly on an inexpensive OpenWrt 23.05 MIPS router (TP-Link TL-WDR4300 v1) with **LuCI Web GUI** (`luci-app-light-control`), UBus/UCI, scene scheduler, brightness curves, deterministic `uloop` shutdown, and native **local Tuya v3.3** (AES-128-ECB + CRC32, zero cloud).
- **Tier 3 — Edge AI Coordinator (`light_ai/` — *"Butler"*):** Zero-copy C++17 video analytics & H.264/MPEG-TS engine on **RK3588** (`V4L2/RTSP/MJPEG → MPP → RGA3 → RKNN INT8 + async cross-camera OSNet Re-ID + Kalman → Mali G610 EGL/GLES → MPP H.264`), no OpenCV, no GStreamer, `SCHED_FIFO` pinning, **66.1 FPS combined** (3-cam `2×2` + Re-ID), **77 unit suites (11,980 checks)**, **12 TSan suites (6,336 checks)**, 2-pass `clang-tidy`, 210+ PRs.

#### 2. [`wxFortress`](https://github.com/xdcsystems/wxFortress) — High-Performance Cross-Platform wxWidgets Showcase
Full C++17 / **wxWidgets 3.2.2** / OpenGL 2.0+ / OpenAL Soft / FFmpeg (DXVA2 & VAAPI with DPB Level 4.1 validation) desktop game + hardware-accelerated video intro with analytical swept-circle CCD physics, GoogleTest (100k-tick endurance + GUI/GL integration), and GitHub Actions CI — engineered to run smoothly even on **ultra-low-spec legacy hardware** (verified on Core 2 Duo + ATI Mobility Radeon HD 3470).

#### 3. [`ffmpeg-rockchip`](https://github.com/xdcsystems/ffmpeg-rockchip) — Upstream Hardware Encoder Bugfix ([PR #273](https://github.com/nyanmisaka/ffmpeg-rockchip/pull/273))
Fork of [`nyanmisaka/ffmpeg-rockchip`](https://github.com/nyanmisaka/ffmpeg-rockchip) containing low-level `libavcodec/rkmppenc` hardware H.264 encoder lifecycle fixes — single EOS per flush, releasing the EOS frame on the EOS packet, and skipping deinit of bufferless frames in `clear_frame_list` — submitted upstream in [`nyanmisaka/ffmpeg-rockchip#273`](https://github.com/nyanmisaka/ffmpeg-rockchip/pull/273).

*(Also in progress: [`VulkanTest`](https://github.com/xdcsystems/VulkanTest) — C++20 Vulkan architecture with a dedicated non-blocking render thread, scheduled for multithreaded benchmark & sync2 expansion.)*

---

### AI-Governed Deterministic Systems Engineering
I operate a structured, multi-model AI engineering pipeline designed for safety-critical C++17/20 — the exact opposite of "vibe coding":
- **Machine-enforced invariants before any LLM review:** custom `clang-tidy` AST rules (banning heap/smart-ptr/static leaks on RT paths), 77 unit suites, and 12 TSan suites enforce correctness deterministically on every PR.
- **Research-Before-Code & Ablation Discipline:** OS/scheduler/driver changes require primary-source references and individual A/B ablation measurements.
- **Flat Multi-Agent Orchestration (`Tier 0–3`):** specialized scouts, builders, gate-fixers, quota-aware model pooling, and an independent **clean-context cross-model adversarial diff-reviewer** inspecting only `git diff` and raw test results.

---

### Communication
> **Async-first engineering communication (Email / GitHub Issues / RFCs).** Written specifications and technical threads are preferred for zero-ambiguity decisions across time zones.

📫 **Contact:** [`xdcsystems@gmail.com`](mailto:xdcsystems@gmail.com) · Open to **Remote B2B / Principal C++ / Technical Leadership & Architecture Audits**.
