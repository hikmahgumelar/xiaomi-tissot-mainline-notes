# Xiaomi Mi A1 (`tissot`) — Mainline Linux Testing Notes

Hardware verification logs, device-tree notes, and sample captures for the **Xiaomi Mi A1 (`tissot`, Qualcomm Snapdragon 625 / MSM8953)** running mainline Linux kernels.

## Device & Environment
- **Device:** Xiaomi Mi A1 (`xiaomi,tissot`)
- **SoC:** Qualcomm MSM8953 (Snapdragon 625)
- **Kernel:** `v7.4.0-rc1` (`arm64`)
- **Userspace:** Debian GNU/Linux (Phosh) + `libcamera v0.4.0`

## Camera Sensors Tested (`CAMSS`)
1. **Front Camera:** Samsung S5K5E8 (`samsung,s5k5e8`, 5MP, 2-lane MIPI CSI-2, I2C addr `0x2d` on CCI bus 1)
2. **Rear Camera:** OmniVision OV12A10 (`ovtc,ov12a10`, 12MP, 4-lane MIPI CSI-2, I2C addr `0x10` on CCI bus 0)

## Test Artifacts (`v7.4-rc1/`)
- `v7.4-rc1/s5k5e8-front-test.jpg` — Sample full-resolution frame (`2584x1944`) captured from the front Samsung S5K5E8 sensor via `libcamera`.
- `v7.4-rc1/ov12a10-rear-test.jpg` — Sample frame captured from the rear OmniVision OV12A10 sensor via `libcamera`.
- `v7.4-rc1/cam-test-log.txt` — Raw `dmesg`, `media-ctl`, and `cam` capture logs.

