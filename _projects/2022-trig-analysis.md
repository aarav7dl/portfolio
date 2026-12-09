---
layout: project
title: Bridge Design Problem
description: Statics and Mechanics class project with Bridge
technologies:
  - JHU Truss Simulator
  - Statics and Mechanics of Materials
featured: true
image: "/assets/images/Screenshot%202026-12-09%20102130.webp"
imagealt: Four-panel Pratt truss with internal member forces under pedestrian loading and self-weight
---

## 1. Introduction

In my Statics and Mechanics of Materials class (ENGRD 2020) at Cornell University, I was tasked with designing a lightweight pedestrian truss bridge spanning a 12-meter gorge in Ithaca, New York. The bridge must support the specified pedestrian loading while minimizing the amount of material required for construction. This project explores how truss configuration, geometry, material selection, and member cross-sectional dimensions influence the structural efficiency of a bridge.

Using static equilibrium, the method of joints, and normal stress relations, I will determine the internal forces in each truss member and evaluate the structural performance of different designs. Additionally, I will explore the unit-load method, a structural analysis technique that builds upon the principles of static equilibrium and elastic deformation to determine the displacement of individual joints within a truss.

Beyond the numerical analysis, I will investigate the engineering trade-offs associated with different truss configurations, geometric dimensions, and material properties. The objective is to minimize the total structural mass while maintaining the required factor of safety against yielding and remaining within the allowable vertical deflection.

This project demonstrates my ability to apply fundamental principles of statics and mechanics of materials to a real-world structural engineering problem, evaluate competing designs, and use numerical results to make engineering design decisions.

I will begin by comparing two truss configurations, the Pratt truss and the Warren truss, to determine which provides a more efficient starting design. I will then investigate the effects of truss height and panel count, compare different materials, and select uniform cross-sectional dimensions for each design. Finally, I will verify the performance of the optimized design, accounting for the self-weight of the truss members, and present the final design along with its advantages, limitations, and potential improvements.

Handwritten free-body diagrams, representative calculations, and simulation outputs are incorporated into the relevant sections throughout this page.

## 2. Given

The following design requirements and constraints were provided:

| Design Parameter | Requirement |
| :--- | :--- |
| Bridge Span | 12 m |
| Truss Height | 2.0–3.0 m |
| Bridge Width | 2.0 m |
| Total Distributed Pedestrian Load | 30 kN |
| Minimum Factor of Safety | 2.0 |
| Maximum Allowable Vertical Deflection | 25 mm |
| Support Conditions | Pin and roller |
| Structural Configuration | Planar, pin-jointed truss |
| Member Geometry | Straight members |
| Structural Rigidity | Required |
| Structural Symmetry | Required |
| Load Distribution | Symmetrical between the two longitudinal trusses |
| Self-Weight | Included in final design verification |
| Design Objective | Minimize total structural mass |

## 3. Find

Determine a truss bridge design that minimizes total structural mass while satisfying the specified design requirements. Specifically, determine the following:

- Optimal truss configuration among the configurations investigated.
- Optimal truss height among the heights investigated.
- Optimal number of panels and panel dimensions among the configurations investigated.
- Suitable material for the truss members.
- Support reactions and internal axial forces in each member.
- Cross-sectional geometry and uniform dimensions of the members in each design.
- Normal stress and factor of safety against yielding of each member.
- Maximum vertical deflection of the truss.
- Total structural mass, including all longitudinal truss members.
- Percentage reduction in structural mass from the initial design to the final optimized design.

## 4. Plan

The design process will be divided into four main stages, with each stage investigating a different aspect of the truss bridge.

### 4.1 Preliminary Truss Configuration Selection

- Develop initial designs for a Pratt truss and a Warren truss.
- Assign identical initial heights, primary panel lengths, materials, and cross-sectional geometries.
- Determine support reactions and internal member forces using static equilibrium.
- Determine the uniform member dimensions required to satisfy the factor of safety and vertical deflection requirements.
- Incorporate member self-weight and compare the total structural mass of both configurations.
- Select the more efficient configuration for further optimization.

### 4.2 Geometric Optimization

- Investigate the effect of increasing the truss height from 2 m to 3 m.
- Compare the structural mass, internal member forces, factors of safety, and vertical deflections.
- Investigate the effect of changing the number of panels by comparing four-panel, six-panel, and eight-panel configurations.
- Select the geometry that achieves the lowest structural mass while satisfying the modeled design requirements.

### 4.3 Material Selection

- Compare structural steel and aluminum based on their densities, yield strengths, and Young's moduli.
- Investigate the advantages and disadvantages of each material using fundamental mechanics of materials principles.
- Select a suitable material for the final bridge design.

### 4.4 Final Design and Verification

- Present the final truss geometry, material, and member dimensions.
- Verify the internal member forces, normal stresses, factors of safety, and vertical deflections while accounting for member self-weight.
- Calculate the total structural mass and percentage reduction in mass relative to the initial design.
- Discuss the advantages, limitations, and potential improvements of the final design.

## 5. Solution

### 5.1 Preliminary Truss Configuration Selection

The first stage of the design process involves comparing two truss configurations: the Pratt truss and the Warren truss. The Pratt truss consists of horizontal, vertical, and diagonal members, while the Warren truss utilizes a series of triangular sections without vertical members.

To establish a consistent basis for comparison, both configurations will initially have the same span, height, primary panel length, material, and cross-sectional geometry. The internal member forces, required cross-sectional dimensions, vertical deflection, and total structural mass will be evaluated to determine which configuration provides a more efficient starting point for further optimization.

#### 5.1.1 Initial Design Parameters

| Parameter | Initial Value |
| :--- | :--- |
| Bridge Span | 12 m |
| Bridge Width | 2 m |
| Truss Height | 2 m |
| Number of Primary Panels | 6 |
| Primary Panel Length | 2 m |
| Total Pedestrian Load | 30 kN |
| Pedestrian Load per Truss | 15 kN |
| Initial Material | Structural Steel |
| Young's Modulus | 200 GPa |
| Yield Strength | 250 MPa |
| Density | 7,850 kg/m³ |
| Cross-Sectional Geometry | Solid Circular |
| Initial Sizing Method | Uniform Cross-Sectional Dimensions |
| Minimum Factor of Safety | 2.0 |
| Maximum Allowable Deflection | 25 mm |

The bridge is modeled as two identical longitudinal trusses separated by a 2-meter-wide pedestrian deck. Due to the symmetrical distribution of loading, only one longitudinal truss needs to be analyzed. Its mass will then be multiplied by two to determine the total mass of the longitudinal truss members.

The initial height of 2 m was selected because it represents the minimum allowable truss height. After selecting a truss configuration, the height will be increased to 3 m to investigate whether the reduction in internal member forces compensates for the increase in member lengths.

Structural steel was selected as the initial material due to its relatively high strength and stiffness. Material selection will be investigated further during a later stage of the design process.

All members are initially assigned uniform solid circular cross sections to isolate the effects of truss configuration and geometry. Member diameters are rounded up to whole millimeters, then verified under combined loading.

#### 5.1.2 Structural Analysis Method

