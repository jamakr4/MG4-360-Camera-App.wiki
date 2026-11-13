# Native dashcam subsystem

The recorder is a native multi-camera consumer inside the standalone app. It shares camera sessions with live views; it is not the stock app's hidden recorder. Source: `dashcam/RecordingService`, `DashcamStorageManager`, `StorageIoGate`, `CameraProbe` and `camera_stream_manager.cpp`.

## Component and data flow

| Component | Responsibility |
|---|---|
| `RecordingService` | Foreground lifecycle, recording worker, segment rotation, event jobs and persisted status |
| `DashcamStorageManager` / `StorageTargetPolicy` | Writable-target selection, probes, USB selection and removal coordination |
| `StorageIoGate` | Coordinate storage work with safe-removal state |
| Native session/composer/encoder | Shared V4L2 inputs, packed conversion/composition, MP4 output and finalization |
| `DashcamEventTriggerReceiver` | Exported event-save integration |
| `DashcamEventOverlayService` | Transient banner/tone and persistent recording indicator |
| `SignalService` / OEM coordinator | Camera priority and release/restore across all consumers |
| `BootReceiver` | Start recording only when enabled; start SignalService independently |

Camera ownership is not recording ownership. Exclusive-mode leases can keep all cameras open even with recording off, and an OEM handback must release more than just an encoder. [Native pipeline](How-to-get-access-to-the-camera-feed) · [OEM coordination](OEM-coexistence-and-recovery)

## Segments and encoder contract

The default combined canvas is **1440 × 1040**: four **720 × 480** cells in a 2 × 2 grid plus an **80-pixel footer**. Footer fields include time, optional speed and a custom signature. Selected cameras are routed into fixed cells; unselected cells remain black rather than shrinking the canvas.

- Default segment length: **30 seconds**.
- Default recording setting: **25 FPS**, configurable **1–60** in Dev. The incoming frame rate and processing throughput still limit actual distinct frames.
- Target combined bitrate: **9 Mbit/s**, unchanged when fewer cameras are selected.
- Default internal retention: **10 rolling clips**, approximately five minutes. USB retention policy can differ; inspect the active target's effective limits rather than assuming every medium uses ten.
- Default retained event-directory count: **5** for the conservative baseline; storage-specific policy/settings can change it.

The worker resolves storage, waits for OEM priority to clear, generates a timestamped segment name, starts `CameraProbe.startCombinedMp4Record(...)`, then checks stop/rotation state during the segment. Completed segments advance the ring and event work. Native stop/finalization separates releasing camera resources from finishing storage flushes; a stop acknowledgement is not proof that a removable medium is idle.

