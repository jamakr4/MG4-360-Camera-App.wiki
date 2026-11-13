# Diagnostics, evidence and validation limits

> ⚠️ The [reported gear-selection/direction mismatch](Critical-bugs#reported-gear-selectiondirection-mismatch) remains unresolved. This page is not a procedure for reproducing it by driving. Historical moving-vehicle checklists remain suspended.

## Start with the observed layer

A camera label, a black panel, a lifecycle property and a device descriptor report different things. “Paused for OEM” or “no image” alone does not prove that our app closed a camera device.

| Question | Evidence to inspect |
|---|---|
| Is a device still open? | `cameraHealth` open flag; native open/close events |
| Who in our process still owns it? | Consumer/lease counts and holder mask |
| Are valid buffers arriving? | Last valid-frame age, frame counter, dequeue/requeue/corrupt-buffer errors |
| Did the main display post them? | `mainPreviewFrameAgeMs`, main lifecycle/attach state |
| Did a separate display post them? | That sink's own age/stats |
| Is Birdseye drawing? | Distinct input-frame counters, fresh-camera mask and renderer progress |
| Why is a PDC bar absent? | Raw/decoded sensor data, age, closest distance, unknown sectors, calibration and the target output's freshness |
| Why are model wheels straight? | Reader/source status, raw Float, read age, scale/invert and lifecycle |
| Is OEM autostart actually restored? | Verified component state and controller result, not just the preference |

A fresh raw rear camera together with an old main-output frame can explain a stalled central picture while Birdseye is smooth. It should no longer leave central PDC geometry drawn over that stale picture.

## Available logs and exports

- **Dev Status / runtime events:** connection/reader state, raw values, projection readiness, performance and output diagnostics.
- **Parking → Copy camera diagnostic log:** bounded app-private takeover/native history, using monotonic times.
- **Parking → Save camera diagnostic log:** explicit export to `<resolved recording folder>/oem-diagnostics/`, with the resulting path shown. USB selection therefore also applies to this export.
- **Camera snapshots:** an explicit four-camera image/raw export, separate from logging and normal recording.

`OemTakeoverManager` writes rotating app-private `oem-takeover.log` / previous-log files, rotating after approximately 128 KiB per current file. Native events are bounded in memory and periodically drained into the controller log. Logged samples include observed gear/speed/lifecycle, app visibility, controller/preference state, lease mask and native health. They do not contain camera pixels.

Review before publishing: timestamps, paths and other metadata may still be identifying. Never attach VINs, plates, precise locations, calibration, OEM binaries/framework dumps or unreviewed vehicle logs automatically. The wiki only records reviewed observations; it does not include any private capture or service-document attachment.

## Snapshot transaction and format

`CameraSnapshotCapture` attaches owned one-shot taps to the existing four sessions. It collects a post-request set within **five seconds**, with each accepted frame at most **500 ms** old and inter-camera dequeue-time skew at most **100 ms**. Taps are detached before conversion and storage work. OEM ownership interrupts the transaction. It does not start the OEM recorder or alter the dashcam setting.

Each new export contains:

```text
left.png / right.png / front.png / rear.png
left.uyvy / right.uyvy / front.uyvy / rear.uyvy
manifest.json
camera_calibdata.bin   (only if readable and valid)
```

PNGs are 720 × 480, unmirrored, without overlays. Packed UYVY files are **691200 bytes each** (1440 bytes × 480 rows, padding removed); manifest metadata retains source stride, field order, sequence, timestamps and hashes. Missing calibration does not by itself prevent image export.

The accepted timing bound is not hardware exposure synchronization. PNG conversion spatially weaves supported stacked fields and may retain motion combing. Original raw data is necessary for other deinterlacing experiments; a screenshot crop is not an equivalent input. [Private replay workflow](Emulating-for-development#private-replay)

## Automated validation layers

| Layer | Examples of coverage | Limits |
|---|---|---|
| JVM | Calibration/coordinates, PDC units and expiry, Car factory/connection shapes, steering, routing, controller journal/fallback, model guard, projection maps | No actual vendor HAL, camera driver or drivetrain |
| Native host/Android tests | Packed field/stride handling, bounded/latest-frame mailboxes, side composition/remapping, concurrent copies and stop behavior | Not a live vehicle capture-device fixture |
| Android emulator | Actual synthetic GLES sampling, model/depth/context paths, Canvas PDC visibility, UI/lifecycle and fake component/service recovery | No ECU state or motion-dependent OEM launch verification |
| Static audit | Call sites, direct setters, file/package/component changes and ownership paths | Does not exclude indirect vendor/firmware effects |

The last recorded local 0.8.25 checks passed **193 JVM tests, 37 selected emulator tests and five native test programs**, plus debug/release builds, lint and signed-release asset checks. They were not repeated merely to update this wiki. “Selected emulator tests” must not be presented as a complete vehicle acceptance run.

The new central-overlay Canvas tests inject main-output ages and verify hide/recovery independently of Birdseye. The native absent-output lookup is exercised; this does not prove every real BufferQueue behavior. V4L2 error-flag rejection is implemented and source-audited; actual driver flag injection remains unverified. Synthetic geometric consistency is not physical distance accuracy.

## Build/test entry points

From the app repository root:

```sh
./gradlew --no-daemon testDebugUnitTest assembleDebug assembleDebugAndroidTest
./gradlew --no-daemon lintDebug lintRelease
```

Native tests live under `app/src/test/cpp/`. `CMakeLists.txt` builds five programs; OpenCV-dependent tests need the matching host or Android OpenCV setup. Keep assertions enabled, for example with a Debug configuration. Header-only tests such as `birdseye_mailbox_test.cpp` can also be compiled with a host C++17 compiler. Run Android-native binaries only on a matching emulator/device ABI with their required runtime libraries.

Use a known emulator serial and its foreground user for instrumentation. `tools/start_debug.sh` opens fixtures; it is not the instrumented-test runner. Model-dependent tests require local `car.meshbin` and matching metadata. [Build/assets](Installing-modified-APKs) · [Emulator/debug reference](Emulating-for-development)

## Reporting a technical finding

State the app build/branch, observed vehicle/firmware configuration, affected output and existing evidence. Separate actual frames from repeated draws, property-read time from sensor-event time, and observed gear from independently confirmed drivetrain state.

For the [reported Asian-market 12.3-inch configuration](Introduction-to-the-MG4-infotainment#reported-asian-market-123-inch-configuration), retain resolution and the software stack as unknown until evidenced. Record actual display dimensions/density, OS/build and vendor-interface information separately when available; the reported diagonal is not a substitute for those measurements or a compatibility result.

For the critical report, the exact first affected commit, running vendor library and ECU fault/event evidence remain unknown. The owner's normal tests after rollbacks are recorded as observations, not proof that a particular reader caused the problem. Further investigation should use existing logs and qualified vehicle-service evidence, not another deliberate motion discrepancy test.
