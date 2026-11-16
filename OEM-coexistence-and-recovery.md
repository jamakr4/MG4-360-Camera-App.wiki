# Fast RVC

During infotainment startup or wake-up, the factory Fast RVC can display the reversing camera before Android and MG4-360 Camera App are ready. It operates independently of the OEM Android camera app, so disabling Allow OEM 360° camera app **does not** disable Fast RVC. There is no verified, universal waiting time in seconds. To use our camera view instead, wait until the boot animation has finished, the launcher responds normally, and MG4-360 Camera App can display a live camera image before selecting reverse. The screen lighting up or showing the MG logo alone does not mean that Android is ready.

# OEM coexistence, exclusive ownership and recovery

The standalone package remains `com.drivehub.kamera`. The stock package remains `com.saicmotor.hmi.aroundview`. We do not replace the OEM APK/package or patch native fast RVC. Firmware-specific behavior still requires independent validation.

These OEM package/service/component contracts refer to the inspected platform. They are unverified for the [reported Asian-market 12.3-inch configuration](Introduction-to-the-MG4-infotainment#reported-asian-market-123-inch-configuration), whose software stack is unknown. Display size alone is not evidence that it uses the same OEM coordination or recovery interfaces.

## Why holding cameras alone was insufficient

The OEM launch receiver can request its Activity before camera initialization succeeds. Keeping V4L2 nodes occupied can therefore cause an OEM initialization failure without preventing an OEM window/task transition.

The former **reactive suppressor** watched OEM broadcasts/lifecycle state, sent `com.android.systemui.ACTION_HARD_KEY_APP_CLOSE` to the OEM package with a `PACKAGE_NAME` extra, waited for teardown and brought our UI back. Its retries were bounded, but the OEM launch receiver was still enabled. Repeated vehicle-triggered launches could race the two windows. Later camera leases made ownership independent of recording/MainActivity, but did not by themselves remove that launch source.

Current code retains the hard-key close contract only for a bounded pre-existing/manual OEM window during takeover. It does not reinstate the old repeating UI-reclaim loop or force-stop the OEM package. The earlier gear-selection concern was subsequently closed following the owner's incline-rolling explanation; it does not establish an OEM lifecycle defect.

## Controller and persisted state

`SignalService` owns `OemTakeoverManager`. One worker serializes settings changes, service checks, component state, camera handback and controller ticks at a 100 ms scheduling interval. `OemTakeoverController` is Android-independent and tested through ports.

| State | Meaning |
|---|---|
| `OEM` | OEM is allowed; ordinary app previews/recording may run until an actual OEM-priority request requires release |
| `PREPARING` | Data-service/receiver/ownership checks in progress |
| `EXCLUSIVE` | Receiver verified blocked; four leases held and rear capture ready |
| `FALLBACK` | Rear-image outage in R caused a latched OEM handback |
| `ERROR` | Takeover/restore failed or an interrupted operation requires recovery |

The private `oem_takeover_journal` records original component state, receiver ownership, pending operation, faults, fallback and the one-shot launch attempt. Critical changes use a durable commit before altering the component. A process restart must not forget a half-completed takeover or a fallback.

```mermaid
stateDiagram-v2
    OEM --> PREPARING: Allow OEM off
    PREPARING --> EXCLUSIVE: verified receiver and cameras
    PREPARING --> ERROR: failed or interrupted preflight
    EXCLUSIVE --> FALLBACK: sustained rear-frame loss in R
    PREPARING --> FALLBACK: rear deadline reached in R
    EXCLUSIVE --> OEM: explicit OEM selection / restore
    FALLBACK --> PREPARING: confirmed exit from R
    ERROR --> OEM: explicit recovery
```
> Diagram is AI generated

This is a conceptual state diagram; the retained preference and journal determine whether a new attempt is permitted. Unknown gear readings do not count as a confirmed exit from R.

## Allow OEM enabled

`SignalService` observes `arcsoft.avm.ActivityLifecycle`, the foreground task and OEM start/stop hints. An actual OEM-priority request causes all of our camera consumers to yield, including visible main/side/surround outputs, overlays, leases and recording. The handoff is not limited to the recording service.

On ordinary P/D operation with no OEM-priority request, enabling coexistence does not permanently forbid our own preview or dashcam. Resume follows the existing OEM lifecycle/ownership policy; closing our UI and finishing an OEM handoff are different events.

## Exclusive preparation

1. Preserve healthy previews/recording while preparing and reserve/reuse the same native sessions. A metadata check is not itself a reason to black out images.
2. Explicitly start and verify **`com.saicmotor.hmi.aroundview/.car.CarManagerServer`**. Disabling the stock receiver also removes its normal boot-start path, so the app must not assume that the data service was started by it.
3. Persist the original state, then disable only **`com.saicmotor.hmi.aroundview/.car.CarBroadcastReceiver`** with `PackageManager.DONT_KILL_APP`; read the actual component state back.
4. If an OEM window was already active, request its existing hard-key close at most three times with a 500 ms interval. Failure remains a fault rather than an unlimited Activity race.
5. Report ready only with all four held-camera bits and a valid rear-capture age no greater than 500 ms. Continue monitoring data-service proof and receiver state.

The ownership-only lease is independent of recording, speed and MainActivity visibility. Closing the camera UI or stopping recording therefore does not release exclusive ownership. No extra camera copies or encoding are done by the lease itself.

### Why the data-service check changed

`getRunningServices` can hide another package's services. Treating an empty result as proof that the OEM data service was dead caused erroneous permanent pauses.

`OemDataServiceConnection` uses explicit start plus binding callbacks. A **null binder is valid for the inspected CarManagerServer**; `onNullBinding` is evidence that its endpoint exists, not a bind failure. Null-binder proof is periodically renewed (one-second probe / three-second proof window), with bounded failed attempts and a controller grace period for lost proof. Closing our connection unbinds it; it does not call `stopService` on the OEM data service.

## Rear failure and process recovery

After **2.5 seconds continuously without a valid rear capture in R**, including the preparation deadline, the controller records fallback before releasing cameras. It restores OEM autostart and attempts the rear OEM Activity launch **once**. A persisted launch marker prevents repeating that launch through a process restart.

Fallback stays latched for the R phase. It is cleared only after a valid P/N/D reading persists for **500 ms**; unknown gear cannot clear it. The controller does not automatically reclaim the screen while still in R.

An interrupted pending takeover is restored first and faulted, without an unbounded takeover retry. A control-plane error outside R preserves healthy own previews rather than indefinitely reporting “Paused for OEM”; the actual error is exposed in Parking. Denied/unverified component restoration remains an error and needs explicit recovery.

## Restoration and uninstall limitation

**Restore OEM camera** enables the Allow OEM preference and requests a fresh restoration check even if it was already enabled. Normal journaled restoration uses the saved original enabled/default state. An orphaned disabled receiver after reinstall has no old journal; current repair explicitly enables that receiver and verifies it after camera release.

Component enablement belongs to the **OEM package**, so it survives uninstalling our app. Our removed app cannot execute an uninstall cleanup hook. Restore OEM access and verify the actual state before removal or vehicle firmware updates. A fresh installation's default preference is not a sufficient component-state check by itself.

With an authorized ADB connection, the stock receiver can be enabled independently:

```sh
adb shell pm enable com.saicmotor.hmi.aroundview/.car.CarBroadcastReceiver
```

The command restores camera autostart, not transmission behavior. No vehicle movement or fault reproduction is required. The confirmed journal-loss defect and its remaining uninstall limitation are recorded separately on [Critical bugs](Critical-bugs#confirmed-separate-issue-oem-autostart-can-remain-disabled-after-uninstall).

## Diagnostics and evidence

Parking exposes actual takeover state and copy/save diagnostics. The manager records bounded monotonic-time samples of preference/state, observed gear/speed, lifecycle, main visibility, lease mask and native health/events. It does not record camera images. Saving uses `<selected dashcam folder>/oem-diagnostics/` and may therefore target USB; internal rolling logs remain app-private.

Automated tests cover component fixtures, null binding, permissions/missing components, settings races, journal loss, process restart and persisted fallback. They do not validate the real firmware's receiver permissions, fast-RVC interaction or moving-vehicle launch behavior. See [Diagnostics and validation](Diagnostics-and-validation).

The receiver-based design is informed by [Rivela's technical notes](https://github.com/andneg7/rivela360-mg4/blob/main/TECHNICAL-NOTES.en.md). It is not a claim that every SAIC firmware supports replacing its persistent OEM package with an ordinary APK update.
