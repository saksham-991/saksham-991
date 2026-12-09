### Saksham

Embedded Linux engineer working on ARM64 bring-up: kernel and platform
integration, graphics/audio stacks, system image build pipelines, and
on-device AI on Qualcomm Hexagon NPUs. Based in India, hardware-first —
most of my work starts on a real device and ends in a reproducible build
someone else can flash.

**Skills:** Linux kernel & drivers · ARM64 / Snapdragon BSP · DRM/Wayland,
ALSA/UCM, VA-API · RPM packaging & GitHub Actions CI · llama.cpp /
ggml-hexagon, GGUF tooling · shell, Python, C++

#### Selected work

- **Fedora on SM7675 tablets** ([uke-fedora](https://github.com/saksham-991/uke-fedora)) — CI image pipeline (ARM GitHub runners, Hyprland/KDE overlays, offline bundles, Hexagon runtime packaging) on MCC45TR's Senemos kernel stack and linuxgamer's Fedora builder; keyboard firmware/auth wiring for the Focus Keyboard.
- **On-device LLM on Hexagon** ([hexagon-v73-npu-llm](https://github.com/saksham-991/hexagon-v73-npu-llm)) — Termux chat stack on HTP0 with HMX, plus a lazy weight-streaming prototype for ggml-hexagon ([stream-weights branch](https://github.com/saksham-991/llama.cpp/tree/stream-weights): deferred rpcmem allocation, file-backed repopulation, chunked eviction under fixed RAM).
- **Pad 7 keyboard on custom ROMs** ([xiaomi-keyboard-fix](https://github.com/saksham-991/xiaomi-keyboard-fix)) — uke hardware validation for JohnnyFFM's MiAuth fix, arrow-key IDC fix shipped upstream in v3.1, root-caused two 100%-CPU bugs fixed in v3.1.1/v3.1.2, and the All-in-One Magisk module that packages it all (reproducible build from source).
- **CI packaging experiments** — Deepin desktop rebuilt for Fedora 44 aarch64 on ARM runners ([deepin-f44-arm64](https://github.com/saksham-991/deepin-f44-arm64)); HyperOS dock-mode script ([xiaomi-pad-7-tv-mode](https://github.com/saksham-991/xiaomi-pad-7-tv-mode)).

Open to Embedded Linux / BSP roles. Contact via GitHub, or sakshamsaxena991@gmail.com.
