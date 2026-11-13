# Critical bugs and report history

> **Update — 13 November 2026:** the earlier gear-selection/direction report is **closed following the owner's clarification**. The observed movement was identified as rolling on an incline in connection with Auto Hold/Hill Hold, not powered travel in the wrong gear caused by the app. The separate OEM camera-autostart issue below remains relevant.

This page distinguishes the owner's incident reports and later clarifications from source inspection and confirmed component-state behavior.

## Reported gear-selection/direction mismatch

| Field | Recorded information |
|---|---|
| Status | **Closed — owner clarified slope-related rolling; not an app gear-selection defect** |
| Vehicle | **2023 MG4 Luxury** |
| Infotainment configuration | **SWI68, R67** |
| Initial report | 12 November 2026, unreleased local test build |
| Clarification | **13 November 2026** |
| Initial indications | Selector showed R, PDC sounded and the stock camera showed the rear view |
| IPK gear indication at the time | Not documented |
| Resolved interpretation | Downhill rolling on an incline, initially mistaken for powered movement in the wrong direction |

### Owner clarification

The owner explained that the tests took place on an incline. Auto Hold was not active. In their account, a light accelerator input released Hill Hold while drive torque was insufficient to prevent the vehicle from rolling downhill. They immediately braked and had initially interpreted that rolling as a gear-selection problem.

The owner consequently withdrew the app-related gear-fault interpretation. This incident is no longer treated as an open PDC, steering-reader or OEM-suppressor defect. The clarification records the owner's explanation of this event; it is not a manufacturer specification of hold-system behavior for every firmware.

### Investigation history

| Change / comparison | Historical observation | Interpretation after clarification |
|---|---|---|
| App uninstalled | Owner initially no longer observed the issue | The earlier correlation did not establish an app fault; the owner subsequently identified incline-related rolling |
| 0.8.22 precaution | Added PDC and steering readers suspended; receiver-based controller already present; normal behavior reported | Precaution during investigation, not a demonstrated gear repair |
| 0.8.23 rollback | Steering restored; PDC returned to the original property-only connection; normal behavior reported | Neither reader was established as the cause |
| 0.8.24 restoration | Later asynchronous `parkingassistance` reader restored | Not a gear-fault fix or regression established by this report |
| 0.8.25 camera/PDC display fixes | Corrupt camera buffers rejected; central PDC tied to main-output freshness | Separate capture/display corrections |
| 13 November clarification | Owner identified rolling on an incline involving Auto Hold/Hill Hold | **Gear-selection concern closed; no app gear-control defect established** |

Earlier PDC/steering and suppressor suspicions were investigation hypotheses. They are not retained as open explanations for this resolved event. Source inspection found no direct gear setter in the reviewed app; the incident is closed because of the owner's clarification, not because a source audit or emulator test proved vehicle behavior.

The historical reader suspensions and investigation notices describe the precautions taken at that time. No gear-selection software repair is claimed, and no deliberate reproduction by moving a vehicle is needed to close this report. General camera, projection and firmware validation limits still apply. See [Diagnostics and validation](Diagnostics-and-validation).

## Confirmed separate issue: OEM autostart can remain disabled after uninstall

This confirmed component-state issue is separate from the closed incline-rolling report.

Exclusive mode changes the enabled state of the OEM package's `CarBroadcastReceiver`. Android retains that other-package setting when our app is uninstalled. Our app cannot execute cleanup code after removal.

An earlier reinstall path assumed its empty recovery journal meant that no receiver restoration was needed. That allowed the default **Allow OEM** selection to coexist with an orphaned disabled receiver. Current code detects and repairs that case, and explicit **Restore OEM camera** rechecks even when the preference is already enabled. Permission or verification failures are still reported as errors.

**The uninstall limitation remains:** restore OEM camera access and verify the result before removing the app or updating vehicle firmware. A normally enabled preference alone is not proof that restoration succeeded.

An authorized ADB connection can restore the exact receiver without installing or running this experimental app:

```sh
adb shell pm enable com.saicmotor.hmi.aroundview/.car.CarBroadcastReceiver
```

This command concerns **OEM camera autostart only**. It does not concern the closed incline-rolling report and requires no gear selection or vehicle movement. See [OEM coexistence and recovery](OEM-coexistence-and-recovery) for the journal, verification and handback sequence.

## Maintaining this page

New critical entries should state the observed configuration, symptoms, evidence quality, unknowns and status. Change an entry to verified fixed only when the evidence supports that claim; distinguish a source-code mitigation, an automated regression test and a vehicle-confirmed result.

If you encounter a critical error, **stop driving as soon as it is safe to do so** and contact an authorized MG service center.
