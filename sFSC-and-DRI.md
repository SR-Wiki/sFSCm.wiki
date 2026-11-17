# sFSC and DRI — anisotropic 3D resolution

Use the MATLAB `sFSC()` function for a 3D volume with MATLAB array layout **`(Y,X,Z)`**.

## Example

```matlab
% volume is a numeric array whose axes are (Y,X,Z)
[FSCXY,FSCZ] = sFSC(volume, 'pixelSize', [0.025 0.025 0.100], ...
                   'singleFrame', true, 'zSampling', false);
disp(FSCXY.xyResolution); % nm
disp(FSCZ.zResolution);   % nm
```

`pixelSize` is **`[x y z]` in µm**, not `[z,y,x]`. Angles in the MATLAB API are **radians** (where 15° is `pi/12`).

## Paired volumes

```matlab
[FSCXY,FSCZ] = sFSC(volume1, volume2, ...
                     'pixelSize', [0.025 0.025 0.100], ...
                     'singleFrame', false);
```

Alternatively, paired data can be supplied in an `(Y,X,Z,2)` array.

## Parameters

| Name-value option | Default | Guidance |
| --- | --- | --- |
| `pixelSize` | `[0.03 0.03 0.1]` | `[x y z]` in µm; set actual values |
| `singleFrame` | `true` | Complementary 3D pair or independently acquired volumes |
| `threshold` | `1/7 hard threshold` | Alternative `3-sigma` |
| `lowAngle` | `pi/12` | >10° recommended |
| `highAngle` | `pi/3` | <80° recommended |
| `numCones` | `5` | ≥5 recommended |
| `zSampling` | `false` | Manually compare odd/even Z if needed |
| `xyMode` | `'slice'` | `'3D'` may help with low-SNR input |

## Output and DRI quality

`FSCXY.xyResolution` is the lateral resolution in nm; `FSCZ.zResolution` is the axial result in nm. The axial output includes `E_DRI` as a **fraction** and the summary includes `E_DRI_percent`. Fit consistency below 10% is generally acceptable under the documented criterion; a high score suggests inspecting directional curves and adjusting the fitting angles. A low score is not proof of physical accuracy.

The core function does not save plots/files; use `demos/sFSC_demo.m` to compare Z Sampling OFF and ON and to export results. The 1/7-only DRI extrapolation policy triggers only if all sampled directions have no usable crossing.

---

[Wiki home](https://github.com/SR-Wiki/srFRCm/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCm)
