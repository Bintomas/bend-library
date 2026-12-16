<div align="center">

# bend-library

**A mode library for bent waveguides on anisotropic thin films · propagation and phase outside the solver**

The current material system is X-cut lithium niobate with straight waveguides along crystal Y. The modes of bent waveguides are solved once over a grid of width × curvature × heading and stored; changing the radius, angle or shape of a bend afterwards is a single matrix product, so bend shapes can be optimized quickly outside the solver and the phase of every bend comes out with it.

[简体中文](README.md) · **English**

[Why](#why) · [What birefringence changes](#what-birefringence-changes) · [Method](#method-planned) · [Roadmap](#roadmap) · [Scope](#scope) · [Relation to mode-library](#relation-to-mode-library) · [License](#copyright-and-license)

</div>

> [!WARNING]
> **Status (2026-12-16): under construction.** The method is being validated and the repository holds no data yet. Everything described below is a plan until the validation results are published.

## Why

The straight-waveguide library [mode-library](https://github.com/Bintomas/mode-library) covers single waveguides that run along a straight line with a slowly varying top width. Real devices contain many bends, and in many of them the phase accumulated in the bends sets the performance:

| Structure | Role of the bends | Quantities needed |
|---|---|---|
| Optical bends of electro-optic (Mach–Zehnder) modulators | Arm fan-out and fan-in, U-turns, S-bends before and after the electrodes | Phase difference between the arms, bend loss, polarization conversion |
| Arrayed waveguide gratings (AWG) | Every array waveguide has its own radius and heading; the phase difference between neighbours forms the image | Accumulated phase and loss of each array waveguide |
| Ring and racetrack resonators | The whole loop is bent and the heading turns through 360° | Round-trip phase (resonance position), loss |
| Any routing on an anisotropic film | The modes change whenever the heading changes | Phase, TE–TM conversion |

On an isotropic material such as silicon, the modes of a bent cross-section depend only on width and curvature, and libraries over width × curvature already exist (see [Reference](#reference)). On birefringent films such as X-cut lithium niobate and lithium tantalate, the modes also depend on the current heading of the waveguide, so the library needs one more dimension. This project deals with that class of materials.

## What birefringence changes

On an X-cut film the optic axis (crystal Z) lies in the film plane. When the waveguide runs along crystal Y, the main electric field of the TE mode lies along Z and sees the extraordinary index $`n_e`$; after a 90° turn, running along Z, the TE field lies along Y and sees the ordinary index $`n_o`$. The main field of the TM mode is normal to the film (crystal X) and sees $`n_o`$ in both cases.

| Material | Wavelength | $`n_o`$ | $`n_e`$ | $`\lvert n_o - n_e \rvert`$ |
|---|---|---|---|---|
| LiNbO₃ (Zelmon 1997) | 1310&nbsp;nm | 2.2200 | 2.1451 | 0.0748 |
| LiNbO₃ (Zelmon 1997) | 1550&nbsp;nm | 2.2111 | 2.1376 | 0.0736 |
| LiTaO₃ (Bond 1965) | 1550&nbsp;nm | 2.1190 | 2.1228 | 0.0039 |

On thin-film lithium niobate a 90° bend therefore changes the material index seen by the TE mode by about 0.07, the same order as the spacing between the TE and TM effective indices of the waveguide itself. Three consequences follow:

- the phase accumulated along a bend is not "one effective index × length"; it has to be integrated over the heading;
- the effective indices of the TE and TM modes approach or separate as the heading turns, so the regions of polarization mixing move and a bend can convert polarization;
- the bend loss varies with the heading.

The birefringence of lithium tantalate is about 20 times smaller, and so are these effects.

## Method (planned)

The same three steps as mode-library, with three parameters instead of one:

1. For a fixed wafer stack and cross-section shape, solve the modes of the bent waveguide once at every point of a grid over top width $`w`$ × curvature $`\kappa = 1/R`$ × heading $`\theta`$, with a finite-difference eigenmode (FDE) solver. $`\theta`$ is the angle between the direction of propagation and crystal Y. The anisotropic permittivity tensor is rotated by $`\theta`$ into the frame of the waveguide and, at each grid point, treated as constant around the bend (local approximation).
2. The library stores two things only: the effective indices of the modes, and the mode overlap matrices between neighbouring grid points.
3. A device is a path on the grid: a straight waveguide has $`\kappa = 0`$, a circular arc has fixed $`\kappa`$ and uniformly varying $`\theta`$, an Euler bend varies $`\kappa`$ and $`\theta`$ together. The transmission is a matrix product, called the same way as in mode-library.

For an X-cut film the rotated tensor depends only on $`\cos^2\theta`$, $`\sin^2\theta`$ and $`\sin\theta\cos\theta`$, so $`\theta`$ from 0° to 90° is enough, and left and right turns are mirror images.

**Phase convention.** The effective index of a bent mode refers to the waveguide centre line (in Lumerical FDE, the reference point that defines the bend radius is placed at the waveguide centre). Over an arc length $`\mathrm{d}s`$ of the centre line the phase of a mode grows by $`k_0 n_{\mathrm{eff}}\,\mathrm{d}s`$, so on an arc of radius $`R`$ turning from heading $`\theta_1`$ to $`\theta_2`$ a single mode accumulates

```math
\varphi = k_0 R \int_{\theta_1}^{\theta_2} n_{\mathrm{eff}}\!\left(w, \tfrac{1}{R}, \theta\right)\mathrm{d}\theta
```

where $`k_0 = 2\pi/\lambda`$ is the vacuum wavenumber and $`n_{\mathrm{eff}}`$ is the effective index of that mode at the grid point (complex; the imaginary part gives the bend radiation loss). Coupling between modes comes from the overlap matrices of neighbouring grid points.

**Loss.** Where a straight waveguide enters a bend, the mode peak shifts outwards and part of the power does not couple into the guided modes of the bend. mode-library forces every interface to conserve power (nearest unitary matrix), which would remove this mismatch loss in a bend. The interface treatment used here will be fixed by the validation.

## Roadmap

| Stage | Content | Status |
|---|---|---|
| 0 | Method validation. 400&nbsp;nm thin-film lithium niobate (200&nbsp;nm etched, 200&nbsp;nm slab, 70° sidewalls, SiO₂ top cladding), 1310&nbsp;nm, 90° bends with radii 50–200&nbsp;µm. Two known answers: 3D FDTD (crystal axes fixed in the lab frame, no local approximation) and Lumerical's own EME (bend radius set cell by cell, tensor rotated with the heading). Compared: TE0 transmission, TE–TM conversion, phase difference between radii | In preparation |
| 1 | First data family: same wafer and wavelength, radii from 50&nbsp;µm up | Not started |
| 2 | More wafers and wavelengths: 1550&nbsp;nm, no top cladding, thin-film lithium tantalate | Not started |

The point-by-point validation data and the acceptance criteria will be published with the first family.

## Scope

These are design limits; the numerical limits will come from the validation.

- **Local approximation.** Each grid point treats the heading as constant, which requires the heading to change slowly compared with the beat lengths between modes. Stage 0 sets the smallest usable radius.
- **One wavelength.** Each family has one wavelength. Group index, free spectral range (FSR) and group delay need at least two wavelengths and are not available yet.
- **Forward propagation only**, no reflections.
- **Single waveguides.** Coupling regions of two nearby waveguides (directional couplers, ring couplers) are not in this library.

## Relation to mode-library

- Same wafer definitions, material data and file format.
- The cross-sections with $`\theta = 0`$ and $`\kappa = 0`$ are the corresponding mode-library family, so the two connect directly at straight sections.
- Straight waveguides along other crystal directions ($`\theta \neq 0`$, $`\kappa = 0`$) come from this library.

## Reference

> J. Song, Y.-I. Sohn, "Ultra-fast and accurate multimode waveguide design based on a dataset-based eigenmode expansion method," *Opt. Express* **33**(22), 46815 (2025). doi:[10.1364/OE.567425](https://doi.org/10.1364/OE.567425), arXiv:[2504.11801](https://arxiv.org/abs/2504.11801)

That paper builds a width × curvature library for isotropic silicon waveguides; this project adds the heading for birefringent films.

## Copyright and license

Copyright © 2026 Bintomas and contributors.

- Code: [MIT License](LICENSE).
- Data and documentation: [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-DATA). You may use, modify and redistribute them freely with attribution:

> Bintomas, bend-library, https://github.com/Bintomas/bend-library

The data are simulation results, not measurements, and are provided as is, without warranty of any kind.

Ansys and Lumerical are trademarks of Ansys, Inc. This project is not affiliated with Ansys, and the repository contains no Ansys software or files distributed with it; regenerating the data requires your own software licence.
