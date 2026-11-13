# UI, preferences and external integrations

This page maps UI-facing behavior to the technical interfaces behind it. Detailed camera, recording and OEM ownership behavior is maintained on the relevant subsystem pages.

## Signal preview and route selection

Signal Cam can use **Fast** or **Enhanced** preview quality. Fast samples a spatial field; Enhanced combines fields with motion-aware interpolation at higher processing cost. A displayed increase in draw FPS does not prove more distinct camera input frames.

`SignalService` routes left/right indication, reverse priority and Digital Rearview into separate app outputs. The central MainActivity camera follows the indicator only while the signal is active, then returns to the gear-based D/R selection. Routing an existing native consumer is different from opening another camera session.

Turn-signal windows can be moved/resized; compact view crops the left and right edges independently. Geometry uses the measured window/display region rather than assuming a permanent SAIC sidebar. Smooth Entry reveals a panel after frame/texture readiness. [Camera pipeline](How-to-get-access-to-the-camera-feed) · [Digital Rearview](Digital-Rearview-and-IPK)

Repeated launcher/hard-key starts can toggle an already visible MainActivity closed. Automatic `MainActivity.ACTION_SHOW_CAMERA` routes show the requested camera instead of performing that launcher toggle. The hard-key close contract uses `com.android.systemui.ACTION_HARD_KEY_APP_CLOSE` and the target `PACKAGE_NAME`; the OEM controller's bounded use of that contract is documented [separately](OEM-coexistence-and-recovery).

## Hiding the SAIC navigation and status bars

`ui/AppSystemBars.java` implements window-local immersive visibility for the main camera activity, TileView and app dialogs. The two bars have separate policies:

| Bar | Current policy |
|---|---|
| SAIC side navigation | Always hidden in these app windows |
| Top SAIC status bar | Controlled by `Settings → Display → Show status bar`; visible by default. Turn it off to hide both bars. The saved key is `showStatusBar`. |

Activities call `AppSystemBars.apply(getWindow())`. Dialogs use `AppSystemBars.showDialog(dialog)` so they inherit the policy before taking focus. An unconfigured dialog can otherwise reveal system controls while the activity behind it remains immersive.

On **Android 9 / API 28**, the helper combines the existing decor-view flags with:

```text
SYSTEM_UI_FLAG_LAYOUT_STABLE
SYSTEM_UI_FLAG_LAYOUT_HIDE_NAVIGATION
SYSTEM_UI_FLAG_LAYOUT_FULLSCREEN
SYSTEM_UI_FLAG_IMMERSIVE_STICKY
SYSTEM_UI_FLAG_HIDE_NAVIGATION
```

It adds `SYSTEM_UI_FLAG_FULLSCREEN` when the status bar should be hidden, or clears that bit when the status bar should remain visible. The legacy flag path applies below API 30. The helper also uses AndroidX `WindowInsetsControllerCompat`: hide `WindowInsetsCompat.Type.navigationBars()`, hide/show `WindowInsetsCompat.Type.statusBars()` according to the preference, and use `BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE`.

`WindowCompat.setDecorFitsSystemWindows(window, false)` keeps layout under app control. `AppSystemBars.contentInsets(...)` reserves display-cutout space and the status bar only when selected; transient navigation bars overlay the camera area instead of shrinking it. This avoids treating the former SAIC sidebar width as a permanent camera-layout margin.

On the observed SAIC stack, vehicle UI can reset visibility without a focus change. A per-window guard therefore reapplies the policy on focus, legacy visibility and inset changes, coalesces pending work, and retries while navigation remains visible and the window is focused. Detachment cancels pending work. `showDialog` temporarily marks a new dialog non-focusable, applies visibility before/after showing, then restores its focus flag.

Swiping inward from a screen edge can temporarily reveal the hidden controls. These policies belong to the relevant app windows; the launcher and other OEM screens retain their own window policies. Screen dimensions and OEM behavior on another firmware still require confirmation.

