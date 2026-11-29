# Thermal Camera DRI Range Calculator (Johnson Criteria)

A free, single-file web tool for thermal imaging and surveillance engineers that computes the **Detection / Recognition / Identification (DRI) range** of a thermal camera using the **Johnson criteria** — from pixel pitch, lens focal length and the target's critical dimension. Forward mode judges the performance level at a given distance; reverse mode solves the maximum range for a target performance level.

## Online use

Open the tool directly in your browser (no install, no dependencies, all math runs client-side):

**https://xiaokeni2.github.io/thermal-camera-dri-calculator/**

## What it does

- Computes **IFOV** from detector pixel pitch and lens focal length: `IFOV (mrad) = pitch (µm) / focal length (mm)`.
- Counts **line pairs on target** (Johnson cycles): `N = critical dimension × 1000 / (range × IFOV × 2)` — one line pair requires two pixels (Nyquist).
- **Forward mode**: enter a range → get the achieved level (Detection ≈ N50 2 / Recognition ≈ 4 / Identification ≈ 8 cycles-on-target, thresholds adjustable).
- **Reverse mode**: pick a level → numeric solver outputs the maximum range, including the atmospheric-attenuation case.
- Presets: target critical dimension (human 0.5 m / vehicle 2.3 m / fire plume 1 m / drone 0.3 m), detectors (640×512 @ 12 µm, 640×512 @ 15 µm, 1280×1024 @ 12 µm), lenses (25–100 mm).
- One-click **scene presets**: Forest Fire Watchtower, Perimeter Intrusion, Vehicle Gate Recognition.
- **DRI range bar chart** (pure CSS) with a marker at your working distance.
- Optional **simplified atmospheric attenuation** switch: transmission `τ = e^(−σR)` with clear-air / haze / light-fog extinction coefficients — clearly marked as a first-pass model (ignores NETD, target ΔT and MTF).
- Pure HTML/CSS/JS, dark engineering UI, mobile friendly.

## Formulas

```
IFOV (mrad) = pixel pitch (µm) / focal length (mm)
N (cycles on target) = critical dim (m) × 1000 / (range (m) × IFOV × 2)
Johnson N50 (50 % probability):  Detection 2 · Recognition 4 · Identification 8
Max range (no atmosphere) = critical dim × 1000 / (N50 × IFOV × 2)
Simplified atmosphere: τ = e^(−σR), σ ≈ 0.05 km⁻¹ clear · 0.2 haze · 0.5 light fog
```

With attenuation enabled, the maximum range is solved numerically (bisection) from `critical dim × 1000 × e^(−σR) / (R × IFOV × 2) = N50`.

## Usage

1. Click a scene preset or enter the target critical dimension, detector and lens manually.
2. Forward mode: type the range in metres → the badge shows Detection / Recognition / Identification / Below Detection.
3. Reverse mode: pick the target level → read the maximum range.
4. Open *Advanced* to tune the N50 thresholds (some doctrines use 1 / 3 / 6) or enable the simplified atmosphere model.

## Disclaimer

First-pass engineering estimates only. The Johnson model ignores NETD, f-number, MTF, display chain and observer variability; vendor range claims should be verified by field trials at your site geometry and weather. This tool is editorial content by [BRIDZA](https://auto.bridza.com/) — independent sourcing of industrial automation, machine vision and security equipment from China.
