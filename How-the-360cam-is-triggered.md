# OEM launch flow and historical launcher patch

**Scope: inspected SAIC launcher / OEM behavior.** The smali example is retained as an earlier experiment, not a patch needed by the standalone `com.drivehub.kamera` app. The current app routes its own camera UI and coordinates the OEM receiver/data service separately. [Current OEM controller](OEM-coexistence-and-recovery)

## Inspected launcher behavior

## Launcher (`com.saicmotor.launcher`)

The investigated MG4 head unit ran the customized SAIC launcher `A9_Launcher_V1.0.2.20` on top of Android Automotive OS 9. In that inspected configuration, a 360° camera trigger — whether by turn signal or reverse gear — made the launcher completely hide its overlay, giving the camera full-screen.

### Broadcast flow

In the inspected launcher, blinker and reverse launches used the same broadcast and code path:

```
com.saicmotor.360camera.show (bare intent, no extras)
↓
ModeManager$ReverseBroadcast.onReceive
↓
access$4800 → sendScreenEvent(0xF000, 1, 1)
↓
ScreenStateMachine → CommonScreenState → transitionTo(ReverseScreen)
↓
ReverseScreen.enter() → lockScreen(false)
↓
onScreenLockState(false) → launcher overlay hides completely
```

There is no separate `com.saicmotor.rvc.show` broadcast. The `REVERSE_TYPE_RVC/360` constants in `ModeConstants.smali` describe hardware configuration only — they are never consulted by `ReverseBroadcast`.

### Historical patch example

Since the broadcast carries no extras indicating the trigger source, we query the vendor-reported reverse status at intercept time using `mCarGeneralClient.getReverseStatus()`, which is already accessible from `ReverseBroadcast` via the outer `ModeManager` instance and its existing `access$000` accessor.

**File:** `smali/com/saicmotor/launcher/model/ModeManager$ReverseBroadcast.smali` (~line 76)

```smali
iget-object p1, p0, Lcom/saicmotor/launcher/model/ModeManager$ReverseBroadcast;->this$0:Lcom/saicmotor/launcher/model/ModeManager;

# --- BEGIN PATCH ---
# Fetch mCarGeneralClient via existing accessor
invoke-static {p1},
Lcom/saicmotor/launcher/model/ModeManager;->access$000(Lcom/saicmotor/launcher/model/ModeManager;)Lcom/saicmotor/carapi/client/CarGeneralClient;
move-result-object v3

# Null-guard: if client unavailable, fall through to full-screen path
if-eqz v3, :send_full_screen

# Query the vendor-reported reverse status
invoke-virtual {v3}, Lcom/saicmotor/carapi/client/CarGeneralClient;->getReverseStatus()Z
move-result v3

# If NOT in reverse (blinker case) → skip sendScreenEvent, launcher stays visible
if-eqz v3, :goto_0

:send_full_screen
# Reload this$0
iget-object p1, p0, Lcom/saicmotor/launcher/model/ModeManager$ReverseBroadcast;->this$0:Lcom/saicmotor/launcher/model/ModeManager;
# --- END PATCH ---

invoke-static {p1, v1, v2, v2, v0}, Lcom/saicmotor/launcher/model/ModeManager;->access$4800(...)V

goto :goto_0
```

### Result

| Trigger | `getReverseStatus()` | Behaviour |
|---|---|---|
| Reverse gear | `true` | → `send_full_screen` → `lockScreen(false)` → **full-screen** (unchanged) |
| Blinker | `false` | → `goto_0` → `sendScreenEvent` skipped → **launcher bar stays visible** |

> The corresponding OEM camera-side window/threshold research is retained at [OEM patch points](what-to-adjust-in-the-360camapk). The earlier unfinished “360camera Patch” link is replaced by that maintained reference.

## Why this is not the current suppressor

A receiver can request an OEM Activity before native camera initialization proves that devices are available. The current controller disables the exact launch receiver with a recovery journal, keeps the OEM data service alive and coordinates shared native owners. The previous reactive hard-key close/reopen loop is described separately on [OEM coexistence](OEM-coexistence-and-recovery#why-holding-cameras-alone-was-insufficient).

The inspected `getReverseStatus()` value is an infotainment/vendor observation; it is not independent confirmation of the drivetrain's engaged direction. [Report history and owner clarification](Critical-bugs#reported-gear-selectiondirection-mismatch)
