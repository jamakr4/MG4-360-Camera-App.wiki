# Emulator & Prototype App

Direct emulation of the original `com.saicmotor.hmi.aroundview` APK is not possible. Instead we extracted the UI resources and rebuilt the app as a standalone prototype for layout development.

## Why you can't just run the original APK of the 360 cam

Two hard blockers prevent direct emulation:

**1. System signature (`sharedUserId="android.uid.system"`)**  
The APK declares itself as a system app. Android rejects installation unless the APK is signed with the exact platform key of the running system image. The AOSP test keys (`platform.x509.pem`) only work if the emulator image was built with those same keys — which Google's pre-built automotive images are not.

**2. Native ARM library (`libavmJni.so`)**  
The actual camera rendering is done by a native `.so` compiled for the MT2712 ARM SoC in the MG4. The AAOS emulator runs under QEMU — an x86/arm64 virtual machine on your Mac. The ARM binary will either segfault immediately or produce no output. There is no camera feed to show regardless.

Even with both of those solved, the `CarSensorManager`, `CarLampManager`, and `CarGeneralClient` APIs that drive gear/blinker/speed data don't exist in the generic AAOS emulator image.

## The prototype approach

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