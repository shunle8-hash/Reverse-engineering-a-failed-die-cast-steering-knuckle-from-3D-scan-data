# Stress Analysis and Optimisation of an Automotive Steering Knuckle — Full Report

> **Status:** In progress. This report covers the steering knuckle. The lower control arm, and the silicone/meta mould work, are planned but not yet carried out.

## Project Overview

A steering knuckle recovered from service had suffered permanent deformation. The objective was to recreate the part as a parametric CAD model from 3D scan data, determine through simulation why the original geometry was inadequate, and revise the design so that it carries the required loading with an acceptable margin.

**Software and equipment:**
- **AiScan 3D laser scanner** — capture of the existing part
- **Autodesk Fusion 360** — mesh repair, alignment and parametric reverse engineering
- **SolidWorks** — CAD editing and static structural simulation

## Material

The scanned part shows **draft angles** and an inherent **flash line**, both artefacts of a moulded manufacturing process. The component is therefore taken to be **high-pressure die cast**, and the analysis assumes **ADC12**, the most widely used die-casting alloy for parts of this class.

| Property | Assumed value (ADC12) |
|---|---|
| Yield strength, σ_y | ~150 MPa |
| Ultimate tensile strength | ~310 MPa |
| Young's Modulus, E | ~71 GPa |
| Poisson's ratio, ν | 0.33 |
| Density, ρ | ~2700–2800 kg/m³ |
| Elongation at break | 1–3% |

> **Limitation.** The studies reproduced below were solved using SolidWorks' default *6061 Alloy* elastic properties (E = 68.9 GPa, ν = 0.33), and re-solving with ADC12 assigned remains outstanding. The consequences are limited and specific:
>
> - **Yield strength is not an input to a linear static solve**, so it affects none of the results — only the factor of safety computed from them.
> - **Stress is unaffected.** In a force-controlled linear static analysis the stress field is set by geometry and applied loading, not by Young's modulus, and ADC12 shares the same Poisson's ratio (0.33). The stress values shown are those an ADC12 solve would also produce.
> - **Displacement scales inversely with E.** The values shown correspond to E = 68.9 GPa; at ADC12's ~71 GPa they would be about 3% lower (1.127 mm → ~1.09 mm, 0.650 mm → ~0.63 mm). The percentage change between the two designs is unaffected, since both scale by the same factor.
> - **Mass is approximate.** The quoted masses were computed at 6061's density of 2700 kg/m³. ADC12 is denser — sources give 2700–2800 kg/m³ depending on copper content — so the true masses may be up to ~4% higher. The 4.19% difference between the two designs is unaffected, as both scale by the same factor.
>
> Factors of safety quoted throughout are computed separately against ADC12's 150 MPa yield strength.
>
> The alloy itself is an assumption drawn from the manufacturing evidence, not a verified specification.

## Analysis of Scanned Data

The scanned data was analysed to identify where deformation or deviation from the intended design had occurred. Design intent was also considered — in particular draft angles, which facilitate part removal from the mould, and the flash line, which is a by-product of the manufacturing process rather than an intentional feature.

<table>
  <tr>
    <td align="center"><b>Arm deformed upwards</b></td>
    <td align="center"><b>Flat face deformed under compression</b></td>
  </tr>
  <tr>
    <td><img src="../media/01-scan-deformed-arm.png" width="100%"></td>
    <td><img src="../media/02-scan-deformed-flat-face.png" width="100%"></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><b>Draft angles present in scanned data</b></td>
    <td align="center"><b>Flash line from the moulding process</b></td>
  </tr>
  <tr>
    <td><img src="../media/03-scan-draft-angles.png" width="100%"></td>
    <td><img src="../media/04-scan-flash-line.png" width="100%"></td>
  </tr>
</table>

Two distinct deformations were identified:

1. Deformation along the extended arm section
2. Deformation of the flat feature located above the slot

## Obtaining the Parametric CAD Model

To build a CAD model from the scanned mesh, the mesh's local coordinate system first had to be aligned to the global coordinate system. This was carried out in Fusion 360:

1. Import the mesh and create a component from it
2. Activate the component and edit the mesh from within it
3. Repair and clean up the mesh:
    1. Repair — remove inverted facets and shells, fill holes
    2. Remove noise — delete floating facets
    3. Decimate — reduce data size while holding a 0.1 mm tolerance
4. Create reference geometry on the mesh (points, planes, axes) for alignment, using the Edit Mesh operator
5. Activate the assembly as the main view and use the Align feature to align the mesh to the global coordinate system:
    1. Plane → Z plane
    2. Line → X/Y axis
    3. Point → global axis, ensuring the point intersects the axis
6. Pin the mesh to fix its position, then create features from it

<table>
  <tr>
    <td align="center"><b>Before repair, decimation and alignment</b></td>
    <td align="center"><b>After repair, decimation and alignment</b></td>
  </tr>
  <tr>
    <td><img src="../media/05-mesh-before-cleanup.png" width="100%"></td>
    <td><img src="../media/06-mesh-after-cleanup-aligned.png" width="100%"></td>
  </tr>
</table>

| | Facet Count |
|---|---|
| Initial mesh | 5,812,124 |
| Edited mesh | 90,006 |
| Percentage reduction | 98.45% |

Feature reconstruction accounted for design intent — including draft angles — and for the offsets inherent in scanned dimensions.

Unlike Geomagic Design X, which provides a colour-mapped deviation analysis to quantify the difference between CAD model and mesh, deviation here was assessed by visual inspection only. The screenshots below show the deviation between the scanned mesh and the reconstructed CAD model.

