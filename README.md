# Integrity Engine - Particle Demo

A fast, lightweight particle generation demo built using the **[Integrity Engine](https://github.com/HaydenKow/integrity)**. This sample serves as a straightforward example showing off integrity on desktop and retro console platforms.

## Features

* **Cross-Platform:** Ready to build natively for desktop or cross-compile for the **Sega Dreamcast** and **Sony PSP**.
* **Minimal Implementation:** Simple scene with input handling and 2d drawing.

---

# Quick Start

## Prerequisites

* [Meson](https://mesonbuild.com) >= 0.65.0
* [Ninja](https://ninja-build.org)
* The `integrity` engine framework source code.

## Clone & Setup

```bash
git clone https://github.com/HaydenKowalchuk/integrity-particles
cd integrity-particles

```

---

# Building and Running

### Native Build (macOS / Linux / Windows)

```bash
# Setup the build directory
meson setup builddir --buildtype=release

# Compile the project
meson compile -C builddir

# Run the demo
meson compile -C builddir run_particles

```

### Retro Console Cross-Compilation

Ensure your toolchain and environment variables (`KOS_BASE` or `PSPDEV`) are set up before running:

- Note, may need to manually edit the cross files to match your environment.

```bash
# Sega Dreamcast
meson setup build-dreamcast --buildtype=release -Dplatform=dreamcast --cross-file sh4-dreamcast-kos
meson compile -C build-dreamcast

# Sony PSP
meson setup build-psp --buildtype=release -Dplatform=psp --cross-file mips-allegrex-psp
meson compile -C build-psp

```

---

# Controls

| Input (Keyboard / Controller) | Action |
| --- | --- |
| **A Button** / Cross / V | Spawn a **single** particle |
| **B Button** / Circle / C | Spawn a massive batch of **4,096** particles |
| **Start** / Enter | Exit the demo |
