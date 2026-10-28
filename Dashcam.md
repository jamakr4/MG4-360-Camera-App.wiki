End-to-end reference for the dashcam subsystem inside `app/src/main/java/com/drivehub/kamera/dashcam/`.
Covers the recording loop, on-disk layout, event capture, OEM 360° AVM coexistence,
external trigger receiver, banner UI, and settings.

## TL;DR

The dashcam continuously records short MP4 segments from the four surround-view cameras (merged
into a single 1440×1040 grid clip, including an 80-pixel footer), keeps a sliding ring buffer on disk, and copies a window of
segments into a separate `events/` folder when an event is triggered. While recording it has to
share four V4L2 camera devices with the OEM AVM (360° around-view) app — that coexistence is the
trickiest part and is described in detail below.

## Component map

| File | Role |
|---|---|
| `RecordingService.java` | Foreground service; owns the recording thread, ring buffer, event copies, status broadcasts |
| `DashcamSettingsController.java` | Settings UI binding and pref accessors (enabled, FPS, signature, banners) |
| `DashcamEventOverlayService.java` | Foreground service that shows the banner overlay (window manager) and plays the optional tone |
| `DashcamEventTriggerReceiver.java` | Exported `BroadcastReceiver` for the external trigger app |
| `OemAvmReceiver.java` | Listens for OEM AVM start/stop broadcasts (backup channel) |
| `signal/SignalService.java` | Watches `arcsoft.avm.ActivityLifecycle` and the AVM foreground state — the primary mechanism for pausing the dashcam when AVM opens |
| `CameraProbe.java` | JNI bridge to the native V4L2 capture/encode (`startCombinedMp4Record`, `stopCombinedMp4Record`, `stopMp4Record`) |
| `boot/BootReceiver.java` | Restarts the recording service and signal service after device boot |

## Recording loop

`RecordingService` runs as a foreground service (`foregroundServiceType="camera"`). When started via
`ACTION_START` it spawns a single worker thread that loops:

1. Wait until any OEM pause clears (`waitForOemPauseToClear`).
2. Generate a base name `yyMMddHHmmss`.
3. Call native `CameraProbe.startCombinedMp4Record(path, 720, 480, fps, 9 Mbps, signature, showSpeed, cameraMask)`
   — this opens the selected V4L2 devices and writes a single combined grid clip.
4. Sleep in 200 ms ticks until either the segment duration is reached (default 30 s) or one of the
   stop flags flips (`stopRequested`, `segmentStopRequested`).
5. Native `stopCombinedMp4Record()` flushes and closes the clip.
6. `onSegmentCompleted(...)` advances the ring buffer, prunes old segments, services any pending
   event copy jobs.
7. Loop back.

The segment duration is fixed at `DashcamSettingsController.DEFAULT_SEGMENT_SEC = 30` s.
Retention defaults to `DEFAULT_RETENTION_CLIP_COUNT = 10` segments (5 minutes of footage), plus a
small slack of 6 segments tracked in memory to satisfy in-flight event copy jobs before pruning.

### Storage layout

The Dashcam settings offer **Auto**, **USB**, and **Internal** storage. Auto prefers a usable USB drive and falls back to internal storage; USB requires a usable USB drive, while Internal uses the internal location. USB selection and safe removal are available in the settings. The internal path defaults to `Downloads/dashcam/` and can be overridden in Dev Mode.

```
<base>/
  ├── 260610142530.mp4         ← rolling segment (combined 1440×1040 grid)
  ├── 260610142600.mp4
  ├── …                        ← keeps DEFAULT_RETENTION_CLIP_COUNT (+slack)
  └── events/
       └── event_260610143012345/
            ├── 260610142930.mp4   ← pre segment(s)
            ├── 260610143000.mp4   ← segment at trigger time
            └── 260610143030.mp4   ← post segment(s)
```

Each segment is a single combined MP4. The native side composes selected cameras into a 2×2 grid, with a 720×480 cell per camera and an 80-pixel footer. Unselected camera cells remain black. Both camera fields are combined, with interpolation where needed to reduce combing. Output size and the fixed 9 Mbit/s bitrate do not change when fewer cameras are selected. At 25 FPS the recording uses about 67 MB per minute. Continuous internal recording causes flash wear; USB storage is recommended for continuous use.
Legacy per-camera files use the `_F` / `_R` / `_X` / `_Y` suffix and are cleaned up by
`cleanupOldSegments`.

### Status model

The service publishes status into `SharedPreferences` and broadcasts
`ACTION_STATUS_CHANGED = "com.drivehub.kamera.ACTION_RECORDING_STATUS_CHANGED"`. Status values:

