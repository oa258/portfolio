---
title: Automobile Air-Conditioning Refrigerant Conversion (R-134a to R-1234yf)
description: Thermodynamic cycle analysis and hardware redesign evaluation for converting a 6.50 kW automotive vapor-compression A/C system from R-134a to R-1234yf.
technologies: Thermodynamics, Vapor-Compression Refrigeration, Property Table Interpolation
featured: true
---

## Project Objective

An automobile air-conditioning system operating on a conventional vapor-compression refrigeration cycle ($1 \rightarrow 2 \rightarrow 3 \rightarrow 4 \rightarrow 1$) is redesigned to replace **R-134a** with the low-GWP refrigerant **R-1234yf**. To isolate the thermodynamic consequences of the refrigerant swap, the redesigned system maintains the exact same evaporator cooling capacity ($\dot{Q}_e = 6.50\text{ kW}$) and saturation temperatures ($T_e = 5^\circ\text{C}$, $T_c = 50^\circ\text{C}$) as the R-134a baseline.

### System Assumptions & Fixed Design Parameters
* **Steady-state operation** with negligible pressure drops across the evaporator, condenser, and connecting lines.
* **Zero suction superheat:** Saturated vapor enters the compressor at State 1 ($T_1 = 5^\circ\text{C}$).
* **Zero liquid subcooling:** Saturated liquid exits the condenser at State 3 ($T_3 = 50^\circ\text{C}$).
* **Isenthalpic throttling:** Expansion valve operates at constant enthalpy ($h_4 = h_3$).
* **Compressor isentropic efficiency:** $\eta_c = 0.75$ for both refrigerants.
* **Negligible kinetic and potential energy changes** across all components.

---

## Part A: R-1234yf Operating Pressures

Using the R-1234yf Saturated Temperature Table (2025 ASHRAE Handbook—Fundamentals SI):

1. **Evaporator Saturation Pressure ($T_e = 5^\circ\text{C}$):**
   $$P_1 = P_4 = P_{\text{sat}}(5^\circ\text{C}) = 3.73075\text{ bar} \quad (373.08\text{ kPa})$$

2. **Condenser Saturation Pressure ($T_c = 50^\circ\text{C}$):**
   $$P_2 = P_3 = P_{\text{sat}}(50^\circ\text{C}) = 13.023\text{ bar} \quad (1302.3\text{ kPa})$$

3. **Compressor Pressure Ratio:**
   $$r_p = \frac{P_2}{P_1} = \frac{13.023\text{ bar}}{3.73075\text{ bar}} = 3.49$$

* **Comparison to R-134a:** The R-1234yf pressure ratio ($3.49$) is **$4.1\%$ lower** than the R-134a baseline ($3.64$) because R-1234yf exhibits a slightly higher evaporator pressure ($3.731\text{ bar}$ vs. $3.626\text{ bar}$) and a slightly lower condenser pressure ($13.023\text{ bar}$ vs. $13.189\text{ bar}$).

---

## Part B: Thermodynamic States for R-1234yf

1. **State 1 — Saturated Vapor at Compressor Inlet ($T_1 = 5^\circ\text{C}$, $P_1 = 3.73075\text{ bar}$):**
   Reading directly from the $5^\circ\text{C}$ saturated vapor entries:
   * $h_1 = h_g(5^\circ\text{C}) = 366.52\text{ kJ/kg}$
   * $s_1 = s_g(5^\circ\text{C}) = 1.5987\text{ kJ/(kg}\cdot\text{K)}$
   * $v_1 = v_g(5^\circ\text{C}) = 0.048235\text{ m}^3\text{/kg}$

2. **State 3 — Saturated Liquid at Condenser Outlet ($T_3 = 50^\circ\text{C}$, $P_3 = 13.023\text{ bar}$):**
   Reading directly from the $50^\circ\text{C}$ saturated liquid entry:
   * $h_3 = h_f(50^\circ\text{C}) = 269.85\text{ kJ/kg}$

3. **State 4 — Two-Phase Mixture at Expansion-Valve Outlet ($P_4 = 3.73075\text{ bar}$, $T_4 = 5^\circ\text{C}$):**
   Applying the isenthalpic valve relation $h_4 = h_3 = 269.85\text{ kJ/kg}$ alongside $h_f(5^\circ\text{C}) = 206.51\text{ kJ/kg}$ and $h_g(5^\circ\text{C}) = 366.52\text{ kJ/kg}$:
   $$x_4 = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = \frac{63.34}{160.01} = 0.3959 \quad (39.6\%)$$

