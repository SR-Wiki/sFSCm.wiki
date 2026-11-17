# srFRC — spatially resolved 2D maps

The MATLAB `srFRC()` function estimates local resolution from a 2D image or a `(Y,X,T)` stack. It returns numerical maps and summary structures.

## Quick start

```matlab
im = imread('image.tif');
result = srFRC(im, 'pixelSize', 0.025, ...
               'blocksize', 64, 'skip', 2, ...
               'threshold', '3-sigma');
map_nm = result.maps(:,:,1,1);
```

Input `pixelSize` is **µm**; output maps and summary resolutions are **nm**. For single-frame analysis, the restored maps match original image geometry; the raw rolling-grid statistics may differ from statistics computed after interpolation.

## Main options

| Parameter | Default | Description |
| --- | --- | --- |
| `pixelSize` | `0.02` | Original XY spacing in µm |
| `singleFrame` | `true` | Complementary pair vs adjacent acquired frames |
| `threshold` | `3-sigma` | Alternative `1/7 hard threshold` |
| `blocksize` | `64` | Local window size |
| `skip` | `2` | Window step |
| `adaptiveBackground` | `true` | Otsu-derived background mask |
| `monitorChange` | `false` | Compare backgrounds on first frame/pair; disable Batch |
| `backgroundIntensity` | `30` | Manual 0–255 intensity cutoff if automatic/monitor are OFF |
| `batchProcessing` | `true` | Process all frames/pairs |
| `parallel` | `true` | Use parallel computing when available |

The function can store multiple background settings as the fourth axis of `result.maps`; metadata includes `mapAxes='YXTB'`, where `B` indexes background groups and `T` indexes processed frames/pairs.

## Outputs

- `result.maps` — `single` precision map(s), in nm, layout `(Y,X,T,B)`.
- `result.summary` — one row/structure per analysed frame and background setting, including mean/min/max, actual intensity background threshold and rFRC value.
- `result.backgroundThresholds` — threshold values arranged by frame and background group.

The local estimator does **not** perform the global extrapolation workflow. The core numerical code neither plots nor saves files; use `demos/srFRC_demo.m`. Foreground statistics exclude masked zeros and are computed **before** map interpolation.

---

[Wiki home](https://github.com/SR-Wiki/srFRCm/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCm)