| Status | Meaning |
|---|---|
| `off` | Service not active or recording stopped |
| `starting` | Worker thread spinning up |
| `recording` | Native side actively writing |
| `paused_oem` | OEM AVM took over the cameras — see below |
| `partial` | Reserved for partial-camera-loss state |
| `error` | Fatal: e.g. storage not writable, grid start failed, stop timeout |

### Status bar indicator

Enable **Recording status in the status bar** in Dashcam settings to show a persistent status dot. It reflects this app's dashcam, independently of factory recordings.

| Color | Meaning |
|---|---|
| 🟢 Green | Recording |
| 🔵 Blue | Starting or paused while the OEM 360 camera is active |
| 🟠 Orange | Error or partial recording |
| ⚪ Gray | Dashcam inactive |

## Event capture (ring-buffer trigger)

During rolling recording, a trigger (`ACTION_TRIGGER_EVENT_SAVE`) bookmarks a window of segment ordinals: `EVENT_SEGMENTS_BEFORE_CURRENT = 2`
segments before plus `EVENT_SEGMENTS_AFTER_CURRENT = 2` segments after the currently-recording one.

The event capture request is persisted under `eventPendingRequests` so it survives a service
restart. As each pre/post segment closes, the worker enqueues an async copy job
(`eventCopyExecutor`, single-threaded). The original segments stay in the ring buffer (and are
protected from cleanup) until all copies finish. Once the last copy lands the request is removed
and the event folder is sealed.

If continuous recording is off, an event trigger can start a future-only recording: it saves footage after the trigger, but there is no pre-trigger footage. A separate test-clip button also supports on-demand recording without loop mode.

Storage failures during arm/copy trigger a `RECORDING_ERROR` banner.

## OEM AVM coexistence (the hard part)

The MG4 ships with `com.saicmotor.hmi.aroundview` (the stock 360° "AVM" view, smali decompile in
`/MG4 Apps/360Camera_eh32_…/`). When the driver shifts to reverse, taps the 360° tile, or triggers
the low-speed turn-signal auto-launch, AVM tries to claim the same four V4L2 devices we're
recording from. Without a release path AVM's `V4l2_Init` returns `EBUSY` and `AVMActivityFinish`
aborts the activity before it ever paints — observed behaviour: a brief flicker then nothing.

The contended devices are fixed slots `0=F (15)`, `1=R (17)`, `2=X (16)`, `3=Y (14)` (kept in
`ACTION_STOP` cleanup as a constant comment).

### Detection — three layers

We don't trust any single signal. From most to least eager:

1. **`arcsoft.avm.ActivityLifecycle` sysprop (primary)** — `SignalService.startOemLifecycleMonitor`
   runs a dedicated `HandlerThread "OemAvmLifecycleMonitor"` polling the prop every
   `OEM_LIFECYCLE_POLL_MS = 75 ms`. Transitions to:
   - `"Start"` → call `pauseForOemRequest`. The AVM smali sets this value in `onCreate`
     **before** `V4l2_Init` runs, giving us a head-start of a few tens of ms.
   - `"DestroyEnd"` → call `resumeAfterOemRequest`. Written after `onDestroy`.
   - `"PauseStart"` is **intentionally ignored** — AVM is `singleInstance`, so a backgrounded
     activity may come back without re-writing `"Start"`. Releasing on `"PauseStart"` causes us to
     reacquire the cameras, then collide when the user pops AVM back to foreground.
