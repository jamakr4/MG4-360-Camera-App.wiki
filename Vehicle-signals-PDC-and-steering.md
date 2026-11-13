# Vehicle signals, rear PDC and model steering

> ⚠️ Read the [unresolved gear-selection report](Critical-bugs#reported-gear-selectiondirection-mismatch). The added readers use getters/subscriptions, but that is not proof that vendor-service or firmware side effects are impossible.

This page describes the current standalone app's data-access paths. Rivela supplies geometry/projection; the app supplies the Car API adapters and lifecycle. There is no guessed PDC distance table hidden in the renderer.

## Existing signal path

`SignalService` combines vendor signal access and observed camera-stack system properties for camera-routing decisions. Relevant properties include:

| Property | Observed use |
|---|---|
| `arcsoft.avm.mCurCarGear` | Camera routing / reverse state |
| `arcsoft.avm.mCurCarTurnLamp` | Turn-signal routing |
| `arcsoft.avm.mCurCarSpeed` | Speed display and policies |
| `arcsoft.avm.ActivityLifecycle` | OEM camera lifecycle observation |

These are **observations of the camera/infotainment stack**, not an independent drivetrain-state sensor. An R value here does not prove that the transmission has engaged reverse. Do not use camera routing, rear-image visibility or PDC activation as that proof.

The extra PDC/steering readers below have separate Car connections and workers. Disabling one is not equivalent to removing all vehicle-facing access from the app.

## Shared asynchronous Car adapter

`helper/vehiclesensors/CarApiFactory` prefers supported factory signatures in this order:

1. `Car.createCar(Context, ServiceConnection, Handler)`;
2. `Car.createCar(Context, ServiceConnection)`;
3. `Car.createCar(Context)` when only the newer form is available.

Reflection avoids bundling a specific OEM `android.car` implementation into the APK. `CarServiceConnection` waits for `isConnected()`; a newly returned Car object is not assumed ready. Connection timeout is five seconds and failed connections use a two-second backoff. Each reader closes its own connection on lifecycle stop. API/permission failures are diagnostic states, not a reason to try arbitrary hidden write APIs.

## Rear PDC property contract

`parking/CarPdcSource` discovers **`parkingassistance` first**, then **`property`**. The fallback is manager/getter discovery, not a per-property retry through a second manager. It prefers `getProperty(Integer.class, id, 0)` where supported; otherwise it uses `getProperty(id, 0)` and decodes the returned `CarPropertyValue`.

| Property | ID | Interpretation used |
|---|---|---|
| Overall status | `0x2140b970` | Raw status retained for diagnostics |
| Rear sector 1 | `0x2140b976` | Leftmost rear sector level |
| Rear sector 2 | `0x2140b977` | Next rear sector level |
| Rear sector 3 | `0x2140b978` | Next rear sector level |
| Rear sector 4 | `0x2140b979` | Rightmost rear sector level |
| Closest obstacle | `0x2140b97b` | Distance in centimetres |

These are the six properties discussed in [issue #21](https://github.com/jamakr4/MG4-360-Camera-App/issues/21). This is rear PDC only; front PDC is not implemented here.

### Sampling, decoding and expiry

- MainActivity starts the reader while resumed; actual reads occur only in R. The worker schedules its next poll after **100 ms**, so IPC time is additional rather than a hard 10 Hz guarantee.
- Typed legacy getters can return the value directly. Wrapped values require available status and a numeric payload. Exceptions become unavailable values with a diagnostic reason.
- Sector levels `0..9` are accepted; `0` means no obstacle indication, and unknown/out-of-range values become `-1`. Raw values remain visible in diagnostics.
- Closest distance is accepted only for integer centimetres **1..254**. Zero, negative and `255`/larger values are unavailable.
- Snapshots are immutable and timestamped at read start. A read that already took more than **500 ms** is not published as fresh. Display consumers independently expire old snapshots.
- Leaving R, stopping the activity or changing lifecycle generation clears the display and prevents late reads from resurrecting old state.
- Individual failed reads remain unknown; six failed property calls close the connection and enter the connection backoff. Unknown sectors suppress spatial bars rather than inventing geometry.

The overall status value is recorded, not mapped through an unverified enable-state table.

### What the spatial bars mean

`PdcGeometry` feeds the original Rivela `PdcBars` animation. The production `LevelToCm` adapter returns unknown for levels without measured distances. Consequently, the reported closest distance can place bars only for sectors at the **lowest positive level present**, provided the spatial snapshot is valid. Other sector states remain a compact status indication.

This does not provide four independent measured distances. There is no fabricated complete level-to-centimetre lookup. The production band mapping is the contributed red/yellow/green mapping; the four differently spaced red/orange/yellow/green bands in the debug fixture are synthetic and are not a new vehicle distance table.

The same geometry is drawn in 2D/3D and projected by `GroundProjector` into the rear camera. The central view uses the camera's stretch and horizontal mirror, mapping reference pixels with `(719-u)*width/720` and `v*height/480`.

Spatial overlays require calibration and fresh output imagery. In particular, the central rear overlay checks the **current main preview's posted frame**, not Birdseye's independently updating raw feed. Its image-age limit is 500 ms. The numeric/sector status can remain useful without a spatial projection.

## Steering data and visual wheel pose

`steering/SteeringReader` reads **Float `0x21601563`** approximately every **50 ms** while MainActivity is resumed. This is not restricted to R.

The source first uses the legacy **`sensor` / CarSensorManager** path: subscribe for that sensor, read `getLatestSensorEvent`, and decode the matching `CarSensorEvent.sensorType`, `floatValues[0]` and timestamp. A bounded recent callback is usable while a latest-event read is unavailable. `property` / CarPropertyManager Float access is the compatibility fallback when the legacy source cannot be established.

Wrong sensor IDs, missing/wrong payloads, non-finite/out-of-range values and unavailable property status are rejected. The current raw bound is **±516.95°**. A successfully read held angle can be current even if its sensor event timestamp is old; read freshness and the original sensor timestamp are exposed separately. Availability expires after **500 ms**.

`SteeringMapping` converts SAIC's positive-left input into the model's positive-right convention:

```text
modelDegrees = clamp(-rawDegrees / visualScale * (invert ? -1 : 1), -35, 35)
initial visualScale = 516.95 / 35 = 14.77
```

The default factor is a **provisional visual mapping**, not a measured steering ratio. Dev scale and invert controls are retained; invalid/stale input returns the model wheels towards neutral through the pose logic. Both front wheel assemblies rotate about exported visual pivots; this is not measured kingpin geometry or a verified Ackermann model, and it sends no steering command.

The debug activity can switch between a manual angle slider and the live reader. Synthetic UI rendering is not validation of a vehicle sensor, its direction or its physical steering ratio.

## Investigation boundaries

The owner requested a temporary PDC/steering suspension in 0.8.22, an original PDC rollback in 0.8.23 and restoration of the later asynchronous PDC reader in 0.8.24. These are investigation history, not proof of cause or a declared fix. [Critical report and observations](Critical-bugs)

Read-only inspection of locally supplied OEM framework code suggested that its parking-assistance wrapper invokes the underlying property getter twice per successful logical call. Both manager names resolved to the same property service in those supplied classes. This has not been measured against the exact running vehicle library. It describes possible service/HAL calls, **not a measured number of CAN frames** or evidence that PDC caused the reported motion.

No direct vehicle-property write was found in the reviewed readers. Vendor framework/HAL behavior, shared-system-UID effects and runtime interactions remain outside what that source audit proves. Use [diagnostics and evidence limits](Diagnostics-and-validation) when reporting results.
