## Prerequisites
- Android Studio installed
- `tools/platform.pk8` and `tools/platform.x509.pem` present

---

#### 1. Make Gradle executable
```bash
chmod +x gradlew && ./gradlew assembleDebug
```

#### 2. Set Android SDK path
```bash
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties
./gradlew assembleDebug
```
> It may display some warnings — not critical.

#### 3. Find apksigner
```bash
APKSIGNER=$(ls ~/Library/Android/sdk/build-tools/*/apksigner | tail -1)
```

#### 4. Sign the APK
```bash
$APKSIGNER sign \
    --key tools/platform.pk8 \
    --cert tools/platform.x509.pem \
    --out app/build/outputs/apk/debug/app-debug-signed.apk \
    app/build/outputs/apk/debug/app-debug.apk
```

#### Output files
| File | Description |
|------|-------------|
| `app-debug.apk` | Unsigned build output |
| `app-debug-signed.apk` | Signed APK — install this |
| `app-debug-signed.apk.idsig` | Signature index — not needed |

>This process worked very unreliable for me often leaving me with a working app but the cameras had no video/the app had no access to the camera feed.

### Single Command
This command worked always for me

```
./gradlew clean assembleRelease && APKSIGNER=$(ls ~/Library/Android/sdk/build-tools/*/apksigner | tail -1) && $APKSIGNER sign --key tools/platform.pk8 --cert tools/platform.x509.pem --out app/build/outputs/apk/release/app-release-signed.apk app/build/outputs/apk/release/app-release-unsigned.apk
```
>also saved in the `build_sign_release.sh` in the tools folder 

### Automation scripts
In the tools folder you can find automation scripts for the building and signing - however they are not written by me and only worked to an extend - so I would stick with the command above. 