For the [reported Asian-market 12.3-inch configuration](Introduction-to-the-MG4-infotainment#reported-asian-market-123-inch-configuration), both display geometry and the software/SystemUI stack remain unknown. The bar-hiding behavior above has not been established for that configuration.

## Saved Parking state

2D/3D mode, eight vehicle colors, Wheels/Sides selection, per-axle correction modes, side correction and missing-area highlight are preferences. Mode or paint changes reuse existing camera sessions.

- Wheels: `none`, `basic`, `advanced`, independently by axle. Legacy booleans migrate to none/basic; custom basic angles remain available in Dev.
- Sides: `none` or `straight`; this is a separate projection choice, not the same map as Advanced Wheels.
- The initial main surround mode is 2D; 3D startup protection may force a 2D fallback while preserving usable camera outputs.

These mappings and their geometric limits are explained in [Calibration and projection](Correcting-the-fisheye).

## External receivers and MG4Control

The manifest advertises two exported receivers with localized labels and `com.mg4.control.action.SHORTCUT` for compatible MG4Control App function discovery. Their bodies still filter their **own action strings**; do not treat the discovery action as a generic execution payload.

| Receiver | Execution action | Extras / behavior |
|---|---|---|
| `.dashcam.DashcamEventTriggerReceiver` | `com.drivehub.kamera.action.TRIGGER_DASHCAM_EVENT` | Event capture when rolling; future-only event recording otherwise |
| `.signal.DigitalRearviewTriggerReceiver` | `com.drivehub.kamera.action.SET_DIGITAL_REARVIEW` | Boolean `enabled` sets an explicit state; omitting it toggles |

The companion apps remain supported. Compatible MG4Control versions expose **Save dashcam event** and **Toggle digital rearview** as App functions; configuring its Broadcast option remains useful for explicit `enabled=true/false` behavior. [Integration reference](https://github.com/SliDeeN/MG4Control/issues/172#issuecomment-6522784068)

These example commands **execute** the named actions; they are not read-only diagnostics and were not executed as part of this documentation update:

```sh
adb shell am broadcast --user <foreground-user-id> \
  -a com.drivehub.kamera.action.TRIGGER_DASHCAM_EVENT \
  -n com.drivehub.kamera/.dashcam.DashcamEventTriggerReceiver

adb shell am broadcast --user <foreground-user-id> \
  -a com.drivehub.kamera.action.SET_DIGITAL_REARVIEW \
  -n com.drivehub.kamera/.signal.DigitalRearviewTriggerReceiver --ez enabled true
```

Use the actual foreground Android user on multi-user AAOS, not a universal assumption of user 0. Do not document private RecordingService actions as supported external continuous-recording start/stop broadcasts when no matching exported command receiver exists in this reviewed branch.

## Dev controls and diagnostics

Five taps on the version label reveal Dev. Technical controls include recording FPS, basic wheel angles, model preloading/protection reset, steering scale/inversion, polling rates, the performance overlay, storage override and reset defaults.

Camera snapshot export is a one-shot tap on existing sessions. Factory recording export reads existing OEM files; neither tool starts the factory recorder. Real data import for the debug views uses app-private replay files, not compiled assets. [Diagnostics and validation](Diagnostics-and-validation) · [Emulator/debug fixtures](Emulating-for-development)

Aggressive polling, repeated model work and storage settings can change load. Default/reset behavior and a passing synthetic test are not a universal guarantee that a firmware interaction is safe.

## Localization and contributing a language

Android selects resources using the device locale. The reviewed app contains **English fallback, German and French**. French was missing from this page's earlier description.

Translations span `values/`, `values-de/` and `values-fr/`, including multiple feature-specific XML files. A contributor must translate the corresponding default resources, not only `strings.xml`. Keep keys, format placeholders and plural/markup structure intact; absent translations fall back to English. Do not change intentionally fixed model/creator identifiers or wire protocol values.

Debug-only strings have their own source-set resources and need not be presented as vehicle release features. Verify localized layout widths, accessibility descriptions and resource references in addition to literal translation.
