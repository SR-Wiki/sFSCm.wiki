# Troubleshooting — MATLAB

## `Undefined function` / wrong helper implementation

Add `src/`, `src/Utils/`, and `src/fSNR/` to the MATLAB path. A different `performFRC` earlier in the path can create mismatched input-argument errors. Re-check the current directory and helper-function shadowing.

## Wrong resolution magnitude

MATLAB expects `pixelSize` in **µm** and reports resolution in **nm**. A 25 nm pixel must be passed as `0.025`, not `25`. For volumes use `[x y z]`, not Python's `[z,y,x]`.

## Missing Toolbox function

The current MATLAB README lists Image Processing, Curve Fitting, and Mapping Toolboxes. Parallel Computing Toolbox is recommended for optional accelerated functionality.

## sFSC poor axial fit

Verify `(Y,X,Z)` order and input spacings, check non-paraxial cutoffs and `E_DRI`, and consider comparing manual `zSampling=true` with the default false. MATLAB fitting angles are **radians**.

## A batch processes more frames than are plotted

The core functions retain the requested numerical batch. The demos are designed to preview the **first** frame/pair and can export all relevant results; this is not evidence that the batch calculation was skipped.

## srFRC foreground mean differs from reloaded TIFF

Summary statistics are calculated on the native cleaned rolling map **before** interpolation. Exported restored maps can have different means. Exclude background zero pixels for foreground-only comparisons.

## Can't find a demo

Add `demos/` relative to your actual repository root or open the script by path. `addpath('demos')` alone is relative to the current MATLAB working directory.

---

[Wiki home](https://github.com/SR-Wiki/srFRCm/wiki/Home) · [Repository](https://github.com/SR-Wiki/srFRCm)
