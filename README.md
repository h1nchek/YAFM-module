# YAFM — Yet Another Font Manager

**Current release:** 1.0.0  
**Module ID:** `yafm`  
**License:** GNU GPL v3.0 only (`GPL-3.0-only`)

YAFM is a systemless Android font module with a KernelSU WebUI. It inspects Android font XML configuration and imports user-provided static TTF/OTF profiles into YAFM-managed Roboto and RobotoStatic overlay slots.

## Features
- Material You-inspired WebUI.
- Read-only inspection of Android font XML, aliases, families and referenced font files.
- Static TTF/OTF profile import.
- Backup-before-apply and rollback on activation failure.
- Restore limited to YAFM-managed filenames.
- No direct writes to /system, /system_ext, /product or /vendor.

## Requirements and compatibility
- KernelSU with its WebUI bridge.
- A compatible KernelSU systemless overlay metamodule (for example, meta-overlayfs) is required for the font overlay to mount.
- Designed around the standard KernelSU module layout.
- APatch, MMRL and Magisk are not declared supported.
- TTC collections and variable-font instances are not applied.

## Important limitations
The importer replaces YAFM-owned Roboto/RobotoStatic overlay slots. It does not rewrite Android font XML or guarantee replacement of OEM-specific families such as Google Sans, OnePlus Sans or HarmonyOS Sans. Font validation checks file size and SFNT signature only; it is not a full font sanitizer.

Host-side tests do not replace physical-device install, boot, rendering and restore tests. No device configuration is claimed as verified by this release.

## Installation
1. Install a compatible KernelSU overlay metamodule.
2. Install the YAFM ZIP in KernelSU Manager.
3. Open the YAFM WebUI.
4. Place permitted static TTF/OTF files in `/sdcard/CustomFonts/`.
5. Run Inspect before applying a profile.

See the release ZIP's README.md and RELEASE-NOTES.md for details.

## Credits
The XML-inspection and module-builder design was informed by public Android font-module projects, including [Font-modules](https://github.com/khirendra03/Font-modules). No source files or font binaries from that repository are included.

## License
Licensed under the GNU General Public License v3.0 only. See [LICENSE](LICENSE).