4. **State 2s — Isentropic Compressor Outlet ($P_{2s} = 13.023\text{ bar}$, $s_{2s} = s_1 = 1.5987\text{ kJ/(kg}\cdot\text{K)}$):**
   * **Phase Check:** At $P_{2s} = 13.023\text{ bar}$ ($T_{\text{sat}} = 50^\circ\text{C}$), the saturated vapor entropy is $s_g(50^\circ\text{C}) = 1.6092\text{ kJ/(kg}\cdot\text{K)}$. Because $s_{2s} = 1.5987 < s_g$, State 2s lies **inside the two-phase saturation dome** (wet compression caused by R-1234yf's positively sloped saturated vapor line on a $T\text{-}s$ diagram).
   * Using $s_f(50^\circ\text{C}) = 1.2312\text{ kJ/(kg}\cdot\text{K)}$ and $s_g(50^\circ\text{C}) = 1.6092\text{ kJ/(kg}\cdot\text{K)}$:
     $$x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = \frac{0.3675}{0.3780} = 0.9722$$
   * Interpolating enthalpy at $50^\circ\text{C}$ ($h_f = 269.85\text{ kJ/kg}$, $h_g = 391.98\text{ kJ/kg}$):
     $$h_{2s} = h_f + x_{2s}(h_g - h_f) = 269.85 + 0.97222(391.98 - 269.85) = 388.59\text{ kJ/kg}$$

5. **State 2 — Actual Compressor Outlet ($P_2 = 13.023\text{ bar}$, $\eta_c = 0.75$):**
   $$h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 366.52 + 29.43 = 395.94\text{ kJ/kg}$$
   *(Since $h_2 = 395.94\text{ kJ/kg} > h_g(50^\circ\text{C}) = 391.98\text{ kJ/kg}$, irreversible compressor heating brings the actual discharge state slightly into the superheated vapor region at approximately $53.1^\circ\text{C}$.)*

### R-1234yf State Summary Table

| State | Description | $P$ (bar abs) | $T$ ($^\circ\text{C}$) | $h$ (kJ/kg) | Additional Properties |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **1** | Saturated vapor, compressor inlet | 3.731 | 5.0 | 366.52 | $s_1 = 1.5987\text{ kJ/(kg}\cdot\text{K)}$, $v_1 = 0.048235\text{ m}^3\text{/kg}$ |
| **2s** | Isentropic compressor outlet (two-phase) | 13.023 | 50.0 | 388.59 | $s_{2s} = 1.5987\text{ kJ/(kg}\cdot\text{K)}$, $x_{2s} = 0.9722$ |
| **2** | Actual compressor outlet (superheated) | 13.023 | 53.1 | 395.94 | — |
| **3** | Saturated liquid, condenser outlet | 13.023 | 50.0 | 269.85 | — |
| **4** | Expansion-valve outlet (two-phase) | 3.731 | 5.0 | 269.85 | $x_4 = 0.3959$ |

---

## Part C: R-1234yf Performance Calculations

1. **Refrigeration Effect ($q_e$):**
   $$q_e = h_1 - h_4 = 366.52 - 269.85 = 96.67\text{ kJ/kg}$$

2. **Required Refrigerant Mass Flow Rate ($\dot{m}$):**
   $$\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.50\text{ kW}}{96.67\text{ kJ/kg}} = 0.06724\text{ kg/s}$$

3. **Compressor Power Input ($\dot{W}_c$):**
   $$\dot{W}_c = \dot{m}(h_2 - h_1) = (0.067239\text{ kg/s})(395.94 - 366.52\text{ kJ/kg}) = 1.98\text{ kW}$$

4. **Cooling Coefficient of Performance ($\text{COP}_R$):**
   $$\text{COP}_R = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.50\text{ kW}}{1.978\text{ kW}} = 3.29$$

5. **Condenser Heat-Rejection Rate ($\dot{Q}_c$):**
   $$\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.50\text{ kW} + 1.98\text{ kW} = 8.48\text{ kW}$$

