---
layout: project
title: Truss Design - ENGRD 2020
description: A 12 m A36 steel truss footbridge sized for strength, buckling and deflection
technologies: [Statics, Method of joints, Unit-load method, Excel]
featured: true
image: /assets/images/FinalTrussDesign.jpg
imagealt: Side view of a flat Pratt truss with members colored by steel angle size
---

*Course project for ENGRD 2020 (Fall 2026), Cornell University.*

## Summary
- Designed a 3 m tall, 12 m span flat Pratt truss, intended to be manufactured with A36 steel
- Each truss has a mass of 181.6 kg, the lowest factor of safety was 2.07 (in the worked member image), and a midspan deflection of 1.7 mm against a 25 mm limit.

## Design objectives

- Span a 12 m gorge with a planar, pin-jointed truss
- Carry a 30 kN uniformly distributed pedestrian load
- Keep every member at a factor of safety of at least 2.0
- Keep midspan deflection under 25 mm
- Minimize the total mass of the structure

## Design requirements

| Parameter | Specification |
| --- | --- |
| Bridge span | 12 m |
| Truss height | 2.0 to 3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

## Truss configuration: 3 m flat Pratt

A Pratt truss was picked because its diagonals are in tension under downward loading, so the longest members can't buckle. Compression is limited to the top chord, and the end points and two lightly loaded verticals as well. The height was set at 3 m, the maximum allowed, because the chord force is approximately the bending moment divided by the height so this keeps the peak chord force at around 7.5 kN.

## Loads, free-body diagram and member forces

The 30 kN load is shared by two identical trusses, so each carries 15 kN, or 1.25 kN/m.
Each interior bottom joint takes 2.5 kN and each end joint 1.25 kN.

<iframe src="{{ '/assets/images/Truss+JointAnalysis.pdf' | relative_url }}" width="100%" height="700" style="border:1px solid #ccc;"></iframe>

[Open the truss and joint analysis as a PDF]({{ '/assets/images/Truss+JointAnalysis.pdf' | relative_url }})

| Member | Force (kN) | State |
| --- | --- | --- |
| AB, FG | 4.17 | Tension |
| BC, EF | 4.17 | Tension |
| CD, DE | 6.67 | Tension |
| AH, LG | 7.51 | Compression |
| HI, KL | 6.67 | Compression |
| IJ, JK | 7.50 | Compression |
| BH, FL | 2.50 | Tension |
| CI, EK | 1.25 | Compression |
| DJ | 0 | Zero-force member |
| HC, LE | 4.51 | Tension |
| ID, KD | 1.50 | Tension |

Forces are for the pedestrian load only. Self-weight is added in the spreadsheet.

## Material selection: A36 structural steel

A36 structural steel was picked because the standard shapes in Appendix D are rolled steel sections. The design is governed mainly by buckling, which depends on E and not yield strength, and all the structural steels share the same E of 200 GPa. A higher-strength grade doesn't reduce the weight of the truss. The largest stress in the final design is about 24 MPa, which is well below the 250 MPa yield strength. 

## Cross-section selection

Standard shapes from Appendix D were chosen for every member. The I-section (S75x8.5) passed all the checks, but its yield factors of safety were 27 or higher and one truss weighed about 476.3 kg. The iterative next step was to use L-shaped angles, and the second iteration included L76x76x6.4 for the end posts, and this choice was changed to the L64x64x6.4 instead for the end posts. All of the member groups were given the lightest angle that could keep its factor of safety at 2.0 or above, with buckling checked. 

<iframe src="{{ '/assets/images/CrossSections.pdf' | relative_url }}" width="100%" height="700" style="border:1px solid #ccc;"></iframe>

[Open the cross-sections as a PDF]({{ '/assets/images/CrossSections.pdf' | relative_url }})

Section properties are from Appendix D of the course textbook (Beer, F. P., Johnston, E. R., Jr., DeWolf, J. T., & Mazurek, D. F. (2020). Statics and mechanics of materials (3rd ed.). McGraw-Hill Education.).

## Stress, buckling and mass calculations

| Quantity | Formula |
| --- | --- |
| Member force with self-weight | F = F(pedestrian) × self-weight factor |
| Self-weight factor | (15 kN + truss weight) ÷ 15 kN |
| Axial stress | σ = F ÷ A |
| Factor of safety, yield | Yield strength ÷ σ |
| Euler buckling load | P = π² E I ÷ L², with I about the weak axis |
| Factor of safety, buckling | P ÷ F, compression members only |
| Member mass | Density × A × L |