To efficiently investigate different truss configurations, I will use the [Johns Hopkins University Truss Simulator](https://ei.jhu.edu/truss-simulator/) to determine the internal axial forces in each member.

The software uses joint coordinates, member connections, external loads, and support conditions to establish a system of static equilibrium equations. For each joint, the horizontal and vertical components of all forces must satisfy:

**ΣFₓ = 0**

**ΣFᵧ = 0**

These are the same equations used in the method of joints. The software automates the process of establishing and solving the simultaneous equilibrium equations for the entire truss.

Positive member forces represent tension, while negative member forces represent compression.

To demonstrate my understanding of the underlying principles and verify the software results, I will draw free-body diagrams, calculate the support reactions, and perform a representative joint analysis.

The calculated member forces will then be used to determine normal stresses, factors of safety against yielding, vertical deflections, and structural mass. Additional load cases and displacement checks are calculated from the same joint-equilibrium equations. The tables retain more precision than the force labels displayed in the simulator screenshots.

#### 5.1.3 Loading Conditions

The total uniformly distributed pedestrian load acting on the bridge is 30 kN. Since the load is distributed equally between the two longitudinal trusses, the total load acting on each truss is:

**P = 30 / 2 = 15 kN**

The uniformly distributed load acting along each truss is:

**w = 15 / 12 = 1.25 kN/m**

To maintain the idealized two-force member model, the distributed load is represented by equivalent concentrated forces acting at the bottom joints of the truss.

Each interior joint supports a tributary length of 2 m:

**P(interior) = 1.25 × 2 = 2.50 kN**

Each end joint supports a tributary length of 1 m:

**P(end) = 1.25 × 1 = 1.25 kN**

The total applied joint load is therefore:

**P(total) = 5(2.50) + 2(1.25) = 15 kN**

The self-weight of the truss members will initially be neglected to determine preliminary cross-sectional dimensions. Once these dimensions are established, the self-weight will be incorporated into the applied joint loads and the structural analysis will be repeated.

#### 5.1.4 Pratt Truss Analysis

The first configuration investigated was a six-panel Pratt truss with a span of 12 m and a height of 2 m.

| Geometric Parameter | Value |
| :--- | :--- |
| Number of Joints | 12 |
| Number of Members | 21 |
| Number of Support Reaction Components | 3 |
| Horizontal Member Length | 2 m |
| Vertical Member Length | 2 m |
| Diagonal Member Length | 2.828 m |
| Diagonal Angle | 45° |

![Initial Pratt truss geometry and equivalent pedestrian joint loads.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20083924.webp)

*Initial Pratt truss geometry and equivalent pedestrian joint loads.*

##### Support Reactions

Using the free-body diagram of the entire truss, the support reactions were determined through static equilibrium.

Taking moments about the left support at node 5:

**ΣM₅ = 0**

**12R₆ᵧ − 2.5(2) − 2.5(4) − 2.5(6) − 2.5(8) − 2.5(10) − 1.25(12) = 0**

**R₆ᵧ = 7.50 kN**

Applying vertical equilibrium:

**ΣFᵧ = 0**

**R₅ᵧ + 7.50 − 15 = 0**

**R₅ᵧ = 7.50 kN**

Since no horizontal external forces are applied:

**R₅ₓ = 0**

##### Representative Joint Analysis

To demonstrate and verify the equilibrium calculations performed by the truss simulator, joint 5 was analyzed by hand using the method of joints.

The diagonal member connecting nodes 3 and 5 has an angle of 45° relative to the horizontal. Assuming both unknown member forces initially act in tension, vertical equilibrium gives:

**ΣFᵧ = 0**

**7.50 − 1.25 + F(3–5)sin(45°) = 0**

**F(3–5) = −8.839 kN**

Applying horizontal equilibrium:

**ΣFₓ = 0**

**F(5–7) − 8.839cos(45°) = 0**

**F(5–7) = 6.250 kN**

Therefore, member 3–5 experiences compression, while member 5–7 experiences tension.

The remaining member forces were determined using the truss simulator, which applies the same equilibrium equations to every joint.

![Handwritten loading calculations, support reactions, representative joint analysis, and virtual-load sketch for the Pratt truss.]({{ site.baseurl }}/assets/images/IMG_6301.webp)

*Handwritten loading calculations, support reactions, representative joint analysis, and virtual-load sketch for the Pratt truss.*

*Note: The original handwritten Pratt sketches do not show the interior diagonals; the complete member connectivity is shown in the simulator figures. For the assumed tension directions in the joint sketch, the correct signed vertical equilibrium equation uses the plus sign shown above.*

##### Member Force Distribution

![Pratt truss member-force distribution under pedestrian loading.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20083954.webp)

*Pratt truss member-force distribution under pedestrian loading.*

| Member Number | Connecting Nodes | Length (m) | Axial Force (kN) | Loading Type |
| :--- | ---: | ---: | ---: | ---: |
| 0 | 5–7 | 2.000 | 6.250 | Tension |
| 1 | 3–5 | 2.828 | −8.839 | Compression |
| 2 | 1–3 | 2.000 | −10.000 | Compression |
| 3 | 1–8 | 2.000 | −1.250 | Compression |
| 4 | 3–7 | 2.000 | 2.500 | Tension |
| 5 | 3–8 | 2.828 | 5.303 | Tension |
| 6 | 7–8 | 2.000 | 6.250 | Tension |
| 7 | 8–9 | 2.000 | 10.000 | Tension |
| 8 | 9–10 | 2.000 | 10.000 | Tension |
| 9 | 10–11 | 2.000 | 6.250 | Tension |
| 10 | 6–11 | 2.000 | 6.250 | Tension |
| 11 | 4–6 | 2.828 | −8.839 | Compression |
| 12 | 4–11 | 2.000 | 2.500 | Tension |
| 13 | 2–10 | 2.000 | −1.250 | Compression |
| 14 | 0–9 | 2.000 | 0.000 | Zero Force |
| 15 | 1–9 | 2.828 | 1.768 | Tension |
| 16 | 2–9 | 2.828 | 1.768 | Tension |
| 17 | 0–1 | 2.000 | −11.250 | Compression |
| 18 | 0–2 | 2.000 | −11.250 | Compression |
| 19 | 2–4 | 2.000 | −10.000 | Compression |
| 20 | 4–10 | 2.828 | 5.303 | Tension |

The upper chord members primarily experience compression, while the lower chord members experience tension. The largest absolute axial force occurs in the two central upper chord members and has a magnitude of 11.250 kN.

##### Preliminary Cross-Sectional Sizing

For the initial configuration comparison, all members are assigned identical solid circular cross sections.

The allowable normal stress is determined using the assumed yield strength of structural steel and the required factor of safety.

**σ(allowable) = σ(yield) / FS**

**σ(allowable) = 250 / 2 = 125 MPa**

Normal stress is calculated using:

**σ = F / A**

Using the largest absolute member force, the minimum required cross-sectional area is:

**A(minimum) = 11,250 / 125 = 90.00 mm²**

For a solid circular cross section:

**A = πd² / 4**

Rearranging for the minimum diameter:

**d(minimum) = √(4A / π)**

**d(minimum) = √(4 × 90 / π) = 10.705 mm**

To simplify the preliminary sizing process, the diameter is rounded up to the nearest whole millimeter.

**Selected Diameter = 11 mm**

The resulting cross-sectional area is:

**A = π(11²) / 4 = 95.033 mm²**

The maximum normal stress and preliminary factor of safety against yielding are therefore:

**σ(maximum) = 11,250 / 95.033 = 118.380 MPa**

**FS(minimum) = 250 / 118.380 = 2.112**

The selected cross-sectional dimensions satisfy the preliminary yielding requirement. However, the dimensions must also satisfy the vertical deflection requirement and account for additional forces caused by member self-weight.

##### Vertical Deflection Analysis: Unit-Load Method

To determine the vertical deflection of the truss, I investigated the unit-load method, which builds upon the principles of static equilibrium, Hooke's law, and axial deformation.

For an individual member subjected to an axial force, normal stress and normal strain are related through Hooke's law:

**σ = Eε**

Substituting the expressions for normal stress and normal strain gives:

**F / A = E(ΔL / L)**

Rearranging gives the axial deformation of an individual member:

**ΔL = FL / (AE)**

However, the vertical displacement of a truss joint cannot be determined by simply adding the axial deformations of the individual members because the members are oriented in different directions.

The unit-load method addresses this problem using the principle of virtual work. All actual loads are removed, and a hypothetical force of magnitude one is applied at the joint and in the direction of the desired displacement.

Equating external and internal virtual work gives:

**Qδ = Σ(Nᵢ∗ × ΔLᵢ)**

where Q is the applied virtual load and Nᵢ∗ is the virtual axial force in member i.

Substituting the axial deformation equation and defining the normalized virtual member force as nᵢ = Nᵢ∗ / Q gives:

**δ = Σ(Fᵢ × nᵢ × Lᵢ / (Aᵢ × Eᵢ))**

where:

| Variable | Definition |
| :--- | :--- |
| δ | Displacement in the direction of the applied virtual load |
| Fᵢ | Actual axial member force |
| nᵢ | Normalized virtual member force |
| Lᵢ | Original member length |
| Aᵢ | Member cross-sectional area |
| Eᵢ | Young's modulus |

Since all members initially have identical cross-sectional areas and material properties, the equation simplifies to:

**δ = Σ(Fᵢ × nᵢ × Lᵢ) / (AE)**

For the Pratt truss, the virtual system places a downward unit load at the center bottom joint (node 9). The virtual coefficients follow from equilibrium of that system. Using symmetry, members experiencing identical actual and virtual forces can be grouped together to simplify the calculations.

| Member Numbers | Quantity | Actual Force (kN) | Virtual Force Coefficient | Length (m) | Total FnL (kN·m) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 0, 6, 9, 10 | 4 | 6.250 | 0.500000 | 2.000 | 25.000 |
| 1, 11 | 2 | −8.839 | −0.707107 | 2.828 | 35.355 |
| 2, 19 | 2 | −10.000 | −1.000000 | 2.000 | 40.000 |
| 3, 13 | 2 | −1.250 | −0.500000 | 2.000 | 2.500 |
| 4, 12 | 2 | 2.500 | 0.000000 | 2.000 | 0.000 |
| 5, 20 | 2 | 5.303 | 0.707107 | 2.828 | 21.213 |
| 7, 8 | 2 | 10.000 | 1.000000 | 2.000 | 40.000 |
| 14 | 1 | 0.000 | 0.000000 | 2.000 | 0.000 |
| 15, 16 | 2 | 1.768 | 0.707107 | 2.828 | 7.071 |
| 17, 18 | 2 | −11.250 | −1.500000 | 2.000 | 67.500 |
| **Total** | **21** |  |  |  | **238.640** |

Using consistent units of N and mm, the vertical deflection of node 9 is:

**δ = (238.639610 × 10⁶) / (95.033178 × 200,000)**

**δ = 12.556 mm downward**

The calculated center deflection is below the allowable deflection of 25 mm.

The minimum cross-sectional area required based on center deflection can also be determined by rearranging the unit-load equation:

**A(deflection) = Σ(Fᵢ × nᵢ × Lᵢ) / (E × δ(allowable))**

**A(deflection) = (238.639610 × 10⁶) / (200,000 × 25)**

**A(deflection) = 47.728 mm²**

| Sizing Constraint | Minimum Required Area |
| :--- | ---: |
| Yielding | 90.000 mm² |
| Center Deflection | 47.728 mm² |

Since the yielding requirement requires a larger cross-sectional area than the deflection requirement, yielding governs the preliminary member sizing. Therefore, the initial diameter of 11 mm is retained.

##### Structural Mass

The Pratt truss consists of the following members:

| Member Group | Quantity | Individual Length (m) | Combined Length (m) |
| :--- | ---: | ---: | ---: |
| Lower Chord | 6 | 2.000 | 12.000 |
| Upper Chord | 4 | 2.000 | 8.000 |
| Vertical Members | 5 | 2.000 | 10.000 |
| Diagonals and End Posts | 6 | 2.828 | 16.971 |
| **Total** | **21** | | **46.971** |

The total length of all members in one truss is:

**L(total) = 15(2) + 6√(2² + 2²)**

**L(total) = 46.971 m**

The mass of an individual member is calculated using:

**m = ρAL**

Since all members initially have identical cross-sectional areas, the mass of one longitudinal truss is:

**m = ρA × L(total)**

**m = 7,850 × (95.033178 × 10⁻⁶) × 46.970563**

**m = 35.041 kg**

Since the bridge consists of two identical trusses:

**M = 2 × 35.04053**

**Total Structural Mass = 70.081 kg**

##### Incorporating Self-Weight

The weight of each member is calculated using:

**W = mg = ρALg**

To maintain the idealized two-force member model, half of each member's weight is applied as a downward force at each of its endpoints.

Using a gravitational acceleration of 9.81 m/s², the member weights are:

| Member Type | Length (m) | Member Weight (N) | Weight at Each Endpoint (N) |
| :--- | ---: | ---: | ---: |
| Horizontal and Vertical | 2.000 | 14.637 | 7.318 |
| Diagonal | 2.828 | 20.699 | 10.350 |

The total self-weight of one longitudinal truss is:

**W(total) = 35.04053 × 9.81 = 343.748 N**

**W(total) = 0.343748 kN**

The weight contributed by every member connected to a joint is added to the corresponding pedestrian load.

For example, node 5 is connected to one horizontal member and one diagonal member.

**W₅ = (14.637 + 20.699) / 2**

**W₅ = 17.668 N**

The total downward force applied at node 5 is therefore:

**P₅ = 1.25 + 0.017668 = 1.267668 kN**

The resulting joint loads are:

| Node | Pedestrian Load (kN) | Self-Weight (kN) | Total Downward Load (kN) |
| :--- | ---: | ---: | ---: |
| 0 | 0.000 | 0.021955 | 0.021955 |
| 1 | 0.000 | 0.032305 | 0.032305 |
| 2 | 0.000 | 0.032305 | 0.032305 |
| 3 | 0.000 | 0.035336 | 0.035336 |
| 4 | 0.000 | 0.035336 | 0.035336 |
| 5 | 1.250 | 0.017668 | 1.267668 |
| 6 | 1.250 | 0.017668 | 1.267668 |
| 7 | 2.500 | 0.021955 | 2.521955 |
| 8 | 2.500 | 0.032305 | 2.532305 |
| 9 | 2.500 | 0.042655 | 2.542655 |
| 10 | 2.500 | 0.032305 | 2.532305 |
| 11 | 2.500 | 0.021955 | 2.521955 |
| **Total** | **15.000** | **0.343748** | **15.343748** |

![Updated Pratt truss joint loads including member self-weight.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20092810.webp)

*Updated Pratt truss joint loads including member self-weight.*

The updated vertical reactions at both supports are:

**R₅ᵧ = R₆ᵧ = 15.343748 / 2 = 7.671874 kN**

The structural analysis was repeated using the combined pedestrian loads and member self-weight.

##### Updated Stress and Factor of Safety Analysis

![Pratt truss member-force distribution including pedestrian loading and member self-weight.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20092816.webp)

*Pratt truss member-force distribution including pedestrian loading and member self-weight.*

| Member Numbers | Quantity | Updated Axial Force (kN) | Normal Stress (MPa) |
| :--- | ---: | ---: | ---: |
| 0, 6, 9, 10 | 4 | 6.404206 | 67.389 |
| 1, 11 | 2 | −9.056915 | −95.303 |
| 2, 19 | 2 | −10.251120 | −107.869 |
| 3, 13 | 2 | −1.314610 | −13.833 |
| 4, 12 | 2 | 2.521955 | 26.538 |
| 5, 20 | 2 | 5.440359 | 57.247 |
| 7, 8 | 2 | 10.251120 | 107.869 |
| 14 | 1 | −0.021955 | −0.231 |
| 15, 16 | 2 | 1.813453 | 19.082 |
| 17, 18 | 2 | −11.533425 | −121.362 |

The updated maximum absolute axial force is 11.533 kN.

**σ(maximum) = 11,533.425 / 95.033178**

**σ(maximum) = 121.362 MPa**

The minimum factor of safety against yielding is:

**FS(minimum) = 250 / 121.362 = 2.060**

Since all members have identical cross-sectional areas and material properties, verifying the member experiencing the greatest absolute axial force also verifies that every remaining member satisfies the yielding requirement.

An interesting observation is that member 14, which was initially a zero-force member, experiences a small compressive force after self-weight is incorporated. This demonstrates the importance of considering self-weight when evaluating structural performance.

##### Updated Vertical Deflection

Since incorporating self-weight does not change the geometry of the truss, the virtual member-force coefficients remain unchanged.

The updated actual member forces are substituted into the unit-load equation.

| Member Numbers | Group Deflection Contribution (mm) |
| :--- | ---: |
| 0, 6, 9, 10 | 1.347783 |
| 1, 11 | 1.906053 |
| 2, 19 | 2.157377 |
| 3, 13 | 0.138332 |
| 4, 12 | 0.000000 |
| 5, 20 | 1.144939 |
| 7, 8 | 2.157377 |
| 14 | 0.000000 |
| 15, 16 | 0.381646 |
| 17, 18 | 3.640863 |
| **Total** | **12.874370** |

The updated vertical deflection at the center bottom joint is 12.874 mm.

To determine the maximum vertical deflection, the unit-load calculation was extended to the other joints using joint equilibrium. Due to symmetry, only one joint from each symmetrical pair needed to be investigated.

| Joint(s) | Downward Deflection (mm) |
| :--- | ---: |
| 5, 6 | 0.000 |
| 7, 11 | 6.890 |
| 8, 10 | 11.141 |
| 9 | 12.874 |
| 3, 4 | 6.625 |
| 1, 2 | 11.279 |
| 0 | 12.877 |

The maximum vertical deflection occurs at the center upper joint (node 0).

**Maximum Vertical Deflection = 12.877 mm**

##### Preliminary Pratt Truss Results

| Parameter | Value |
| :--- | ---: |
| Number of Members | 21 |
| Number of Joints | 12 |
| Truss Height | 2 m |
| Member Diameter | 11 mm |
| Member Cross-Sectional Area | 95.033 mm² |
| Total Member Length per Truss | 46.971 m |
| Maximum Tensile Force | 10.251 kN |
| Maximum Compressive Force | 11.533 kN |
| Maximum Normal Stress Magnitude | 121.362 MPa |
| Minimum Yielding Factor of Safety | 2.060 |
| Maximum Vertical Deflection | 12.877 mm |
| Total Structural Mass | 70.081 kg |

The preliminary Pratt truss satisfies the modeled factor of safety and vertical deflection requirements after accounting for member self-weight.

#### 5.1.5 Warren Truss Analysis

The second configuration investigated was a six-panel Warren truss with the same span, height, material, and primary panel length as the Pratt truss.

Unlike the Pratt configuration, the Warren truss utilizes repeating triangular sections without vertical members.

| Geometric Parameter | Value |
| :--- | :--- |
| Number of Joints | 13 |
| Number of Members | 23 |
| Number of Support Reaction Components | 3 |
| Horizontal Member Length | 2 m |
| Diagonal Member Length | 2.236 m |
| Diagonal Angle | 63.435° |

![Initial Warren truss geometry and equivalent pedestrian joint loads.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20091251.webp)

*Initial Warren truss geometry and equivalent pedestrian joint loads.*

![Handwritten external and virtual-load free-body diagrams for the Warren truss.]({{ site.baseurl }}/assets/images/IMG_6303.webp)

*Handwritten external and virtual-load free-body diagrams for the Warren truss.*

##### Support Reactions and Representative Joint Analysis

Since the loading conditions and support locations are identical to those of the Pratt truss, the support reactions are also identical.

**R₀ᵧ = R₆ᵧ = 7.50 kN**

**R₀ₓ = 0**

To check the simulation results, the following representative method-of-joints calculation was performed at joint 0.

The diagonal angle is calculated using the geometry of the truss:

**θ = arctan(2 / 1) = 63.435°**

Applying vertical equilibrium:

**ΣFᵧ = 0**

**7.50 − 1.25 + F(0–7)sin(63.435°) = 0**

**F(0–7) = −6.988 kN**

Applying horizontal equilibrium:

**ΣFₓ = 0**

**F(0–1) − 6.988cos(63.435°) = 0**

**F(0–1) = 3.125 kN**

Therefore, member 0–7 experiences compression, while member 0–1 experiences tension.

The remaining member forces were determined using the truss simulator.

##### Member Force Distribution

![Warren truss member-force distribution under pedestrian loading.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20091257.webp)

*Warren truss member-force distribution under pedestrian loading.*

| Member Number | Connecting Nodes | Length (m) | Axial Force (kN) | Loading Type |
| :--- | ---: | ---: | ---: | ---: |
| 0 | 0–1 | 2.000 | 3.125 | Tension |
| 1 | 1–2 | 2.000 | 8.125 | Tension |
| 2 | 2–3 | 2.000 | 10.625 | Tension |
| 3 | 3–4 | 2.000 | 10.625 | Tension |
| 4 | 4–5 | 2.000 | 8.125 | Tension |
| 5 | 5–6 | 2.000 | 3.125 | Tension |
| 6 | 7–8 | 2.000 | −6.250 | Compression |
| 7 | 8–9 | 2.000 | −10.000 | Compression |
| 8 | 9–10 | 2.000 | −11.250 | Compression |
| 9 | 10–11 | 2.000 | −10.000 | Compression |
| 10 | 11–12 | 2.000 | −6.250 | Compression |
| 11 | 0–7 | 2.236 | −6.988 | Compression |
| 12 | 7–1 | 2.236 | 6.988 | Tension |
| 13 | 1–8 | 2.236 | −4.193 | Compression |
| 14 | 8–2 | 2.236 | 4.193 | Tension |
| 15 | 2–9 | 2.236 | −1.398 | Compression |
| 16 | 9–3 | 2.236 | 1.398 | Tension |
| 17 | 3–10 | 2.236 | 1.398 | Tension |
| 18 | 10–4 | 2.236 | −1.398 | Compression |
| 19 | 4–11 | 2.236 | 4.193 | Tension |
| 20 | 11–5 | 2.236 | −4.193 | Compression |
| 21 | 5–12 | 2.236 | 6.988 | Tension |
| 22 | 12–6 | 2.236 | −6.988 | Compression |

Similar to the Pratt truss, the upper chord experiences compression and the lower chord experiences tension. However, the Warren truss distributes forces through alternating tensile and compressive diagonal members.

The largest absolute axial force is 11.250 kN, identical to that of the Pratt truss.

##### Preliminary Cross-Sectional Sizing

Since both configurations have identical maximum absolute member forces and material properties, the minimum uniform cross-sectional area required against yielding is also identical.

**A(minimum) = 11,250 / 125 = 90.00 mm²**

**d(minimum) = √(4 × 90 / π) = 10.705 mm**

Therefore, the same uniform member diameter of 11 mm was selected.

**A = 95.033 mm²**

**σ(maximum) = 118.380 MPa**

**FS(minimum) = 2.112**

##### Vertical Deflection Analysis

The vertical deflection of the Warren truss was determined using the same unit-load method described in the Pratt truss analysis.

A downward virtual unit load was applied at the center bottom joint (node 3), and the resulting virtual member-force coefficients were determined from equilibrium.

![Warren truss virtual-load analysis at the center bottom joint (node 3).]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20100601.webp)