6. **Compressor Inlet Volumetric Flow Rate ($\dot{V}_1$):**
   $$\dot{V}_1 = \dot{m}v_1 = (0.067239\text{ kg/s})(0.048235\text{ m}^3\text{/kg}) = 0.003243\text{ m}^3\text{/s} = 11.68\text{ m}^3\text{/h}$$

---

## Part D: Performance Comparison & Engineering Discussion

### R-134a vs. R-1234yf Comparison Table

| Quantity | R-134a Baseline | R-1234yf Redesign | Absolute Change | Percent Change |
| :--- | :---: | :---: | :---: | :---: |
| Evaporator pressure (bar abs) | 3.626 | 3.731 | $+0.105\text{ bar}$ | $+2.9\%$ |
| Condenser pressure (bar abs) | 13.189 | 13.023 | $-0.166\text{ bar}$ | $-1.3\%$ |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | $-32.53\text{ kJ/kg}$ | $-25.2\%$ |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | $+0.01693\text{ kg/s}$ | $+33.7\%$ |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | $+109.72\text{ kJ/kg}$ | — |
| Compressor power (kW) | 1.79 | 1.98 | $+0.19\text{ kW}$ | $+10.5\%$ |
| Cooling COP | 3.63 | 3.29 | $-0.34$ | $-9.5\%$ |
| Condenser heat rejection (kW) | 8.29 | 8.48 | $+0.19\text{ kW}$ | $+2.3\%$ |
| Compressor inlet volume flow ($\text{m}^3\text{/h}$) | 10.19 | 11.68 | $+1.49\text{ m}^3\text{/h}$ | $+14.6\%$ |
| Compressor pressure ratio | 3.64 | 3.49 | $-0.15$ | $-4.1\%$ |

### Evaluation & Engineering Takeaways

1. **Mass Flow Rate Change:** The required mass flow rate increases by **$+33.7\%$** (from $0.05031$ to $0.06724\text{ kg/s}$) because R-1234yf has a $25.2\%$ smaller specific refrigerating effect ($96.67\text{ kJ/kg}$ vs. $129.20\text{ kJ/kg}$).
2. **Inlet Volumetric Flow Rate Change:** The suction volumetric flow rate increases by **$+14.6\%$** (from $10.19$ to $11.68\text{ m}^3\text{/h}$). Although R-1234yf vapor is denser at $5^\circ\text{C}$ ($v_1 = 0.048235$ vs. $0.05625\text{ m}^3\text{/kg}$), the $14.3\%$ lower specific volume does not fully offset the $33.7\%$ increase in mass flow rate.
3. **Compressor Displacement Requirement:** Assuming unchanged compressor rotational speed ($N$) and volumetric efficiency ($\eta_v$), the required displacement ratio is:
   $$\frac{V_{d,\text{yf}}}{V_{d,134\text{a}}} = \frac{\dot{V}_{1,\text{yf}}}{\dot{V}_{1,134\text{a}}} = \frac{11.68}{10.19} = 1.146$$
   The compressor displacement must increase by **$+14.6\%$** to maintain the $6.50\text{ kW}$ cooling capacity.
4. **Compressor Power Change:** Required shaft power increases by **$+10.5\%$** ($+0.19\text{ kW}$, from $1.79\text{ kW}$ to $1.98\text{ kW}$).
5. **Cooling COP Change:** System COP drops by **$-9.5\%$** (from $3.63$ to $3.29$), driven primarily by higher throttling losses across the expansion valve ($x_4 = 39.6\%$ flash gas for R-1234yf compared to $32.9\%$ for R-134a).
6. **Condenser Heat Rejection Change:** Total heat rejected in the condenser rises by **$+2.3\%$** ($+0.19\text{ kW}$, from $8.29\text{ kW}$ to $8.48\text{ kW}$) due to the additional compressor power input.
7. **Operating Pressure Changes:** Evaporator pressure increases slightly by **$+0.105\text{ bar}$ ($+2.9\%$)** while condenser pressure decreases by **$-0.166\text{ bar}$ ($-1.3\%$)**, resulting in a slightly lower pressure differential across the system ($9.29\text{ bar}$ vs. $9.56\text{ bar}$).
8. **Why Component Redesign Is Necessary:** Even though the cooling load and operating temperatures are unchanged, R-1234yf cannot simply be dropped into unmodified R-134a hardware without losing cooling capacity:
