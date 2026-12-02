# Valeton GP-200 ROM Emulator

> **Developer-focused real-time desktop emulator** for testing, debugging, and validating official or custom **Valeton GP-200 (NXP i.MX RT1062 — ARM Cortex-M7)** firmwares, mods, patches, and translations directly on Windows before flashing to physical hardware.

![Status](https://img.shields.io/badge/Status-BETA-F59E0B?style=flat-square)
![Audience](https://img.shields.io/badge/Focus-Firmware%20Developers-8B5CF6?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0A84FF?style=flat-square)
![Target](https://img.shields.io/badge/Target-Valeton%20GP--200%20V1.8.2-22C55E?style=flat-square)
![Releases](https://img.shields.io/badge/Download-GitHub%20Releases-3B82F6?style=flat-square)

> [!WARNING]
> **BETA Release:** **Valeton GP-200 ROM Emulator** (`valeton-gp-200-rom-emulator`) is still under active development. Certain hardware peripherals (such as real-time DSP audio processing and USB MIDI) are simulated/mocked, and unexpected behavior or crashes may occur with specific firmware mods.  
> Found a bug or crash? **[Open an Issue here](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/issues/new)** to help improve the tool!

![Valeton GP-200 ROM Emulator](assets/preview.png)

---

## Who Is This Tool For?

**Valeton GP-200 ROM Emulator** is built for **firmware developers and reverse-engineering researchers** working on the GP-200:

- **Safely test firmware mods and patches:** validate Thumb-2/Cortex-M7 assembly edits, string translations, UI changes, and logic tweaks without flashing your physical unit over USB on every build.
- **Inspect live CPU & RAM state:** monitor `PC`, `LR`, `SP`, `Global BPM`, `Preset BPM`, `eLCDIF` framebuffer address, and `g_state` (`0x2025_F370`) flags in real time.
- **Debug events and peripherals:** view filterable `Boot`, `MMIO`, `DSP`, `Input`, and `Crash` logs directly inside the built-in **Dev Panel**.

---

## Download

Download the latest portable Windows x64 `.exe` from the **[Releases](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/releases)** page:

1. Download `gp200-emu.exe` (or the `.zip` archive).
2. Run the executable — **no installation required**.
3. Click **Abrir ROM** (Open ROM) and select your Valeton GP-200 `.bin` firmware file (e.g., `GP-200_USB_Firmware_V1.8.2.bin` or your custom ROM).

> [!IMPORTANT]
> This repository **does not distribute** any proprietary firmware (`.bin`) files. You must obtain the official firmware directly from Valeton's website or provide your own modified ROM.

---

## Key Features

- **Real ARM Cortex-M7 firmware execution:** emulates the GP-200 bootloader and main application (Cortex-M7 FPU, `eLCDIF` `480×272` ARGB8888 display, `FlexSPI` 8 MB virtual NOR Flash, `SysTick`, `GPIO`, and live UI event ring buffer at `0x803D_CE08`).
- **Interactive 3D faceplate:** live LCD screen, 8 LED-ring footswitches, 10 module buttons (`PRE`–`RVB`), 11 knobs/encoders (`PARA`, `MASTER`, `Quick 1–3`, AMP section), and expression pedal (`EXP 1/2`).
- **Authentic Press-and-Hold behavior:**
  - Hold **`TAP`** for `0.6s` (or right-click) to enter **Tuner** mode.
  - Hold **`CTRL`** for `0.6s` (or right-click) to enter **Looper** mode.
  - Hold any module button (`PRE`–`RVB`) to toggle bypass (`ON/OFF`).
- **Virtual effect DB, presets & CABs:** automatically populates the effect database from the ROM, 128 factory preset slots (`01-A` .. `32-D`), and 24 virtual CABs — or loads a real 8 MB NOR Flash dump via `gp200_nvram.bin`.
- **Collapsible Dev Panel (left sidebar):** live Cortex-M7 & RAM inspector, BPM KPIs, mock tuner frequency slider (`Hz`), and virtualized log console (`Boot`, `MMIO`, `DSP`, `Input`, `Crash`).

---

## Controls & Shortcuts

### Mouse
| Control | Action |
| :--- | :--- |
| **Footswitches (`BANK-`, `BANK+`, `CTRL`, `TAP`, `A`–`D`)** | Left-click = short press · Hold `0.6s` or right-click = **Hold** |
| **Module Buttons (`PRE`–`RVB`)** | Left-click = edit module · Hold `0.6s` or right-click = **ON/OFF** |
| **`PARA` Encoder** | Vertical drag / scroll = rotate · Left-click = confirm/select · Right-click = Hold |
| **Knobs (`Quick 1–3`, `VOLUME`–`TREBLE`, `MASTER`)** | Vertical drag or mouse wheel |
| **Expression Pedal (`EXP`)** | Vertical drag or mouse wheel · Double-click = **Toe Switch** (`EXP 1` / `EXP 2`) |

### Keyboard
| Key | Footswitch |
| :--- | :--- |
| `1` / `2` | `BANK-` / `BANK+` |
| `3` / `4` | `CTRL` / `TAP` |
| `Q` / `W` / `E` / `R` | `A` / `B` / `C` / `D` |

---

## Reporting Issues & Feedback

Since this tool is currently in **BETA**, feedback from other firmware developers is highly appreciated! If you encounter a bug, emulation crash, unmapped peripheral, or have ideas for debugging features:

- Open a **[New Issue](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/issues/new)** or browse **[existing Issues](https://github.com/jonaspimenteldev/valeton-gp-200-rom-emulator/issues)**.
- Whenever possible, please include:
  1. Emulator release tag (e.g., `v0.1.0-beta.1`) and tested ROM version (`V1.8.2` stock or specific mod).
  2. Logs from the **Crash** / **MMIO** tabs in the Dev Panel (including `PC`, `LR`, `SP`).
  3. Steps to reproduce (and a screenshot if helpful).

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **GPU:** OpenGL 3.2+ support (any modern integrated or dedicated GPU)
- **Firmware:** Compatible Valeton GP-200 `.bin` firmware (`V1.8.2`)

---

## Legal Disclaimer

This is an independent project created for educational, research, and custom firmware development purposes. **Valeton** and **GP-200** are registered trademarks of their respective owners. No official binary or proprietary firmware is included or distributed in this repository.

---

Developed by [@jonaspimenteldev](https://github.com/jonaspimenteldev)
