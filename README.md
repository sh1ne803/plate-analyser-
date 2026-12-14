# PlateLab Modal Analyzer

<img src="assets/platelab-logo.svg" alt="PlateLab logo" width="96">

A standalone, browser-based tool for estimating the natural frequencies and mode shapes of thin plates. Open [`index.html`](index.html) directly in a modern browser; no build step or external dependencies are required.

## Features

- Rectangular and square plates with independently selectable clamped, simply supported, and free edges.
- Circular plates with uniform clamped or simply supported rims; circular results are first-mode estimates.
- Editable material properties and presets for carbon steel, stainless steels, aluminium, titanium, copper, and glass.
- Length inputs in millimetres or inches, plus animated mode shapes and frequency plots.
- Touch and mouse camera controls, pinch/scroll zoom, fullscreen mode, and PNG snapshots.
- Material, boundary-condition, and planform comparisons; thickness sweeps; CSV export.

## Model scope

Rectangular plates use a finite-order polynomial Rayleigh–Ritz approximation. Circular plates use classical first-mode frequency parameters for uniformly clamped or simply supported rims; their animated radial profile is illustrative, not the exact Bessel-function mode shape. Both models assume homogeneous, isotropic, linearly elastic, thin plates using Kirchhoff–Love theory. Shear deformation, damping, prestress, material layering, and geometric nonlinearity are not included. Results are estimates, not validated design values; verify important results independently with a suitable finite-element model or physical test.

## Publish with GitHub Pages

In the repository settings, enable **Pages** and select the `main` branch and `/ (root)` as the publishing source. The app will then be available from the repository’s GitHub Pages URL.
