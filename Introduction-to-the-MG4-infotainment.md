# Infotainment platform and OEM research context

This is platform research for the pre-2026 MG4 stack, not a statement that every trim, region or R-version exposes identical services. The documented incident vehicle is **2023 MG4 Luxury, SWI68, R67**; its earlier gear-selection concern was closed after the owner clarified rolling on an incline involving Auto Hold/Hill Hold. [Issue and report history](Critical-bugs)

## Layers and package boundaries

| Layer | Research context / current use |
|---|---|
| Android base | AAOS / Android 9, API 28 on the investigated head unit, with SAIC vendor additions |
| Hardware | The investigated FICM platform uses MediaTek MT2712; permissions and drivers are firmware-specific |
| SAIC launcher / SystemUI | Launcher UI, overlays, hard-key handling and some OEM feature launch paths |
| Vendor Car framework / services | Vehicle-facing managers, callbacks, property access and service/HAL integration |
| OEM camera package | `com.saicmotor.hmi.aroundview`: camera Activity/renderer, launch receiver and `CarManagerServer` |
| Current standalone app | `com.drivehub.kamera`: independent UI, shared native capture, recording and projection, coordinated with OEM components |

The earlier description “standard AOSP automotive, mostly unmodified” was too broad. Classes such as the inspected lamp/general/cluster managers and their factory signatures are vendor-dependent. A standard AAOS emulator does not necessarily supply these interfaces or this vehicle's native devices.

## Reported Asian-market 12.3-inch configuration

**Maintainer-reported configuration, not technically characterized:** an Asian-market MG4 configuration uses a different **12.3-inch infotainment display**. The report does not establish its exact market, model year or hardware/software revision.

| Item | Evidence / status |
|---|---|
| Display diagonal | 12.3 inches, reported by the maintainer |
| Resolution, aspect ratio and pixel density | Unknown; do not reuse the research head unit's 1920 × 720 fixture as a specification |
| Software stack | Unknown, including OS/version, launcher/SystemUI and vendor Car services |
| Hardware and camera interfaces | Not established for this configuration |
| App compatibility | Unverified; neither support nor incompatibility has been demonstrated |

The AAOS 9 / API 28, MediaTek, package/component, signing, camera-node and IPK findings elsewhere in this wiki describe the investigated platform. A larger display alone does not show that this other configuration shares those interfaces or differs only in layout. Keep its unknowns separate from the documented research configuration until matching evidence is available.

## Launcher and OEM components

The earlier launcher inspection used `A9_Launcher_V1.0.2.20`. It showed a fullscreen/overlay response to the stock 360-camera trigger. Those findings explain the historical launcher patch, not a requirement to modify the launcher for this app. [Observed trigger flow](How-the-360cam-is-triggered)

System features are split across packages, but that does not make them independently replaceable in all firmware. System signing/shared UID, protected components, native dependencies and persistent-package behavior matter. Replacing a stock APK with a differently signed ordinary update is not a general recovery method. [Historical OEM install notes](Installing-modified-APKs-(USB))

Current exclusive operation changes only the exact OEM launch receiver's enabled state with `DONT_KILL_APP`; it starts/verifies the data-service endpoint and coordinates native camera owners. It neither renames itself to the OEM package nor replaces the OEM renderer. [OEM coexistence and recovery](OEM-coexistence-and-recovery)

## Signals are not independent drivetrain confirmation

Camera-stack gear properties, the selected camera, PDC beeps and a selector LED are observations from different parts of the system. They do not by themselves establish the transmission's actual direction. A software-layer diagram is not a physical wiring diagram or proof that the infotainment cannot affect another subsystem indirectly.

The direct setters absent from the reviewed app code do not rule out vendor-service/HAL, shared-UID, driver or load-related interactions. These are general evidence limits; the earlier gear-selection report itself is closed following the owner's incline-rolling clarification. [Vehicle data paths](Vehicle-signals-PDC-and-steering) · [Investigation evidence](Diagnostics-and-validation)

## Historical illustration

<img width="680" height="582" alt="Historical conceptual infotainment architecture illustration" src="https://github.com/user-attachments/assets/7d00959c-9316-444c-bd1a-3ce43db63e8e" />

> Diagram is AI generated

The retained image is **AI-generated** and conceptual. It is not verified vehicle wiring or a reference for ECU safety analysis. The current software data/ownership flow is described on [Home](Home#architecture-at-a-glance) and the [native pipeline page](How-to-get-access-to-the-camera-feed).
