# Source of the build of 2026-12-24

The build is crDroid 17.0 ([manifest](https://github.com/crdroidandroid/android/tree/17.0) commit `7ce5fb3`, synced on 2026-12-23) with the device repositories and patches below. Each folder is named after the path in the source tree, with `_` instead of `/`. For every row, the base commit plus the patches gives exactly the source that was built.

## Device, kernel and camera

| Path | Base | Patches |
|---|---|---|
| `kernel/samsung/sm7225` | [Sbase25/android_kernel_samsung_sm7225](https://github.com/Sbase25/android_kernel_samsung_sm7225/tree/lineage-24.0) `8c3fb3cc093b` | 1 |
| `device/samsung/a52xq` | [Sbase25/android_device_samsung_a52xq](https://github.com/Sbase25/android_device_samsung_a52xq/tree/lineage-24.0) `d50b6c042deb` | 1 |
| `device/samsung/sm7225-common` | [Sbase25/android_device_samsung_sm7225-common](https://github.com/Sbase25/android_device_samsung_sm7225-common/tree/lineage-24.0) `26ef8d7fa154` | 4 |
| `hardware/samsung` | [Sbase25/android_hardware_samsung](https://github.com/Sbase25/android_hardware_samsung/tree/lineage-24.0) `98ee95df525d` | 3 |

The vendor files are not in this repository. They are based on [samsung-sm7225/android_vendor_samsung_sm7225-common](https://github.com/samsung-sm7225/android_vendor_samsung_sm7225-common) `9d845ec29e3b` and mostly come from the stock firmware of the SM-A526B. The display files are from the Fairphone 4 (FP4.TP31.C.0143.20250917).

## Repositories of crDroid

| Path | Base in [crdroidandroid](https://github.com/crdroidandroid), branch 17.0 | Patches |
|---|---|---|
| `build/soong` | `a30ba97c8a46` | 1 |
| `frameworks/base` | `db6369ccb57d` | 11 |
| `frameworks/opt/telephony` | `3c170487f491` | 1 |
| `hardware/lineage/interfaces` | `de5b62a4dca3` | 1 |
| `packages/modules/Connectivity` | `67ba40de1bf0` | 1 |
| `system/core` | `5247f33f4e9e` | 1 |

## Repositories of LineageOS and AOSP

| Path | Base | Patches |
|---|---|---|
| `cts` | platform/cts `3d1bf2a7eb2b` | 1 |
| `development` | LineageOS/android_development `9b4db301ff47` | 1 |
| `hardware/qcom-caf/sm8250/display` | LineageOS/android_hardware_qcom_display `1062b67b900e` | 2 |
| `packages/apps/Aperture` | LineageOS/android_packages_apps_Aperture `767ab91bf6cb` | 6 |
| `packages/modules/Nfc` | LineageOS/android_packages_modules_Nfc `d242f590ed98` | 1 |
| `system/zygote` | LineageOS/android_system_zygote `592d0d0fc66b` | 1 |
| `vendor/apn` | LineageOS/android_vendor_apn `16739dfd6109` | 1 |

## Applying the patches

Check out the base commit in the path from the table and run this inside it, for example in `packages/apps/Aperture`:

```
git am /path/to/patches/packages_apps_Aperture/*.patch
```

Each patch has the license of the project it changes. For the kernel that is GPL-2.0.
