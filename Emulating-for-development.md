# MG4 Display Specs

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

>⚠️ All layouts, dimension values, and GLSurfaceView sizes must be designed for **1778×720px**, not the full 1920×720px. Using full width will cause elements to be obscured by the icon bar.

## Emulator setup — step by step
>Some of the apps (including the launcher it self) can't be emulated (or at least I wasn't able to get it working). The 360 Cam works to a certain extend (the cam image/video-feed will remain black in the emulator).

Android Studio's Device Manager does not expose a resolution field in the UI. You must edit the AVD config directly.

### 1. Edit the config file

```bash
nano ~/.android/avd/Automotive_1408p_landscape.avd/config.ini
```

> `Automotive_1408p_landscape` is the name of the AVD used during development — yours might be different. Run `~/Library/Android/sdk/emulator/emulator -list-avds` to find your AVD name.

Search for `hw.lcd.width` (Ctrl+W in nano) and set:

```
hw.lcd.width=1778
hw.lcd.height=720
hw.lcd.density=160
```

Save with `Ctrl+X` → `Y` → Enter.

### 2. Start the emulator

**Recommended:** Start directly via Android Studio's Device Manager (play button next to the AVD). This avoids cold boot issues on Apple Silicon that can cause indefinite loading screens.

**Via terminal:**
```bash
~/Library/Android/sdk/emulator/emulator -avd Automotive_1408p_landscape -writable-system -no-snapshot
```

> If the terminal command results in an infinite loading screen, use Android Studio's Device Manager instead.  
> Use `-no-snapshot` after changing the AVD resolution to avoid loading a stale snapshot with the old dimensions. On subsequent starts you can omit it.

### 3. Install your APK

```bash
adb install path/to/your.apk
```

For reinstalling over an existing version:
```bash
adb install -r path/to/your.apk
```



## Automation for emulator installation

The install_app.sh script automates the build, installation, and launch process.

```
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
cd "$ROOT_DIR"

SERIAL="${ANDROID_SERIAL:-emulator-5554}"
PACKAGE_NAME="com.drivehub.kamera"
MAIN_ACTIVITY="${PACKAGE_NAME}/.MainActivity"
APK_PATH="app/build/outputs/apk/debug/app-debug.apk"
SDK_DIR="${ANDROID_SDK_ROOT:-${ANDROID_HOME:-/Users/jan/Library/Android/sdk}}"
OPEN_SETTINGS=0
SCREENSHOT_PATH="${SCREENSHOT_PATH:-/tmp/drivehub_settings_open.png}"

usage() {
  echo "Usage: $0 [--serial emulator-5554] [--open-settings] [--screenshot /tmp/file.png]"
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --serial)
      SERIAL="${2:?Missing serial value}"
      shift 2
      ;;
    --open-settings)
      OPEN_SETTINGS=1
      shift
      ;;
    --screenshot)
      SCREENSHOT_PATH="${2:?Missing screenshot path}"
      OPEN_SETTINGS=1
      shift 2
      ;;
    -h|--help)
      usage
      exit 0
      ;;
    *)
      echo "Unknown argument: $1" >&2
      usage >&2
      exit 2
      ;;
  esac
done

if [[ ! -f local.properties ]]; then
  echo "sdk.dir=${SDK_DIR}" > local.properties
fi

echo "Building debug APK..."
./gradlew :app:assembleDebug

echo "Waiting for Android device: ${SERIAL}"
adb -s "$SERIAL" wait-for-device

echo "Installing ${APK_PATH}..."
adb -s "$SERIAL" install -r "$APK_PATH"

echo "Stopping previous app instance..."
adb -s "$SERIAL" shell am force-stop "$PACKAGE_NAME"

echo "Launching ${MAIN_ACTIVITY}..."
adb -s "$SERIAL" shell am start -n "$MAIN_ACTIVITY" >/dev/null

if [[ "$OPEN_SETTINGS" -eq 1 ]]; then
  echo "Opening settings dialog and capturing screenshot..."
  sleep 1
  adb -s "$SERIAL" shell input tap 50 575
  sleep 1
  adb -s "$SERIAL" shell screencap -p /sdcard/drivehub_settings_open.png
  adb -s "$SERIAL" pull /sdcard/drivehub_settings_open.png "$SCREENSHOT_PATH" >/dev/null
  echo "Screenshot: ${SCREENSHOT_PATH}"
fi

echo "Done."

```

**Options**
* --serial <id>: Target device ID (Default: emulator-5554).

* --open-settings: Automatically triggers the settings dialog via UI tap.

* --screenshot <path>: Captures a screenshot after opening settings.

>Note: The UI interaction (input tap) uses fixed coordinates. If using a custom screen resolution, adjust the coordinates in the script.