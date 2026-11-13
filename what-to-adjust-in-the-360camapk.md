# OEM camera patch points — historical research

These notes describe patch locations in one inspected OEM build. They are retained for research and existing links, **not as changes required by the standalone app**. Line numbers, package details and speed gates are not stable interfaces across firmware. Current camera/ownership logic is in our own source; see [Native pipeline](How-to-get-access-to-the-camera-feed) and [OEM coordination](OEM-coexistence-and-recovery).

# 360° Camera APK — Structure

**Package:** `com.saicmotor.hmi.aroundview`  
**File:** `360Camera_eh32_360camera_eh32_eu_P.apk`  
**Privilege:** `sharedUserId="android.uid.system"` — shared privileged context; vendor/device access depends on platform policy

---

## Background service layer

This layer runs permanently in the background, monitors vehicle signals, and decides when to launch the camera UI.

**`CarBroadcastReceiver`**  
Observed launch entry point for `com.saicmotor.hmi.aroundview.startAVMActivity` and other registered events. Its launch/setting checks are APK-specific. A camera availability check is not a reliable prerequisite for the receiver requesting an Activity; holding our camera descriptors alone did not prevent OEM task transitions.

**`CarManager`**  
Polls `CarSensorManager` (speed, gear) and `CarLampManager` (turn signal). Determines which camera to show: rear (msg=1), left (msg=2), right (msg=3). Contains the primary speed gate (`0xf` = 15 km/h).

**`CarManagerServicePart`**  
Parallel code path to `CarManager`. Contains `BroadcastStartActivity()` and additional copies of the observed 15 km/h speed threshold. The earlier OEM-patching experiment therefore considered multiple sites; our current app does not require patching these files.

---

## Frontend layer

Only active when the camera is visible on screen.

**`AVMActivity`**  
Main activity. Receives the camera mode (1/2/3), sets `mCurDrawMode`, calls into the native engine. Contains `drawLogicProcess()` — the third speed-check location that auto-closes the camera if speed exceeds the threshold while the view is open.

**`AVMActivity$AVMRenderer`**  
OpenGL surface renderer. Calls `avmJni` (native `.so`) via JNI. Adapts to whatever dimensions the `GLSurfaceView` reports — resizing the layout is enough to change the viewport, no native changes needed.

**`AVMActivity$2`**  
Inner `BroadcastReceiver`. Listens for `com.android.systemui.ACTION_HARD_KEY_APP_CLOSE` to force-close the activity when the driver presses a hard key.

---

## Data & config

**SharedPreferences** — file: `com.saicmotor.hmi.aroundview.ConfigData`  
On-device path: `/data/data/com.saicmotor.hmi.aroundview/shared_prefs/`

| Key | Type | Default | Purpose |
|---|---|---|---|
| `LowSpeedTurnAutoStartAVM` | boolean | `true` | Enable/disable blinker camera — the in-app toggle you switched off |
| `SeclectAuxlineStatusID` | int | `0x7f080067` | Auxline pattern selection |

Note: the speed threshold is **not** in SharedPreferences — it is hardcoded at four locations in smali.

**Layout files**
- `res/layout/activity_avm.xml` — LHD (left-hand drive, Europe)
- `res/layout/activity_avm_right.xml` — RHD (UK, Japan, etc.)
- `/configure/EP21_CAL.config` — key `CAL_DRIVE_HDL_TYPE`: `0x01` = RHD, else LHD

---

## What lives where — quick reference

| What you want to change | File | What to look for |
|---|---|---|
| Speed threshold (auto-close) | `AVMActivity.smali:902` | `const/16 v9, 0xf` |
| Speed threshold (start block) | `CarManagerServicePart.smali:923` | `const/16 v2, 0xf` |
| Speed threshold (blinker gate) | `CarManagerServicePart.smali:2434` | `const/16 v1, 0xf` |
| Speed threshold (parallel path) | `CarManager.smali:359` | `const/16 v2, 0xf` |
| Tile / window size | `res/values/dimens.xml` | `avm_surfaceview_width` |
| Tile / layout | `res/layout/activity_avm.xml` | `GLSurfaceView` height + alignment |
| Blinker toggle (runtime) | SharedPreferences | `LowSpeedTurnAutoStartAVM` |

## Current receiver/data-service distinction

`CarBroadcastReceiver` also participates in boot/launch behavior. Current exclusive mode disables only that receiver and explicitly starts/verifies `.car.CarManagerServer`, rather than stopping the OEM package or treating all camera classes as one process-lifecycle contract. Its enabled state survives uninstalling our app. [Recovery and limitation](OEM-coexistence-and-recovery#restoration-and-uninstall-limitation)

A shared system UID or an observed getter is not proof that all indirect vehicle effects are impossible. The [earlier gear-selection report](Critical-bugs#reported-gear-selectiondirection-mismatch) is closed following the owner's incline-rolling clarification; it does not establish a fault in this interface.
