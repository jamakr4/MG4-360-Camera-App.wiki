# Native camera pipeline and ownership

This page describes the standalone `com.drivehub.kamera` implementation. The older single-preview `startPreview` / global-buffer examples have been replaced by shared per-device sessions and independent outputs.

## Devices and index spaces

The observed MG4 mapping is fixed in `camera/CameraIndex.java` and the native manager:

| Physical camera | V4L2 node | Surround/mailbox index |
|---|---|---:|
| Left | `/dev/video16` | 0 |
| Right | `/dev/video14` | 1 |
| Front | `/dev/video15` | 2 |
| Rear | `/dev/video17` | 3 |

Recorder slots/masks use their own front/rear/left/right ordering. Do not substitute a recorder slot for a surround camera index. `CameraProbe.probeAll(maxIndex)` reports driver capabilities; a discovered node alone does not validate the physical camera mapping on another firmware.

## Session and consumer model

`CameraProbe.java` and the Birdseye JNI bridge forward into `camera_stream_manager.cpp`. A `CameraSession` owns one device descriptor, its MMAP buffers and its capture thread. Consumers share that session instead of reopening the node independently.

```mermaid
flowchart TD
    D["DQBUF: one shared capture"] --> Q{"Buffer valid?"}
    Q -->|"error flag"| X["Requeue; no publication"]
    Q -->|"valid"| T["Copy-only raw taps first"]
    T --> B["Birdseye mailbox"]
    T --> S["One-shot full-frame snapshot"]
    T --> C["RGBA conversion if needed"]
    C --> P["Latest-frame workers: main / side / IPK"]
    T --> R["Packed-frame recorder consumers"]
    L["Ownership-only lease"] -.-> D
```
> Diagram is AI generated

A camera lease is an ordinary owner with no image copy, conversion, GL or encoder work. Exclusive OEM policy can therefore retain devices while MainActivity is hidden and recording is off. It does not depend on a visible `Surface`. Detachment stops a particular consumer; session teardown depends on remaining consumers and any bounded keep-warm hold.

The native OEM access gate rejects new attachments and tears down app consumers when a verified handback is required. See [OEM coexistence and recovery](OEM-coexistence-and-recovery); taking a `Surface` away and releasing the V4L2 device are different operations.

## Capture and corrupt buffers

The session opens the node, reads/validates format and stride, requests MMAP streaming buffers, queues them and starts V4L2 streaming. The capture thread waits using `select`, then dequeues a frame.

A successful `VIDIOC_DQBUF` can still carry `V4L2_BUF_FLAG_ERROR`. Current code records an error transition, returns that buffer with `VIDIOC_QBUF` and skips **all** publication: raw mailboxes, snapshots, RGBA previews and recorders. It leaves the last valid-frame time unchanged. Requeue failure ends that capture; recoverable corrupt buffers do not themselves close the device. See the [kernel buffer-flag definition](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/buffer.html#buffer-flags).

UYVY buffers without that error flag advance the native valid-frame health counters. Consumer-specific dimensions, field layout and mapping bounds have separate checks; a fresh capture counter does not prove that a projection or display accepted the image. The error-flag branch is source-audited, but a real driver error-injection fixture remains a validation gap.

## UYVY, fields and conversion

The nominal calibration reference is **720 × 480, unmirrored**. The packed UYVY422 bytes represent pairs of pixels, not an RGBA image. Driver format, row stride and field order must be inspected rather than inferred from a displayed screenshot.

- **Fast display / surround sampling:** use one spatial field. Birdseye copies a 720 × 240 packed field into a bounded mailbox. It handles supported stacked top-first/bottom-first and woven layouts spatially; unsupported single/alternate layouts are rejected.
- **GLES sampling:** a pair-packed field is uploaded as a **360 × 240 RGBA byte texture**, then the shader reconstructs U/Y/V and converts to RGB. This storage layout does not mean four-channel camera color data.
- **Enhanced preview / recording:** combine the two fields with the applicable interpolation/deinterlacing path. This is different from blindly resizing a 720 × 240 field to 720 × 480.
- **Snapshot export:** preserve all 720 × 480 packed data plus field metadata; exported PNGs spatially weave supported stacked fields. Weaving does not remove motion combing or establish exposure synchronization.

The former explanation that the bottom half was simply a duplicate was an early assumption, not a universal driver guarantee. OpenCV is used for conversion, interpolation and side-view remapping where needed; packed recorder/surround consumers avoid unnecessary UYVY → RGBA → YUV round trips.

## Independent output workers

`ParallelPreviewConsumer` owns its `ANativeWindow` and a bounded latest-frame mailbox. Main, side and additional/IPK outputs post through their own workers. A blocked `ANativeWindow_lock` on the main rear display must not block the raw rear mailbox used by Birdseye or force capture teardown to join a wedged display worker.

Old queued output frames can be dropped. This is intentional: bounded latency is more useful for live cameras than replaying a backlog. The native rear display mirrors horizontally; calibration and exported camera inputs remain unmirrored.

Surround drawing follows display vsync. That draw rate is not the camera rate: drawing at 60 Hz can sample a camera that provides 25 distinct frames per second. The raw Birdseye mailbox no longer imposes the former 50 ms submission throttle.

## Freshness is output-specific

| Signal | What it measures | What it does not prove |
|---|---|---|
| `CameraProbe.cameraHealth()` | Per-device open state, consumers, leases, last valid capture age, error and valid-frame count | That a particular display posted the image |
| `CameraProbe.mainPreviewFrameAgeMs(videoIndex)` | Age of the capture timestamp of the last valid frame successfully posted by the current main output | That Birdseye or an extra sink is updating |
| `previewSinkFrameAgeMs` / `previewSinkStats` | Successful posts/statistics for the addressed extra output | Main-output health |
| Birdseye frame timestamps + draw watchdog | Usable camera mailboxes and recent renderer progress | Central rear-camera display freshness |

The main-output query returns `-1` before its first valid post, after detachment, or once its worker has stopped. Its capture timestamp is carried through conversion, rather than being replaced by the later post time.

Central rear PDC requires its **own** active main output and a capture age of at most **500 ms**, in addition to reverse selection, fresh PDC and calibration. It no longer uses Birdseye freshness as a proxy. See [PDC and steering](Vehicle-signals-PDC-and-steering).

## Relevant interfaces and source map

- `CameraProbe.attachPreview(videoIndex, Surface)` / `attachEnhancedPreview(...)` / `detachPreview(videoIndex)` — main output.
- `attachPreviewSink(videoIndex, sinkId, Surface)` / `detachPreviewSink(...)` — extra outputs without replacing the main preview.
- `cameraHealth()` / `drainCameraEvents()` — bounded metadata-only diagnostics. Health is four groups in left/right/front/rear order, each with six values: open flag, consumer count, lease count, valid-frame age ms, last error, valid-frame count.
- `birdseye/BirdseyeNative`, `birdseye_mailbox.h`, `camera_snapshot_mailbox.h` — owned raw taps and bounded copies.
- `camera_stream_manager.cpp`, `side_camera_preview.cpp`, `side_camera_advanced.h` — session, output and remapping code.

Access uses the vehicle's exposed V4L2 nodes, not Camera2. System signing/shared UID, device-node permissions and SELinux policy are separate requirements; a compatible signature does not universally grant camera access on every firmware. See [build and platform constraints](Installing-modified-APKs) and [diagnostics](Diagnostics-and-validation).
