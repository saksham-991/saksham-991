### Saksham

I work on Linux for ARM64 devices — system images, hardware bring-up
glue, and on-device AI. Most projects here were built and tested on a
Xiaomi Pad 7 (SM7675) first, then turned into scripts and CI that can
be rerun from a clean checkout.

**Skills:** Linux, ARM64, RPM packaging, GitHub Actions, Python, shell,
C++, graphics/audio stacks, llama.cpp

#### Selected work

- **Fedora on SM7675 tablets** ([uke-fedora](https://github.com/saksham-991/uke-fedora)) — CI image pipeline, desktop overlays and Hexagon runtime packaging for the Pad 7 / POCO Pad X1, on top of the Senemos kernel (MCC45TR) and Fedora builder (linuxgamer).
- **Local LLM on Hexagon NPU** ([hexagon-v73-npu-llm](https://github.com/saksham-991/hexagon-v73-npu-llm)) — chat stack in Termux using llama.cpp's Hexagon backend, plus a weight-streaming prototype branch for ggml-hexagon.
- **Pad 7 keyboard fix** ([xiaomi-keyboard-fix](https://github.com/saksham-991/xiaomi-keyboard-fix)) — testing and field fixes for JohnnyFFM's MiAuth keyboard fix on uke hardware: arrow-key IDC fix (upstream v3.1), reports that led to the two 100%-CPU fixes (v3.1.1/v3.1.2), and the All-in-One Magisk module, which now builds reproducibly from source.
- **GooglebookOS UKE Port** ([googlebookos-uke](https://GitHub.com/saksham-991/googlebookos-uke).) - An Experimental bring-up of googlebookOS on Xiaomi Pad 7. Boots to desktop with most stuff working (just like a custom ROM).
- **Other device/CI work** — A HyperOS dock-mode script for USB-C displays ([xiaomi-pad-7-tv-mode](https://github.com/saksham-991/xiaomi-pad-7-tv-mode)).

Contact via GitHub, or sakshamsaxena991@gmail.com.
