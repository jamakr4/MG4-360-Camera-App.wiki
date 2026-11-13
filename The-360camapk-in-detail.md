# OEM camera APK contents

**Historical inspection of the stock APK.** These names/paths are an observed OEM layout, not the source tree or asset policy of `com.drivehub.kamera`. The standalone app uses its own native capture/projection integration and a separately licensed MG4 model. [Current architecture](How-to-get-access-to-the-camera-feed)

## Observed decompiled structure

```plaintext
360Camera_eh32_360camera_eh32_eu_P/
├── AndroidManifest.xml
├── apktool.yml
├── assets/
├── lib/
│   └── arm64-v8a/
│       └── libavmJni.so        — OEM native renderer; vendor/device dependent
├── original/
├── smali/
│   └── com/saicmotor/hmi/aroundview/
│       ├── AVMActivity.smali
│       ├── CarManager.smali
│       ├── CarManagerServicePart.smali
│       └── ...
├── unknown/
│   └── META-INF/               — androidx + material .version manifests, irrelevant for mod
└── res/
    ├── anim/                   — animation XMLs (androidx)
    ├── animator/               — property animator XMLs (androidx)
    ├── color/                  — color state lists
    ├── color-night/            — night mode color overrides
    ├── drawable/               — app PNGs + XML selectors (density-independent fallback)
    ├── drawable-mdpi/          — ★ main app assets (car, camera overlays, PDC arcs)
    ├── drawable-night/         — night mode asset overrides
    ├── drawable-[hdpi|xhdpi|xxhdpi|xxxhdpi]/  — density variants (mostly androidx)
    ├── drawable-ldrtl-*/       — RTL mirrored drawables
    ├── drawable-watch/         — wearable variants (unused on MG4)
    ├── interpolator/           — animation interpolators (androidx)
    ├── layout/                 — ★ activity_avm.xml, set_manage.xml, pdc_top_warning_layout.xml
    ├── layout-land/            — landscape layout overrides
    ├── layout-ldrtl/           — RTL layout overrides
    ├── layout-sw600dp/         — tablet layout overrides
    ├── layout-watch/           — wearable layouts (unused)
    ├── mipmap-[mdpi→xxxhdpi]/  — launcher icon densities
    ├── mipmap-anydpi/          — vector launcher icon
    ├── values/                 — ★ colors.xml, dimens.xml, strings.xml, ids.xml
    ├── values-mdpi/            — ★ mdpi dimension overrides (MG4-specific)
    ├── values-night/           — night mode value overrides
    ├── values-v28/             — API 28 specific overrides
    ├── values-[af|am|ar|...]/  — 70+ locale translations (androidx strings)
    ├── values-[hdpi|large|small|land|port|w*dp|h*dp]/ — screen config overrides
    └── xml/                    — misc XML configs (androidx backup rules etc.)
```

## Current integration boundary

The OEM `libavmJni.so`, vehicle calibration and OEM graphics are not dependencies to copy into our runtime renderer. Native ABI compatibility alone does not supply physical V4L2 cameras or vendor services in an emulator. APK-bundled calibration is a possible OEM fallback, not proof of a universal vehicle calibration. See [Calibration and projection](Correcting-the-fisheye), [Build/local assets](Installing-modified-APKs) and [OEM coexistence](OEM-coexistence-and-recovery).
