---
title: Automobile A/C Refrigerant Conversion (R-134a to R-1234yf)
description: Thermodynamic analysis and component sizing evaluation for converting a 6.50 kW automotive vapor-compression A/C system from R-134a to R-1234yf.
technologies: Thermodynamics, Vapor-Compression Cycle, Refrigerant Property Tables
featured: true
---

## Overview

In this project, I evaluated what changes thermodynamically and mechanically when converting an automobile air-conditioning system from **R-134a** to **R-1234yf**. To isolate the effect of the refrigerant itself, the redesigned cycle (1 → 2 → 3 → 4 → 1) maintains the same **6.50 kW** cooling capacity, **5 °C** evaporator saturation temperature, and **50 °C** condenser saturation temperature as the R-134a baseline.

### Key Assumptions
* **Steady-state operation** with negligible pressure drops in the heat exchangers and connecting lines.
* **Zero suction superheat:** Saturated vapor enters the compressor at State 1 (5 °C).
* **Zero liquid subcooling:** Saturated liquid exits the condenser at State 3 (50 °C).
* **Isenthalpic expansion:** Constant enthalpy across the expansion valve (h<sub>4</sub> = h<sub>3</sub>).
* **Compressor isentropic efficiency:** η<sub>c</sub> = 0.75 for both systems, with negligible kinetic and potential energy changes.

---

## Part A: Operating Pressures

Using the R-1234yf saturated temperature table (2025 ASHRAE Handbook—Fundamentals SI, linearly interpolated at 5 °C increments):

* **Evaporator pressure (T<sub>e</sub> = 5 °C):** P<sub>1</sub> = P<sub>4</sub> = **3.731 bar** (373.08 kPa)
* **Condenser pressure (T<sub>c</sub> = 50 °C):** P<sub>2</sub> = P<sub>3</sub> = **13.023 bar** (1302.3 kPa)
* **Compressor pressure ratio:** r<sub>p</sub> = P<sub>2</sub> / P<sub>1</sub> = 13.023 / 3.73075 = **3.49**

Compared to R-134a (P<sub>1</sub> = 3.626 bar, P<sub>2</sub> = 13.189 bar, r<sub>p</sub> = 3.64), R-1234yf operates at very similar pressures—about 0.105 bar higher on the low side and 0.166 bar lower on the high side—resulting in a **4.1% lower pressure ratio**.

---

## Part B: Thermodynamic States (R-1234yf)

1. **State 1 — Compressor Inlet (Saturated vapor at 5 °C, 3.731 bar):**
   * h<sub>1</sub> = h<sub>g</sub>(5 °C) = **366.52 kJ/kg**
   * s<sub>1</sub> = s<sub>g</sub>(5 °C) = **1.5987 kJ/(kg·K)**
   * v<sub>1</sub> = v<sub>g</sub>(5 °C) = **0.048235 m³/kg**

2. **State 3 — Condenser Outlet (Saturated liquid at 50 °C, 13.023 bar):**
   * h<sub>3</sub> = h<sub>f</sub>(50 °C) = **269.85 kJ/kg**

3. **State 4 — Expansion Valve Outlet (Two-phase mixture at 5 °C, 3.731 bar):**
   * Since expansion is isenthalpic, h<sub>4</sub> = h<sub>3</sub> = **269.85 kJ/kg**.
   * Using h<sub>f</sub> = 206.51 kJ/kg and h<sub>g</sub> = 366.52 kJ/kg at 5 °C:
     x<sub>4</sub> = (269.85 − 206.51) / (366.52 − 206.51) = 63.34 / 160.01 = **0.396** (39.6% vapor quality)

4. **State 2s — Isentropic Compressor Outlet (13.023 bar, s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K)):**
   * **Saturation dome check:** At 50 °C (13.023 bar), saturated vapor entropy is s<sub>g</sub> = 1.6092 kJ/(kg·K). Because s<sub>2s</sub> = 1.5987 < s<sub>g</sub>, an ideal isentropic compression lands **slightly inside the two-phase dome** rather than in the superheated vapor table (due to R-1234yf's positively sloped saturated vapor curve on a T-s diagram).
   * Using s<sub>f</sub> = 1.2312 kJ/(kg·K) and s<sub>g</sub> = 1.6092 kJ/(kg·K) at 50 °C:
     x<sub>2s</sub> = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.3675 / 0.3780 = **0.9722**
   * Interpolating enthalpy at 50 °C (h<sub>f</sub> = 269.85 kJ/kg, h<sub>g</sub> = 391.98 kJ/kg):
     h<sub>2s</sub> = 269.85 + 0.97222 × (391.98 − 269.85) = **388.59 kJ/kg**

5. **State 2 — Actual Compressor Outlet (13.023 bar, η<sub>c</sub> = 0.75):**
   * h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>) / η<sub>c</sub> = 366.52 + (388.59 − 366.52) / 0.75 = **395.94 kJ/kg**
   * Because h<sub>2</sub> = 395.94 kJ/kg exceeds h<sub>g</sub> = 391.98 kJ/kg at 50 °C, compressor irreversibilities push the actual discharge state into the superheated region. Interpolating the 13 bar superheated vapor table between 50 °C (h = 392.0 kJ/kg) and 55 °C (h = 398.3 kJ/kg) puts the discharge temperature at roughly **53.1 °C**.

