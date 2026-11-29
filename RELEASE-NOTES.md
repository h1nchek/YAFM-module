# YAFM 1.0.0 — First public release

- KernelSU module with built-in WebUI.
- Read-only Android font XML diagnostics.
- Static TTF/OTF profile import into Roboto and RobotoStatic overlay slots.
- Backup-before-apply and rollback on activation failure.
- Restore limited to YAFM-managed filenames.
- Licensed under GNU GPL v3.0 only (`GPL-3.0-only`).

## Requirements
A compatible KernelSU systemless overlay metamodule (for example, `meta-overlayfs`) is required. YAFM does not write directly to system partitions.

## Validation
Host-side syntax, archive integrity, JavaScript syntax and transaction tests pass. Physical-device installation, reboot, rendering and restore remain unverified.
