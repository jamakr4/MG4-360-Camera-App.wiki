## Overview

This project does **not** use the regular Android `Camera` or `Camera2` APIs for live preview.
Instead, it opens the vehicle camera devices directly through Linux V4L2 nodes such as:

- `/dev/video14`
- `/dev/video15`
- `/dev/video16`
- `/dev/video17`

The Java side talks to a native library called `cameraprobe`, and that native layer handles:

- probing available `/dev/videoX` devices
- opening a selected camera node
- reading frames via V4L2
- converting the raw frame format into RGBA
- drawing the result onto an Android `Surface`

## Architecture

The access path is:

1. Java calls a JNI method in `CameraProbe.java`.
2. JNI forwards the request into `cameraprobe.cpp`.
3. The native code opens `/dev/videoX` directly with `open(...)`.
4. V4L2 buffers are allocated with `VIDIOC_REQBUFS`.
5. Frames are dequeued with `VIDIOC_DQBUF`.
6. The raw UYVY image is converted to RGBA using OpenCV.
7. The converted frame is written into an `ANativeWindow` backed by the app `Surface`.

For recording, the same JNI bridge exposes dedicated native record functions via `CameraProbe.startMp4Record(...)` and `CameraProbe.stopMp4Record(...)`.

## JNI Entry Points

The main native entry points exposed by `CameraProbe.java`)are:

- `probeAll(int maxIndex)`
- `startPreview(int videoIndex, Surface surface)`
- `stopPreview()`
- `startMp4Record(int slot, int videoIndex, String outputPath, int width, int height, int fps, int bitrate)`
- `stopMp4Record(int slot)`

These methods are implemented in the native `cameraprobe` shared library loaded through:

```java
System.loadLibrary("cameraprobe");
```

## Device Discovery

`probeAll(...)` scans `/dev/video0` up to the requested maximum index and inspects each node with `VIDIOC_QUERYCAP`.

For every available device, the native code reports:

- driver name
- card name
- bus info
- capability flags
- advertised pixel formats

This is useful when mapping the MG4's physical cameras to Linux video nodes.

## Preview Pipeline

When `startPreview(...)` is called:

1. The requested device node is opened with read/write access.
2. The current V4L2 format is read with `VIDIOC_G_FMT`.
3. Width, height, and source stride are cached globally.
4. The Java `Surface` is converted into an `ANativeWindow`.
5. A worker thread starts streaming frames from the selected video node.

Inside the preview thread:

- 4 MMAP buffers are requested
- buffers are queued with `VIDIOC_QBUF`
- streaming starts with `VIDIOC_STREAMON`
- the thread waits with `select(...)` before `VIDIOC_DQBUF`
- the raw frame is converted from `UYVY` to `RGBA` with OpenCV
- the converted frame is rendered into the Android window buffer

## Why the Frame Height Is Halved

The current implementation uses:

```cpp
int displayHeight = g_height / 2;
```

This is intentional. On the target system, the driver appears to duplicate the image vertically, so only the top half is used for display.


## Rear Camera Mirroring

The rear feed (`videoIndex == 17`) is mirrored before display:

```cpp
if (g_videoIndex == 17) {
    cv::flip(rgbaFrame, rgbaFrame, 1);
}
```

This is a display-side adjustment and is applied only in the preview path.

## OpenCV Usage

OpenCV is used for the color conversion step from raw V4L2 camera data into a displayable RGBA frame.

The build is configured in `CMakeLists.txt` with:

- `OpenCV_STATIC ON`
- `find_package(OpenCV REQUIRED core imgproc)`

The current project setup links against the local Android OpenCV SDK and uses OpenCV `4.9.0`.

## Why This Needs Elevated Access

Direct access to `/dev/videoX` is very different from normal Android camera app development.

This approach typically requires:

- a privileged or system-signed app environment
- SELinux rules and file permissions that allow opening the camera device nodes
- a target system where those V4L2 devices are exposed and usable from the app process

In other words: this is a platform-level integration, not a Play Store style camera app.

## Why Not Camera2?

The MG4 camera stack is not exposed in a convenient way through standard Android camera APIs for this use case.
Using V4L2 directly gives the mod deterministic access to the exact vehicle camera nodes used by the system.

That is especially useful for:

- fixed left/right/front/rear camera routing
- fast signal-triggered switching
- native recording from multiple camera nodes
- bypassing OEM UI flows