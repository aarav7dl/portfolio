---
layout: project
title: Bridge Design Problem
description: Statics and Mechanics class project with Bridge
technologies:
  - MATLAB
  - Python
featured: true   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

## Introduction

The Ithaca community is planning to construct a lightweight pedestrian bridge spanning a 12-meter gorge. The bridge must safely support pedestrian loading while minimizing the amount of material required for construction. A truss structure is particularly suitable for this application because its triangulated geometry allows external loads to be transferred primarily through axial tension and compression.

The objective of this project is to develop a structurally efficient truss bridge that minimizes total structural mass while satisfying the specified geometric, loading, factor of safety, and deflection requirements.

To accomplish this objective, several truss configurations will be evaluated using static equilibrium and member-force analysis. The most promising configurations will then be optimized by varying their geometry, material, and cross-sectional dimensions. Normal stress and vertical deflection calculations will be performed to evaluate each design, with the self-weight of the truss members incorporated into the structural analysis. The results of successive design iterations will be compared to determine the most efficient configuration within the scope of the analytical model.


### Design Requirements

The following design requirements and constraints were established for the pedestrian bridge:

| Design Parameter | Requirement |
| :--- | :--- |
| Bridge Span | 12 m |
| Bridge Height | 2–3 m |
| Bridge Width | 2 m |
| Total Distributed Pedestrian Load | 30 kN |
| Minimum Factor of Safety | 2.0 |
| Maximum Vertical Deflection | 25 mm |
| Support Conditions | Pin and roller |
| Structural Configuration | Planar, pin-jointed truss |
| Member Geometry | Straight members |
| Structural Rigidity | Required |
| Structural Symmetry | Required |
| Self-Weight | Included in final analysis |
| Design Objective | Minimize total structural mass |

### Engineering Assumptions

To simplify the structural analysis, the following assumptions were made:

- The bridge consists of two identical longitudinal trusses separated by a 2-meter-wide pedestrian deck.
- The total pedestrian load is distributed equally between the two trusses.
- All joints are modeled as ideal, frictionless pin connections.
- All members are modeled as two-force members experiencing only axial tension or compression.
- The uniformly distributed pedestrian load is represented by equivalent concentrated loads at the deck joints.
- The structural materials are homogeneous, isotropic, and linearly elastic under the applied loading conditions.
- The self-weight of each member is distributed equally between its two endpoints.
- The mass of the longitudinal truss members is used as the primary optimization metric. The deck, connections, and transverse bracing are excluded because their specifications are not provided.
- Material yielding and elastic deflection are considered in the structural analysis. Buckling and other instability-related failure mechanisms are outside the scope of this analysis.






