# Digital Rearview and the instrument cluster

This page describes the current app output policy and native camera sharing. The [IPK protocol research](Introduction-to-the-MG4-ipk-interaction) records earlier observations about cluster pages and steering-wheel controls; it is not the same layer as the mirror renderer.

## One preference, independent outputs

`signal/DigitalRearviewPolicy` chooses **infotainment**, **IPK**, or **both**. One saved enabled state controls the feature, but hiding/replacing one output need not stop the other.

| Event | Infotainment mirror | IPK mirror |
|---|---|---|
| Turn-signal overlay | Matching side view takes priority; rear mirror returns afterwards | Rear output can remain |
| MainActivity / settings opens | Main-screen UI replaces the floating mirror | Independent output may remain |
| Temporary tap-to-hide | Hidden temporarily (default five seconds) | Unaffected |
| Explicit disable / mirror X | Disabled by the shared preference | Disabled |
| Reverse / OEM ownership / dedicated four-camera TileView | Higher-priority camera policy wins | Removed/paused |

The dedicated `TileViewActivity` and the three-panel MainActivity are distinct policy inputs. Do not assume “some app UI is visible” must block every display.

## IPK page discovery

`IpkCarClient` reads the current cluster page on its own IO handler. It does not switch the cluster page or set a vehicle property.

- Property: **`IPK_CLUSTER_TAB_BTN_STS = 0x21407b18`**.
- Preferred manager: **`vendorinstrumentcluster`**, `getGlobalProperty(Integer.class, id)`.
- Fallback: **`property`**, typed `getProperty`, trying the observed areas `0x1000000` then `0`.
- Accepted page domain: `0..7`; the supported selected pages are **Navigation = 1** and **Media = 2**.

A page observation must remain recent (one second in the output policy). Missing/stale page information hides the overlay rather than guessing the driver's current page. Opening the Navigation/Media page is a user action, not something this reader forces with hard-key broadcasts.

Vendor APIs, page IDs, display layout and permissions are platform observations. The two-argument Car factory used by this existing IPK client is separate from the newer shared factory adapter used by added PDC/steering readers.

## Display and native sink

`IpkCameraOverlay` discovers a suitable non-default display and creates an application-overlay window in that display's context. It uses a `TextureView` and an **additional native preview sink**, leaving the central main preview and recorder attached to their shared rear-camera session.

The IPK window uses fixed route geometry with bounded panel dimensions. Infotainment overlay position/size preferences do not become instrument-cluster placement controls. The rear image keeps its logical 720:480 aspect handling and display-side mirror.

Main-thread window state is separated from preview IO and Car IO handlers. Generation checks reject late surface attachments and reads after a window/output was replaced. A blocked display post belongs to that output's worker, rather than the shared V4L2 capture thread. [Camera ownership and freshness](How-to-get-access-to-the-camera-feed)

### Overlay area and background

The current IPK allocation is a **260 × 260 px square**, bounded down to the actual display dimensions when necessary. These are display pixels, not density-independent `dp`. This is the app's fixed content-panel allocation, not a claim that the entire cluster screen is available for arbitrary overlays.

For the **1280 × 480 px** cluster layout covered by `IpkRoutePolicyTest`:

| Element | Geometry / appearance |
|---|---|
| Covering panel | Top-left **x = 722, y = 126**; **260 × 260 px** |
| Rear-camera image | **260 × 173 px**, centered inside the square; full logical 720:480 image |
| Space above/below the image | Approximately **43 / 44 px**, covered by the panel background |
| Panel background | **`#FF0C0C0C` ARGB**: fully opaque RGB **12, 12, 12** (`#0C0C0C`) |

`IpkCameraOverlay` fills the **whole square**, including the letterbox bands and the area behind the image's rounded corners. This prevents the original Navigation/Media content from showing through there. The `ipk_content_background` color in `app/src/main/res/values/colors.xml` is intended to match SAIC's `screen_background_dark`; the source comments also reference MG4Control's use of that shade.

`camera/IpkRoutePolicy.java` derives placement from the actual display size with fixed route offsets; the table is the tested 1280 × 480 case, not a universal coordinate guarantee for other clusters or firmware. Infotainment drag/resize settings do not enlarge this IPK area. Confirm display geometry and background matching separately on another platform.

The [reported Asian-market 12.3-inch infotainment configuration](Introduction-to-the-MG4-infotainment#reported-asian-market-123-inch-configuration) does not establish an instrument-cluster resolution or IPK interface. Its software stack is unknown; the cluster geometry, page properties and background described here cannot be assumed to apply to it.

## Smooth Entry and failure handling

The same Smooth Entry preference applies to the IPK mirror:

- Wait for both fresh native output health and an actual texture frame before revealing the panel.
- Fade the entire panel/background in over **110 ms**.
- For an ordinary disable/deselection, release camera ownership at fade-out start and fade the retained panel out over **90 ms**.
- Remove immediately for OEM takeover, reverse, wrong/unknown page, frame failure, display removal or screen-off; do not hold the camera just to finish an animation.

The IPK frame watchdog uses **1500 ms**, distinct from the central PDC overlay's 500 ms image requirement. Diagnosing one output with another output's timestamp can hide a stalled BufferQueue.

## External control and diagnostics

`signal/DigitalRearviewTriggerReceiver` accepts:

```text
Action: com.drivehub.kamera.action.SET_DIGITAL_REARVIEW
Boolean extra: enabled
```

With `enabled`, the request is explicit; without the extra, it toggles. Compatible MG4Control App function discovery and the companion trigger app reuse this integration. See [external interfaces](Additional-features#external-receivers-and-mg4control).

Dev status/events expose selected page, output/display state and frame statistics. Distinguish a missing cluster API, stale page observation, absent display, native attach failure and missing frames before attributing a blank panel to a rendering bug.

These display tests do not confirm an actual engaged gear. The [earlier motion report](Critical-bugs#reported-gear-selectiondirection-mismatch) was closed after the owner clarified incline-related rolling involving Auto Hold/Hill Hold. [Diagnostics and validation](Diagnostics-and-validation) lists the evidence boundaries.
