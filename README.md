<p align="center">
  <img src="icon.svg" alt="YAFM gold Y icon" width="128">
</p>

### Yet Another Font Manager · Android / KernelSU

<p align="center">
  <strong>Make Android typography yours.</strong><br>
  A clean, systemless way to inspect, apply and restore custom font profiles.
</p>

<p align="center">
  <a href="https://github.com/h1nchek/YAFM-module/releases"><img src="https://img.shields.io/github/v/release/h1nchek/YAFM-module?style=for-the-badge&color=d9b66f&label=release" alt="Latest release"></a>
  <a href="https://github.com/h1nchek/YAFM-module/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-d9b66f?style=for-the-badge" alt="GPL-3.0-only"></a>
  <img src="https://img.shields.io/badge/platform-Android-292a30?style=for-the-badge&logo=android&logoColor=d9b66f" alt="Android">
  <img src="https://img.shields.io/badge/root-KernelSU-292a30?style=for-the-badge" alt="KernelSU">
</p>

<p align="center">
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-installation">Installation</a> ·
  <a href="#-compatibility">Compatibility</a> ·
  <a href="#-roadmap">Roadmap</a>
</p>

---

## ✨ What is YAFM?

**YAFM (Yet Another Font Manager)** is a systemless Android font module with a dedicated KernelSU WebUI and release update checker.

It lets you inspect the system font configuration, stage a custom static TTF/OTF profile, apply it to YAFM-managed Roboto slots, and return to the ROM's original fonts when needed.

The interface uses a graphite-and-gold visual identity: minimal, readable, and focused on the task.

## 📱 Screenshots

<p align="center">
  <img src="docs/images/yafm-home.jpg" alt="YAFM home screen showing module status and profile controls" width="48%">
  &nbsp;
  <img src="docs/images/yafm-library.jpg" alt="YAFM font library, diagnostics and restore sections" width="48%">
</p>

<p align="center"><sub>YAFM 1.0.0 · Android 15 · mojito test device</sub></p>

## 🚀 Features

| | Feature | What it does |
|:--:|---|---|
| 🎨 | **Custom WebUI** | Graphite-and-gold interface built for KernelSU |
| 🔎 | **Font diagnostics** | Read-only inspection of Android font XML, aliases, families and references |
| 🔤 | **Font profiles** | Import static TTF/OTF files from your font folder |
| 🛡️ | **Systemless apply** | Uses a YAFM-managed overlay instead of directly modifying system partitions |
| ↩️ | **Restore** | Removes only YAFM-managed overlay files |
| 📦 | **Backup & rollback** | Keeps backups before applying and attempts rollback on activation failure |\n| 🔄 | **Update checker** | Checks GitHub Releases and links to the latest available version |

## 📥 Installation

1. Make sure KernelSU and its WebUI bridge are available.
2. Install a compatible KernelSU systemless overlay metamodule. **YAFM needs this for the font overlay to mount.**
3. Download the latest ZIP from [GitHub Releases](https://github.com/h1nchek/YAFM-module/releases).
4. Flash the ZIP through KernelSU Manager and open the YAFM WebUI.
5. Put your static font files in:

   `/sdcard/CustomFonts/`

6. Run **Inspect**, select your profile and press **Apply**.

> [!TIP]
> Use clear font filenames containing weight/style labels such as `Regular`, `Medium`, `SemiBold`, `Bold`, `Black` or `Italic`. Missing weights are mapped to a nearby available face.

## 🧩 Compatibility

- **Root manager:** KernelSU (with its WebUI bridge)
- **Overlay:** compatible KernelSU systemless overlay metamodule, e.g. [meta-overlayfs](https://github.com/KernelSU-Modules-Repo/meta-overlayfs)
- **Designed around:** standard KernelSU module layout
- **Not declared supported:** APatch, MMRL or Magisk

### Known limitations

- YAFM currently manages Roboto and RobotoStatic overlay slots.
- It does **not** rewrite Android font XML, so OEM-specific families (for example Google Sans, OnePlus Sans or HarmonyOS Sans) may remain unchanged.
- TTC collections and variable-font instances are not applied.
- Font validation checks file size and SFNT signature; it is not a full font sanitizer.
- A successful host-side test is not a substitute for device installation, reboot, rendering and restore testing.

## 🗺️ Roadmap

- [x] First public release — v1.0.0
- [x] Maintenance update — v1.0.1 (update checker and reliability fixes)
- [x] KernelSU WebUI
- [x] Static TTF/OTF profile workflow
- [x] Diagnostics and restore flow
- [ ] Broader device and ROM testing
- [ ] More robust font-family and OEM mapping
- [ ] TTC and variable-font support research

Have an idea or found a bug? Open an [issue](https://github.com/h1nchek/YAFM-module/issues) with your device, Android version, root solution and relevant logs.

## 🙌 Credits

YAFM's design and feature direction were informed by public Android font-module projects, including [Font-modules](https://github.com/khirendra03/Font-modules). No source files or font binaries from that repository are included.

## 📄 License

YAFM is licensed under **GNU GPL v3.0 only**. See [LICENSE](LICENSE).

---

<p align="center">
  <strong>YAFM</strong> · Make it yours. ✦<br>
  <sub>Built for Android customization enthusiasts.</sub>
</p>