### R-1234yf State Summary

| State | Phase / Location | P (bar abs) | T (°C) | h (kJ/kg) | Other Properties |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **1** | Saturated vapor (compressor inlet) | 3.731 | 5.0 | 366.52 | s<sub>1</sub> = 1.5987 kJ/(kg·K), v<sub>1</sub> = 0.048235 m³/kg |
| **2s** | Two-phase mixture (isentropic outlet) | 13.023 | 50.0 | 388.59 | s<sub>2s</sub> = 1.5987 kJ/(kg·K), x<sub>2s</sub> = 0.9722 |
| **2** | Superheated vapor (actual outlet) | 13.023 | 53.1 | 395.94 | — |
| **3** | Saturated liquid (condenser outlet) | 13.023 | 50.0 | 269.85 | — |
| **4** | Two-phase mixture (valve outlet) | 3.731 | 5.0 | 269.85 | x<sub>4</sub> = 0.396 |

---

## Part C: System Performance Calculations

* **Refrigeration effect:** q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 366.52 − 269.85 = **96.67 kJ/kg**
* **Required mass flow rate:** ṁ = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 kW / 96.67 kJ/kg = **0.06724 kg/s**
* **Compressor power:** Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>) = 0.06724 × (395.94 − 366.52) = **1.98 kW**
* **Cooling COP:** COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 / 1.98 = **3.29**
* **Condenser heat rejection:** Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 + 1.98 = **8.48 kW**
* **Compressor inlet volume flow:** V̇<sub>1</sub> = ṁv<sub>1</sub> = 0.06724 × 0.048235 = 0.003243 m³/s = **11.68 m³/h**

---

## Part D: Conversion Evaluation & Comparison

| Parameter | R-134a Baseline | R-1234yf Redesign | Change |
| :--- | :---: | :---: | :---: |
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +0.105 bar (+2.9%) |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −0.166 bar (−1.3%) |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −32.53 kJ/kg (−25.2%) |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +0.01693 kg/s (+33.6%) |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | N/A (different reference states) |
| Compressor power (kW) | 1.79 | 1.98 | +0.19 kW (+10.5%) |
| Cooling COP | 3.63 | 3.29 | −0.34 (−9.5%) |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +0.19 kW (+2.3%) |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +1.49 m³/h (+14.6%) |
| Compressor pressure ratio | 3.64 | 3.49 | −0.15 (−4.1%) |

### Key Takeaways & Hardware Implications

1. **Mass Flow Rate (+33.6%):** R-1234yf has a 25.2% lower latent heat of vaporization than R-134a, so the system must circulate roughly one-third more refrigerant mass per second to achieve the same 6.50 kW cooling load.
2. **Suction Volume Flow & Compressor Sizing (+14.6%):** Although R-1234yf vapor is denser at 5 °C (v<sub>1</sub> = 0.048235 vs. 0.05625 m³/kg), that higher density only partially offsets the 33.6% jump in mass flow. Assuming the same compressor speed and volumetric efficiency (V<sub>d,yf</sub> / V<sub>d,134a</sub> = 11.68 / 10.19 = **1.146**), the compressor displacement needs to increase by **14.6%** (or run at a higher speed).
3. **Efficiency & Heat Rejection (−9.5% COP, +2.3% Q̇<sub>c</sub>):** Higher throttling losses across the expansion valve (39.6% flash gas vs. 32.9% for R-134a) increase required compressor power by 10.5% (+0.19 kW) and lower the COP from 3.63 to 3.29. Consequently, the condenser must reject an extra 0.19 kW of heat.
4. **Why Hardware Must Change:** Even though operating pressures are nearly identical—making R-1234yf look like a drop-in replacement on paper—unmodified R-134a hardware would lose cooling capacity. Beyond upsizing the **compressor displacement**, the **expansion valve** orifice must be resized to pass 33.6% more mass flow across a slightly smaller pressure differential (9.29 bar vs. 9.56 bar) with a higher vapor fraction. In practice, automotive conversions also add an **internal heat exchanger (IHX)** to subcool the liquid leaving the condenser, which recovers the lost COP and keeps liquid droplets out of the compressor suction line.
