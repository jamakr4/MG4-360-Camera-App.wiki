# Calibration, surround rendering and curbside projection

The calibration parser and working projections now exist. This page replaces the earlier proposal to decode the file and the assumption that a single universally valid calibration had been established.

## Which calibration is used

The app reads only the actual vehicle file at **`/configure/camera_calibdata.bin`** for live projection. It validates a bounded 520-byte read, rejects malformed/non-finite data and caches derived geometry by calibration hash. It does not substitute the stock APK asset when that vehicle file is missing.

The inspected OEM APK contains `assets/camera_calibdata.bin`; its renderer can use that bundled file when its configured calibration cannot be read. That makes the asset useful for format research, but its presence does not prove correspondence to a particular vehicle.

### Earlier comparison: limited evidence

Earlier wiki research reported equal files/hashes from these samples:

| Sample | Vehicle | Year | Trim | Reported market |
|---|---|---:|---|---|
| 1 | MG4 | 2023 | Luxury v2 | Germany |
| 2 | MG4 | 2023 | Luxury v2 | Turkey |
| 3 | MG4 | 2024 | XPower | Unknown |
| 4 | MG4 | 2024 | Luxury | Germany |

Here, “v2” was the contributor's informal name for the mid-2023 equipment revision. The original table did not retain enough extraction-path/provenance detail to establish whether every sample was an actual `/configure` file rather than a bundled fallback.

**Equal sampled files do not establish that MG never performs individual calibration, or that one file is physically valid for every vehicle.** Keep the comparison as an observation, not a replacement for validating the actual vehicle geometry. New comparisons should record file origin, vehicle/firmware context and hash without publishing private files.

## Implemented 520-byte interpretation

`birdseye/BirdseyeCalibration.java` reads **65 little-endian doubles**: one leading 8-byte value and four 128-byte camera blocks. The leading value and two values per block remain semantically uninterpreted.

Camera order used by the implementation is **left, right, front, rear**, with a **720 × 480 unmirrored reference image**. The interpretation is inferred and checked for mathematical consistency; it is not a claim that every field's OEM semantics have been independently confirmed.

For camera `i`, its block starts at byte `8 + 128*i`:

| Double index within block | Byte offset within block | Interpretation used |
|---|---:|---|
| 0, 1 | 0, 8 | `fx`, `fy` |
| 2, 3 | 16, 24 | `cx`, `cy` |
| 4, 5 | 32, 40 | Reserved / not interpreted |
| 6–9 | 48–72 | Angular fisheye polynomial `k1..k4` |
| 10–12 | 80–96 | Rodrigues world-to-camera rotation vector |
| 13–15 | 104–120 | World-to-camera translation `t` |

The distortion coefficients are **not** the `k1,k2,p1,p2` tangential-distortion guess from the early notes.

For world point `P`, camera-space direction is `q = R*P + t`; camera center is `C = -transpose(R)*t`. With `theta = atan2(hypot(qx,qy),qz)`, the angular radial model is:

```text
r(theta) = theta * (1 + k1*theta^2 + k2*theta^4 + k3*theta^6 + k4*theta^8)
u = cx + fx * qx * r(theta) / hypot(qx,qy)
v = cy + fy * qy * r(theta) / hypot(qx,qy)
```

The optical-axis limit is handled separately when the denominator tends to zero. Validation includes positive focal lengths, reference principal-point bounds, finite derived positions, rotation orthogonality and monotonic radial mapping over the applicable lens interval.

## Shared coordinates and 2D ground projection

The integration uses millimetres and a shared vehicle frame: **X right, Y towards the rear, Z down**. Front is negative Y. Vehicle center is derived from the side-camera midpoint in X and front/rear-camera midpoint in Y. The approximate body footprint is **4287 × 1836 mm**, without mirrors.

The 2D mesh projects points on `Z=0` into each camera, independently calculates lens-angle and image-border weights, and blends the available cameras. The baseline weight is `cos(theta)^4 * min(1, border/16)`, with zero weight outside its bounded 88-degree lens interval or image border.

The PNG vehicle silhouette masks ground that the cameras cannot see. Removing the old black rectangle around the transparent artwork does not reconstruct the hidden ground below the vehicle. Paint swatches select prepared artwork, not a new calibration.

## 3D Rivela bowl

`RivelaScene` adapts the same immutable intrinsics, rotation and translation to Andrew N / andneg7's contributed Rivela classes. The integration retains the original camera model, vehicle frame, bowl, shader foundation, PDC geometry and ground projector from [PR #102](https://github.com/jamakr4/MG4-360-Camera-App/pull/102).