*Warren truss virtual-load analysis at the center bottom joint (node 3).*

| Member Numbers | Quantity | Actual Force (kN) | Virtual Force Coefficient | Length (m) | Total FnL (kN·m) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 0, 5 | 2 | 3.125 | 0.250000 | 2.000 | 3.125 |
| 1, 4 | 2 | 8.125 | 0.750000 | 2.000 | 24.375 |
| 2, 3 | 2 | 10.625 | 1.250000 | 2.000 | 53.125 |
| 6, 10 | 2 | −6.250 | −0.500000 | 2.000 | 12.500 |
| 7, 9 | 2 | −10.000 | −1.000000 | 2.000 | 40.000 |
| 8 | 1 | −11.250 | −1.500000 | 2.000 | 33.750 |
| 11, 22 | 2 | −6.988 | −0.559017 | 2.236 | 17.469 |
| 12, 21 | 2 | 6.988 | 0.559017 | 2.236 | 17.469 |
| 13, 20 | 2 | −4.193 | −0.559017 | 2.236 | 10.482 |
| 14, 19 | 2 | 4.193 | 0.559017 | 2.236 | 10.482 |
| 15, 18 | 2 | −1.398 | −0.559017 | 2.236 | 3.494 |
| 16, 17 | 2 | 1.398 | 0.559017 | 2.236 | 3.494 |
| **Total** | **23** |  |  |  | **229.764** |

