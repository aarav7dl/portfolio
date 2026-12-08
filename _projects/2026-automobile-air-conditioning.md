---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
featured: true
image: /assets/images/car_ac.jpg
imagealt: Automobile Air-Conditioning System
---

> ## Project Introduction

In my Thermodynamics class (MAE 2210) at Cornell University, I was tasked with analyzing and redesigning an automobile air-conditioning system to transition from R-134a to R-1234yf refrigerant while maintaining the same cooling capacity and operating temperatures. This project explores how a change in refrigerant properties influences the performance, efficiency, and component design of a vapor-compression refrigeration system.

Using thermodynamic property tables, conservation of energy, and isentropic efficiency relations, I determined the thermodynamic properties at each state and evaluated key performance metrics, including refrigerant mass flow rate, compressor power, coefficient of performance (COP), condenser heat rejection, and compressor displacement requirements.

Beyond the numerical analysis, I investigated the engineering implications of the refrigerant conversion, particularly how differences in thermodynamic properties introduce design trade-offs and may require modifications to existing mechanical components.

This project demonstrates my ability to apply fundamental thermodynamic principles to a real-world automotive engineering problem, evaluate system performance, and use numerical results to make engineering design considerations.

I will begin by presenting the thermodynamic state table for the redesigned system and analyzing the properties of the refrigerant throughout the refrigeration cycle. I will then compare the performance of the redesigned system with the original R-134a system and explain the reasoning behind the observed differences. Finally, I will discuss the mechanical implications of the conversion and conclude by evaluating its advantages, disadvantages, and potential improvements.

All handwritten calculations used to obtain the values presented throughout this project can be found at the bottom of this page.

---

## Design Requirements and Assumptions

To isolate the effects of changing the refrigerant, several operating conditions were held constant between the original and redesigned systems.

| Design Parameter | Specified Value |
| :--- | :--- |
| Evaporator cooling capacity | 6.50 kW |
| Evaporator saturation temperature | 5°C |
| Condenser saturation temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve process | Isenthalpic |

Additionally, the system was assumed to operate at steady state, with negligible pressure losses throughout the evaporator, condenser, and connecting lines. Changes in kinetic and potential energy were also neglected.

By maintaining these conditions, I can evaluate how changing the refrigerant alone affects the performance of the system.

---

## Thermodynamic State Analysis (Parts A and B)

The first step in analyzing the redesigned air-conditioning system was to determine its operating pressures and the thermodynamic properties of R-1234yf at each state throughout the refrigeration cycle.

Using the supplied R-1234yf property tables and the relationships governing each component, I obtained the following state properties.

### R-1234yf Thermodynamic State Table

| Property | State 1 | State 2s | State 2 | State 3 | State 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Pressure (bar abs) | 3.73 | 13.02 | 13.02 | 13.02 | 3.73 |
| Temperature (°C) | 5 | 50 | >50 | 50 | 5 |
| Phase | Sat. vapor | Two-phase | Superheated vapor | Sat. liquid | Two-phase |
| h (kJ/kg) | 366.520 | 388.588 | 395.943 | 269.850 | 269.850 |
| s (kJ/kg·K) | 1.5987 | 1.5987 | — | — | — |
| v (m³/kg) | 0.0482 | — | — | — | — |
| Quality (x) | 1 | 0.972 | N/A | 0 | 0.396 |

**State Descriptions:**

- State 1: Compressor inlet
- State 2s: Isentropic compressor outlet
- State 2: Actual compressor outlet
- State 3: Condenser outlet
- State 4: Expansion valve outlet

*Uncalculated properties are indicated by a dash (—).*

### Analysis of Operating Pressures (Part A)

Since the refrigerant exits the evaporator as saturated vapor and exits the condenser as saturated liquid, I used the specified saturation temperatures of 5°C and 50°C to find the corresponding pressures from the supplied R-1234yf saturated-temperature table.

Within the evaporator, the refrigerant absorbs thermal energy at a constant temperature as the remaining liquid vaporizes. Within the condenser, the refrigerant first cools to its saturation temperature before undergoing condensation at constant temperature. Assuming negligible pressure losses, the pressure remains constant throughout each heat exchanger.

Comparing the two refrigerants, I noticed that R-1234yf has a higher evaporator pressure but a lower condenser pressure than R-134a. Consequently, the compressor pressure ratio decreases from 3.64 to 3.491.

Initially, I expected that a lower pressure ratio might result in a lower compressor power requirement. However, as the following analysis demonstrates, other thermodynamic properties must also be considered when determining compressor power.

### Analysis of Thermodynamic States (Part B)

#### State 1 — Compressor Inlet

The refrigerant enters the compressor as saturated vapor at 5°C because the compressor inlet superheat is assumed to be zero. Therefore, I obtained its enthalpy, entropy, and specific volume directly from the saturated-temperature table.

These properties are important for determining the compressor discharge enthalpy, refrigeration effect, and compressor inlet volumetric flow rate.

