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