## Overview

```
Modify APK → Recompile → Re-sign → Copy to USB → Install on MG4
```

Modified system APKs must be re-signed before the MG4 will install them. The original SAIC signing key is not available, so we use the public AOSP test keys — these work because the MG4's Engineering Mode file manager bypasses the system signature check.

---

## Step 1 — Recompile with APKTool

After making your smali or resource changes:

```bash
apktool b 360Camera_eh32_360camera_eh32_eu_P -o 360Camera_mod.apk
```

> Run this from the parent directory of the decompiled folder.

---

## Step 2 — Get the signing tools

You need `apksigner` (included in Android SDK build-tools) and the AOSP platform keys.

**apksigner** is already installed if you have Android Studio:
```bash
~/Library/Android/sdk/build-tools/$(ls ~/Library/Android/sdk/build-tools | tail -1)/apksigner
```

**AOSP platform keys** — download once:
```bash
cd ~/Downloads
curl -o platform.x509.pem https://raw.githubusercontent.com/aosp-mirror/platform_build/master/target/product/security/platform.x509.pem
curl -o platform.pk8 https://raw.githubusercontent.com/aosp-mirror/platform_build/master/target/product/security/platform.pk8
```

---

## Step 3 — Sign the APK

```bash
~/Library/Android/sdk/build-tools/$(ls ~/Library/Android/sdk/build-tools | tail -1)/apksigner sign \
  --cert ~/Downloads/platform.x509.pem \
  --key ~/Downloads/platform.pk8 \
  --out ~/Downloads/360Camera_signed.apk \
  ~/Downloads/360Camera_mod.apk
```

You may see Java warnings about native access — these are harmless, as long as there is no `error:` in the output.

> **Note:** If you get `java.lang.IllegalArgumentException` with a Java version number, your system JDK is too new for the signing tool. Switch to JDK 17:
> ```bash
> export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home
> ```
> Then re-run the sign command.

---

## Step 4 — Copy to USB stick

The USB stick must be formatted as **FAT32**.

```
USB stick/
└── 360Camera_signed.apk
```

Eject the stick from your Mac before removing it.

---

## Step 5 — Install on the MG4

1. Plug the USB stick into the MG4's USB port
2. Open the file manager on the MG4
3. Navigate to the USB stick
4. Tap `360Camera_signed.apk`
5. Confirm installation

The MG4 will install the APK and replace the existing version. A restart of the infotainment system may be required for changes to take effect.

> ⚠️ If installation fails with a signature error, the Engineering Mode file manager is required. Access it via the Engineering Mode keyboard shortcut for your trim level (see [XDA thread](https://xdaforums.com/t/mg4-electric-aaos-9-playing-and-possibly-other-mg-models.4697712/) for the exact sequence).

---

## Reverting

Keep a copy of the original APK (extracted via APK Extractor before any modifications) so you can reinstall it the same way if needed.