#### States 2s and 2 — Compressor Outlet

One of the most interesting findings was the difference between the ideal and actual compressor outlet states.

For the ideal isentropic compression process, entropy remains constant. By comparing the entropy at state 1 with the saturated liquid and vapor entropy values at the condenser pressure, I determined that state 2s lies within the saturation dome.

The calculated quality of 0.972 indicates that the theoretical compressor outlet consists of 97.2% vapor and 2.8% liquid by mass.

However, the actual compressor operates at an isentropic efficiency of 75%. Therefore, more work is required than in the ideal compression process, resulting in a higher discharge enthalpy.

The actual discharge enthalpy of 395.943 kJ/kg exceeds the saturated vapor enthalpy at the condenser pressure. Consequently, the refrigerant actually exits the compressor as superheated vapor at a temperature greater than 50°C.

This demonstrates how accounting for irreversibility can change not only the amount of work required but also the physical state of the refrigerant.

#### State 3 — Condenser Outlet

The refrigerant rejects thermal energy as it passes through the condenser, eventually becoming saturated liquid at 50°C. Since the condenser outlet subcooling is assumed to be zero, its enthalpy can be obtained directly from the saturated-temperature table.

#### State 4 — Expansion Valve Outlet

The refrigerant undergoes an isenthalpic expansion process, meaning that its pressure decreases while its enthalpy remains constant.

After expansion, the refrigerant enters the evaporator as a liquid-vapor mixture with a quality of 0.396. This means that 39.6% of the refrigerant mass is vapor, while the remaining 60.4% is liquid.

Compared with the R-134a baseline quality of 0.329, a greater proportion of R-1234yf has already vaporized before entering the evaporator. This leaves a smaller liquid fraction available to vaporize and absorb thermal energy. Differences in latent heat also contribute to the difference in refrigeration effect.

Having determined the properties of the refrigerant at each state, I can now use conservation of energy to evaluate the performance of the redesigned system.

---

## System Performance and Conversion Evaluation (Parts C and D)

Using the thermodynamic properties determined in the previous section, I calculated the refrigeration effect, required refrigerant mass flow rate, compressor power, cooling COP, condenser heat rejection, and compressor inlet volumetric flow rate.

I then compared these results with the supplied R-134a baseline to determine how changing the refrigerant affects the overall performance of the system.

### System Performance Comparison: R-134a vs. R-1234yf

| Performance Quantity | R-134a | R-1234yf | Absolute Change | % Change |
| :--- | ---: | ---: | ---: | ---: |
| Evaporator pressure (bar abs) | 3.626 | 3.73 | +0.104 | +2.87% |
| Condenser pressure (bar abs) | 13.189 | 13.02 | -0.169 | -1.28% |
| Compressor pressure ratio | 3.64 | 3.491 | — | — |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | — | — |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | — | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.943 | — | — |
| Compressor power (kW) | 1.79 | 1.9784 | +0.1884 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | -0.3445 | -9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +0.1884 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.67579 | — | +14.58% |
| Compressor displacement | — | — | — | +14.58% |

*All percentage changes are calculated relative to the R-134a baseline. Dashes indicate values that were not provided or explicitly calculated. Absolute changes have the same units as their corresponding performance quantities.*

### Analysis of System Performance

#### Operating Pressures

The evaporator pressure increases by 2.87%, while the condenser pressure decreases by 1.28%, because the two refrigerants have different saturation pressure-temperature relationships. As discussed in Part A, these changes result in a lower compressor pressure ratio despite the operating temperatures remaining unchanged.

#### Refrigeration Effect and Mass Flow Rate

The refrigeration effect decreases from 129.20 kJ/kg to 96.67 kJ/kg, meaning that each kilogram of R-1234yf absorbs less thermal energy as it passes through the evaporator.

Consequently, the required refrigerant mass flow rate increases by 33.65% to compensate for the lower refrigeration effect and maintain the required cooling capacity of 6.50 kW.

#### Compressor Inlet Volumetric Flow Rate and Displacement

Although R-1234yf has a lower specific volume at the compressor inlet, the increase in mass flow rate outweighs this reduction, resulting in a 14.58% increase in compressor inlet volumetric flow rate.

Since compressor displacement is directly proportional to volumetric flow rate when rotational speed and volumetric efficiency remain constant, the required compressor displacement also increases by 14.58%.

#### Compressor Power

The compressor power requirement increases by 10.53% because the increase in refrigerant mass flow rate outweighs the decrease in compressor work required per kilogram.

This was an interesting result because, despite the compressor operating at a lower pressure ratio, it requires more total power. This demonstrates why the pressure ratio alone cannot be used to determine the compressor power requirement.

#### Cooling Coefficient of Performance (COP)

The cooling COP decreases by 9.49% because the redesigned system requires more compressor power to provide the same cooling capacity. Therefore, under the specified operating conditions, the redesigned system is less energy-efficient than the original system.