Using the unit-load equation:

**δ = (229.764412 × 10⁶) / (95.033178 × 200,000)**

**δ = 12.089 mm downward**

The minimum cross-sectional area required by the center deflection constraint is:

**A(deflection) = (229.764412 × 10⁶) / (200,000 × 25)**

**A(deflection) = 45.953 mm²**

| Sizing Constraint | Minimum Required Area |
| :--- | ---: |
| Yielding | 90.000 mm² |
| Center Deflection | 45.953 mm² |

As with the Pratt truss, yielding governs the preliminary member sizing. Therefore, the uniform member diameter of 11 mm is retained.

##### Structural Mass

| Member Group | Quantity | Individual Length (m) | Combined Length (m) |
| :--- | ---: | ---: | ---: |
| Lower Chord | 6 | 2.000 | 12.000 |
| Upper Chord | 5 | 2.000 | 10.000 |
| Diagonal Members | 12 | 2.236 | 26.833 |
| **Total** | **23** | | **48.833** |

The total length of all members in one Warren truss is:

**L(total) = 11(2) + 12√(1² + 2²)**

**L(total) = 48.833 m**

The mass of one longitudinal truss is:

**m = 7,850 × (95.033178 × 10⁻⁶) × 48.832816**

**m = 36.430 kg**

The total mass of both longitudinal trusses is:

**M = 2 × 36.42979**

**Total Structural Mass = 72.860 kg**

##### Incorporating Self-Weight

The self-weight of each member was incorporated into the applied joint loads using the same procedure as the Pratt truss analysis.

| Member Type | Length (m) | Member Weight (N) | Weight at Each Endpoint (N) |
| :--- | ---: | ---: | ---: |
| Horizontal | 2.000 | 14.637 | 7.318 |
| Diagonal | 2.236 | 16.364 | 8.182 |

The total self-weight of one longitudinal truss is:

**W(total) = 36.42979 × 9.81**

**W(total) = 357.376 N = 0.357376 kN**

The updated joint loads are:

| Node | Pedestrian Load (kN) | Self-Weight (kN) | Total Downward Load (kN) |
| :--- | ---: | ---: | ---: |
| 0 | 1.250 | 0.015501 | 1.265501 |
| 1 | 2.500 | 0.031001 | 2.531001 |
| 2 | 2.500 | 0.031001 | 2.531001 |
| 3 | 2.500 | 0.031001 | 2.531001 |
| 4 | 2.500 | 0.031001 | 2.531001 |
| 5 | 2.500 | 0.031001 | 2.531001 |
| 6 | 1.250 | 0.015501 | 1.265501 |
| 7 | 0.000 | 0.023683 | 0.023683 |
| 8 | 0.000 | 0.031001 | 0.031001 |
| 9 | 0.000 | 0.031001 | 0.031001 |
| 10 | 0.000 | 0.031001 | 0.031001 |
| 11 | 0.000 | 0.031001 | 0.031001 |
| 12 | 0.000 | 0.023683 | 0.023683 |
| **Total** | **15.000** | **0.357376** | **15.357376** |

![Updated Warren truss joint loads including member self-weight.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20100823.webp)

*Updated Warren truss joint loads including member self-weight.*

The updated vertical support reactions are:

**R₀ᵧ = R₆ᵧ = 15.357376 / 2**

**R₀ᵧ = R₆ᵧ = 7.678688 kN**

The structural analysis was repeated using the updated joint loads.

##### Updated Stress and Factor of Safety Analysis

![Warren truss member-force distribution including pedestrian loading and member self-weight.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20100827.webp)

*Warren truss member-force distribution including pedestrian loading and member self-weight.*

| Member Numbers | Quantity | Updated Axial Force (kN) | Normal Stress (MPa) |
| :--- | ---: | ---: | ---: |
| 0, 5 | 2 | 3.206594 | 33.742 |
| 1, 4 | 2 | 8.330598 | 87.660 |
| 2, 3 | 2 | 10.892600 | 114.619 |
| 6, 10 | 2 | −6.401346 | −67.359 |
| 7, 9 | 2 | −10.244349 | −107.798 |
| 8 | 1 | −11.525351 | −121.277 |
| 11, 22 | 2 | −7.170162 | −75.449 |
| 12, 21 | 2 | 7.143684 | 75.170 |
| 13, 20 | 2 | −4.313938 | −45.394 |
| 14, 19 | 2 | 4.279278 | 45.029 |
| 15, 18 | 2 | −1.449533 | −15.253 |
| 16, 17 | 2 | 1.414873 | 14.888 |

The updated maximum normal stress is:

**σ(maximum) = 11,525.351 / 95.033178**

**σ(maximum) = 121.277 MPa**

The minimum factor of safety against yielding is therefore:

**FS(minimum) = 250 / 121.277**

**FS(minimum) = 2.061**

##### Updated Vertical Deflection

The updated member forces were combined with the previously calculated virtual member-force coefficients.

| Member Numbers | Group Deflection Contribution (mm) |
| :--- | ---: |
| 0, 5 | 0.168709 |
| 1, 4 | 1.314898 |
| 2, 3 | 2.865473 |
| 6, 10 | 0.673591 |
| 7, 9 | 2.155952 |
| 8 | 1.819157 |
| 11, 22 | 0.943113 |
| 12, 21 | 0.939630 |
| 13, 20 | 0.567425 |
| 14, 19 | 0.562866 |
| 15, 18 | 0.190661 |
| 16, 17 | 0.186102 |
| **Total** | **12.387579** |

The updated vertical deflection at the center bottom joint is 12.388 mm.

The unit-load calculation was extended to the remaining joints to determine the maximum vertical deflection.

| Joint(s) | Downward Deflection (mm) |
| :--- | ---: |
| 0, 6 | 0.000 |
| 1, 5 | 6.432 |
| 2, 4 | 10.831 |
| 3 | 12.388 |
| 7, 12 | 3.302 |
| 8, 11 | 8.853 |
| 9, 10 | 11.898 |

The maximum vertical deflection occurs at the center bottom joint (node 3).

**Maximum Vertical Deflection = 12.388 mm**

##### Preliminary Warren Truss Results

| Parameter | Value |
| :--- | ---: |
| Number of Members | 23 |
| Number of Joints | 13 |
| Truss Height | 2 m |
| Member Diameter | 11 mm |
| Member Cross-Sectional Area | 95.033 mm² |
| Total Member Length per Truss | 48.833 m |
| Maximum Tensile Force | 10.893 kN |
| Maximum Compressive Force | 11.525 kN |
| Maximum Normal Stress Magnitude | 121.277 MPa |
| Minimum Yielding Factor of Safety | 2.061 |
| Maximum Vertical Deflection | 12.388 mm |
| Total Structural Mass | 72.860 kg |

The preliminary Warren truss satisfies the modeled factor of safety and vertical deflection requirements after accounting for member self-weight.

#### 5.1.6 Configuration Comparison and Selection

After completing the structural analysis of both configurations, their performance was compared to determine which design provides a more efficient starting point for further optimization.

All results presented below account for member self-weight.

| Parameter | Pratt Truss | Warren Truss |
| :--- | ---: | ---: |
| Span (m) | 12 | 12 |
| Height (m) | 2 | 2 |
| Number of Primary Panels | 6 | 6 |
| Number of Joints | 12 | 13 |
| Number of Members | 21 | 23 |
| Total Member Length per Truss (m) | 46.971 | 48.833 |
| Member Diameter (mm) | 11 | 11 |
| Cross-Sectional Area (mm²) | 95.033 | 95.033 |
| Maximum Tensile Force (kN) | 10.251 | 10.893 |
| Maximum Compressive Force (kN) | 11.533 | 11.525 |
| Maximum Normal Stress Magnitude (MPa) | 121.362 | 121.277 |
| Minimum Yielding Factor of Safety | 2.060 | 2.061 |
| Maximum Vertical Deflection (mm) | 12.877 | 12.388 |
| Self-Weight per Truss (kN) | 0.344 | 0.357 |
| **Total Structural Mass (kg)** | **70.081** | **72.860** |

