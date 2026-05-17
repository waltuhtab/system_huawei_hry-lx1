# system_huawei_hry-lx1
## Proprietary System Blobs — Honor 10 Lite (HRY-LX1)

Huawei-specific system blobs extracted from stock EMUI 10 (Android 10) firmware.
These complement the vendor blobs and are required for full ROM compatibility.

## Contents

| Path | Description |
|------|-------------|
| `proprietary/system/lib64/` | 64-bit Huawei-specific libs (audio, display, TEE, NFC, iAware, media) |
| `proprietary/system/lib64/vendor.huawei.hardware.*.so` | System-side HIDL stubs for all Huawei HALs |
| `proprietary/system/lib64/extractors/` | Huawei custom media extractors (MKV, MP4, MP3, MPEG2) |
| `proprietary/system/lib/` | 32-bit counterparts of key libs |
| `proprietary/system/framework/` | Huawei framework JARs (hwEmui, hwframework, hwPartTelephony, etc.) |
| `proprietary/system/etc/permissions/` | System-side hardware permission XMLs |

## Related Repositories

| Repo | Description |
|------|-------------|
| [vendor_huawei_hry-lx1](https://github.com/waltuhtab/vendor_huawei_hry-lx1) | Vendor blobs (GPU, TEE, camera, audio HAL) |
| [android_device_huawei_hry-lx1](https://github.com/waltuhtab/android_device_huawei_hry-lx1) | TWRP device tree |

## Device

| Component | Details |
|-----------|---------|
| Model | Honor 10 Lite (HRY-LX1) |
| SoC | HiSilicon Kirin 710 |
| Android | 10 (EMUI 10) |
| VNDK | 29 |

## Disclaimer

For research and development purposes only.
All intellectual property rights belong to their respective owners.