#### Condenser Heat Rejection

The condenser heat-rejection requirement increases by 2.27% because the additional energy supplied by the compressor must ultimately be rejected through the condenser.

Since the evaporator cooling capacity remains constant, the increase in condenser heat rejection must equal the increase in compressor power. Both quantities increase by 0.1884 kW, which also serves as a verification of the calculations through conservation of energy.

These results demonstrate how a change in one thermodynamic property can affect multiple components throughout the refrigeration cycle. Having quantified these changes, I can now consider what mechanical modifications may be necessary to accommodate them.

---

## Engineering Implications of the Refrigerant Conversion

Although the required cooling capacity and operating temperatures remain unchanged, the differences in system performance suggest that simply replacing R-134a with R-1234yf may not be sufficient.

### Compressor

The compressor must accommodate a greater refrigerant mass flow rate and volumetric flow rate to maintain the required cooling capacity.

Assuming that rotational speed and volumetric efficiency remain constant, a compressor with a 14.58% greater displacement would be required. Alternatively, it may be possible to increase the rotational speed of the existing compressor so that it processes more refrigerant per unit time.

Additionally, the compressor requires more power to operate under the new conditions. Therefore, the existing compressor and its power source would need to be evaluated to determine whether they can accommodate these increased requirements.

### Expansion Valve

The expansion valve must accommodate a 33.65% greater refrigerant mass flow rate despite operating across a smaller pressure difference.

Since the amount of refrigerant that flows through the expansion valve depends on the pressure difference, refrigerant properties, and size of the opening, the existing valve may not allow enough refrigerant to pass through.

A potential modification would be to increase the effective opening of the valve, allowing more refrigerant to flow into the evaporator. Further analysis would be necessary to determine how much the valve opening would need to change.

### Condenser

The condenser must reject 2.27% more thermal energy while maintaining the same saturation temperature of 50°C.

If the existing condenser cannot accommodate this additional heat, potential modifications could include increasing its surface area or increasing the amount of air flowing over it. Both approaches could improve heat transfer between the refrigerant and the surrounding air.

---

## Conclusion and Future Design Considerations

After conducting some additional research on R-1234yf, I found that one of the primary motivations for transitioning to this refrigerant is its significantly lower global warming potential compared with R-134a. This means that refrigerant leakage has a smaller impact on climate change, making the conversion environmentally beneficial in terms of direct refrigerant emissions.

However, my thermodynamic analysis demonstrates that the conversion also introduces several disadvantages under the specified operating conditions.

### Advantages and Disadvantages

| Advantages | Disadvantages |
| :--- | :--- |
| Lower global warming potential | Lower cooling COP |
| Lower condenser pressure | Higher compressor power |
| Lower compressor pressure ratio | Greater refrigerant mass flow requirement |
| Lower compressor work per unit mass | Greater compressor displacement requirement |
| Lower climate impact from refrigerant leakage | Greater condenser heat-rejection requirement |

One trade-off I found particularly interesting is that although R-1234yf has a lower global warming potential, it requires more energy to provide the same cooling capacity under the specified conditions.

In a gasoline-powered vehicle, this additional energy requirement could contribute to greater fuel consumption. Similarly, in an electric vehicle, operating the air-conditioning system could consume more battery energy and reduce driving range.

Therefore, when evaluating the environmental benefits of the refrigerant conversion, I would want to consider both the environmental impact of the refrigerant itself and the additional energy required to operate the system.

### Potential Improvements

One potential improvement I would investigate is increasing the compressor rotational speed rather than increasing its displacement. This could allow the existing compressor to process a greater volume of refrigerant without necessarily increasing its physical size. However, I would need to determine whether the compressor could operate reliably at a higher speed and whether doing so would affect its efficiency.

Another possibility would be to investigate the effects of subcooling the refrigerant before it enters the expansion valve. Since the expansion process is isenthalpic, lowering the enthalpy at the condenser outlet would also lower the enthalpy at the evaporator inlet. This would increase the refrigeration effect per kilogram and potentially reduce the required refrigerant mass flow rate.

Both ideas would require further thermodynamic analysis to determine whether they could improve the performance of the redesigned system.

### Final Reflection

Through this project, I developed a deeper understanding of vapor-compression refrigeration cycles and how thermodynamic principles can be applied to practical mechanical engineering problems.

My most significant takeaway was that improving one aspect of a system does not necessarily improve its overall performance. Although the redesigned system operates at a lower compressor pressure ratio, it requires more compressor power because of its greater mass flow rate.

Furthermore, the environmental advantages of R-1234yf must be considered alongside its increased energy requirements. This demonstrates the importance of evaluating engineering systems as a whole and considering the trade-offs between performance, efficiency, environmental impact, and mechanical design.

---

## Handwritten Calculations


<p align="center">
  <img src="/assets/images/IMG_6292.jpg" width="800" alt="Handwritten thermodynamic analysis and refrigerant conversion calculations">
</p>
