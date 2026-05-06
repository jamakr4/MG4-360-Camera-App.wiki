# How It Works

## Launcher (`com.saicmotor.launcher`)

The MG4 runs a customized SAIC launcher (`A9_Launcher_V1.0.2.20`) on top of Android Automotive OS 9. When the 360° camera is triggered — whether by turn signal or reverse gear — the launcher completely hides its overlay, giving the camera full-screen.

### Broadcast flow

Both blinker and reverse gear go through the exact same broadcast and code path:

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

### The patch

Since the broadcast carries no extras indicating the trigger source, we query the gear position directly at intercept time using `mCarGeneralClient.getReverseStatus()`, which is already accessible from `ReverseBroadcast` via the outer `ModeManager` instance and its existing `access$000` accessor.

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

# Query actual gear position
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

> **Note:** The camera window size and style for the blinker case are controlled by `com.saicmotor.360camera` — see [360camera Patch](360camera-Patch) for the floating/tile window changes. (Coming soon)