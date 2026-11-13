# Critical bugs and unresolved safety reports

> ⚠️ **The reported gear-selection/direction mismatch is unresolved.** Normal behavior in a later test and passing emulator tests are not a verified explanation or remedy. The investigated branch is not cleared for driving on the evidence recorded here.

Technical review: **13 November 2026**. This page separates owner reports, source inspection and confirmed component-state behavior. It is not a procedure for reproducing faults by moving a vehicle.

## Reported gear-selection/direction mismatch

| Field | Recorded information |
|---|---|
| Severity / status | **Critical; reported; cause and verified remedy unknown** |
| Vehicle | **2023 MG4 Luxury** |
| Infotainment configuration | **SWI68, R67**; project targets the pre-facelift AAOS 9 stack |
| Report date | 12 November 2026 |
| Observable indications | Selector indicated R, PDC sounded, stock camera showed the rear view |
| Reported motion | Vehicle moved forwards despite those indications |
| Scope across other vehicles / firmware | Unknown |

> [!NOTE]
> This fault occurred in an unreleased local test build. No corresponding incident in a published release has been reported in this investigation.

### Owner-reported observations

The owner reported that the motion discrepancy disappeared after uninstalling this app (unreleased test version). They also said it had occurred before the later receiver-based OEM takeover changes. This supports investigating an interaction with the app or its environment, but does not identify the responsible commit or subsystem.

Selected gear shown by a selector, a camera image or an observed camera-stack property is not independent confirmation of the drivetrain's actually engaged direction.

The instrument-cluster (IPK) gear indication at the time was not documented.

### Investigation history

| Change / comparison | What was reported or changed | What it establishes |
|---|---|---|
| App uninstalled | Owner no longer observed the problem | A reported correlation; not an isolated mechanism |
| 0.8.22 precaution | Added live PDC and steering readers suspended; the receiver-based controller was already present; owner reported normal behavior | Both readers changed together; neither was isolated individually, and this was not an isolated test of the earlier suppressor |
| 0.8.23 rollback | Steering restored; PDC rolled back to the original property-only connection; owner reported normal behavior | Successful PDC reads on that firmware were not independently demonstrated |
| 0.8.24 restoration | Later asynchronous `parkingassistance` PDC path restored at the owner's request | Re-enables the later reader; does not prove or disprove a cause |
| 0.8.25 camera/PDC display fixes | Error-flagged buffers discarded; central PDC tied to actual main-output freshness | Rendering/capture corrections, **not a demonstrated drivetrain remedy** |

The precise first affected build is not established. Do not turn this timeline into a claim that every older or newer release is safe or affected.

### Source audit and competing hypotheses

The reviewed main Java/C++ sources contain no direct gear setter, Car property setter, system-property setter, CAN socket write or corrective gear-control broadcast. The added PDC path reads six vendor properties; the steering path subscribes to/read events. The app also shares system-level privileges, opens native camera devices and coordinates OEM components.

**Read-only API calls do not prove that indirect effects are impossible.** Vendor Car service/HAL behavior, firmware faults, driver interactions and resource contention have not been ruled out. The exact running vehicle libraries and ECU fault/event records were not available for this audit.

Two owner-suggested explanations remain hypotheses:

- the former reactive OEM window-closing suppressor;
- the later PDC access path, or an interaction involving vehicle-data connections.

Neither has a verified causal link to the reported movement. The later receiver-based controller's introduction does not by itself explain the reported earlier onset. Keeping the Rivela projection/animation code separate from vehicle access also matters: the contributed geometry is not a transmission-control implementation.

### Operating restriction and useful evidence

Do not deliberately reproduce the discrepancy by moving the vehicle, and do not use historical driving checklists as current test instructions. The existing local investigation checklists are suspended. The report requires qualified investigation of vehicle faults and requested-versus-actual drivetrain state, rather than another camera-display test.

Useful **existing** evidence includes the installed app build, firmware configuration, retained diagnostic logs around the event and vehicle fault/event records interpreted by qualified MG service.

Review logs before sharing. Do not publish VINs, plates, precise locations, camera captures, calibration files or unreviewed vehicle logs. See [Diagnostics and validation](Diagnostics-and-validation).

## Confirmed separate issue: OEM autostart can remain disabled after uninstall

This is a different issue from the reported motion discrepancy.

Exclusive mode changes the enabled state of the OEM package's `CarBroadcastReceiver`. Android retains that other-package setting when our app is uninstalled. Our app cannot execute cleanup code after removal.

An earlier reinstall path assumed its empty recovery journal meant that no receiver restoration was needed. That allowed the default **Allow OEM** selection to coexist with an orphaned disabled receiver. Current code detects and repairs that case, and explicit **Restore OEM camera** rechecks even when the preference is already enabled. Permission or verification failures are still reported as errors.

**The uninstall limitation remains:** restore OEM camera access and verify the result before removing the app or updating vehicle firmware. A normally enabled preference alone is not proof that restoration succeeded.

An authorized ADB connection can restore the exact receiver without installing or running this experimental app:

```sh
adb shell pm enable com.saicmotor.hmi.aroundview/.car.CarBroadcastReceiver
```

This command concerns **OEM camera autostart only**. It is not a proposed fix for the gear-selection report and requires no gear selection or vehicle movement. See [OEM coexistence and recovery](OEM-coexistence-and-recovery) for the journal, verification and handback sequence.

## Maintaining this page

New critical entries should state the observed configuration, symptoms, evidence quality, unknowns and status. Change an entry to verified fixed only when the evidence supports that claim; distinguish a source-code mitigation, an automated regression test and a vehicle-confirmed result.

If you encounter a critical error, **stop driving as soon as it is safe to do so** and contact an authorized MG service center.
