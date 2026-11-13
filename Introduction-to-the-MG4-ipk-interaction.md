# IPK and steering-wheel protocol research

**Scope: inspected OEM/SystemUI code and earlier research.** Raw/logical IDs below describe those observations; stability across other firmware has not been established. This page does not prescribe injecting hard-key or vehicle-control broadcasts. The current rear-camera IPK renderer reads the selected page and attaches an independent output; see [Digital Rearview and IPK](Digital-Rearview-and-IPK).

The earlier R/motion report was closed after the owner clarified incline-related rolling involving Auto Hold/Hill Hold. Cluster-page or hard-key observations were not the basis for that resolution. See [issue and report history](Critical-bugs).

![mg4_hardkey_and_ipk_display_v3](https://github.com/user-attachments/assets/9e91c1b9-0c35-4131-b9e6-5bf3c4d2565b)

> Diagram is AI generated

## Relevant Broadcasts

### Raw Hardkey Broadcast

SystemUI receives the steering-wheel / hardkey events first as a raw broadcast:

```text
Action: com.saic.keyevent.hardkey.report
Extras:
  android.intent.extra.hardkey.keycode
  android.intent.extra.hardkey.down
  android.intent.extra.hardkey.longpress
```

In the inspected translation path, the raw IDs remain the same while their logical meaning changes with MG state. That makes them useful research evidence, not a guarantee that another firmware uses the same values. The current app does not need a new raw-stick suppressor to render the IPK mirror.

OEM locations found:

```text
SystemUIService.registerPhysicalReceiver()
PhysicalKeysBroadcastReceiver.onReceive()
```

### SystemUI Hardkey Broadcast

SystemUI then translates the raw events into a logical broadcast:

```text
Action: com.android.systemui.ACTION_HARD_KEY_EVENT
Extras:
  KEY_CODE
  DOWN
  LONG_PRESS
```

The translation happens in:

```text
PhysicalKeysBroadcastReceiver.reformatKeyEventIfNeed(...)
```

## Stick Raw IDs

| Stick action | Raw ID | Hex |
| --- | ---: | ---: |
| Up | 297 | 0x129 |
| Down | 298 | 0x12a |
| Left | 299 | 0x12b |
| Right | 300 | 0x12c |
| Press / Center | 301 | 0x12d |

OEM constants:

```text
SWC_UP     = 0x129
SWC_DOWN   = 0x12a
SWC_LEFT   = 0x12b
SWC_RIGHT  = 0x12c
SWC_CENTER = 0x12d
```

## MG State 1: Multimedia State

Note: From the user's perspective this is the normal multimedia state. In SystemUI code this state is technically `mSwcFunChgSwa == 0`.

In this state the 5 stick events are mapped to multimedia functions:

| Stick action | Raw ID | Logical KEY_CODE | OEM function |
| --- | ---: | ---: | --- |
| Up | 0x129 | 1 | Volume Up |
| Down | 0x12a | 2 | Volume Down |
| Left | 0x12b | 4 | Media Previous |
| Right | 0x12c | 5 | Media Next |
| Press / Center | 0x12d | 3 | Mute / Pause-like |


## MG State 2: IPK / Driver Display State

This state is activated or used through the Phone / Social Contact button. In SystemUI code this is `mSwcFunChgSwa == 1`.

In this state the 5 stick events are mapped to D-pad / IPK functions:

| Stick action | Raw ID | Logical KEY_CODE | OEM function |
| --- | ---: | ---: | --- |
| Up | 0x129 | 6 | D-Pad Up |
| Down | 0x12a | 7 | D-Pad Down |
| Left | 0x12b | 9 | D-Pad Left |
| Right | 0x12c | 10 | D-Pad Right |
| Press / Center | 0x12d | 8 | D-Pad OK |

ClusterInteraction confirms these codes through `HardKeyManager`:

```text
KEY_EVENT_UP    = 6
KEY_EVENT_DOWN  = 7
KEY_EVENT_LEFT  = 9
KEY_EVENT_RIGHT = 10
KEY_EVENT_OK    = 8
KEY_EVENT_PHONE = 16
```


## Additional State: AC State

SystemUI also knows `mSwcFunChgSwa == 2`. In that state the stick is mapped to climate / HVAC functions (requires HVAC shortcut on the * button):

| Stick action | Raw ID | Logical KEY_CODE | OEM function |
| --- | ---: | ---: | --- |
| Up | 0x129 | 11 | AC Temp Up |
| Down | 0x12a | 12 | AC Temp Down |
| Left | 0x12b | 14 | AC Wind Down |
| Right | 0x12c | 13 | AC Wind Up |
| Press / Center | 0x12d | 15 | AC Auto |


## Other Steering-Wheel buttons

| Button / function | Raw ID | Hex | Comment |
| --- | ---: | ---: | --- |
| left `*` button | 17 | 0x11 | Historical toggle candidate; not a verified current binding |
| right `*` / SRC-like button | 286 | 0x11e | Interesting, but the code naming is ambiguous |
| Voice | 287 | 0x11f | Possible, but has voice-assistant side effects |
| Phone / Social Contact | 291 | 0x123 | Activates / controls IPK context, phone / cluster side effects |
| Volume Up | 24 | 0x18 | Generic Android keycode |
| Volume Down | 25 | 0x19 | Generic Android keycode |
| Volume Mute | 164 | 0xa4 | Generic Android keycode |
| Media Next | 87 | 0x57 | Generic Android keycode |
| Media Previous | 88 | 0x58 | Generic Android keycode |



```text
STEER_WHEEL_AC             = 0
STEER_WHEEL_ENERGY_RECOVER = 2
STEER_WHEEL_DRIVE_MODE     = 3
STEER_WHEEL_360_IMAGE      = 4
```

## Relationship to the current app

The mirror uses `0x21407b18` to observe the selected Navigation/Media page through vendor/property getters; it does not send these D-pad events to force a page. MG4Control discovery/external actions are documented in [UI and integrations](Additional-features#external-receivers-and-mg4control). Keep observed OEM constants, current app execution interfaces and possible future experiments separate.
