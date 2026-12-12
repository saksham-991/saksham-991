<h1 align="center">Saksham</h1>

<p align="center">
  Linux for ARM64 devices — system images, hardware bring-up, on-device AI.<br/>
  Built and tested on a Xiaomi Pad 7 (SM7675) first, then turned into scripts and CI.
</p>

<p align="center">
  <a href="https://github.com/saksham-991"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-0d0e12?style=flat-square&logo=github&logoColor=8b95f0" /></a>
  <a href="https://github.com/saksham-991/googlebookos-uke/releases/tag/v1.3.0"><img alt="gbOS_uke_v1" src="https://img.shields.io/badge/gbOS_uke_v1-ROM-0d0e12?style=flat-square&logo=android&logoColor=8b95f0" /></a>
  <a href="https://github.com/saksham-991/googlebookos-uke/releases/download/v1.3.0/termux_gbOS_patched.apk"><img alt="Termux APK" src="https://img.shields.io/badge/Termux_APK-gbOS_patched-0d0e12?style=flat-square&logo=android&logoColor=8b95f0" /></a>
  <a href="https://github.com/saksham-991/uke-fedora"><img alt="uke-fedora" src="https://img.shields.io/badge/uke--fedora-Fedora-0d0e12?style=flat-square&logo=fedora&logoColor=8b95f0" /></a>
  <a href="mailto:sakshamsaxena991@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-0d0e12?style=flat-square&logo=gmail&logoColor=8b95f0" /></a>
</p>

### Selected work

- **GooglebookOS UKE Port** ([googlebookos-uke](https://github.com/saksham-991/googlebookos-uke)) — Aluminium OS as a DSU for the Pad 7 (no flashing): resolved AVB rejection and SELinux init stalls to a working desktop; ships `gbOS_uke_v1` ROM + patched Termux (arm64 + x86_64).
- **Fedora on SM7675 tablets** ([uke-fedora](https://github.com/saksham-991/uke-fedora)) — CI image pipeline, desktop overlays and Hexagon runtime packaging for Pad 7 / POCO Pad X1, on the Senemos kernel (MCC45TR) and Fedora builder (linuxgamer).
- **Local LLM on Hexagon NPU** ([hexagon-v73-npu-llm](https://github.com/saksham-991/hexagon-v73-npu-llm)) — chat stack in Termux using llama.cpp's Hexagon backend, plus a weight-streaming prototype branch for ggml-hexagon.
- **Pad 7 keyboard fix** ([xiaomi-keyboard-fix](https://github.com/saksham-991/xiaomi-keyboard-fix)) — field fixes for JohnnyFFM's MiAuth keyboard fix on uke hardware: arrow-key IDC fix (upstream v3.1), reports behind the two 100%-CPU fixes (v3.1.1/v3.1.2), All-in-One Magisk module from source.
- **Other device/CI work** — HyperOS dock-mode script for USB-C displays ([xiaomi-pad-7-tv-mode](https://github.com/saksham-991/xiaomi-pad-7-tv-mode)).

**Skills:** Linux, ARM64, RPM packaging, GitHub Actions, Python, shell, C++, graphics/audio stacks, llama.cpp

Contact via GitHub, or sakshamsaxena991@gmail.com.
