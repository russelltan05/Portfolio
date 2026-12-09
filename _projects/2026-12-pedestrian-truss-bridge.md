---
layout: project
title: "A lightweight pedestrian truss bridge"
description: "Flipping the diagonals put the longest web members in tension. That change made a smaller steel tube practical for a 12 m span."
technologies:
  - Structural mechanics
  - Method of joints
  - Virtual work
featured: false
image: /assets/images/bridge-figures/bridge-geometry.png
imagealt: "Russell Tan’s six-panel Pratt truss, with a 12 m span, 2 m height, and diagonals that descend toward the center of the bridge."
---

**Russell Tan · Cornell ENGRD 2020 · Fall 2026**

My goal was to carry a 30 kN pedestrian load across a 12 m gorge using as little steel as possible. I compared two arrangements of the same six panels. In the final Pratt truss, the long diagonals carry tension and the largest compression forces occur in shorter top-chord members. That allowed me to use a 40 × 40 × 2 mm square steel tube throughout. The two longitudinal trusses together use **262.70 kg of steel**, **46.1% less** than the initial design. Under pedestrian load and truss self-weight, the governing member buckling factor is **2.97** and the largest calculated vertical joint movement is **4.62 mm downward**.

## Geometry and design iterations

Two identical planar trusses stand 2.00 m apart. Each side has six 2.00 m bays and is 2.00 m tall. A pin at B0 and a roller at B6 support the bottom chord. B0 through B6 are bottom joints and T0 through T6 are the corresponding top joints. Each side has 12 horizontal chord members, seven verticals, and six diagonals. The chord segments and verticals are 2.00 m long. Each diagonal is √(2² + 2²) = 2.828 m. Total member length is 54.9706 m per side. The triangular panels provide in-plane rigidity. The 25 members and three support reactions give 28 unknowns for the 28 joint equilibrium equations.

The first sketch placed the outer diagonal between B0 and T1. The final dimensioned drawing reverses it to T0–B1, with the other five diagonals flipped symmetrically. Both the **section** and the **diagonal direction** changed between designs. The extra comparison below keeps the initial layout and changes only the tube size to show why the direction matters.

| Layout and tube size | Mass of both trusses | Governing Euler buckling factor | Deflection at B3 |
|:---|---:|---:|---:|
| Initial sketch, 50 × 50 × 3 mm | 487.37 kg | 5.05, outer diagonal | 2.66 mm |
| Initial sketch, 40 × 40 × 2 mm (comparison) | 262.70 kg | 1.89, outer diagonal | 4.64 mm |
| Final Pratt layout, 40 × 40 × 2 mm | 262.70 kg | 2.97, center top chord | 4.62 mm |

Reversing the diagonals at the same tube size leaves member mass unchanged. It takes the long outer diagonals out of compression, raising the governing buckling factor from 1.89 to 2.97 and bringing the lighter section above the required 2.0. The comparison identifies the lightest passing design among these options.

<details>
<summary>Initial truss sketch and member lengths</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/01-initial-geometry.png' | relative_url }}" alt="Initial six-panel truss and handwritten calculation of the diagonal and total member lengths." width="1322" height="1215" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The initial outer diagonal rises from B0 to T1. Reversing its orientation leaves the 2.828 m diagonal length and total steel length unchanged.</figcaption>
</figure>
</details>

<details>
<summary>Final side and end views</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/09-final-bridge-views.png' | relative_url }}" alt="Russell’s final Pratt side elevation and end view showing the two longitudinal trusses." width="1303" height="1095" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The final elevation sets the diagonal pattern for the force table. The end view shows the two side trusses 2 m apart.</figcaption>
</figure>
</details>

## Loads and support reactions

The two trusses share the 30 kN pedestrian load equally. For one truss, 15 kN over 12 m gives 1.25 kN/m. Floor beams deliver this load to the lower panel joints. Each interior joint carries 2.50 kN and each end joint carries 1.25 kN. For self-weight, half of each member’s weight is assigned to each of its end joints, including the upper joints. This adds 1.2885 kN per truss.

<figure>
<img src="{{ '/assets/images/bridge-figures/bridge-free-body.png' | relative_url }}" alt="Forces on the final side truss with a pin at B0 and a roller at B6. Pedestrian and member self-weight loads act downward and the support reactions act upward." width="1980" height="1064" style="max-width:100%;height:auto" loading="lazy">
<figcaption>Gravity loads and support reactions for one final side truss. The 15 kN pedestrian load reaches the truss through the bottom joints.</figcaption>
</figure>