Both configurations satisfy the specified factor of safety against yielding and maximum vertical deflection requirements within the analytical model.

The Warren truss experiences slightly less vertical deflection than the Pratt truss, indicating that it is slightly stiffer under the specified loading conditions. However, both configurations remain well below the maximum allowable deflection of 25 mm.

The minimum factors of safety against yielding are nearly identical, meaning that neither configuration provides a significant advantage in terms of resistance to axial yielding.

Since both configurations require the same uniform cross-sectional dimensions, their difference in structural mass is attributed to their total member lengths. Despite having shorter diagonal members and no vertical members, the Warren truss requires a greater total length of material due to its larger number of diagonal members.

The Pratt truss achieves a total structural mass of 70.081 kg, compared with 72.860 kg for the Warren truss.

The percentage reduction in mass obtained by selecting the Pratt truss is:

**Mass Reduction = ((72.860 − 70.081) / 72.860) × 100**

**Mass Reduction = 3.81%**

Since minimizing structural mass is the primary objective of this project, the Pratt truss was selected for further optimization.

The next stage of the design process will investigate the effect of increasing the truss height from 2 m to 3 m. Although increasing the height requires longer vertical and diagonal members, it may reduce internal axial forces sufficiently to allow smaller cross-sectional dimensions and ultimately reduce structural mass.

The Pratt truss represents the lighter configuration among the two preliminary designs investigated using uniform member dimensions. This analysis is limited to axial yielding and elastic deformation and does not account for instability or connection failure. The calculated structural mass includes only the two longitudinal trusses.

### 5.2 Geometric Optimization

After selecting the Pratt truss as the more efficient initial configuration, the next stage of the design process involves optimizing its geometry. Two geometric variables will be investigated: truss height and number of panels.

Changing the height of the truss affects the angles and lengths of the diagonal members, as well as the internal forces required to maintain equilibrium. Similarly, changing the number of panels affects the distribution of external loads, the number of members, and the total length of material required.

Throughout this stage, the bridge span, total pedestrian load, material properties, and cross-sectional geometry will remain constant. The uniform member diameter will be adjusted for each design to satisfy the factor of safety and vertical deflection requirements.

#### 5.2.1 Effect of Truss Height

The initial Pratt truss has a height of 2 m, which represents the minimum allowable height. To investigate whether increasing the height improves structural efficiency, a second configuration with a height of 3 m was analyzed.

The number of panels remains constant at six, and each panel maintains a length of 2 m.

| Parameter | Original Design | Increased Height Design |
| :--- | ---: | ---: |
| Span (m) | 12 | 12 |
| Height (m) | 2 | 3 |
| Number of Panels | 6 | 6 |
| Panel Length (m) | 2 | 2 |
| Number of Members | 21 | 21 |
| Number of Joints | 12 | 12 |
| Diagonal Member Length (m) | 2.828 | 3.606 |
| Diagonal Member Angle | 45.000° | 56.310° |

For the increased-height design, the diagonal member length is:

**L(diagonal) = √(2² + 3²) = 3.606 m**

The corresponding diagonal angle is:

**θ = arctan(3 / 2) = 56.310°**

##### Effect on Internal Member Forces

Increasing the height changes the angle at which the diagonal members transfer forces throughout the truss.

For example, consider the diagonal member connected to the left support. Before accounting for self-weight, the vertical support reaction is 7.50 kN, while the downward pedestrian load at the support is 1.25 kN.

Applying vertical equilibrium:

**ΣFᵧ = 0**

**7.50 − 1.25 + F(diagonal)sin(θ) = 0**

Rearranging:

**F(diagonal) = −6.25 / sin(θ)**

For the original 2 m high truss:

**F(diagonal) = −6.25 / sin(45°) = −8.839 kN**

For the increased-height 3 m truss:

**F(diagonal) = −6.25 / sin(56.310°) = −7.512 kN**

Applying horizontal equilibrium at the same joint:

**F(bottom chord) = −F(diagonal)cos(θ)**

For the original truss:

**F(bottom chord) = 8.839cos(45°) = 6.250 kN**

For the increased-height truss:

**F(bottom chord) = 7.512cos(56.310°) = 4.167 kN**

Increasing the truss height therefore reduces both the compressive force in the end diagonal and the tensile force in the connected bottom chord member.

The remaining member forces were calculated using the same joint-equilibrium method established in the preliminary configuration analysis.

##### Cross-Sectional Sizing

The largest absolute axial member force under pedestrian loading for the 3 m high truss is:

**F(maximum) = 7.512 kN**

Using the previously established allowable normal stress of 125 MPa:

**A(minimum) = F(maximum) / σ(allowable)**

**A(minimum) = 7,511.565 / 125 = 60.093 mm²**

For a solid circular cross section:

**d(minimum) = √(4A / π)**

**d(minimum) = √(4 × 60.093 / π) = 8.747 mm**

Rounding up to the nearest whole millimeter:

**Selected Diameter = 9 mm**

The corresponding cross-sectional area is:

**A = π(9²) / 4 = 63.617 mm²**

The original 2 m high truss required an 11 mm member diameter. Increasing the height to 3 m allows the diameter to be reduced to 9 mm.

##### Structural Mass

The increased-height Pratt truss contains ten horizontal members, five vertical members, and six diagonal members.

| Member Group | Quantity | Individual Length (m) | Combined Length (m) |
| :--- | ---: | ---: | ---: |
| Lower Chord | 6 | 2.000 | 12.000 |
| Upper Chord | 4 | 2.000 | 8.000 |
| Verticals | 5 | 3.000 | 15.000 |
| Diagonals and End Posts | 6 | 3.606 | 21.633 |
| **Total** | **21** | | **56.633** |

The total length of all members in one longitudinal truss is:

**L(total) = 10(2) + 5(3) + 6√(2² + 3²)**

**L(total) = 56.633 m**

The total mass of both longitudinal trusses is:

**M = 2ρA × L(total)**

**M = 2 × 7,850 × (63.617251 × 10⁻⁶) × 56.633308**

**M = 56.565 kg**

Although increasing the height increases the total length of material required, the reduction in cross-sectional area results in a lower overall structural mass.

##### Structural Verification

The self-weight of the members was recalculated using the new geometry and the 9 mm diameter before being incorporated into the joint loads. The self-weight of one longitudinal truss is:

**W = (56.565 / 2) × 9.81 = 277.450 N**

**W = 0.277450 kN**

The following combined loads were used in the corrected equilibrium calculation:

| Node | Pedestrian Load (kN) | Self-Weight (kN) | Total Downward Load (kN) |
| :--- | ---: | ---: | ---: |
| 0 | 0.000 | 0.017147 | 0.017147 |
| 1 | 0.000 | 0.025979 | 0.025979 |
| 2 | 0.000 | 0.025979 | 0.025979 |
| 3 | 0.000 | 0.029912 | 0.029912 |
| 4 | 0.000 | 0.029912 | 0.029912 |
| 5 | 1.250 | 0.013731 | 1.263731 |
| 6 | 1.250 | 0.013731 | 1.263731 |
| 7 | 2.500 | 0.017147 | 2.517147 |
| 8 | 2.500 | 0.025979 | 2.525979 |
| 9 | 2.500 | 0.034811 | 2.534811 |
| 10 | 2.500 | 0.025979 | 2.525979 |
| 11 | 2.500 | 0.017147 | 2.517147 |
| **Total** | **15.000** | **0.277450** | **15.277450** |

The corrected vertical support reactions are 7.638725 kN each. Including member self-weight, the maximum absolute axial force increases to 7.662 kN.

The maximum normal stress magnitude is:

**σ(maximum) = 7,661.790 / 63.617251**

**σ(maximum) = 120.436 MPa**

The minimum factor of safety against yielding is:

**FS(minimum) = 250 / 120.436 = 2.076**

The vertical displacement was determined using the unit-load method.

**δ = Σ(Fᵢ × nᵢ × Lᵢ) / (AE)**

![Six-panel, 3 m high Pratt truss with a virtual unit load at the center bottom joint (node 9).]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20101706.webp)

*Six-panel, 3 m high Pratt truss with a virtual unit load at the center bottom joint (node 9).*

For the bottom center joint shown above, the calculated displacement including self-weight is 11.153 mm. Extending the equilibrium calculation to the center upper joint (node 0) gives the maximum displacement. The corresponding sum of member contributions is:

**Σ(Fᵢ × nᵢ × Lᵢ) = 141.961 kN·m**

Therefore:

**δ(maximum) = (141.960514 × 10⁶) / (63.617251 × 200,000)**

**δ(maximum) = 11.157 mm**

Both the factor of safety against yielding and the vertical deflection requirements are satisfied.

##### Height Comparison

| Parameter | 2 m Height | 3 m Height |
| :--- | ---: | ---: |
| Number of Panels | 6 | 6 |
| Total Member Length per Truss (m) | 46.971 | 56.633 |
| Uniform Member Diameter (mm) | 11 | 9 |
| Cross-Sectional Area (mm²) | 95.033 | 63.617 |
| Maximum Absolute Axial Force (kN) | 11.533 | 7.662 |
| Maximum Normal Stress Magnitude (MPa) | 121.362 | 120.436 |
| Minimum Yielding Factor of Safety | 2.060 | 2.076 |
| Maximum Vertical Deflection (mm) | 12.877 | 11.157 |
| **Total Structural Mass (kg)** | **70.081** | **56.565** |