2. **`OemAvmReceiver` broadcast** — backup channel. Listens for
   `com.saicmotor.hmi.aroundview.ACTION_STOP` (reliable, fired in AVM's `onDestroy`) and
   `ACTION_START` (only fires on first init / calibration data load — unreliable as a launch
   indicator but harmless). The `startAVMActivity` action declared in the manifest is dead — the
   sender uses `setPackage("com.saicmotor.hmi.aroundview")`, making it package-scoped and
   invisible to external receivers. Kept for documentation.
3. **`reconcileOemAvmState` foreground poll** — second safety net inside `SignalService`. Each
   property/lamp poll asks `ActivityManager.getRunningTasks(1)` whether AVM is on top. Requires
   system-app privileges to return real top-task info; on the MG4 with system signing this is
   reliable. Catches the case where AVM dies without writing `"DestroyEnd"` (e.g. OOM kill).

### Release — fast path

`RecordingService.ACTION_PAUSE_FOR_OEM_REQUEST` sets `oemPauseRequested=true` and
`segmentStopRequested=true`, **then** wakes the worker immediately:

```java
synchronized (stateLock) { stateLock.notifyAll(); }
if (worker != null) { worker.interrupt(); }
```

The worker's `Thread.sleep(200)` inside `recordClip` throws `InterruptedException`, the loop's stop
check fires, and the native stop path releases the V4L2 devices. Timing depends on the vehicle and current recording state; handoff and recovery should be verified on the target head unit.

`ACTION_RESUME_AFTER_OEM_REQUEST` clears the flags, notifies the lock, and the worker exits
`waitForOemPauseToClear`, restarting at the next segment.

### Sysprop reference (from AVM smali)

| Property | Values | Set in |
|---|---|---|
| `arcsoft.avm.ActivityLifecycle` | `Start` / `PauseStart` / `DestroyEnd` / `action_boot` | `AVMActivity.onCreate` / `onPause` / `onDestroy` / `CarBroadcastReceiver` |
| `arcsoft.avm.StartAVMLampOrGear` | (turn-lamp or gear value) / `false` | `AVMActivity.onCreate` / `onDestroy` |
| `arcsoft.avm.mCurCarGear` | integer | system writes; we read for our own signal logic |
| `arcsoft.avm.mCurCarTurnLamp` | integer | system writes; we read for the turn-signal overlay |
| `arcsoft.avm.mCurCarSpeed` | float string | used by `readSpeedKmhFromSystemProperty` for the speed overlay |

## External trigger app

`DashcamEventTriggerReceiver` is an exported broadcast receiver. Anything on the head unit (or ADB)
can fire `com.drivehub.kamera.action.TRIGGER_DASHCAM_EVENT` to save an event clip. The companion
Android app is at <https://github.com/jamakr4/MG4-Dashcam-Trigger>.

The receiver calls `RecordingService.triggerEventSaveOrFutureOnly(context)`: with the dashcam running it saves a rolling event window; otherwise it starts a future-only event recording.

Manual test from a shell:
```
am broadcast -a com.drivehub.kamera.action.TRIGGER_DASHCAM_EVENT \
  -n com.drivehub.kamera/.dashcam.DashcamEventTriggerReceiver
```

## Banners and tone (`DashcamEventOverlayService`)

A small foreground service that draws a coloured-dot + title/subtitle overlay via the window
manager and auto-hides after `AUTO_HIDE_MS = 4 s`. Three banner *groups*, each independently
toggleable, sizeable (S/M/L), and volume-controlled in settings:

| Group | Used for |
|---|---|
| `EVENT` | Manual event saved (from in-app or external trigger) |
| `PAUSE_RESUME` | OEM AVM took / released the cameras |
| `ERROR_RECOVERED` | Recording error or recovery |

The optional notification tone (`R.raw.notification_sound_7062_henrycena82595`) is played by a
`MediaPlayer` with `AudioAttributes` (USAGE_ASSISTANCE_SONIFICATION).

**No audio focus is requested.** Requesting `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` does work — it
makes Android Auto duck its music — but on this car's media stack the duck doesn't reliably
release on `abandonAudioFocusRequest`. The volume stays low until the user pauses + resumes
playback. Mixing the short tone over the music without taking focus avoids that bug entirely;
banner volume is exposed in settings so it can be tuned.

## Settings model

All persisted under `UiPrefs.getPrefs(context)` (a single `SharedPreferences` instance):

| Key | Type | Default | Notes |
|---|---|---|---|
| `enabled` | bool | `false` | Master switch; binds storage permission request |
| `recordsPath` | string | empty → `DOWNLOADS/dashcam/` | Custom records base dir |
| `recordingFps` | int | `25` | Clamped to `[1, 60]` |
| `recordingSignature` | string | empty | Burned-in label; max 40 chars |
| `recordingShowSpeed` | bool | `true` | Burns speed overlay from `arcsoft.avm.mCurCarSpeed` |
| `banner_event_*`, `banner_pause_resume_*`, `banner_error_recovered_*` | mixed | enabled, size S, vol 80% | Per-group: `_enabled` bool, `_size` int (0/1/2), `_volume` int 0–100 |
| `recordingStatus`, `recordingActiveCameras`, `recordingTotalCameras`, `recordingLastError` | persisted status snapshot for UI restore |
| `eventCompletedSegmentCount`, `eventRecentSegments`, `eventPendingRequests` | persisted event-capture state across restarts |

## Boot behaviour

`BootReceiver` listens for `BOOT_COMPLETED` and, if the dashcam pref is on, starts
`RecordingService` and `SignalService`. The OEM AVM monitor lives inside `SignalService` so it
comes up automatically as soon as the latter does — no separate registration needed.


