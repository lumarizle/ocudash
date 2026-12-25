# OcuDash

The Oculus Rift S Dash, rebuilt as a standalone VR app for Quest. This repo only holds the ready-to-install APK. The source is in a private repo for now.

**[Download the latest APK](../../releases/latest)**


![Themes](images/themes.jpg)

## Features

- **Rift S belt and curved panels**, with Rift S hands that can push buttons
- **Home:** time, volume, recent apps and quick actions
- **Library:** your installed VR and 2D apps, with search, sort and filter
- **Gallery and Browser** inside the dash
- **Environments:** the Rift S void, six 3D environments, or your own 360 photo
- **Themes:** eight presets, twelve accent colours, or your own
- **120 Hz** by default, with lower rates to save battery

![Environments](images/environments.jpg)

### With root (optional)

Turn on Settings > SuperUser Advantage to get:

- The Meta button opens OcuDash
- The real Store and Social apps inside the panel
- Screenshots and video recording from Home
- Render width, foveation, and CPU and GPU levels, for everything or per app
- Force stop, live performance numbers and controller battery

OcuDash does not root the headset for you.

## Requirements

- Made for and run on a **Quest 3S** with Horizon OS v210. Other Quest headsets are untested.
- Android 12L (API 32) or newer
- Developer Mode, if you install from a PC

## Install

**From a PC**

1. Download the APK from [Releases](../../releases/latest).
2. Connect the headset and allow USB debugging in it.
3. Run this with the name of the file you downloaded:

   ```
   adb install -r OcuDash-0.5.0-standalone.apk
   ```

**On the headset**

1. Open GitHub in the headset's browser and download the APK from Releases.
2. Open it with a file manager and allow that app to install unknown apps.

Then open OcuDash from your app library. A setup guide appears at the first start.

**To update,** install the new APK over the old one. Your settings stay.

## Uninstall

1. If you used SuperUser Advantage, press **Reset all** on that page first. Some of its settings otherwise stay on the headset.
2. Uninstall from Settings > Dash in OcuDash, or run `adb uninstall com.ocudash.riftsdash`.

## Good to know

- Without root, the Meta button still opens Meta's menu, and Store and Social open in Meta's own windows.
- If root ends when the headset restarts, the root features turn off until it is back.
- If you are too high or stuck in the ground, press **Reset View** on the belt, or adjust Settings > Dash > Height.
- **Never disable or uninstall `com.oculus.vrshell`.** The headset can become unusable without it.
- This is an early version, and many newer features have had little testing on a headset.

## Disclaimer

OcuDash is an unofficial fan project. It is not made, approved or supported by Meta. Oculus, Quest and Rift are trademarks of Meta. Use the root features at your own risk.