The bowl uses **144 angular segments × 56 rings**, a **1500 mm flat region** and **1500 mm curvature parameter**. Its surface rises beyond the flat region; in the shared Z-down frame the elevated bowl has negative Z. The mesh carries four camera UVs and lens-validity/spatial-preference weights. The bowl's wider validity range is separate from the conservative 2D ground projector.

The GLES2 integration samples the existing packed UYVY field textures, applies current camera availability and renormalizes surviving weights. View changes do not open new cameras. A depth buffer supports the vehicle and PDC geometry; unsupported 3D or failed model loading falls back to 2D.

The orbit starts above the rear-right quarter. Its yaw/pitch/distance are bounded; dragging, pinching and reset update the virtual eye. Bowl-rim/coverage handling is a rendering limitation, not reconstruction of an unlimited world.

This is a warped camera presentation, not a measured 3D scan. Flat-ground assumptions, seams, exposure differences, timing and raised objects remain relevant. A wall or a person cannot be treated as lying on the ground plane just because it appears in the projection.

## Wheel and side views are different projections

| Mode | Mapping | Unavailable-calibration behavior |
|---|---|---|
| Wheels: none | Original fixed crop | No calibration required |
| Wheels: basic | Existing per-axle crop rotation, opposite sign on the other side | No calibration required |
| Wheels: advanced | `WheelSillPatch`: vehicle-aligned angular near-field mapping that retains wheel/body rays and aligns longitudinal sills | Falls back to basic |
| Sides: none | Original tall side crop | No calibration required |
| Sides: straight | `SideGroundPatch`: vehicle-aligned ground strip with a small body margin | Falls back to the original crop |

Advanced Wheels is **not** the earlier generic rectilinear center correction or a road-plane warp of the wheel. It builds a vehicle-axis angular view, with a bounded near-field lens limit up to 95 degrees where the polynomial remains usable. This does not expand the 2D ground projector's 88-degree limit. Wheel arches and real body curvature are still physical curves.

Straight Sides uses a road-plane strip to compare the longitudinal body edge and adjacent curb. Elevated objects may stretch; this is not a verified distance-measurement tool.

`WheelLensMaps` caches four **254 × 224** wheel maps and two **254 × 456** side maps by calibration hash. The visible panel's loader publishes immutable maps into a generation-checked native registry. Existing RGBA output workers use `cv::remap`; no per-frame Java geometry build or camera-session restart is required. Sampling a spatial half-field converts reference `v` to the corresponding field row.

Transient calibration IO failure may retain validated side maps for two seconds; malformed data clears them. Generation tokens reject results arriving after pause, OEM handoff or a newer view. Missing-area hatching uses map coverage, not “black pixel means missing”; actual dark image content is preserved.

## Model assets, caches and startup protection

The runtime vehicle is a locally prepared binary mesh with a body and four wheel groups. Eight paint atlases and metadata are versioned; the source OBJ and prepared `car.meshbin` are ignored. Hashes, bounded geometry and wheel pivots are validated before publication. Model-dependent tests require the matching local binary. [Build and asset preparation](Installing-modified-APKs)

Validated CPU models/paints are reused across Activities in a process cache keyed by asset metadata. Projection meshes/scenes are keyed by calibration hash. GPU objects are recreated for each EGL context.

The boot-started SignalService schedules low-priority CPU preloading once per process. Before model work, an atomic, device-protected ledger records an unconfirmed attempt. Five unconfirmed attempts block the next load; a responsive main loop after the 60-second stability window acknowledges success. Corrupt/unwritable state fails closed. Early normal process exits can count as unconfirmed, so this is a bounded startup safeguard, not proof that the head unit cannot crash. Dev controls expose automatic preloading and explicit reset; reset selects 2D.

## Validation and remaining unknowns

- Analytic equidistant rays, rotation orthogonality and inverse/forward ground-ray checks establish internal mathematics.
- Synthetic captures and GLES tests cover sampling, absent cameras, blending, depth fallback, model orientation, context recreation and steering visuals.
- They do not establish physical camera positions, all-vehicle calibration, exposure synchronization, real obstacle distance or drivetrain safety.
- The leading calibration value and two reserved values per camera are still not fully interpreted.

Use the app repository's `tools/birdseye/BirdseyePreview.java`, `CurbsidePreview.java` and export/render scripts with local inputs. See [debug fixtures](Emulating-for-development), [diagnostics](Diagnostics-and-validation) and [vehicle data / PDC](Vehicle-signals-PDC-and-steering). The model and its 2D/3D derivatives remain separately licensed under CC BY-NC-SA 4.0; projection-code attribution is not an artwork license.