The inputs into the spreadsheet are the member forces from the joint analysis, the unit load forces, and each shape's area and weak-axis moment of inertia from Appendix D. From these, it calculates stress, axial factor of safety and buckling factory of safety, and the deflection contributions and mass of each member. Self-weight is also factored in by scaling the member force by the ratio of total load to pedestrian load. 

<iframe src="{{ '/assets/images/WorkedMemberSpreadsheetWorkflow.pdf' | relative_url }}" width="100%" height="700" style="border:1px solid #ccc;"></iframe>

[Open the worked member and spreadsheet workflow as a PDF]({{ '/assets/images/WorkedMemberSpreadsheetWorkflow.pdf' | relative_url }})

## Vertical deflection: unit-load method

δ = Σ (F × f × L) ÷ (A × E), summed over all 21 members = 1.7 mm, against a limit of 25 mm.

F is the member force from the real loads including self-weight, f is the member force
from a 1 kN load at midspan joint D, L is the member length, A its area and E the modulus of steel.

<iframe src="{{ '/assets/images/UnitLoadMethod.pdf' | relative_url }}" width="100%" height="700" style="border:1px solid #ccc;"></iframe>

[Open the unit-load calculation as a PDF]({{ '/assets/images/UnitLoadMethod.pdf' | relative_url }})

## Design iterations

| | 1: I-sections | 2: Angles | 3: Lightest angles |
| --- | --- | --- | --- |
| End posts | S75 × 8.5 | L76 × 76 × 6.4 | L64 × 64 × 6.4 |
| Top chord | S75 × 8.5 | L64 × 64 × 4.8 | L64 × 64 × 4.8 |
| All other members | S75 × 8.5 | L51 × 51 × 3.2 | L51 × 51 × 3.2 |
| Mass of one truss | 476.3 kg | 190.7 kg | 181.6 kg |
| Mass of both trusses | 952.6 kg | 381.5 kg | 363.3 kg |
| Lowest factor of safety | 2.9 | 3.7 | 2.07 |
| Midspan deflection | 0.9 mm | 1.7 mm | 1.7 mm |

### Iteration 1: S75 × 8.5 I-sections for all members

![Spreadsheet for iteration 1, with every member an S75 × 8.5 I-section]({{ '/assets/images/IterationOne.png' | relative_url }})

### Iteration 2: equal-leg angles sized by member group

![Spreadsheet for iteration 2, with L76 × 76 × 6.4 end posts]({{ '/assets/images/IterationTwo.png' | relative_url }})

### Iteration 3: lighter end posts (final design)

![Spreadsheet for iteration 3, with L64 × 64 × 6.4 end posts]({{ '/assets/images/IterationThree.png' | relative_url }})

As stated previously, the first iteration used the S75 x 8.5 I-shaped sections for all 21 members. The second iteration replaced these with equal-leg angles sized by member group, which reduced the mass of the truss by ~60% (from 476.3 to 190.8). The third reduced the end posts by one size, saving another 9 kg per truss and bringing the lowest FS (member AH) to 2.07 (unrounded). 

## Final design

<iframe src="{{ '/assets/images/FinalTrussDesign.pdf' | relative_url }}" width="100%" height="500" style="border:1px solid #ccc;"></iframe>

[Open the final design drawing as a PDF]({{ '/assets/images/FinalTrussDesign.pdf' | relative_url }})

| Group | Members | Shape | Length each (m) | Count | Group mass (kg) |
| --- | --- | --- | --- | --- | --- |
| End posts | AH, LG | L64 × 64 × 6.4 | 3.606 | 2 | 43.5 |
| Top chord | HI, IJ, JK, KL | L64 × 64 × 4.8 | 2.000 | 4 | 36.5 |
| Bottom chord | AB to FG | L51 × 51 × 3.2 | 2.000 | 6 | 29.4 |
| Verticals | BH, CI, DJ, EK, FL | L51 × 51 × 3.2 | 3.000 | 5 | 36.8 |
| Diagonals | HC, ID, KD, LE | L51 × 51 × 3.2 | 3.606 | 4 | 35.4 |
| One truss | | | | 21 | 181.6 |