| Joint positions, left to right | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Bottom joints, total downward load (kN) | 1.297 | 2.603 | 2.603 | 2.637 | 2.603 | 2.603 | 1.297 |
| Top joints, self-weight (kN) | 0.080 | 0.103 | 0.103 | 0.070 | 0.103 | 0.103 | 0.080 |

Symmetry gives vertical reactions of (15.000 + 1.2885) / 2 = **8.1443 kN upward** at both supports of one truss. The horizontal pin reaction is zero. The reactions sum to 16.2885 kN before rounding, balancing the total downward load.

<details>
<summary>Handwritten loads and reactions</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/02-loads-and-reactions.png' | relative_url }}" alt="Handwritten free-body diagram, tributary pedestrian loads and symmetric reactions." width="1304" height="1844" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The arrows in the hand sketch show the pedestrian loads. The reactions also include member self-weight. Keeping full precision gives 1.2885 kN of self-weight per truss and 8.1443 kN at each support.</figcaption>
</figure>
</details>

## Forces in the final truss

At B0, horizontal equilibrium gives zero force in B0–B1. The upward vertical reaction of 8.1443 kN and the local downward load of 1.2969 kN leave 6.8474 kN to be balanced by **compression** in B0–T0. At T0 this compression pushes upward. Allowing for 0.0800 kN of local self-weight gives **9.5705 kN tension** in the 45° diagonal T0–B1 and **6.7674 kN compression** in T0–T1. The same two joint equilibrium equations determine the remaining forces. [Method of joints, Engineering Statics](https://engineeringstatics.org/method-of-joints.html)

The table pairs members on opposite sides of the centerline. Positive values denote tension and negative values denote compression. Together the 13 rows cover all 25 members of one side truss.

| Left member | Matching right member | Axial force in each (kN) |
|:---|:---|---:|
| B0–B1 | B5–B6 | 0.000 |
| B1–B2 | B4–B5 | +6.767 |
| B2–B3 | B3–B4 | +10.828 |
| T0–T1 | T5–T6 | −6.767 |
| T1–T2 | T4–T5 | −10.828 |
| T2–T3 | T3–T4 | −12.181 |
| B0–T0 | B6–T6 | −6.847 |
| B1–T1 | B5–T5 | −4.164 |
| B2–T2 | B4–T4 | −1.457 |
| B3–T3 | Center member | −0.070 |
| T0–B1 | B5–T6 | +9.570 |
| T1–B2 | B4–T5 | +5.742 |
| T2–B3 | B3–T4 | +1.914 |

<details>
<summary>Handwritten joint equations</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/03-sample-joint-equations.png' | relative_url }}" alt="An excerpt from the method-of-joints calculations for the final truss." width="1288" height="1462" style="max-width:100%;height:auto" loading="lazy">
<figcaption>With tension positive, the B1–T1 vertical carries −4.164 kN in compression. At the left support, B0–B1 carries zero axial force under this load case.</figcaption>
</figure>
</details>

<details>
<summary>Handwritten member-force summary</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/04-member-force-summary.png' | relative_url }}" alt="Member forces mirrored across the centerline, with tension and compression marked." width="1285" height="1002" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The rounded peaks of 10.83 kN in tension and 12.18 kN in compression agree with the full equilibrium solution.</figcaption>
</figure>
</details>

## Steel selection and member safety factors

The calculation uses ideal square hollow sections with sharp corners. The assumed steel properties are a yield strength of **250 MPa**, elastic modulus of **200 GPa**, and density of **7,860 kg/m³**. A closed square section has the same second moment of area about both centroidal axes. With outer width b and wall thickness t, the area is A = b² − (b − 2t)² and the second moment of area is I = [b⁴ − (b − 2t)⁴] / 12.

| Section | Area A | Second moment of area I |
|:---|---:|---:|
| 50 × 50 × 3 mm | 564 mm² | 208,492 mm⁴ |
| 40 × 40 × 2 mm | 304 mm² | 73,365 mm⁴ |

| Final design check | Calculation | Factor of safety |
|:---|:---|---:|
| Tensile yielding, bottom chord B2–B3 or B3–B4 | 10,827.8 N / 304 mm² = 35.62 MPa | 250 / 35.62 = **7.02** |
| Compressive yielding, top chord T2–T3 or T3–T4 | 12,181.2 N / 304 mm² = 40.07 MPa | 250 / 40.07 = **6.24** |
| Elastic buckling, same top-chord members | 36.20 kN critical load / 12.181 kN applied | **2.97** |

For each compression member, the pin-ended Euler calculation uses its own length: P<sub>cr</sub> = π²EI/(KL)², with K = 1. For the governing final member, L = 2.00 m. For an outer diagonal in the initial geometry, L = 2.828 m, which halves the critical load for a given section. Checking each member gives the 5.05 initial and 2.97 final factors in the comparison table. [Euler buckling, MIT OpenCourseWare](https://ocw.mit.edu/courses/1-050-engineering-mechanics-i-fall-2007/ec501d2b0af7374520084ee3f20a79bb_lec34.pdf)

<details>
<summary>Square tube dimensions and section properties</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/05-section-properties.png' | relative_url }}" alt="Square hollow sections with outer widths of 50 and 40 mm and their calculated section properties." width="1316" height="1225" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The stress and safety-factor calculations use a yield strength of 250 MPa. The larger and smaller sections have areas of 564 and 304 mm².</figcaption>
</figure>
</details>

<details>
<summary>Handwritten yield and buckling checks</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/06-stress-and-buckling.png' | relative_url }}" alt="Stress, yielding and Euler buckling calculations for the final tube." width="1314" height="1587" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The center top chord has the smallest final safety factor. Its 2.00 m effective length gives 36.20 kN of ideal Euler capacity against 12.18 kN of compression.</figcaption>
</figure>
</details>

## Vertical deflection

To find the movement at B3, apply a downward unit load at that joint and solve for the axial force in every member again. For each member, multiply its force N under the actual loads by its axial force per unit applied load n and by L/(AE). The sum gives the displacement in the direction of the unit load. [Unit-load method, Structural Analysis by Felix Udoeyo, §8.1.2](https://eng.libretexts.org/Bookshelves/Civil_Engineering/Structural_Analysis_%28Udoeyo%29/01%3A_Chapters/1.08%3A_Deflections_of_Structures-_Work-Energy_Methods)

| Contribution to deflection at B3 | Downward movement |
|:---|---:|
| Bottom chord | 0.93496 mm |
| Top chord | 2.13706 mm |
| Verticals | 0.41014 mm |
| Diagonals | 1.13335 mm |
| **Total, B3** | **4.61551 mm** |

A stiffness calculation gives the same B3 displacement. Checking all 14 joints locates the largest vertical movement at T3, **4.61782 mm** downward. The center vertical shortens slightly under compression, which accounts for the 0.00231 mm difference between the two midspan joints. Both round to **4.62 mm**, below the 25 mm limit.

<details>
<summary>Handwritten unit-load calculation</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/07-midspan-deflection.png' | relative_url }}" alt="The unit-load deflection sum at B3 and the comparison with 25 mm." width="1290" height="646" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The handwritten value is 4.615 mm at B3. The sum with unrounded member forces gives 4.61551 mm at B3 and the maximum vertical joint movement is 4.61782 mm at T3.</figcaption>
</figure>
</details>

## Mass and final recommendation

Each final side truss has a mass of 7,860 × 0.000304 × 54.97056 = **131.3489 kg**. The two trusses have a combined mass of **262.6977 kg**, compared with **487.3734 kg** for the larger tubes. The smaller section saves **224.68 kg**, a **46.10%** reduction. The lengths are identical in both designs, so the mass reduction also follows directly from 1 − 304/564.

For this assignment’s symmetric gravity loading, I would use the final Pratt layout and the 40 × 40 × 2 mm section. The two longitudinal trusses meet the specified member safety factor and vertical deflection limits within the planar model. The deck, transverse floor beams, lateral bracing, connections and supports would need separate sizing. Their mass is outside the 262.70 kg total. In particular, a detailed design must establish that the top chord is restrained out of plane at the assumed 2 m spacing.

<details>
<summary>Handwritten design comparison and mass calculation</summary>
<figure>
<img src="{{ '/assets/images/bridge-handwork/08-mass-and-iterations.png' | relative_url }}" alt="Original two-truss mass arithmetic and the comparison of initial and final designs." width="1319" height="1561" style="max-width:100%;height:auto" loading="lazy">
<figcaption>Recalculating from the dimensions and specified density gives 487.37 kg initially and 262.70 kg finally. The handwritten 7.93 applies to the larger tube in the final Pratt orientation. For the initial diagonal orientation as sketched, the longer outer diagonals govern at 5.05. The mass reduction remains 46.10%.</figcaption>
</figure>
</details>

The calculation table lists the real member forces, unit-load forces, and deflection contributions for all 25 members. [Download the member calculations (CSV)]({{ '/assets/data/bridge/final-member-checks.csv' | relative_url }})
