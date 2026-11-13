# MG4 Camera Mod — technical wiki

> ⚠️ **Open critical safety report:** a 2023 MG4 Luxury with SWI68 / R67 reportedly moved forwards with R indicated. The cause and a verified remedy remain unresolved. Read [Critical bugs](Critical-bugs) before evaluating experimental vehicle builds.

This wiki records how the standalone camera mod, `com.drivehub.kamera`, interfaces with the pre-2026 MG4 camera and infotainment stack. It covers native capture, projection, vehicle-data access, recording, OEM coordination and the evidence behind our conclusions. It is a technical reference, rather than an installation or settings walkthrough; start with the [project README](https://github.com/jamakr4/MG4-360-Camera-App) for those.

**Review basis: 13 November 2026, local `Rivela360-Test` / 0.8.25 source.** Some implementation described here is experimental or not yet in a public release. Version numbers are used where they explain a change or a reported failure, rather than as a compatibility guarantee.

## Architecture at a glance

The app is a separate Android package. Its current camera views do not require patching the stock launcher, replacing the OEM camera APK or loading the OEM surround renderer.

```mermaid
flowchart LR
    V["V4L2 camera nodes"] --> C["Shared native CameraSessions"]
    C --> M["Raw UYVY mailboxes"]
    C --> P["Independent preview workers"]
    C --> R["Native recorder / composer"]
    M --> G["2D / 3D GLES projection"]
    D["SAIC Car APIs and observed system properties"] --> S["Signals, PDC and steering readers"]
    S --> G
    O["OEM takeover controller"] --> C
    O --> E["OEM receiver and data-service coordination"]
```

- **Capture and ownership:** one native session per camera node, shared by previews, recording, raw taps and ownership-only leases. [Camera pipeline](How-to-get-access-to-the-camera-feed)
- **Projection:** a bounded calibration parser, shared vehicle coordinates, 2D ground mapping, the Rivela bowl, and separate wheel/side correction maps. [Calibration and projection](Correcting-the-fisheye)
- **Vehicle data:** asynchronous vendor Car connections, rear PDC property reads, steering subscriptions and explicit expiry. [PDC and steering](Vehicle-signals-PDC-and-steering)
- **OEM coordination:** verified receiver changes, persistent recovery state and camera handback. [OEM coexistence](OEM-coexistence-and-recovery)
- **Outputs:** [Digital Rearview / IPK](Digital-Rearview-and-IPK), [native dashcam](Dashcam), [OTA](OTA-Update) and [UI / external integrations](Additional-features).

## How to read the evidence

| Label | What it means |
|---|---|
| Source-backed implementation | The behavior follows the reviewed app code; it is not automatically validated on every firmware. |
| Owner-reported observation | A vehicle result was reported; details and missing evidence are stated with the report. |
| OEM research | An inspected APK/framework or a historical experiment; applicability depends on its version and vehicle. |
| Hypothesis / unknown | A possible explanation or missing validation, not a confirmed behavior or fix. |

The main research target is the pre-facelift AAOS 9 MG4 stack. The critical report's vehicle is **2023 MG4 Luxury, SWI68, R67**. This is a recorded configuration, not a claim that all other MG4s are affected or unaffected. See [platform context](Introduction-to-the-MG4-infotainment).

A different **12.3-inch infotainment configuration for the Asian market** has been reported by the maintainer. Its resolution and software stack are unknown, and app compatibility is unverified. It must not be treated as the same AAOS 9 platform with a larger screen. [Reported variant and unknowns](Introduction-to-the-MG4-infotainment#reported-asian-market-123-inch-configuration)

## Development and investigation

- [Build, signing and local assets](Installing-modified-APKs)
- [Emulator and debug fixtures](Emulating-for-development)
- [Diagnostics, evidence and validation limits](Diagnostics-and-validation)
- [OEM APK / launcher research](How-the-360cam-is-triggered)
- [Early prototype history](My-approach-for-prototyping-the-new-UI)
- [Project board](https://github.com/users/jamakr4/projects/4) and [issues](https://github.com/jamakr4/MG4-360-Camera-App/issues)

Older OEM-patching pages remain reachable to preserve research and existing links. They are marked as historical and must not be read as the build process for the standalone app. Source paths in code formatting refer to the app repository; they are intentionally not links to unpublished commits or ignored local documents.

## Credits and licenses

- **Andrew N / [andneg7](https://github.com/andneg7)**, author of [Rivela 360](https://github.com/andneg7/rivela360-mg4), contributed the camera model, PDC geometry/animation, ground projection and bowl/shader foundation in [PR #102](https://github.com/jamakr4/MG4-360-Camera-App/pull/102). Original authorship is retained; the contributed code is GPL-3.0.
- **[Tommaso Vietina / Tommasov](https://github.com/Tommasov)** contributed dashcam work and integration improvements; see [MG4_Dashcam](https://github.com/Tommasov/MG4_Dashcam).
- **[MattDoesBlender](https://sketchfab.com/MattDoesBlender)** created the [MG4 model](https://sketchfab.com/3d-models/2025-mg-mg4-glbmgmotorcommx-ee2e3b0e1a7b481cb2c08e6fc6d2ed9e) used for the 2D artwork and 3D derivatives, separately licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
- **HenryCena82595** created the optional [notification sound](https://freesound.org/s/731783/), under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

App code and artwork have different licenses; see the repository [README](https://github.com/jamakr4/MG4-360-Camera-App#license) and [GPL-3.0 license](https://github.com/jamakr4/MG4-360-Camera-App/blob/main/LICENSE). Existing OEM reverse-engineering notes do not grant redistribution rights to OEM APKs, firmware, assets or third-party service documentation.
