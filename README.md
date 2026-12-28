# Compact Wide-Angle Camera Lens: Zemax OpticStudio Design

A six-element, f/2, 70° field-of-view camera lens designed and optimized in **Ansys Zemax OpticStudio**. It is built for a 5.8 × 4.3 mm sensor with 2.2 µm pixels, and its total track is only **7.13 mm**.

> ENSC 470 (Optical & Laser Engineering Applications) Design Project, Simon Fraser University, Fall 2026
> **Authors:** Hassan Sheref & Benett Wilson

![Final lens layout](images/01_layout_v18.png)

---

## Highlights

| | |
|---|---|
| **Effective focal length** | 6.001 mm |
| **Field of view** | 70° full (±35°) |
| **Entrance pupil** | 3.0 mm (working f/2.10) |
| **Total axial length** | 7.132 mm (limit 15 mm) |
| **Elements / glasses** | 6 elements, 3 Schott glasses (N-BK7, N-SF5, N-F2) |
| **Aspheres** | Even-asphere conics on L1, L5, L6 |
| **Wavelengths** | 450 / 550 / 650 nm |

## Repository contents

```
├── zemax/
│   └── LENSoptimizedv18.ZMX        # Final optimized lens (open in OpticStudio)
└── images/                         # Layouts and analysis plots from the report
```

To use the design, open `zemax/LENSoptimizedv18.ZMX` in Ansys Zemax OpticStudio (it was made in 2025 R2). Ray aiming is set to *Paraxial* because the stop sits inside the lens.

---

## Design specification

| Requirement | Target |
|---|---|
| Elements | 5 to 7, at least 3 glass types |
| Effective focal length | about 6 mm |
| Full field of view | about 70° |
| Entrance pupil diameter | about 3 mm (≈ f/2) |
| Max outer diameter | ≤ 8 mm |
| Total axial length | ≤ 15 mm |
| RMS spot radius | < 10 µm |
| Distortion | < 2 % |
| Chromatic focal shift | < 50 µm |
| MTF @ 30 lp/mm | > 30 % |
| Edge relative illumination | > 70 % |

**The central difficulty.** Natural cos⁴θ falloff leaves only about 45 % illumination at 35°, and the easiest way to recover edge brightness is barrel distortion. That conflicts directly with the 2 % distortion limit. The geometry also works against the spec: an undistorted 35° image lands at 6·tan 35° = 4.20 mm, but the sensor half-diagonal is only 3.61 mm.

---

## Final prescription (v18)

| Element | Glass | R1 (mm) | R2 (mm) | Centre thickness (mm) | Diameter (mm) | Air gap after (mm) |
|---|---|---:|---:|---:|---:|---:|
| L1 | N-BK7 | 3.082 (asph, k = −0.543) | 73.402 | 0.682 | 3.927 | 0.346 |
| L2 | N-SF5 | −6.420 | 5.401 | 0.525 | 3.700 | 0.099 |
| L3 | N-BK7 | 3.383 | −8.522 | 0.500 | 2.865 | 0.099 + 0.628 (stop) |
| L4 | N-F2 | 6.278 | −18.196 | 0.583 | 3.342 | 1.755 |
| L5 | N-SF5 | −1.403 (asph, k = −0.471) | −3.757 (asph, k = −0.318) | 0.499 | 5.178 | 0.099 |
| L6 | N-F2 | 20.505 (asph, k = +23.321) | 32.512 (asph, k = +58.895) | 0.878 | 8.015 | 0.439 (BFD) |

The aperture stop is surface 7, between L3 and L4. The layout is close to symmetric: a crown–flint–crown group sits in front of the stop and a flint group behind it, with meniscus elements curving around the stop.

![Lens data editor](images/07_lens_data_v18.png)

---

## Results

| Parameter | Target | Final design (v18) | Status |
|---|---|---|:---:|
| Effective focal length | ≈ 6 mm | 6.001 mm | ✅ |
| Total axial length | ≤ 15 mm | 7.132 mm | ✅ |
| Chromatic focal shift | < 50 µm | 13.771 µm | ✅ |
| MTF @ 30 lp/mm | > 30 % | 0.87 (0°), 0.83–0.88 (15°), 0.69–0.76 (25°), 0.36–0.67 (35°) | ✅ |
| Edge relative illumination | > 70 % | 79.3 % at 35° (minimum ≈ 53 % near 33°) | ✅ |
| RMS spot radius | < 10 µm | 7.27 / 7.07 / 10.34 / 11.51 µm (0/15/25/35°) | ⚠️ passes 0–15° |
| Max outer diameter | ≤ 8 mm | 8.015 mm mechanical (8.000 mm clear) | ⚠️ 15 µm over |
| Max distortion | < 2 % | 3.80 % (barrel, at 35°) | ❌ |

