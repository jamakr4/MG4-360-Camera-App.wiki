# Building, signing and locally supplied assets

This retained URL now documents the **standalone `com.drivehub.kamera` app**. Rebuilding a modified OEM camera APK is a different, historical workflow: [OEM installation research](Installing-modified-APKs-(USB)). The current app does not require launcher smali patches or an OEM package replacement.

## Build environment and platform boundary

The reviewed project is Java 11 source with native C++17, Android Gradle/SDK tooling and an **arm64-v8a** native ABI. It currently compiles against SDK 36.1 and has Android 9 / API 28 as its minimum. Use a JDK supported by the repository's Gradle/Android plugin combination; Android Studio's JBR is suitable for the recorded local builds. `tools/java_env.sh` selects a usable configured/local JDK.

1. Install the Android SDK, matching build tools, NDK and CMake through the normal SDK tooling. Android Studio generates the ignored `local.properties` with `sdk.dir`.
2. Obtain the **OpenCV Android SDK** (`opencv-android-sdk.zip`, not a desktop OpenCV package). `app/src/main/cpp/CMakeLists.txt` currently points at a machine-local OpenCV path; configure `OpenCV_DIR` for the local Android SDK. Required modules are `core` and `imgproc`, linked statically.
3. Prepare the optional sound and the model binary below for the desired runtime features/tests.
4. Run build/tests from the **app repository root**, not the separate wiki repository.

The manifest requests `android.uid.system` shared UID, protected/vendor permissions, overlay access and direct camera-node access. Signing, actual platform grants and SELinux/device policy all matter. The repository's platform keys do not prove that an arbitrary MG firmware will accept an APK or grant access. An emulator UI test is not a substitute for that compatibility check.