Packed UYVY recorder consumers avoid an unnecessary full RGBA intermediate. Both camera fields are used with the applicable interpolation/deinterlacing path. Reference size, field layout and temporal motion remain different concerns. Error-flagged buffers are now discarded before recorder delivery. [Field handling](How-to-get-access-to-the-camera-feed#uyvy-fields-and-conversion)

At the target bitrate, allow roughly **67 MB/minute** or **4 GB/hour** plus container/implementation variation. Ten 30-second clips are about **340 MB**. Fewer selected cameras reduce capture/processing work, not the fixed output bitrate. Continuous internal writes cause flash wear; capacity alone is not the only storage consideration.

## Storage resolution and directory creation

| Target | Resolution policy |
|---|---|
| Auto | Use a writable detected/selected USB target; otherwise a writable internal target |
| USB only | Require a usable USB target; do not silently create an internal recording fallback |
| Internal only | Use internal storage without probing USB |

Internal normally resolves to **`Downloads/dashcam/`** or the Dev override. If that preferred internal path is not writable, the manager can try the app-private `files/dashcam` directory. USB resolution uses selected-volume information and writable mount/app-specific candidates rather than assuming the public volume root is writable on all AAOS builds.

Resolving a target may create its directory and run a uniquely named write probe. Settings/status checks and explicit exports can request resolution too: an existing `dashcam` directory is **not evidence that loop recording is enabled**. Deleting the directory does not disable the feature; a later resolution can recreate it when that internal target is selected or Auto has no usable USB. A usable Auto/USB target avoids creating the internal fallback during normal resolution.

Typical layout:

```text
<resolved recording folder>/
  <timestamp>.mp4
  events/<event-id>/<segment>.mp4
  test/<test-clip>.mp4
  avm/<explicitly exported OEM captures>
  camera-snapshots/<export-id>/
  oem-diagnostics/<explicitly saved log>
```

These subdirectories serve different producers and retention rules. Do not treat every file under the base as a rolling clip. OEM capture exports only copy existing factory files; they do not start the OEM recorder.

USB safe removal coordinates recording, copies, flushes and other storage users. A successful target probe is not an eject acknowledgement. Auto fallback, unavailable USB, selected-media mismatch, write failure and unplug events remain distinguishable diagnostic states.

## Event capture and on-demand paths

During rolling recording, an event bookmarks **two segments before the current segment and two after**, plus the current segment. Ordinals and pending jobs are persisted. Copy jobs run on a single event-copy executor; required ring segments are protected until copying completes. The result is an event directory of clips, not a re-encoded stitched movie.

Overlapping requests and restarts must preserve pending work; cleanup cannot delete a segment still needed by a pending event. Copy/write failure is a recording error rather than a successful event indication.

If loop recording is off, the same event integration can start **future-only recording** (three segments in the current source). There is no pre-trigger footage to recover. A separate test-clip path defaults to 30 seconds, has a settings bound up to 120 seconds, writes to `test/`, and does not use normal ring cleanup.

The public receiver action is `com.drivehub.kamera.action.TRIGGER_DASHCAM_EVENT`. Companion apps, configured hazard-trigger handling and compatible MG4Control integrations can request an event; see [external interfaces](Additional-features#external-receivers-and-mg4control). Internal RecordingService action strings are not a published general-purpose external recording API.

## Status, banners and persistent indicator

`RecordingService` persists status and broadcasts `com.drivehub.kamera.ACTION_RECORDING_STATUS_CHANGED`. UI restore does not require inferring recording from file existence.

| Value | Meaning |
|---|---|
| `off` | Not recording / service inactive |
| `starting` | Preparing recorder |
| `recording` | Native recording active |
| `paused_oem` | Yielded for OEM camera priority |
| `partial` | Defined status/UI category; do not infer per-camera health without the actual diagnostics |
| `error` | Failure such as unavailable storage, encoder/start or stop/finalization error |

The persistent dot is independent of factory recording: green recording; blue starting/OEM pause; orange error/partial; gray inactive. Its normalized horizontal/vertical position is saved and constrained to the screen. The historical “in the status bar” label does not mean the current dot is fixed to that bar.

Transient event, pause/resume and error/recovery banner groups have independent enable, size and volume settings. Banners auto-hide after four seconds. The optional locally supplied tone is looked up by resource name; without it, the app still builds and the sound is skipped. Playback does not request audio focus, avoiding the previously observed AAOS ducking/recovery problem. [Local assets](Installing-modified-APKs#optional-notification-sound)

## OEM coexistence and boot

OEM lifecycle/foreground/broadcast observation is coordinated by SignalService and the takeover controller, not solely by this service. With OEM allowed, a priority request wakes/interrupts recording stop work and releases app consumers; restart waits for the handoff policy. With OEM disabled, shared leases and verified receiver control operate even without recording.

The old recording-only explanation and the idea that holding V4L2 nodes necessarily prevents an OEM Activity launch are incomplete. [Current OEM state machine](OEM-coexistence-and-recovery)

After boot, `BootReceiver` calls `RecordingService.startIfDashcamEnabled` and separately starts SignalService. Model preloading belongs to SignalService's static-asset path and is not an instruction to start recording. [CPU cache and startup protection](Correcting-the-fisheye#model-assets-caches-and-startup-protection)

## Validation boundaries

Host/JVM tests check state/storage/event policies; native tests check packed/preview/field behavior; emulator tests cover UI and lifecycle with fixtures. USB mount behavior, actual throughput, driver field order, OEM exclusivity and power-loss durability need device evidence. The [earlier gear-selection concern](Critical-bugs#reported-gear-selectiondirection-mismatch) was closed following the owner's incline-rolling clarification; it is not an established recorder fault.
