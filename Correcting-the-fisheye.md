### The issue
The native camera output has a distortion in the image because it uses a so called "fisheye" lens.
The original OEM app contains a file called `camera_calibdata.bin`, which appears to hold the vehicle camera calibration data.
* Path in extracted app: `assets/camera_calibdata.bin` 

So the idea was to reverse engineer this file in order to get a distortion free image.

### Universal File
MG **does not** seem to perform an individual calibration at the factory. In order to verify that, I compared different `camera_calibdata.bin` files from different vehicles.

The result: They all were exactly the same and also had the same SHA-256 hash.

| | #1 | #2 | #3 | #4 |
|---|---|---|---|---|
| **Model** | MG4 | MG4 | MG4 | MG4 |
| **Year** | 2023 | 2023 | 2024 | 2024 |
| **Trim** | Luxury v2 | Luxury v2 | XPower | Luxury |
| **Market** | Germany | Turkey | Unknown | Germany |

> **v2** refers to the "mini facelift" — vehicles from mid-2023 onwards featuring the rear wiper, OPD, and 3rd headrest in the rear passenger space. 2024 and later models should usually be v2.

What we know so far:
- The file is bundled inside the original app under `assets/camera_calibdata.bin`
- The OEM app loads this file and passes it directly as a `byte[]` into the native `AVM_Init(..., calibData)` call
- The file size is `520 bytes`
- Its structure appears to be:
  - `8 bytes` header / magic
  - `4 blocks` of `128 bytes` each
- Each 128-byte block can be interpreted as `16 little-endian double values`
- The native libraries in the OEM app contain calibration-related symbols such as:
  - `SDK_AVM_CALIB_Init`
  - `SDK_AVM_CALIB_Process`
  - `setCalibInfo`
  - `collectCalibrationData`
  - `remap`
  - `undistortPoints`
  - `perspectiveTransform`

Initial inspection suggests that each block likely contains:
- camera intrinsic values
- distortion coefficients
- extrinsic parameters

The file is not directly compatible with the OpenCV fisheye module and therefore has to be parsed first.

### Current assumptions

Based on the decoded values, each camera block may contain something close to:
- `cx`, `cy`, `fx`, `fy`
- `k1`, `k2`, `p1`, `p2`
- rotation values
- translation values

This is not fully confirmed yet:
- the exact field order is still unknown
- the mapping of the 4 blocks to `front / rear / left / right` is still unknown
- it is also not yet confirmed whether the distortion model matches classic OpenCV calibration or a vendor-specific variant

### The solution

Create a parser for `camera_calibdata.bin` and convert the OEM binary format into a readable intermediate format such as JSON.

The parser should:
- read the binary file
- split it into header + 4 camera blocks
- decode each block into 16 little-endian `double` values
- label likely intrinsic / distortion / extrinsic fields
- export the result into a readable format for comparison and testing

After that, the decoded values can be mapped into OpenCV structures such as:
- camera matrix `K`
- distortion coefficients `D`
- optional extrinsic matrices / vectors

This will allow:
- comparison of calibration files from multiple vehicles
- validation of which values are constant and which vary per car
- testing whether the OEM calibration can be reused for preview undistortion in this project