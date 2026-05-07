# MG4 Display — Technical specs

## Physical display
- Screen size: 10.25"
- Resolution: 1920×720px
- DPI: 160

## Effective working area for apps

The left side of the screen is permanently occupied by the SAIC icon bar (navigation, home, back, etc.). This bar is **142×720px** and cannot be overlaid by apps.

| | Width | Height |
|---|---|---|
| Full display | 1920px | 720px |
| Icon bar | 142px | 720px |
| **App working area** | **1778px** | **720px** |

⚠️ All layouts, dimension values, and GLSurfaceView sizes must be designed for **1778×720px**, not the full 1920×720px. Using full width will cause elements to be obscured by the icon bar.

## Emulator setup

To match the real MG4 display in Android Studio, create an AVD with:
- Resolution: **1778×720px**
- DPI: **160**
- Device type: Automotive

This ensures layouts render at the correct dimensions during development.

## Emulator setup — step by step

Android Studio's Device Manager does not expose a resolution field in the UI. You must edit the AVD config directly.

### 1. Edit the config file

```bash
nano ~/.android/avd/Automotive_1408p_landscape.avd/config.ini
```
> Automotive_1408p_landscape.avd is the name of my sim - yours might be different 

Search for `hw.lcd.width` (Ctrl+W in nano) and set:
```
hw.lcd.width=1778
hw.lcd.height=720
hw.lcd.density=160
```

Save this

### 2. Start the emulator

Always start with `-writable-system` and `-no-snapshot` to avoid stale state:

```bash
~/Library/Android/sdk/emulator/emulator -avd Automotive_1408p_landscape -writable-system -no-snapshot
```
> Automotive_1408p_landscape.avd is the name of my sim - yours might be different

> If the CLI command will take you to an infinite loading screen, try starting directly via the GUI directly in the Android Studio device manager

### 3. Install your APK

```bash
adb install path/to/your.apk
```