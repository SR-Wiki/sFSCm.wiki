# Parameters and defaults — MATLAB

MATLAB name-value options are in **camelCase**. Sampling inputs are in **µm**; reported resolution is in **nm**.

| Feature | Option | Default |
| --- | --- | --- |
| sFRC | `pixelSize` | `0.02` µm (replace with actual value) |
| sFRC | `singleFrame` / `threshold` | `true` / `'1/7 hard threshold'` |
| sFRC | `batchProcessing` / `meanFilterWidth` | `true` / `3` |
| sFSC | `pixelSize` | `[0.03 0.03 0.1]` µm (`[x y z]`) |
| sFSC | `singleFrame` / `zSampling` | `true` / `false` |
| sFSC | `lowAngle`, `highAngle`, `numCones` | `pi/12`, `pi/3`, `5` (radians) |
| sFSC | `xyMode` | `'slice'` |
| srFRC | `pixelSize` | `0.02` µm |
| srFRC | `blocksize`, `skip` | `64`, `2` |
| srFRC | `threshold` | `'3-sigma'` |
| srFRC | `adaptiveBackground`, `monitorChange` | `true`, `false` |
| srFRC | `backgroundIntensity`, `parallel` | `30`, `true` |
| srFRC | `batchProcessing` | `true` |

The defaults are **not** substitutes for acquisition calibration. Input arrays follow `(Y,X,T)` or `(Y,X,Z)`, unlike Python. Optional global curve extrapolation applies to 1/7 only; local srFRC fallback criteria remain internal.

See the [advanced parameter reference](https://github.com/SR-Wiki/srFRCm/blob/main/docs/advancedParameters.md) and MATLAB function help for the full API.

---

[Wiki home](https://github.com/SR-Wiki/srFRCm/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCm)
