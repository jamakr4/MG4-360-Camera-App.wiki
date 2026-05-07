# 360° Camera APK — Structure

**Package:** `com.saicmotor.hmi.aroundview`  
**File:** `360Camera_eh32_360camera_eh32_eu_P.apk`  
**Privilege:** `sharedUserId="android.uid.system"` — runs as system, required for CAN bus access

---

## Background service layer

This layer runs permanently in the background, monitors vehicle signals, and decides when to launch the camera UI.

**`CarBroadcastReceiver`**  
Entry point. Receives `com.saicmotor.hmi.aroundview.startAVMActivity` from the launcher. Checks whether `LowSpeedTurnAutoStartAVM` is enabled before forwarding to the activity.

**`CarManager`**  
Polls `CarSensorManager` (speed, gear) and `CarLampManager` (turn signal). Determines which camera to show: rear (msg=1), left (msg=2), right (msg=3). Contains the primary speed gate (`0xf` = 15 km/h).

**`CarManagerServicePart`**  
Parallel code path to `CarManager`. Contains `BroadcastStartActivity()` and two additional copies of the 15 km/h speed threshold. Both files need to be patched.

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