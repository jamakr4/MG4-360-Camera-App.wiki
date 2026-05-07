# Introduction — How the infotainment system works

The MG4 EV (pre-2026 facelift) runs a fully custom infotainment stack built on top of Android Automotive OS 9. Understanding this layered architecture is key to knowing where and how mods need to be applied.

## The layers

### Android Automotive OS 9 (base)
The foundation is AAOS 9 (API 28) running on a MediaTek MT2712 SoC. It provides the core Android framework and — crucially — the car-specific APIs: `CarSensorManager` (speed, gear), `CarLampManager` (turn signals), and `CarGeneralClient`. This is standard AOSP automotive, mostly unmodified.

### SAIC Launcher (`com.saicmotor.launcher`)
On top of AAOS sits the custom SAIC launcher (`A9_Launcher_V1.0.2.20`). This is the shell the driver interacts with — the home screen, status bar, and overlay. It acts as the central coordinator: it listens for system events and sends broadcasts to launch individual feature APKs.

### System APKs
Individual features are isolated in separate APKs. The launcher calls them via broadcasts when needed — for example, `com.saicmotor.360camera.show` triggers the camera app. This means each feature can be updated or modified independently. Known APKs include:

- `com.saicmotor.hmi.aroundview` — 360° camera & turn signal view (this mod's target)
- Climate control
- Media / audio
- Navigation
- Settings, and more
<img width="680" height="582" alt="mg4_infotainment_architecture" src="https://github.com/user-attachments/assets/7d00959c-9316-444c-bd1a-3ce43db63e8e" />

> Image is AI generated

## Why this matters for modding

Because behavior is split across multiple APKs, a mod often needs to touch more than one component. For example, changing the camera from full-screen to a tile view requires changes in **both** the launcher (overlay behavior) and the camera APK (window size and speed threshold). See [How the 360cam is triggered](How-the-360cam-is-triggered) for the detailed breakdown.