The percentage reduction in structural mass achieved by increasing the height is:

**Mass Reduction = ((70.081 − 56.565) / 70.081) × 100**

**Mass Reduction = 19.29%**

Increasing the truss height results in longer vertical and diagonal members. However, the improved force distribution reduces the cross-sectional area required to satisfy the factor of safety requirement.

The reduction in cross-sectional area outweighs the increase in total member length, resulting in a lighter structure.

The increased-height configuration also experiences less vertical deflection despite its smaller member diameter.

Therefore, a height of 3 m was selected for the remaining geometric optimization.

#### 5.2.2 Effect of Number of Panels

After selecting a truss height of 3 m, the effect of changing the number of panels was investigated.

Three configurations were compared: four panels, six panels, and eight panels. The bridge span and truss height remain constant for all three configurations.

Increasing the number of panels creates shorter horizontal members but requires additional vertical and diagonal members. Reducing the number of panels decreases the number of members but increases their individual lengths.

The objective is to determine which arrangement provides the lowest structural mass while maintaining the required factor of safety against yielding and maximum allowable deflection.

##### Geometry and Loading Conditions

The panel length is determined by dividing the bridge span by the number of panels.

**b = 12 / p**

where p is the number of panels.

Since the distributed pedestrian load acting on one longitudinal truss remains 1.25 kN/m, the equivalent joint loads must be recalculated for each configuration.

**P(interior) = 1.25b**

**P(end) = 1.25b / 2**

| Parameter | Four Panels | Six Panels | Eight Panels |
| :--- | ---: | ---: | ---: |
| Span (m) | 12 | 12 | 12 |
| Height (m) | 3 | 3 | 3 |
| Panel Length (m) | 3.000 | 2.000 | 1.500 |
| Number of Joints | 8 | 12 | 16 |
| Number of Members | 13 | 21 | 29 |
| Interior Joint Load (kN) | 3.750 | 2.500 | 1.875 |
| End Joint Load (kN) | 1.875 | 1.250 | 0.9375 |
| Total Pedestrian Load (kN) | 15 | 15 | 15 |

The same pin and roller support conditions were maintained for all three configurations.

![Handwritten free-body diagrams of the six-panel, four-panel, and eight-panel Pratt trusses at a height of 3 m under pedestrian loading.]({{ site.baseurl }}/assets/images/IMG_6302.webp)

*Handwritten free-body diagrams of the six-panel, four-panel, and eight-panel Pratt trusses at a height of 3 m under pedestrian loading.*

##### Four-Panel Pratt Truss

The four-panel configuration consists of four lower chord members, two upper chord members, three vertical members, and four diagonal members.

The diagonal member length is:

**L(diagonal) = √(3² + 3²) = 4.243 m**

The total member length of one longitudinal truss is:

**L(total) = 6(3) + 3(3) + 4√(3² + 3²)**

**L(total) = 43.971 m**

Under pedestrian loading, the maximum absolute member force is 7.955 kN.

The minimum required cross-sectional area is:

**A(minimum) = 7,954.951 / 125 = 63.640 mm²**

The minimum diameter is:

**d(minimum) = √(4 × 63.640 / π)**

**d(minimum) = 9.002 mm**

Although this value is very close to 9 mm, rounding down would result in a factor of safety below 2.0. Therefore, following the same whole-millimeter sizing convention as the previous configurations:

**Selected Diameter = 10 mm**

**A = π(10²) / 4 = 78.540 mm²**

The total mass of both longitudinal trusses is:

**M = 2 × 7,850 × (78.539816 × 10⁻⁶) × 43.970563**

**M = 54.219 kg**

After accounting for member self-weight, the maximum absolute member force increases to 8.112 kN.

![Four-panel Pratt truss with a height of 3 m under combined pedestrian loading and member self-weight.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20102130.webp)

*Four-panel Pratt truss with a height of 3 m under combined pedestrian loading and member self-weight.*

The maximum normal stress magnitude is:

**σ(maximum) = 8,112.027 / 78.539816**

**σ(maximum) = 103.286 MPa**

The minimum factor of safety against yielding is:

**FS(minimum) = 250 / 103.286 = 2.420**

Using the unit-load method, the maximum vertical deflection is:

**δ(maximum) = (145.326648 × 10⁶) / (78.539816 × 200,000)**

**δ(maximum) = 9.252 mm**

The four-panel configuration satisfies both modeled structural requirements. The virtual-load screenshot and detailed displacement calculation for this design are presented in Section 5.4.5.

##### Eight-Panel Pratt Truss

The eight-panel configuration consists of eight lower chord members, six upper chord members, seven vertical members, and eight diagonal members.

The diagonal member length is:

**L(diagonal) = √(1.5² + 3²) = 3.354 m**

The total member length of one longitudinal truss is:

**L(total) = 14(1.5) + 7(3) + 8√(1.5² + 3²)**

**L(total) = 68.833 m**

Under pedestrian loading, the maximum absolute member force is 7.500 kN.

The minimum cross-sectional area required is:

**A(minimum) = 7,500 / 125 = 60.000 mm²**

The minimum diameter is:

**d(minimum) = √(4 × 60 / π) = 8.740 mm**

Rounding up to the nearest whole millimeter:

**Selected Diameter = 9 mm**

**A = 63.617 mm²**

The total mass of both longitudinal trusses is:

**M = 2 × 7,850 × (63.617251 × 10⁻⁶) × 68.832816**

**M = 68.750 kg**

After accounting for member self-weight, the maximum absolute member force increases to 7.681 kN.

![Eight-panel Pratt truss with a height of 3 m under combined pedestrian loading and member self-weight.]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20102838.webp)

*Eight-panel Pratt truss with a height of 3 m under combined pedestrian loading and member self-weight.*

The maximum normal stress magnitude is:

**σ(maximum) = 7,681.468 / 63.617251**

**σ(maximum) = 120.745 MPa**

The minimum factor of safety against yielding is:

**FS(minimum) = 250 / 120.745 = 2.070**

![Eight-panel Pratt truss virtual-load analysis at the center bottom joint (node 4).]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20102904.webp)

*Eight-panel Pratt truss virtual-load analysis at the center bottom joint (node 4).*

The center bottom joint shown in the virtual-load simulation has a calculated displacement of 12.091 mm. The center upper joint (node 12) gives the slightly larger maximum displacement when the virtual equilibrium calculation is extended to that joint.

**δ(maximum) = (153.889023 × 10⁶) / (63.617251 × 200,000)**

**δ(maximum) = 12.095 mm**

The eight-panel configuration also satisfies both modeled structural requirements.

##### Panel Count Comparison

The structural performance of all three configurations was compared after accounting for member self-weight.

| Parameter | Four Panels | Six Panels | Eight Panels |
| :--- | ---: | ---: | ---: |
| Truss Height (m) | 3 | 3 | 3 |
| Panel Length (m) | 3.000 | 2.000 | 1.500 |
| Number of Members | 13 | 21 | 29 |
| Number of Joints | 8 | 12 | 16 |
| Total Member Length per Truss (m) | 43.971 | 56.633 | 68.833 |
| Maximum Axial Force Without Self-Weight (kN) | 7.955 | 7.512 | 7.500 |
| Minimum Area Based on Yielding (mm²) | 63.640 | 60.093 | 60.000 |
| Minimum Area Based on Deflection Before Self-Weight (mm²) | 28.478 | 27.801 | 30.015 |
| Uniform Member Diameter (mm) | 10 | 9 | 9 |
| Cross-Sectional Area (mm²) | 78.540 | 63.617 | 63.617 |
| Maximum Axial Force Including Self-Weight (kN) | 8.112 | 7.662 | 7.681 |
| Maximum Normal Stress Magnitude (MPa) | 103.286 | 120.436 | 120.745 |
| Minimum Yielding Factor of Safety | 2.420 | 2.076 | 2.070 |
| Maximum Vertical Deflection (mm) | 9.252 | 11.157 | 12.095 |
| Self-Weight per Truss (kN) | 0.266 | 0.277 | 0.337 |
| **Total Structural Mass (kg)** | **54.219** | **56.565** | **68.750** |

All three configurations satisfy the required factor of safety against yielding of 2.0 and the maximum allowable vertical deflection of 25 mm.

The four-panel configuration requires a larger member diameter than the six-panel and eight-panel configurations. However, it contains significantly fewer members and requires a smaller total length of material.

Despite having longer individual members, the four-panel configuration achieves the lowest total structural mass.

The percentage reduction in mass relative to the six-panel configuration is:

**Mass Reduction = ((56.565 − 54.219) / 56.565) × 100**

**Mass Reduction = 4.15%**

Additionally, the four-panel configuration has the lowest maximum vertical deflection and the highest minimum factor of safety against yielding among the three sized configurations.

Therefore, the four-panel Pratt truss with a height of 3 m was selected as the final geometry.

#### 5.2.3 Geometric Optimization Summary

| Design Iteration | Truss Height (m) | Number of Panels | Member Diameter (mm) | Total Mass (kg) |
| :--- | ---: | ---: | ---: | ---: |
| Initial Pratt Truss | 2 | 6 | 11 | 70.081 |
| Increased Height | 3 | 6 | 9 | 56.565 |
| Reduced Panel Count | 3 | 4 | 10 | 54.219 |
| Increased Panel Count | 3 | 8 | 9 | 68.750 |

The overall reduction in structural mass achieved through geometric optimization is:

**Mass Reduction = ((70.081 − 54.219) / 70.081) × 100**

**Mass Reduction = 22.63%**

This analysis demonstrates that reducing the internal forces and reducing the total length of material are both important considerations when designing a lightweight structure.

Although increasing the number of panels can improve force distribution, it does not necessarily produce a lighter structure. The additional members may increase the total structural mass more than the reduction in individual member forces can compensate for.

The four-panel, 3 m high Pratt truss provides the most efficient combination of member count, cross-sectional dimensions, structural mass, and vertical deflection among the geometries investigated.

