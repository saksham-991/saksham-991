### Hi, I'm Saksham

I work on Linux for ARM64 tablets — image builds, hardware bring-up glue,
and on-device inference. Most of my kernel/platform work builds on the
[Uke Linux](https://github.com/MCC45TR/uke-linux) / Senemos stack by
Mürşit Can Cihan (MCC45TR) and the Fedora port by
[linuxgamer](https://github.com/linuxgamer); I focus on the integration
layers on top of it (CI image pipelines, packaging, keyboard/firmware
wiring, and Hexagon runtime packaging). Where I import someone else's
driver or patch series, the upstream author is credited in the repo.

#### Projects

- **[`uke-fedora`](https://github.com/saksham-991/uke-fedora)** — Fedora
  (Wayland/KDE/Hyprland) image builds for the Xiaomi Pad 7 / POCO Pad X1
  (SM7675) on top of the MCC45TR Senemos kernel and linuxgamer's builder.
  My part: the GitHub Actions image pipeline in this fork, Hyprland/TTY
  overlays, offline bundles, keyboard (WN8030, by map220v) firmware/auth
  wiring, and packaging the Hexagon v73 runtime into the images.
- **[`hexagon-v73-npu-llm`](https://github.com/saksham-991/hexagon-v73-npu-llm)**
  — local chat UI in Termux backed by llama.cpp's Hexagon backend,
  including on-device distillation/eval experiments. Performance figures
  in that repo's README are labelled with how they were measured.
- **[`llama.cpp` (fork, `stream-weights` branch)](https://github.com/saksham-991/llama.cpp/tree/stream-weights)**
  — a prototype lazy weight-streaming mode for ggml-hexagon (deferred
  rpcmem allocation, file-backed repopulation, chunked eviction).
  Unmerged upstream; a branch prototype, not a shipped backend.
- **[`xiaomi-pad-7-tv-mode`](https://github.com/saksham-991/xiaomi-pad-7-tv-mode)**
  — HyperOS script that mirrors the Pad 7 to a USB-C monitor with
  lid-sleep bypassed.
- **[`xiaomi-keyboard-fix`](https://github.com/saksham-991/xiaomi-keyboard-fix)**
  — fork of [JohnnyFFM's](https://github.com/JohnnyFFM/xiaomi-keyboard-fix)
  Xiaomi Pad 7 keyboard fix for crDroid/AOSP; my additions there are
  documentation and a Magisk packaging attempt.

#### Stack

- **Systems:** Linux, ARM64, Fedora/RPM packaging, Android/Termux, shell
- **Graphics & media:** DRM/Wayland bring-up glue, ALSA/UCM, VA-API
- **On-device AI:** llama.cpp (incl. ggml-hexagon), GGUF tooling, eval harnesses
- **Tooling:** Git/GitHub Actions (ARM runners), Python, build containers

#### Contact

GitHub issues on the repos above, or sakshamsaxena991@gmail.com.
