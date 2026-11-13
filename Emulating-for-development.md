# Emulator and debug fixtures

An emulator is useful for UI, native/GLES math and lifecycle tests. It does not emulate MG4 V4L2 hardware, OEM ownership, ECU behavior or vehicle safety. [Issue and report history](Critical-bugs) · [Validation limits](Diagnostics-and-validation)

## Display assumptions

The research head unit has a nominal **1920 × 720** landscape display. The original wiki reserved a permanent 142-pixel left sidebar and mandated 1778 × 720 layouts. That describes an older launcher presentation, not the current app's invariant.

The maintainer reports an **Asian-market configuration with a different 12.3-inch infotainment display**. Its resolution, aspect ratio, pixel density and software stack are unknown; the investigated head unit's AAOS 9, hardware and vendor interfaces must not be assumed to apply. Display diagonal alone does not define an emulator profile or establish app compatibility. See [the platform variant and remaining unknowns](Introduction-to-the-MG4-infotainment#reported-asian-market-123-inch-configuration).

The app hides the SAIC side navigation in its own main view/dialogs and handles actual window insets. The status bar is configurable, and temporary system controls must not force a camera-session restart. Use the actual available display/window region; do not hard-code a universal 1778-pixel width or assume another firmware/trim has identical geometry. See [SAIC bar visibility and inset implementation](Additional-features#hiding-the-saic-navigation-and-status-bars).

Use a matching **arm64** AVD for the currently built arm64-v8a JNI library. A generic x86 image is not automatically a native-camera test environment. An automotive image also commonly has multiple Android users.

```sh
adb devices -l
adb -s <serial> shell am get-current-user
```

Target that device/user deliberately. The helper detects the foreground user; it does not assume user 0 or that only one emulator exists.

For approximate layout work, stop the AVD before editing its `config.ini`; use `hw.lcd.width=1920`, `hw.lcd.height=720`, `hw.lcd.density=160` for the existing research-display fixture. This is not a profile for the uncharacterized 12.3-inch configuration. Different sizes remain useful regression cases. Find the actual AVD name with `emulator -list-avds`; do not copy a machine-specific AVD path as a universal name. Device Manager is a valid way to start it; writable-system is not a requirement for the app's synthetic rendering fixtures.

## Existing debug entry points

From the **app repository root**:

```sh
./tools/start_debug.sh --help
./tools/start_debug.sh --serial emulator-5554 --view birdseye
./tools/start_debug.sh --serial emulator-5554 --view curbside --region side
./tools/start_debug.sh --serial emulator-5554 --view wheels
./tools/start_debug.sh --serial emulator-5554 --build --view birdseye
```

`--build` builds/installs then opens the selected debug activity; `--install` uses the existing debug APK. Release APKs do not include these activities. Multiple devices require a selection or explicit `--serial`; non-interactive use should always specify one. The script does not boot an emulator or import a camera export.

It uses a data-preserving reinstall and does not uninstall to work around a signature conflict. Resolve signing/version compatibility deliberately. The older `install_debug_sim.sh` and platform-specific installers have different behavior; do not assume every helper preserves existing data. [Build/signing reference](Installing-modified-APKs)

## Synthetic capabilities

| Fixture | What it exercises |
|---|---|
| Birdseye debug | Synthetic camera pattern through the live UYVY/GLES contract, 2D/3D switch, orbit, pinch/reset, zoom buttons, eight prepared paints and model steering |
| Synthetic rear PDC | Four explicitly known, differently spaced colored bars for rendering checks; no vehicle reads or production distance table |
| Manual steering slider | Visual front-wheel rotation independent of a sensor |
| Curbside debug | Wheel/whole-side projection comparison, automatic framing, manual diagnostic points and missing coverage |
| Wheel-rotation debug | Existing wheel-view rotation/layout experiment |

The synthetic pattern is labeled as such. It is not a vehicle camera screenshot, and a successful reconstruction verifies the chosen mathematics rather than physical calibration. Optional live-steering mode uses the real reader and therefore has a different evidence/safety boundary from the manual slider.

The original “only colored placeholders are possible” prototype description is obsolete for this app: native synthetic GLES rendering now works. Emulating an actual OEM APK remains a separate problem involving signature, native ABI, vendor services and physical devices, not simply an inability to draw the UI.

## Private replay

Use one complete export produced by the app's **Export four camera images** transaction. Keep the host copy under ignored `local-private/camera-snapshots/<export-id>/`, outside all Android source/assets directories.

```sh
python3 tools/birdseye/load_private_capture.py \
  --serial emulator-5554 \
  --source local-private/camera-snapshots/<export-id> --launch birdseye

./tools/start_debug.sh --serial emulator-5554 --view curbside \
  --capture <export-id> --region front
```

The importer validates the export, uses the foreground Android user and the debuggable app's private files, verifies copied hashes, and publishes a new import rather than modifying an APK. An existing import is not silently overwritten. Keep the full export/manifest together. The debug UI must remain visibly labeled private/synthetic as appropriate.

The imported recordings are not compiled into debug/test/release APKs by this workflow. Do not use legacy ignored test-asset directories to package house/vehicle imagery. Do not publish screenshots from private replay; diagnostic coordinates, snapshots and derived crops can reveal the same scene as their originals.

For host-only experiments, `tools/birdseye/BirdseyePreview.java` and `CurbsidePreview.java` use local inputs. Commands and class dependencies are documented in `tools/birdseye/README.md`. A real 720 × 480 reference image must be spatially interpreted correctly; a screen montage or blindly enlarged field is not a calibration reference.

## Reproduction and test boundaries

Run synthetic UI/GLES/native tests without opening actual vehicle nodes. Missing-device errors on an emulator do not prove OEM contention. A model-load failure may instead mean the local binary is missing or mismatched; inspect its metadata and startup-protection state.

An emulator cannot test motion-triggered OEM launch behavior, physical camera positions, all firmware signatures/permissions or actual engaged gear. The earlier gear-selection report was closed after the owner clarified incline-related rolling involving Auto Hold/Hill Hold; emulator results were not the basis for that resolution. Use [Diagnostics and validation](Diagnostics-and-validation) for interpreting tests and preparing reviewed evidence.