### 5.3 Material Selection

The initial structural analysis was performed using representative properties of structural steel. However, aluminum is another potential material for lightweight structural applications.

To evaluate the advantages and disadvantages of both materials, their densities, yield strengths, and Young's moduli were compared.

| Material Property | A36 Structural Steel | 6061-T6 Aluminum |
| :--- | ---: | ---: |
| Density (kg/m³) | 7,850 | 2,700 |
| Yield Strength (MPa) | 250 | 276 |
| Young's Modulus (GPa) | 200 | 68.9 |
| Allowable Normal Stress at FS = 2 (MPa) | 125 | 138 |

These values are representative material properties used for the preliminary comparison, rather than guaranteed design allowables for every product or connection.

#### 5.3.1 Density Comparison

The mass of an individual member is determined using:

**m = ρAL**

For members with identical dimensions, the ratio of their masses is equal to the ratio of their densities.

**m(aluminum) / m(steel) = ρ(aluminum) / ρ(steel)**

**m(aluminum) / m(steel) = 2,700 / 7,850 = 0.344**

Therefore, an aluminum member would have approximately 34.4% of the mass of an equivalent steel member with identical dimensions.

This represents a potential mass reduction of 65.6%, making aluminum an attractive option for lightweight structural applications.

#### 5.3.2 Yield Strength Comparison

The allowable normal stress is determined using the yield strength of the material and the required factor of safety.

For steel:

**σ(allowable) = 250 / 2 = 125 MPa**

For aluminum:

**σ(allowable) = 276 / 2 = 138 MPa**

The selected aluminum alloy has a slightly higher representative yield strength than the structural steel considered.

Since the minimum cross-sectional area required against yielding is:

**A(minimum) = F / σ(allowable)**

Aluminum has the potential to satisfy the yielding requirement using a slightly smaller cross-sectional area for the same axial force.

#### 5.3.3 Stiffness Comparison

Although aluminum provides significant advantages in terms of density and yield strength relative to its weight, it has a considerably lower Young's modulus.

The axial deformation of a member is determined using:

**ΔL = FL / (AE)**

For members experiencing identical axial forces and having identical dimensions:

**ΔL(aluminum) / ΔL(steel) = E(steel) / E(aluminum)**

**ΔL(aluminum) / ΔL(steel) = 200 / 68.9 = 2.903**

An aluminum member would therefore experience approximately 2.9 times the axial deformation of an equivalent steel member under identical loading conditions.

To achieve the same axial stiffness, an aluminum member would require approximately 2.9 times the cross-sectional area of the equivalent steel member.

The corresponding mass ratio for members with equal axial stiffness is approximately:

**m(aluminum) / m(steel) = (2,700 / 7,850) × (200 / 68.9)**

**m(aluminum) / m(steel) = 0.998**

This indicates that steel and aluminum have very similar axial stiffness-to-weight ratios, despite their significantly different densities and Young's moduli.

#### 5.3.4 Final Material Selection

Aluminum provides significant potential advantages in terms of structural mass and resistance to yielding relative to its weight. However, its lower Young's modulus means that deformation must be carefully considered when determining appropriate member dimensions.

Steel was retained as the material for the final design due to its higher stiffness for a given cross-sectional area and its established performance throughout the geometric optimization process.

This selection allows the effects of geometric optimization to be evaluated without introducing additional changes in material properties and member dimensions.

Although aluminum may provide opportunities for further mass reduction, a complete material-specific sizing and deflection analysis would be required to determine whether an aluminum design could outperform the optimized steel design. Steel is therefore the material retained for this project, rather than a proven globally optimal material.

### 5.4 Final Design and Structural Verification

The final configuration selected through the design process is a four-panel Pratt truss with a span of 12 m and a height of 3 m.

The bridge consists of two identical longitudinal trusses separated by a 2 m wide pedestrian deck. Each longitudinal truss contains 13 members and eight joints.

All members are assigned solid circular steel cross sections with a uniform diameter of 10 mm.

#### 5.4.1 Final Design Specifications

| Design Parameter | Final Value |
| :--- | :--- |
| Truss Configuration | Pratt |
| Bridge Span | 12 m |
| Bridge Width | 2 m |
| Truss Height | 3 m |
| Number of Panels | 4 |
| Panel Length | 3 m |
| Number of Longitudinal Trusses | 2 |
| Members per Truss | 13 |
| Joints per Truss | 8 |
| Material | Structural Steel |
| Cross-Sectional Geometry | Solid Circular |
| Member Diameter | 10 mm |
| Cross-Sectional Area | 78.540 mm² |
| Young's Modulus | 200 GPa |
| Yield Strength | 250 MPa |
| Material Density | 7,850 kg/m³ |
| Total Pedestrian Load | 30 kN |

#### 5.4.2 Final Geometry

The following joint coordinates define the geometry of one longitudinal truss.

| Node | x-Coordinate (m) | y-Coordinate (m) |
| :--- | ---: | ---: |
| 0 | −6.0 | 0.0 |
| 1 | −3.0 | 0.0 |
| 2 | 0.0 | 0.0 |
| 3 | 3.0 | 0.0 |
| 4 | 6.0 | 0.0 |
| 5 | −3.0 | 3.0 |
| 6 | 0.0 | 3.0 |
| 7 | 3.0 | 3.0 |

Node 0 is assigned a pin support, while node 4 is assigned a roller support that allows horizontal displacement.

#### 5.4.3 Final Loading Conditions

For the four-panel configuration, the equivalent concentrated pedestrian loads are 3.750 kN at each interior bottom joint and 1.875 kN at each end joint.

The self-weight of each member is calculated using:

**W = ρALg**

For horizontal and vertical members:

**W = 7,850 × (78.539816 × 10⁻⁶) × 3 × 9.81**

**W = 18.145 N**

For diagonal members:

**W = 7,850 × (78.539816 × 10⁻⁶) × 4.242641 × 9.81**

**W = 25.660 N**

Half of each member's weight is applied to each of its endpoints.

The resulting combined joint loads are:

| Node | Pedestrian Load (kN) | Self-Weight (kN) | Total Downward Load (kN) |
| :--- | ---: | ---: | ---: |
| 0 | 1.875 | 0.021903 | 1.896903 |
| 1 | 3.750 | 0.027217 | 3.777217 |
| 2 | 3.750 | 0.052878 | 3.802878 |
| 3 | 3.750 | 0.027217 | 3.777217 |
| 4 | 1.875 | 0.021903 | 1.896903 |
| 5 | 0.000 | 0.043805 | 0.043805 |
| 6 | 0.000 | 0.027217 | 0.027217 |
| 7 | 0.000 | 0.043805 | 0.043805 |
| **Total** | **15.000** | **0.265944** | **15.265944** |

The total downward force acting on one longitudinal truss is:

**P(total) = 15 + 0.265944 = 15.265944 kN**

Due to the symmetry of the loading and support locations:

**R₀ᵧ = R₄ᵧ = 15.265944 / 2**

**R₀ᵧ = R₄ᵧ = 7.632972 kN**

Since no external horizontal forces are applied:

**R₀ₓ = 0**

![Handwritten final dimensioned side view and external free-body diagram including pedestrian loading and member self-weight.]({{ site.baseurl }}/assets/images/IMG_6304.webp)

*Handwritten final dimensioned side view and external free-body diagram including pedestrian loading and member self-weight.*

#### 5.4.4 Final Member Force and Stress Analysis

The internal axial forces were calculated under the combined pedestrian and self-weight loading conditions. The four-panel actual-load simulation is presented in Section 5.2.2.

The normal stress and factor of safety against yielding for each member were determined using:

**σ = F / A**

**FS = σ(yield) / |σ|**

The mass of each member was determined using:

**m = ρAL**

| Member | Length (m) | Axial Force (kN) | Normal Stress (MPa) | Yielding Factor of Safety | Member Mass (kg) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 0–1 | 3.000 | 5.736 | 73.034 | 3.423 | 1.850 |
| 1–2 | 3.000 | 5.736 | 73.034 | 3.423 | 1.850 |
| 2–3 | 3.000 | 5.736 | 73.034 | 3.423 | 1.850 |
| 3–4 | 3.000 | 5.736 | 73.034 | 3.423 | 1.850 |
| 5–6 | 3.000 | −7.651 | −97.417 | 2.566 | 1.850 |
| 6–7 | 3.000 | −7.651 | −97.417 | 2.566 | 1.850 |
| 0–5 | 4.243 | −8.112 | −103.286 | 2.420 | 2.616 |
| 4–7 | 4.243 | −8.112 | −103.286 | 2.420 | 2.616 |
| 1–5 | 3.000 | 3.777 | 48.093 | 5.198 | 1.850 |
| 2–6 | 3.000 | −0.027 | −0.347 | 721.421 | 1.850 |
| 3–7 | 3.000 | 3.777 | 48.093 | 5.198 | 1.850 |
| 2–5 | 4.243 | 2.708 | 34.483 | 7.250 | 2.616 |
| 2–7 | 4.243 | 2.708 | 34.483 | 7.250 | 2.616 |

Positive axial forces and normal stresses indicate tension, while negative values indicate compression. Calculations were performed using unrounded member forces and lengths.

The largest tensile force occurs in the lower chord members.

**F(tension, maximum) = 5.736 kN**

The largest compressive force occurs in the two end diagonal members.

**F(compression, maximum) = 8.112 kN**

The maximum normal stress magnitude is:

**σ(maximum) = 103.286 MPa**

The corresponding minimum factor of safety against yielding is:

**FS(minimum) = 250 / 103.286**

**FS(minimum) = 2.420**

Since the minimum factor of safety exceeds 2.0, every member satisfies the axial yielding requirement under the modeled loading conditions.

#### 5.4.5 Final Vertical Deflection Analysis

The vertical displacements of the final truss were determined using the unit-load method established earlier in the project.

The virtual-load simulation below applies a downward unit load at the center bottom joint, node 2, with all actual loads removed.

