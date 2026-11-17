# Getting started — MATLAB

This guide covers **srFRCm**, the numerical reference implementation described in the project README.

## Installation

The currently documented tested environment is **Windows 10 with MATLAB R2022b**. Main toolboxes listed by the project are **Image Processing Toolbox**, **Curve Fitting Toolbox**, and **Mapping Toolbox** (`roundn` in plotting). Parallel Computing Toolbox is recommended for optional parallel/GPU workflows.

Clone the repository in a **terminal** (the following is not a MATLAB statement):

```bash
git clone https://github.com/SR-Wiki/srFRCm.git
```

Then configure the MATLAB search path:

```matlab
root = 'path/to/srFRCm';
addpath(fullfile(root, 'src'));
addpath(fullfile(root, 'src', 'Utils'));
addpath(fullfile(root, 'src', 'fSNR'));
addpath(fullfile(root, 'demos'));
% Optional: savepath;
```

Adding `demos/` lets you call its scripts by name outside the repository root; `src/Utils/` and `src/fSNR/` hold numerical and plotting helpers. Main functions also arrange helper paths during execution.

## Units and array layout

**Important:** input `pixelSize` uses **µm**, while resolution outputs use **nm**. MATLAB does not automatically obtain this value from Fiji *Image Properties*.

| Analysis | MATLAB array layout | Sampling input |
| --- | --- | --- |
| sFRC, srFRC image | `(Y,X)` | `pixelSize=0.025` (example: 25 nm) |
| sFRC, srFRC stack | `(Y,X,T)` | XY spacing in µm |
| sFSC volume | `(Y,X,Z)` | `pixelSize=[x y z]` in µm |

## Minimal quick start

```matlab
% im is your loaded (Y,X) image, e.g. imread('image.tif')
im = imread('image.tif');
frc = sFRC(im, 'pixelSize', 0.025, 'singleFrame', true);
disp(frc.summary);

% volume is your already-loaded (Y,X,Z) numeric array
[FSCXY, FSCZ] = sFSC(volume, 'pixelSize', [0.025 0.025 0.100]);
disp(FSCXY.xyResolution); % nm
disp(FSCZ.zResolution);  % nm

local = srFRC(im, 'pixelSize', 0.025, 'singleFrame', true);
resolution_map = local.maps(:,:,1,1);  % numerical map, nm
```

The array `volume` must be loaded and checked for ordering before the sFSC call. The core MATLAB functions calculate numerical results; the demo scripts handle plots and exports.

## Example scripts

Use `demos/sFRC_demo.m`, `demos/sFSC_demo.m`, and `demos/srFRC_demo.m`. Extract the [shared example data](https://github.com/SR-Wiki/srFRCj/releases/download/v1.0/example_data.zip) into the repository `example_data/` directory, check each sample file and sampling value, then run:

```matlab
sFRC_demo;
sFSC_demo;
srFRC_demo;
```

For a complete description see [advancedParameters.md](https://github.com/SR-Wiki/srFRCm/blob/main/docs/advancedParameters.md).

---

[Wiki home](https://github.com/SR-Wiki/srFRCm/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCm)
