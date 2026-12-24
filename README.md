# crDroid 13.2 (Android 17) for the Galaxy A52 5G

Unofficial build for the Samsung Galaxy A52 5G, model **SM-A526B** (a52xq). The crDroid team did not make or test it. Please report problems in the [issues](https://github.com/Sbase25/crDroid-a52xq/issues) of this repository and not to them.

**[Download the latest build](https://github.com/Sbase25/crDroid-a52xq/releases/latest)**

| | |
|---|---|
| Build | crDroid 13.2, Android 17, 2026-12-24 |
| Security patch | 2026-12-01 |
| Kernel | Overgrowth 4.19.325-cip128 |
| SELinux | enforcing |
| Google apps | not included, you can add them |
| Root | not included |

## Read this first

- This build is only for the SM-A526B. Do not install it on the A52 4G, the A52s or another model.
- Unlocking the bootloader can void your warranty and trips Knox for good.
- The first installation erases everything on the phone, also when you come from LineageOS or another ROM.
- You install it at your own risk.

## What this build adds

- **64 MP photos.** Add the "64 MP camera" tile to the quick settings and turn it on. The main camera then saves photos of 9248x6936. The camera restarts when you switch, which takes 7 to 18 seconds. With the tile off you get normal 16 MP photos.
- **Macro camera** (5 MP) as an extra lens in camera apps.
- **Power-off alarm.** A phone that is switched off turns itself on 3 minutes before the next alarm.
- **Face unlock** for the lock screen. It only uses the front camera, so a photo of you may fool it.

Fixed in this build:

- Automatic brightness did nothing. It now follows Samsung's own brightness curve.
- The home screen stuttered. Window blur is now off by default. You can turn it on in the settings.
- Photos were lost when you left the camera right after pressing the shutter, mostly at 64 MP.
- The camera app crashed when you came back to it during a video or the self-timer, and when another app asked for a photo at 64 MP.
- Other camera apps could not take photos while 64 MP was on.
- The screen could stay black when an app opened right after unlocking. This happened in 3 of 100 tries before the fix and in 0 of 200 tries after it.
- The recent apps button stopped working after closing a floating window (three-button navigation).

## Status

Tested on one SM-A526B, partly with test builds from earlier the same day: calls, SMS, mobile data (4G and 5G), fingerprint, face unlock, NFC (reading a card), Bluetooth audio, wired headphones, USB OTG, casting, all camera lenses, photos, video from 480p to 4K, speakers, microphones, torch, Wi-Fi, hotspot, GPS, sensors, SD card, USB file transfer, alarms, split screen, floating windows, screen recording, Widevine L1, and updating without losing data.

Not tested on crDroid yet: 25 W charging and contactless payments. 25 W charging works in my [LineageOS 24 build](https://github.com/Sbase25/android_device_samsung_a52xq), which uses the same device code.

Known issues:

- The built-in Updater finds nothing for this phone. New builds are posted on this page.
- After a restart it takes 1 to 3 minutes before GPS sees any satellites.
- A photo with flash is lost when you leave the camera within about half a second.
- Dual SIM: one user of my LineageOS build had no signal bars with two SIMs. The fix is included but not confirmed. I can only test one SIM.
- MMS: I can't test it, because the Dutch providers no longer support MMS. One user of my LineageOS build cannot send MMS. The cause is not known yet.

## Installing

You need a computer with [adb](https://developer.android.com/tools/releases/platform-tools), an unlocked bootloader, and stock Android 14 firmware A526BXXSCGYC1 or newer on the phone before the first installation.

1. Back up everything. You will lose all data.
2. Download the zip and `recovery.img` from the [release](https://github.com/Sbase25/crDroid-a52xq/releases/latest). Compare their SHA-256 with the list in the release (`Get-FileHash <file>` in Windows PowerShell, `sha256sum <file>` on Linux).
3. Put the phone in download mode and flash `recovery.img` with the [LineageOS web flasher](https://download.lineageos.org/flash/odin) in Chrome or Edge. From TWRP you can use Install > Install Image > Recovery.
4. Start recovery right away: hold Volume Up and Power while the USB cable is connected to the computer. Choose **Factory reset > Format data / factory reset**.
5. Choose **Apply update > Apply from ADB** and run:
   ```
   adb sideload crDroid-13.2-a52xq-20261224-UNOFFICIAL.zip
   ```
6. If you want Google apps, install them now, before the first start. Choose **Apply from ADB** again and sideload [MindTheGapps for Android 17](https://github.com/MindTheGapps/17.0.0-arm64/releases). Answer **Yes** to "Signature verification failed".
7. Choose **Reboot system now**. The first start can take a few minutes.

If recovery says "Signature verification failed" for the crDroid zip itself, stop. The download is probably damaged.

The `recovery.img` in the release is LineageOS Recovery, the one I used for the first installation of crDroid. I did not test installing from TWRP or OrangeFox.

The setup wizard has a page "Update crDroid Recovery", which is on by default. It replaces your recovery with crDroid Recovery. Turn it off there if you want to keep your own.

## Updating

Do not format data. Your apps, data and Google apps stay.

Compare the SHA-256 of the new zip with the release first. crDroid Recovery installs any zip without checking its signature, so it does not notice a damaged download. Then turn on USB debugging and run:

```
adb reboot sideload-auto-reboot
adb sideload <new zip>
```

The phone restarts by itself when it is done. If you use Magisk, patch the new `boot.img` again.

## Reporting a bug

Write down the build date, what you did and what happened, and add a log made right after the problem: `adb logcat -b all -d > logcat.txt`. A log can contain phone numbers and account names, so check it before you post it.

## Source code

The [patches](patches) folder lists every source repository that differs from crDroid 17.0, with the commit it starts from. The kernel source is [android_kernel_samsung_sm7225](https://github.com/Sbase25/android_kernel_samsung_sm7225/tree/lineage-24.0) plus one patch.

## Credits

- The [crDroid](https://crdroid.net) and [LineageOS](https://lineageos.org) teams
- Blitzhagen and ata-kaner for the Overgrowth kernel
- The maintainers of the sm7225 and a52xq device trees
- AOSPA for the face unlock app