![Final four-panel Pratt truss virtual-load simulation at the center bottom joint (node 2).]({{ site.baseurl }}/assets/images/Screenshot%202026-12-09%20102208.webp)

*Final four-panel Pratt truss virtual-load simulation at the center bottom joint (node 2).*

The calculated bottom-center displacement under combined actual loading is:

**δ₂ = (145.244997 × 10⁶) / (78.539816 × 200,000) = 9.247 mm**

The maximum vertical displacement occurs at the center upper joint, node 6. A separate virtual equilibrium calculation for a unit load at node 6 has the same virtual member forces as the bottom-center case except for the central vertical member, which experiences a virtual compressive force of magnitude one.

The virtual member-force coefficients were then combined with the actual member forces under pedestrian and self-weight loading.

**δ = Σ(Fᵢ × nᵢ × Lᵢ) / (AE)**

Due to the symmetry of the truss, members experiencing identical forces can be grouped together.

| Member Group | Quantity | Actual Force (kN) | Virtual Force Coefficient | Length (m) | Combined Deflection Contribution (mm) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Lower Chord | 4 | 5.736070 | 0.500000 | 3.000 | 2.191 |
| Upper Chord | 2 | −7.651117 | −1.000000 | 3.000 | 2.923 |
| End Diagonals | 2 | −8.112027 | −0.707107 | 4.243 | 3.099 |
| Outer Verticals | 2 | 3.777217 | 0.000000 | 3.000 | 0.000 |
| Center Vertical | 1 | −0.027217 | −1.000000 | 3.000 | 0.005 |
| Interior Diagonals | 2 | 2.708286 | 0.707107 | 4.243 | 1.034 |
| **Total** | **13** |  |  |  | **9.252** |

Using the unrounded member forces and lengths:

**Σ(Fᵢ × nᵢ × Lᵢ) = 145.326648 kN·m**

**δ₆ = (145.326648 × 10⁶) / (78.539816 × 200,000)**

**δ₆ = 9.252 mm downward**

The remaining joint displacements were calculated using virtual equilibrium at the corresponding joints.

| Node(s) | Location | Downward Deflection (mm) |
| :--- | :--- | ---: |
| 0, 4 | Supports | 0 |
| 1, 3 | Outer Bottom Joints | 7.472 |
| 2 | Center Bottom Joint | 9.247 |
| 5, 7 | Outer Upper Joints | 6.751 |
| 6 | Center Upper Joint | 9.252 |

The maximum vertical deflection is therefore:

**δ(maximum) = 9.252 mm**

This is significantly below the allowable deflection of 25 mm.

The percentage of the allowable deflection experienced by the structure is:

**Deflection Utilization = (9.252 / 25) × 100**

**Deflection Utilization = 37.01%**

Therefore, the final design satisfies the vertical deflection requirement within the planar elastic model.

#### 5.4.6 Final Structural Mass

The total length of all members in one longitudinal truss is:

**L(total) = 43.970563 m**

The mass of one longitudinal truss is:

**m = 7,850 × (78.539816 × 10⁻⁶) × 43.970563**

**m = 27.1095 kg**

The total mass of both longitudinal trusses is:

**M = 2 × 27.1095**

**Final Structural Mass = 54.219 kg**

This mass includes the longitudinal truss members only and does not include the pedestrian deck, connections, transverse members, or additional lateral bracing.

#### 5.4.7 Final Design Verification

| Design Requirement | Required Value | Final Design Value | Status |
| :--- | :--- | :--- | :--- |
| Bridge Span | 12 m | 12 m | Satisfied |
| Bridge Width | 2 m | 2 m | Specified in Layout |
| Truss Height | 2–3 m | 3 m | Satisfied |
| Pedestrian Load | 30 kN | 30 kN | Included |
| Member Self-Weight | Included | Included | Satisfied |
| Minimum Yielding Factor of Safety | 2.0 | 2.420 | Satisfied |
| Maximum Vertical Deflection | 25 mm | 9.252 mm | Satisfied |
| In-Plane Geometric Stability | Required | Triangulated | Satisfied in Idealized Model |
| Structural Symmetry | Required | Symmetrical | Satisfied |
| Structural Mass | Minimized | 54.219 kg | Lowest Among Tested Designs |

Within the assumptions of the analytical model, the final four-panel Pratt truss satisfies the investigated design requirements. This is an academic concept design, not a bridge verified for construction or public use.

#### 5.4.8 Comparison with Initial Design

| Parameter | Initial Pratt Truss | Final Pratt Truss |
| :--- | ---: | ---: |
| Truss Height (m) | 2 | 3 |
| Number of Panels | 6 | 4 |
| Members per Truss | 21 | 13 |
| Joints per Truss | 12 | 8 |
| Total Member Length per Truss (m) | 46.971 | 43.971 |
| Uniform Member Diameter (mm) | 11 | 10 |
| Maximum Absolute Axial Force (kN) | 11.533 | 8.112 |
| Maximum Normal Stress Magnitude (MPa) | 121.362 | 103.286 |
| Minimum Yielding Factor of Safety | 2.060 | 2.420 |
| Maximum Vertical Deflection (mm) | 12.877 | 9.252 |
| **Total Structural Mass (kg)** | **70.081** | **54.219** |

The total reduction in structural mass is:

**Mass Saved = 70.081 − 54.219 = 15.862 kg**

**Percentage Mass Reduction = (15.862 / 70.081) × 100**

**Percentage Mass Reduction = 22.63%**

The reduction in maximum vertical deflection is:

**Deflection Reduction = ((12.877 − 9.252) / 12.877) × 100**

**Deflection Reduction = 28.15%**

The number of members required for each longitudinal truss was reduced from 21 to 13.

In addition to reducing structural mass, the final design achieves a higher factor of safety against yielding and a smaller maximum vertical deflection than the initial design.

These improvements demonstrate the importance of geometric optimization when designing lightweight structures.

## 6. Reflection and Conclusion

The objective of this project was to design a lightweight pedestrian truss bridge while satisfying specified loading, factor of safety, and vertical deflection requirements.

Through the preliminary comparison of the Pratt and Warren trusses, I determined that the Pratt truss provided a lighter starting configuration under the selected loading conditions and initial uniform member dimensions.

Increasing the height of the Pratt truss from 2 m to 3 m reduced the internal axial forces, allowing smaller cross-sectional dimensions to be used. Although the increased height required longer individual members, the reduction in required cross-sectional area resulted in a lower overall structural mass.

Investigating different panel counts further demonstrated that adding more members does not necessarily improve structural efficiency. While increasing the number of panels can reduce some individual member forces, it also increases the number of vertical and diagonal members and the total length of material required.

The final four-panel Pratt truss achieved a structural mass of 54.219 kg, representing a 22.63% reduction relative to the initial Pratt configuration. The final design also achieved a minimum factor of safety against yielding of 2.420 and a maximum vertical deflection of 9.252 mm.

One of the most important concepts I learned throughout this project was the relationship between structural geometry, internal forces, material properties, and deformation. Rather than simply increasing the cross-sectional dimensions of the members to improve structural performance, modifying the geometry allowed the structure to distribute loads more efficiently.

Additionally, investigating the unit-load method allowed me to build upon the concepts of static equilibrium, Hooke's law, and axial deformation covered in class and apply them to a more complex structural displacement problem.

### Limitations and Potential Improvements

The bridge was analyzed using an idealized planar truss model in which all members are assumed to experience only axial forces and all joints are assumed to behave as ideal pin connections.

The analysis focuses on axial yielding and elastic deformation. Other potential failure mechanisms, including compression-member buckling and connection failure, were not investigated because they were outside the scope of the analysis. The calculated yielding factor of safety does not establish a factor of safety against these other failure modes.

Additionally, the calculated structural mass includes only the two longitudinal trusses. The mass and structural behavior of the pedestrian deck, connections, transverse members, and lateral bracing were not included.

All members within each configuration were assigned uniform cross-sectional dimensions. Further reductions in structural mass may be possible by assigning different cross-sectional areas to individual members based on their internal forces and contributions to overall displacement.

Aluminum and other lightweight materials could also be investigated through a more detailed material-specific structural analysis.

Finally, only a limited number of geometric configurations were investigated. Therefore, the final design represents the lightest steel design among the configurations analyzed using whole-millimeter uniform diameters rather than an absolute minimum-mass solution.

Despite these limitations, this project demonstrates how fundamental principles of statics and mechanics of materials can be applied to evaluate competing structural designs and make informed engineering design decisions.

## 7. References

- Cornell University, Statics and Mechanics of Materials: Course Lectures and Project Specifications.
- [Johns Hopkins University — Truss Simulator](https://ei.jhu.edu/truss-simulator/)
- [Structural Analysis — Deflections of Structures: Work-Energy Methods](https://eng.libretexts.org/Bookshelves/Civil_Engineering/Structural_Analysis_%28Udoeyo%29/01%3A_Chapters/1.08%3A_Deflections_of_Structures-_Work-Energy_Methods)
- [MatWeb — ASTM A36 Structural Steel](https://www.matweb.com/search/datasheet_print.aspx?matguid=d1844977c5c8440cb9a3a967f8909c3a)
- [MatWeb — Aluminum 6061-T6 Material Properties](https://asm.matweb.com/search/SpecificMaterial.asp?bassnum=MA6061T6)

## 8. AI Usage Disclosure

ChatGPT was used to assist in organizing the design methodology, understanding the unit-load method, planning the geometric optimization process, generating reference calculations using joint equilibrium and the unit-load method, checking numerical results, and formatting the project documentation.

I used the Johns Hopkins University Truss Simulator to produce the displayed simulation outputs and prepared handwritten free-body diagrams and representative equilibrium calculations. The additional virtual load cases and corrected six-panel, 3 m self-weight calculations were obtained from AI-assisted equilibrium calculations. The included figures document the load cases actually simulated; additional computed results are identified in the text.

