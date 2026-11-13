# OEM APK extraction and inspection

**Research workflow, not a prerequisite for building the standalone app.** Keep APKs, decompiled resources/frameworks and vehicle-specific files local. Extracting something for inspection does not grant a redistribution license. Do not add these files to the app repository or wiki.

The earlier procedure below records APK Extractor / APKTool usage. Package names, storage paths and access depend on the inspected firmware; obtain tools from their official sources. For the app's own build/signing/assets, use [Building and local assets](Installing-modified-APKs).

## Getting the APK

### 1. Extract on the MG4

Install [APK Extractor](https://f-droid.org/packages/axp.tool.apkextractor/) via sideload (FAT32 USB stick). Open the app (on your MG4), find `360Camera_eh32_360camera_eh32_eu_P` and tap Extract. The APK will be saved to internal storage under a folder called something like `ExtractedApps`.

Navigate to that folder using the MG4's file manager, select the `360Camera_eh32_360camera_eh32_eu_P` folder and copy it to your USB stick.

### 2. Decompile on your computer

Install APKTool if you haven't already — [CLI](https://apktool.org) or [GUI (APKToolGUI)](https://github.com/AndnixSH/APKToolGUI) for Windows. 

Then decompile:

```bash
apktool d 360Camera_eh32_360camera_eh32_eu_P.apk
```

This gives you the full smali source and resources to work with.

## Evidence to retain locally

Record package/version, original file hash and extraction origin before drawing conclusions from a decompile. Distinguish `assets/camera_calibdata.bin` from the actual `/configure/camera_calibdata.bin`. A framework archive copied from one system is not proof that the investigated car runs identical classes. Share reviewed findings and source references, not private binaries, calibrations or whole service-document attachments. [Calibration interpretation](Correcting-the-fisheye) · [Diagnostics](Diagnostics-and-validation)