<table>
  <tr>
    <td><img src="../media/07-cad-vs-mesh-deviation-1.png" width="100%"></td>
    <td><img src="../media/08-cad-vs-mesh-deviation-2.png" width="100%"></td>
  </tr>
</table>

## Failure Analysis Using the CAD Model

To investigate the two observed deformations, the CAD model was evaluated under representative real-world operating conditions.

| Type | Location | Magnitude |
|---|---|---|
| Material | — | ADC12 (assumed) |
| Geometric constraint | Hole A | Fixed |
| Torque (counter-clockwise) | Holes B, C, D, E, F | 100 Nm |
| Force (−X axis) | Hole G | 4825 N |
| Force (−Z axis) | Hole H | 2412.5 N |
| Force (−Z axis) | Hole I | 2412.5 N |
| Force (−X axis) | Hole J | 4825 N |
| Force (−X axis) | Hole K | 100 N |

![Load and constraint locations on the CAD model](../media/09-load-and-constraint-locations.png)

*Hole labelling used throughout this report.*

### Legacy design results

<table>
  <tr>
    <td align="center"><b>Von Mises stress</b></td>
    <td align="center"><b>Resultant displacement</b></td>
  </tr>
  <tr>
    <td><img src="../media/10-legacy-vonmises-animation.gif" width="100%"></td>
    <td><img src="../media/11-legacy-displacement-animation.gif" width="100%"></td>
  </tr>
</table>

![Legacy design peak stress region](../media/12-legacy-vonmises-stress.png)

Peak Von Mises stress of **117.6 MPa** occurs at the thinnest section of the extended arm. Against ADC12's 150 MPa yield this gives a factor of safety of:

$$\text{FoS}_{\text{legacy}} = \frac{150}{117.6} = 1.28$$

A 28% margin is well below accepted practice for a safety-critical suspension component, where a factor of 2 to 3 is typical. It leaves no allowance for the impact loading a knuckle sees from kerb strikes and potholes, nor for fatigue over service life. This is compounded by the material: with 1–3% elongation and the gas porosity inherent to high-pressure die casting, ADC12 has limited capacity to redistribute stress at a geometric concentration.

The predicted peak-stress location matches the first of the two deformations found on the scan — the upward deformation of the extended arm. The second, the flat feature above the slot, does not coincide with a stress concentration in this load case and is not accounted for by this analysis; it may arise from a loading condition not represented here.

### Design iteration

Variations explored to reduce the stress concentration at the thinnest section of the extended arm:

1. Increasing the fillets around the feature
2. Increasing the thickness of the feature
3. Changing the profile of the cutout section

The finalised model removes the cutout at the extended arm section entirely.

<table>
  <tr>
    <td align="center"><b>Legacy Design</b></td>
    <td align="center"><b>Improved Design</b></td>
  </tr>
  <tr>
    <td><img src="../media/13-legacy-design.png" width="100%"></td>
    <td><img src="../media/14-improved-design.png" width="100%"></td>
  </tr>
</table>

### Improved design results

<table>
  <tr>
    <td align="center"><b>Von Mises stress</b></td>
    <td align="center"><b>Resultant displacement</b></td>
  </tr>
  <tr>
    <td><img src="../media/15-improved-vonmises-animation.gif" width="100%"></td>
    <td><img src="../media/16-improved-displacement-animation.gif" width="100%"></td>
  </tr>
</table>

![Improved design peak stress region](../media/17-improved-vonmises-stress.png)

Peak Von Mises stress falls to **52.55 MPa**:

$$\text{FoS}_{\text{improved}} = \frac{150}{52.55} = 2.85$$

## Results Summary

<table>
  <tr>
    <td align="center"><b>Legacy Design — 117.6 MPa</b></td>
    <td align="center"><b>Improved Design — 52.55 MPa</b></td>
  </tr>
  <tr>
    <td><img src="../media/12-legacy-vonmises-stress.png" width="100%"></td>
    <td><img src="../media/17-improved-vonmises-stress.png" width="100%"></td>
  </tr>
</table>

*Note that the two plots use different colour scales, set by their respective peak values.*

| Criteria | Legacy Design | Improved Design | Change |
|---|---|---|---|
| Mass (kg) | 2.15 | 2.24 | +4.19% |
| Max Von Mises Stress (MPa) | 117.6 | 52.55 | −55.31% |
| Max Displacement (mm) | 1.127 | 0.650 | −42.32% |
| Factor of Safety (ADC12) | 1.28 | 2.85 | +123.8% |

*Displacements correspond to E = 68.9 GPa; see the limitation note under [Material](#material).*

Removing the cutout at the extended arm section reduced peak stress by 55.31% and maximum displacement by 42.32%, at a mass penalty of 4.19%. The factor of safety rose from 1.28 to 2.85, bringing the component within the range normally expected of a suspension part.

The original design's shortcoming was not outright static yielding under nominal load — at 117.6 MPa it sits below ADC12's yield strength. It was **insufficient margin**: a 28% reserve offers no protection against the overload and fatigue loading a knuckle experiences in service, particularly in a low-ductility, porous die casting that cannot redistribute stress at a concentration.

## Planned Work

1. Lower control arm — the same scan, reverse-engineer and analyse sequence
2. Re-solve both studies with ADC12 material properties assigned
3. Simple silicone mould design, accounting for undercuts (SolidWorks)
4. If feasible, a meta mould to reproduce the silicone mould