| Spot diagram | MTF |
|:---:|:---:|
| ![Spot diagram](images/09_spot_diagram.png) | ![MTF](images/11_mtf.png) |
| **Field curvature / distortion** | **Chromatic focal shift** |
| ![Field curvature and distortion](images/10_field_curvature_distortion.png) | ![Chromatic focal shift](images/12_chromatic_focal_shift.png) |
| **Relative illumination** | **Image simulation** |
| ![Relative illumination](images/13_relative_illumination.png) | ![Image simulation](images/14_image_simulation.png) |

---

## Design evolution

The lens went through 18 iterations. Three versions show how it developed.

| Metric | v1 (initial) | v8 (intermediate) | v18 (final) |
|---|---:|---:|---:|
| Stop position | Front | Between L3/L4 | Between L3/L4 |
| RMS spot @ 35° | 229 µm | 64.5 µm | 11.5 µm |
| Max distortion | 27.19 % | 11.59 % | 3.80 % |
| Chromatic focal shift | 187.9 µm | 58.5 µm | 13.8 µm |
| Total length | 13.53 mm | 12.31 mm | 7.13 mm |

**v1: neutral start.** Six thin, symmetric (R₂ = −R₁) elements of equal power (f = 36 mm each), with alternating crown and flint glass and a front stop. The optimizer immediately pushed toward a symmetric layout with the stop in the middle.

<p align="center"><img src="images/03_layout_v1.png" width="45%"> <img src="images/05_layout_v8.png" width="45%"></p>
<p align="center"><em>Left: v1 layout. Right: v8 layout.</em></p>

**v8: structural fixes.**
- Moving the stop between L3 and L4 let the front and rear groups cancel coma, distortion and lateral colour. This change alone cut distortion from 27 % to 11.6 %.
- The elements were re-bent into menisci around the stop.
- The glass order was rearranged into a crown–flint–crown front triplet.
- Thicknesses and air gaps became variable.
- A thick, weakly positive field-flattener was added near the image.

**v18: merit-function fixes and aspheres.**
- An `RSCE` operand was added at Hy = 1.0. The 35° field had never been optimized before.
- The `OPGT` illumination bound was repointed to `RELI`. It had been pointing at `EFFL` by mistake.
- `DIMX` was replaced with a `REAY` + `OPGT` edge-image-height floor.
- Five surfaces were made even-aspheric.
- L5 became a strong negative field-flattening meniscus, and L6 a wide aspheric corrector.

### Merit function (v18)

| Operand | Role |
|---|---|
| `EFFL` | Hold EFL at 6.000 mm (weight 30) |
| `TTHI` + `OPLT` | Total track < 15 mm |
| `MXSD` | Semi-diameter ≤ 4.0 mm |
| `REAY` + `OPGT` | 35° chief-ray height > 3.62 mm (limits barrel distortion) |
| `AXCL` + `OPLT`/`OPGT` | Axial colour within ±40 µm |
| `LACL` | Minimize lateral colour |
| `RELI` + `OPGT` | Edge relative illumination > 0.70 |
| `RSCE` ×4 | RMS spot at Hy = 0, 0.43, 0.71, 1.0 (weight 60 each) |

![Merit function editor](images/06_merit_function_v18.png)

---

## Trade-offs and discussion

- **Distortion vs. illumination.** Reaching 79 % edge illumination needed strong positive conics on L6 (k = +23, +59) to expand the off-axis pupil. Those conics kept barrel distortion from dropping below about 3.8 %.
- **Resolution is limited by the optics, not the sensor.** The sensor's Nyquist frequency is about 227 lp/mm, and the Airy radius (1.41 µm) is smaller than a pixel. Even so, the 7–11.5 µm RMS spots spread across 3–5 pixels, so residual astigmatism, lateral colour and higher-order coma at the field edge set the resolution.
- **Manufacturability.** All centre thicknesses are ≥ 0.50 mm and all air gaps ≥ 0.10 mm. The glasses are Schott preferred catalog types, and the aspheres can be made by precision glass moulding or MRF. With 12 uncoated air-glass surfaces, transmission would be only about 61 %, so a broadband AR coating (R < 0.5 %) is needed to bring it to about 94 %.
- **Future work.**
  - Model the sensor cover glass and IR-cut filter.
  - Try high-index lanthanum crowns (N-LAK) to relax steep curvatures such as L5's −1.403 mm radius.
  - Use a stronger negative front element to increase pupil distortion.

---

## Authors

- **Hassan Sheref**: [@TheSheref](https://github.com/TheSheref)
- **Benett Wilson**

Both authors did the optical design, Zemax ray tracing, merit-function optimization and analysis together.

## References

1. W. J. Smith, *Modern Optical Engineering*, McGraw-Hill.
2. R. E. Fischer, B. Tadic-Galeb, P. R. Yoder, *Optical System Design*, McGraw-Hill.
3. R. Kingslake, R. B. Johnson, *Lens Design Fundamentals*, Academic Press.
4. E. Hecht, *Optics*, Pearson.
5. Ansys, *Zemax OpticStudio User Manual*.
6. SCHOTT, *Optical Glass Data Sheets* (N-BK7, N-SF5, N-F2).
