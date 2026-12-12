# Stress Analysis and Optimisation of an Automotive Steering Knuckle

Reverse engineering of a failed die-cast steering knuckle from 3D laser scan data, followed by FEA-driven redesign that cut peak Von Mises stress by **55%** and more than **doubled the factor of safety**.

![Improved design](media/14-improved-design.png)

> **Status:** In progress. Steering knuckle complete; lower control arm and mould design are planned.

## Summary

A steering knuckle recovered from service showed two distinct permanent deformations. The part was 3D laser scanned, reverse engineered into a parametric CAD model in **Fusion 360**, then analysed in **SolidWorks Simulation** under representative suspension loads to establish why it failed. Design variations were explored and a final geometry selected that removes the stress concentration at the extended arm section.

## Key Results

| Metric | Legacy Design | Improved Design | Change |
|---|---|---|---|
| Mass (kg) | 2.15 | 2.24 | +4.19% |
| Max Von Mises Stress (MPa) | 117.6 | 52.55 | −55.31% |
| Max Displacement (mm) | 1.127 | 0.650 | −42.32% |
| Factor of Safety | 1.28 | 2.85 | +123.8% |

Mesh reduction during reverse engineering: **5,812,124 → 90,006 facets (98.45%)**, held within a 0.1 mm tolerance.

## Material Assumption

The part exhibits a flash line and draft angles, indicating it was **high-pressure die cast**. The analysis assumes **ADC12** (σ_y ≈ 150 MPa), the most common die-casting alloy for components of this type.

> **Note on the figures:** the plots in this repository were solved using SolidWorks' default *6061 Alloy* elastic properties (E = 68.9 GPa, ν = 0.33). Yield strength is not an input to a linear static solve, and the stress field does not depend on Young's modulus, so the **stress values are unaffected**. **Displacements** correspond to E = 68.9 GPa and would be ~3% lower at ADC12's ~71 GPa; the percentage change between designs is unaffected. **Masses** were computed at 6061's density and may be up to ~4% light for ADC12, though the difference between designs is unaffected. The factors of safety above are computed against ADC12's 150 MPa yield. Re-solving with ADC12 assigned is outstanding.

## Process

1. 3D laser scan of the failed part (AiScan), point cloud → mesh
2. Mesh repair, noise removal and decimation in Fusion 360
3. Alignment of the mesh to the global coordinate system
4. Parametric CAD reconstruction, accounting for draft angles and scan offsets
5. Static structural FEA in SolidWorks under representative suspension loading
6. Design iteration to remove the stress concentration at the extended arm

## Tools

Fusion 360 (mesh processing, reverse engineering) · SolidWorks (CAD, static FEA) · AiScan 3D laser scanner

## Full Report

See [`report/analysis.md`](report/analysis.md) for the scan analysis, reverse engineering procedure, load case, simulation setup and results.
