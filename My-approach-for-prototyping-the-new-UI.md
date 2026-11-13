# Early UI prototype — historical record

This page records the first OEM-resource/layout prototype. Its file-copy tables and placeholder views are history, not the current standalone app's implementation. Current synthetic native/GLES fixtures can render 2D/3D cameras, PDC and steering without real vehicle inputs; see [Emulator and debug fixtures](Emulating-for-development). The current 3D model is separately licensed artwork rather than the OEM vehicle image.

# Emulator & Prototype App

Direct operation of the inspected OEM APK was not achieved in the original emulator setup. The early work therefore rebuilt a resource/layout prototype for UI development. This is an observation about that setup, not a universal claim that no OEM code can ever load in a compatible virtual environment.

## Why you can't just run the original APK of the 360 cam

Two hard blockers prevent direct emulation:

**1. System signature (`sharedUserId="android.uid.system"`)**  
The inspected APK requested the system shared UID. Acceptance depends on the running image's signing/shared-UID policy; public AOSP test keys are not universally accepted. Do not infer vehicle compatibility from a separately signed emulator fixture.

**2. Native ARM library (`libavmJni.so`)**  
The inspected native renderer depends on its ABI, linked vendor environment and camera devices. A matching ARM64 emulator removes an ISA mismatch but does not create MG4 V4L2 hardware or the OEM service/driver contracts. Native load, UI drawing and obtaining actual camera images are separate questions.

The SAIC-specific manager shapes used for gear/lamp/general data are also not guaranteed in a generic AAOS image. Current tests use explicit synthetic sources and service fixtures rather than assuming those vendor APIs exist.

## The original prototype approach

I extracted all the UI resources from the decompiled APK and rebuilt the activity in a normal (non-system) Android app. The camera area is replaced with colored placeholder views.

### Files copied 1:1

| Source (APK) | Destination (prototype) |
|---|---|
| `res/layout/activity_avm.xml` | `app/src/main/res/layout/activity_avm.xml` |
| `res/layout/activity_avm_right.xml` | same |
| `res/layout/activity_avm_light.xml` | same |
| `res/layout/set_manage.xml` | same |
| `res/layout/pdc_top_warning_layout.xml` | same |
| `res/drawable/` + `res/drawable-mdpi/` | all PNGs and XML selectors |
| `res/values/colors.xml` | merged into prototype colors.xml |
| `res/values/dimens.xml` | copied, mdpi overrides preserved |
| `res/values/strings.xml` | merged |

### Files modified

**`AVMActivity.smali` → `AVMActivity.kt`**  
The original smali bytecode was rewritten in Kotlin. Key changes:
- `GLSurfaceView` replaced with plain `View` placeholders (colored per camera: Rear=red, Front=orange, Left=amber, Right=blue, Top=green)
- `avmJni` calls removed entirely
- Camera switching logic reimplemented in Kotlin using `CamType` enum
- PDC direction areas wired as tap targets for camera selection
- Swipe gesture detector added for fullscreen ↔ split mode toggle

**`res/layout/activity_avm.xml`**  
- `GLSurfaceView` → `FrameLayout` + `View` placeholder + label
- Layout restructured to three-column: PDC (400dp) | active cam (fill) | top view (400dp)
- `warningBanner` ID added to the anonymous warning `RelativeLayout`
- `carImageView` removed (was an overlay on the GL surface, meaningless without it)

### Files newly created

| File | Purpose |
|---|---|
| `activity_avm_split.xml` | Split screen layout — PDC left, active cam + L/R cams center, top view right |
| `settings_dialog.xml` | Redesigned settings dialog (not in original) |
| `widget/RelativeRadioGroup.kt` | Single-selection RadioButton group (ported from smali) |
| `res/drawable/bg_settings_card.xml` | Dark rounded card background for settings |

### Known differences from the real app

- No camera feed — colored placeholders only
- No CAN bus data — gear/blinker simulated via PDC tap targets
- No speed threshold enforcement
- `set_manage.xml` (classic settings) kept alongside
- `settings_dialog.xml` for comparison

<img width="1123" height="530" alt="Screenshot 2026-05-07 at 15 55 38" src="https://github.com/user-attachments/assets/4a9e26f0-86e7-4cc3-8877-ea026ac6a6a8" />

> First Prototype

## Current replacement for this workflow

Use the app's Java/C++ source, debug-only synthetic inputs and the existing `tools/start_debug.sh` entry points. A model-dependent 3D test still requires the locally prepared licensed binary. Historical copied-resource notes do not grant redistribution rights to OEM assets; no OEM APK, resource archive or private vehicle image is added by this wiki update. [Build/assets](Installing-modified-APKs) · [Validation limits](Diagnostics-and-validation)
