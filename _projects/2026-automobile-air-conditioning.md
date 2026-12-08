---
layout: project
title: Automobile Air-Conditioning System
description: R-134a Baseline and Conversion to R-1234yf
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/car_ac.jpg
imagealt:
---

> ## Project Introduction

In my Thermodynamics class (MAE 2210) at Cornell University, I was tasked with analyzing and redesigning an automobile air-conditioning system to transition from R-134a to R-1234yf refrigerant while maintaining the same cooling capacity and operating temperatures. This project explores how a change in refrigerant properties influences the performance, efficiency, and component design of a vapor-compression refrigeration system.

Using thermodynamic property tables, conservation of energy, isentropic efficiency relations, and property interpolation, I conducted a comprehensive analysis of the redesigned refrigeration cycle. I determined the thermodynamic properties at each state and evaluated key performance metrics, including refrigerant mass flow rate, compressor power, coefficient of performance (COP), condenser heat rejection, and compressor displacement requirements.

Beyond the numerical analysis, I investigated the engineering implications of the refrigerant conversion, particularly how changes in thermodynamic properties introduce design trade-offs and necessitate modifications to existing mechanical components. Rather than simply evaluating whether the replacement refrigerant could meet the cooling requirements, this project examines what changes would be necessary for the redesigned system to achieve those requirements.

This project demonstrates my ability to apply fundamental thermodynamic principles to a real-world automotive engineering problem, perform quantitative system-level analysis, evaluate engineering trade-offs, and translate analytical results into practical design recommendations.



## R-1234yf Thermodynamic State Table

| State | Description | P&nbsp;(bar&nbsp;abs) | T&nbsp;(°C) | Phase | h&nbsp;(kJ/kg) | s&nbsp;(kJ/kg·K) | v&nbsp;(m³/kg) | x |
| :---: | :--- | ---: | ---: | :--- | ---: | ---: | ---: | ---: |
| 1 | Compressor&nbsp;inlet | `3.73` | `5` | Sat.&nbsp;vapor | `366.520` | `1.5987` | `0.0482` | `1` |
| 2s | Isentropic&nbsp;discharge | `13.02` | `50` | Two&#8209;phase | `388.588` | `1.5987` | — | `0.972` |
| 2 | Actual&nbsp;discharge | `13.02` | `>50` | Superheated&nbsp;vapor | `395.943` | — | — | N/A |
| 3 | Condenser&nbsp;outlet | `13.02` | `50` | Sat.&nbsp;liquid | `269.850` | — | — | `0` |
| 4 | Expansion&nbsp;valve&nbsp;outlet | `3.73` | `5` | Two&#8209;phase | `269.850` | — | — | `0.396` |

**Nomenclature:**
- P — Absolute pressure
- T — Temperature
- h — Specific enthalpy
- s — Specific entropy
- v — Specific volume
- x — Vapor quality

*Uncalculated properties are indicated by a dash (—).*

**Nomenclature:**
- P — Absolute pressure
- T — Temperature
- h — Specific enthalpy
- s — Specific entropy
- v — Specific volume
- x — Vapor quality

*Uncalculated properties are indicated by a dash (—).*


## System Performance Comparison: R-134a vs. R-1234yf

| Performance Quantity | Unit | R-134a (Baseline) | R-1234yf (Redesigned) |
| :--- | :---: | ---: | ---: |
| Evaporator pressure | bar abs | 3.626 | 3.73 |
| Condenser pressure | bar abs | 13.189 | 13.02 |
| Refrigeration effect | kJ/kg | 129.20 | 96.67 |
| Refrigerant mass flow rate | kg/s | 0.05031 | 0.06724 |
| Compressor discharge enthalpy | kJ/kg | 286.22 | 395.943 |
| Compressor power | kW | 1.79 | 1.9784 |
| Cooling coefficient of performance (COP) | Dimensionless | 3.63 | 3.2855 |
| Condenser heat rejection | kW | 8.29 | 8.4784 |
| Compressor inlet volumetric flow rate | m³/h | 10.19 | 11.67579 |
| Compressor pressure ratio | Dimensionless | 3.64 | 3.491 |