The [reported Asian-market 12.3-inch configuration](Introduction-to-the-MG4-infotainment#reported-asian-market-123-inch-configuration) has an unknown software stack and unverified hardware/interfaces. The build's API/ABI, signing assumptions and vendor dependencies are not evidence of compatibility with it. Its display resolution is also unknown.

## Build and release artifacts

```sh
./gradlew --no-daemon testDebugUnitTest assembleDebug assembleDebugAndroidTest
./gradlew --no-daemon lintDebug lintRelease
./tools/build_sign_release.sh
```

The release helper builds, signs using the existing project `tools/platform.pk8` / `platform.x509.pem`, and writes the checksum **after signing**:

```text
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk
app/build/outputs/apk/release/MG4-360-Camera-App-v<version>-release.apk
app/build/outputs/apk/release/MG4-360-Camera-App-v<version>-release.apk.sha256
```

The ordinary Gradle debug APK is debug-signed, not “unsigned”. It may work for synthetic emulator development but be incompatible with a vehicle's shared UID/signature requirements. A differently signed update can be rejected. The earlier wiki's claim that one shell command “always works” was a local observation, not a firmware-independent guarantee.

`build_sign_release.sh` performs a clean build, so keep any required comparison artifacts outside generated build output. The script prints upload instructions; executing the local build does not itself publish a release. [OTA artifact contract](OTA-Update#release-asset-requirements)

Platform-specific `.bat` helpers also exist; inspect their local SDK paths and installation behavior. `tools/install_debug_sim.sh` can uninstall on signature mismatch, which deletes app data. For data-preserving debug updates, use `tools/start_debug.sh` and resolve incompatible signing explicitly rather than treating uninstall as harmless.

## Optional notification sound

The locally supplied `notification_sound_7062_henrycena82595.ogg` is ignored under `app/src/main/res/raw/`. The app resolves it dynamically; a clean clone builds without it and skips that optional banner sound.

Source: [notification-sound-7062 by HenryCena82595](https://freesound.org/s/731783/), [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Obtain it under its terms, convert to Ogg/Vorbis if necessary, and place it at:

```text
app/src/main/res/raw/notification_sound_7062_henrycena82595.ogg
```

Keep its attribution/license information. This documentation update does not supply or convert the sound.

## Local MG4 mesh and matching metadata

For 3D, supply **`app/src/main/assets/mg4/model3d/car.meshbin`** with matching `model.json`, `paint-variants.json` and paint PNGs. The validated binary has no runtime OBJ fallback. Missing/mismatched geometry makes 3D unavailable and falls back to 2D; model-dependent tests require a valid matching model.

Already versioned: eight 2D vehicle PNGs and registration metadata, eight 3D paint atlases, the base atlas, material/model metadata and attribution. Intentionally local: the original GLB, Blender scenes, intermediate `car.obj` and final `car.meshbin`.

The original [MG4 GLB by MattDoesBlender](https://sketchfab.com/3d-models/2025-mg-mg4-glbmgmotorcommx-ee2e3b0e1a7b481cb2c08e6fc6d2ed9e) and derived artwork are [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), separate from GPL app code. Keep attribution and derived-asset license information with the export. Store source scenes/work directories under `local-private/`, outside compiled Android asset trees.

### Preparation pipeline

Use Blender 5.x and the checked-in Python exporters. Output directories must be new/empty where the scripts require it. A typical pipeline, from the app repository root:

```sh
blender --background --factory-startup --python tools/birdseye/render_topview.py -- \
  --input /path/to/original-mg4.glb --output local-private/model-work/scene

blender --background --factory-startup --python tools/birdseye/export_car_model.py -- \
  --blend local-private/model-work/scene/mg4-topview.blend \
  --output local-private/model-work/model

blender --background --factory-startup --python tools/birdseye/export_car_paints.py -- \
  --blend local-private/model-work/scene/mg4-topview.blend \
  --model-dir local-private/model-work/model \
  --paints app/src/main/assets/mg4/birdseye/color-renders.json \
  --output local-private/model-work/paint-export
```

Copy the base model export into `app/src/main/assets/mg4/model3d/`, then overlay the paint export **as a matching set**. The paint exporter updates the base atlas and metadata too; copying only the colored PNGs is insufficient. Then compile:

```sh
python3 tools/birdseye/compile_car_mesh.py \
  --model-dir app/src/main/assets/mg4/model3d
```

The standard-library-only compiler checks the OBJ hash/groups, writes the binary atomically and updates `runtime_mesh` metadata. Use `--overwrite` deliberately for regeneration. The runtime format is little-endian `MG4MSH01`, version 1, eight Float32 values per vertex, with bounded body/four-wheel ranges and pivots. The exporter targets about 88,000 triangles, within the 100,000-triangle limit.

Keep metadata/atlases together when reviewing regenerated assets. Both OBJ and binary remain ignored; APK packaging excludes `car.obj` / `car.mtl` and includes the binary. Do not place original GLBs or Blender files under runtime assets merely because those paths are ignored by Git: Git ignore is not an APK exclusion rule.

`render_car_colors.py` optionally regenerates the 2D color artwork from the same scene. `inspect_model.py` is a Blender inspection helper; normal builds need neither Blender nor Python after a valid binary is prepared. The repository's `tools/birdseye/README.md` has the detailed render/export recipe.

## Calibration, replay data and verification

Actual vehicle calibration is read from `/configure/camera_calibdata.bin` on the device; it is not a build asset. Do not replace it with an extracted OEM bundled fallback. Real camera exports and OEM APK/framework reference files remain private and are not prerequisites for an ordinary app build.

Synthetic debug sources need no vehicle calibration or photographs. For controlled local replay, use the [private import workflow](Emulating-for-development#private-replay) rather than copying images into source/assets folders. Model-dependent synthetic tests still need the licensed local geometry.

Check packaged asset names, native ABI, versionCode/versionName and release signature before distributing an artifact. SHA-256 must match the signed APK; do not infer it from an unsigned build. Read [Critical bugs](Critical-bugs) and [validation limits](Diagnostics-and-validation) before treating a successful build as a safe vehicle release.
