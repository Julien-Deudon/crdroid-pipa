# crDroid for Xiaomi Pad 6 (pipa)

Unofficial crDroid builds for the Xiaomi Pad 6 (`pipa`), maintained after the end
of official support.

## Builds
| Android | crDroid | Source base |
|---|---|---|
| **17** | **13.2** | LineageOS 24.0 pipa trees + kernel 4.19 (`17.rksu`) |
| 16 | 12.14 | crDroid 16.0-pipa tree + kernel 4.19 (Linux 4.19.325) |

Download the ZIP from **Releases**. GApps are **not** included — flash
**NikGapps core (Android 17)** right after the ROM if you want Google apps.

## Installation
1. Download the ZIP from Releases.
2. Reboot to recovery (stock crDroid/LineageOS recovery, not TWRP).
3. `Apply update` → `Apply from ADB`, then run `adb sideload <file>.zip` from a PC.
4. When it shows `Install completed`, select `Reboot system now`.
5. Optionally sideload the GApps ZIP the same way.

No data wipe required: A/B package, apps and data are kept. The recovery screen is
landscape on the Pad 6 — this is normal.

## Notes
- **Widevine L1 works.**
- **Play Integrity fails** on custom ROMs (expected); it does not block most apps.
- Firmware (radio images) is bundled in the ZIP.

## Build pipeline
Builds are produced on a home server and published here (ZIP + `pipa.json` for the
CrDroid Updater). The Android 17 variant uses the community `lineage-24.0` pipa
device/common/vendor trees and a native pipa 4.19 Android 17 kernel; the Android 16
variant uses the crDroid `16.0-pipa` trees with local fixes.

## Sources
- Device tree (17): https://github.com/MufasaXz/device_xiaomi_pipa/tree/lineage-24.0
- Common tree (17): https://github.com/MufasaXz/android_device_xiaomi_sm8250-common/tree/lineage-24.0
- Kernel (17): https://github.com/SD870/kernel_xiaomi_sm8250/tree/17.rksu-perf
- Device tree (16): https://github.com/crdroidandroid/android_device_xiaomi_pipa
- Common tree (16): https://github.com/crdroidandroid/android_device_xiaomi_sm8250-common/tree/16.0-pipa
- Kernel (16): https://github.com/crdroidandroid/android_kernel_xiaomi_sm8250/tree/16.0-pipa

## Maintainer
Julien Deudon — questions and bug reports in the
[XDA thread](https://xdaforums.com/t/rom-17-0-unofficial-crdroid-13-x-xiaomi-pad-6-pipa.4811652/).

## Support
Optional tip jar: https://ko-fi.com/quasar19414
