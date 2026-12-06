# crDroid for Xiaomi Pad 6 (pipa)

Unofficial crDroid builds for the Xiaomi Pad 6 (`pipa`), maintained after the end
of official support. Built from the crDroid 16.0 tree (LineageOS 23.2, Android 16).

## Latest build
- **crDroid 12.14** — security patch 2026-11-01 (see Releases)

## Installation
1. Download the ZIP from Releases.
2. Reboot to recovery (stock crDroid/LineageOS recovery, not TWRP).
3. `Apply update` → `Apply from ADB`, then run `adb sideload <file>.zip` from a PC.
4. When it shows `Install completed`, select `Reboot system now`.

No data wipe required: A/B package, apps and data are kept. The recovery screen is
landscape on the Pad 6 — this is normal.

## Build pipeline
Builds are produced monthly on a home server with a systemd timer, then published
here (ZIP + `pipa.json` for the CrDroid Updater OTA). The device tree applies the
upstream 16.0-pipa tree plus 22 local fixes (displayfeature V1.0, Dirac presets,
Dolby via EPPE, kernel openssl, sepolicy).

## Sources
- Device tree: https://github.com/crdroidandroid/android_device_xiaomi_pipa
- Common tree: https://github.com/crdroidandroid/android_device_xiaomi_sm8250-common/tree/16.0-pipa
- Kernel: https://github.com/crdroidandroid/android_kernel_xiaomi_sm8250/tree/16.0-pipa

## Maintainer
Julien Deudon — questions and bug reports in the XDA thread.
