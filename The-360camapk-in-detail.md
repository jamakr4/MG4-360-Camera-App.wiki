## After decompiling the app with apk tool, you will se the following folder structure:

```plaintext
360Camera_eh32_360camera_eh32_eu_P/
├── AndroidManifest.xml
├── apktool.yml
├── assets/
├── lib/
│   └── arm64-v8a/
│       └── libavmJni.so        — native OpenGL camera engine (not emulatable)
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