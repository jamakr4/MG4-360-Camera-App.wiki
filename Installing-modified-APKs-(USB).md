# Historical OEM APK rebuild / installation experiments

> ⚠️ **Not the build/install procedure for the standalone camera mod.** The current app does not replace the stock package. OEM persistent-package, signature, permission and firmware rules can reject an update or prevent a simple rollback. An Engineering Mode file manager is not established as a universal cryptographic-signature bypass. Do not apply these historical examples as a current vehicle-recovery procedure.

Use [Building, signing and local assets](Installing-modified-APKs) for our own app. Preserve the original research below as context for inspected builds; its commands are examples, not verified instructions for another firmware. [OEM component recovery](OEM-coexistence-and-recovery) covers the much narrower receiver-state restoration.

## Overview

```
Modify APK → Recompile → Re-sign → Copy to USB → Install on MG4
```

The earlier experiments rebuilt and signed modified APKs using public AOSP test keys. Installation acceptance depends on platform signature/shared-UID policy and package update restrictions. The earlier assertion that a file manager universally bypasses signature checks was not established and must not be relied upon.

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

Some local Java versions emitted native-access warnings. Check the tool exit status and explicit APK signature verification; the absence of a literal `error:` string is not sufficient verification.

> Historical workaround for one tool/JDK combination: a compatible installed JDK was selected as below. That exception alone does not prove a universal “JDK too new” diagnosis; confirm the actual tool/JDK versions first:
> ```bash
> export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home
> ```
> Then re-run the sign command.

---

## Step 4 — Copy to USB stick

FAT32 was used in the recorded USB workflow. Other filesystem/mount support is firmware-dependent, so this is not a universal format requirement.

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

This was the attempted installation flow. It does not establish that a given OEM persistent/system package can be replaced by an ordinary update on current firmware, or that rebooting repairs a rejected/incompatible package.

> A signature error requires identifying the actual signing/shared-UID/package policy. Trying a different file manager is not a verified general solution. The [XDA research thread](https://xdaforums.com/t/mg4-electric-aaos-9-playing-and-possibly-other-mg-models.4697712/) records community context, not a guarantee for another firmware.

---

## Reverting

Keep the original APK and provenance for research, but do not assume that reinstalling it restores a persistent/system package or other changed component state. A tested, firmware-specific recovery path is a separate requirement. This is distinct from our app's documented OEM receiver enablement command.
