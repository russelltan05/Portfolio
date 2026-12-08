---
layout: project
title: "Sizing a compressor for an automotive refrigerant change"
description: "An R-1234yf system needs about 15% more compressor displacement to deliver the same 6.50 kW of cabin cooling as the R-134a system."
technologies:
  - Refrigerant property tables
  - Vapor-compression cycle analysis
featured: false
image: /assets/images/refrigerant-conversion.png
imagealt: "At 6.50 kW of cooling, R-1234yf increases mass flow by 33.65%, compressor inlet volume flow by 14.58%, and compressor power by 10.52%. Cooling COP falls by 9.49%."
---

For my ENGRD 2210 project, I looked at what a switch from R-134a to R-1234yf would mean for a car’s air-conditioning compressor. Both systems must remove 6.50 kW of heat from the cabin, with the refrigerant evaporating at 5 °C and condensing at 50 °C. Under those conditions, the model predicts that the replacement system needs 11.68 m³/h of vapor at the compressor inlet. The original system needs 10.19 m³/h. At the same speed and volumetric efficiency, the compressor must therefore displace about 15% more volume per revolution.

## A. Operating pressures

The cycle runs at steady state. Saturated vapor enters the compressor and saturated liquid leaves the condenser. Pressure losses and changes in kinetic and potential energy are negligible. The expansion valve operates at constant enthalpy. Both compressors have an isentropic efficiency of 0.75.

The course workbook’s **Temperature Table** lists both design temperatures directly. Row 13 gives an R-1234yf evaporator pressure of **3.73075 bar absolute** at 5 °C. Row 22 gives a condenser pressure of **13.023 bar absolute** at 50 °C. The pressure ratio is 13.023 / 3.73075 = **3.491**, compared with **3.64** for R-134a.

<details open>
<summary>Handwritten work on operating pressures</summary>
<figure>
<img src="{{ '/assets/images/refrigerant-work/a-operating-pressures.png' | relative_url }}" alt="Russell’s Part A calculations for the two saturation pressures, their ratio and the percentage change." width="1185" height="663" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The handwritten −4.12% uses the rounded ratio 3.49. Keeping 3.490719 until the last step gives −4.10% against the supplied 3.64 baseline.</figcaption>
</figure>
</details>

## B. Finding the refrigerant states

At the compressor inlet (state 1), the saturated-vapor column at 5 °C gives the enthalpy, entropy, and specific volume. At the condenser outlet (state 3), the saturated-liquid column at 50 °C gives an enthalpy of 269.85 kJ/kg. These two lookups anchor the rest of the cycle.

**Expansion valve.** Enthalpy stays at 269.85 kJ/kg as the pressure drops to the evaporator pressure. At 5 °C, the saturated liquid and vapor enthalpies are 206.51 and 366.52 kJ/kg. The vapor mass fraction at the valve outlet is therefore x₄ = (269.85 − 206.51) / (366.52 − 206.51) = **0.3959**. About 39.6% of the mass entering the evaporator is already vapor.

<details>
<summary>Handwritten work on states 1, 3 and 4</summary>
<figure>
<img src="{{ '/assets/images/refrigerant-work/b-inlet-condenser-valve.png' | relative_url }}" alt="Handwritten property lookups and calculation of the vapor fraction at the expansion-valve outlet." width="978" height="770" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The inlet entropy is 1.5987 kJ/(kg·K). The state 1 lookup in the handwritten work omits the k in kJ. The valve-outlet vapor fraction is 0.3959.</figcaption>
</figure>
</details>

**Ideal compressor outlet.** Isentropic compression keeps the entropy at 1.5987 kJ/(kg·K). At the condenser pressure, this lies between the saturated-liquid entropy of 1.2312 and the saturated-vapor entropy of 1.6092 kJ/(kg·K). The ideal outlet, state 2s, is just inside the two-phase region. Interpolating between the saturated liquid and vapor gives

- Vapor mass fraction at 2s = (1.5987 − 1.2312) / (1.6092 − 1.2312) = **0.97222**.
- Ideal outlet enthalpy = 269.85 + 0.97222 × (391.98 − 269.85) = **388.59 kJ/kg**.

**Actual compressor outlet.** Applying the 75% efficiency gives h₂ = 366.52 + (388.5875 − 366.52) / 0.75 = **395.94 kJ/kg**. This exceeds the saturated-vapor enthalpy of 391.98 kJ/kg at the same pressure, so the actual discharge is superheated.

<details>
<summary>Handwritten work on the ideal and actual compressor outlets</summary>
<figure>
<img src="{{ '/assets/images/refrigerant-work/b-compressor-outlets.png' | relative_url }}" alt="Entropy interpolation for the ideal outlet and efficiency calculation for the actual outlet." width="1178" height="819" style="max-width:100%;height:auto" loading="lazy">
<figcaption>State 2s is the ideal outlet. Its enthalpy is 388.59 kJ/kg. State 2 is the actual outlet. Its enthalpy is 395.94 kJ/kg.</figcaption>
</figure>
</details>

| State | Location and condition | Pressure (bar absolute) | Enthalpy (kJ/kg) | Other property used or calculated |
|:---|:---|---:|---:|:---|
| 1 | Compressor inlet, saturated vapor at 5 °C | 3.73075 | 366.52 | Entropy 1.5987 kJ/(kg·K), specific volume 0.048235 m³/kg |
| 2s | Ideal compressor outlet, liquid–vapor mixture at 50 °C | 13.023 | 388.59 | Entropy 1.5987 kJ/(kg·K), vapor mass fraction 0.9722 |
| 2 | Actual compressor outlet, superheated vapor | 13.023 | 395.94 | Temperature above 50 °C |
| 3 | Condenser outlet, saturated liquid at 50 °C | 13.023 | 269.85 | Vapor mass fraction 0 |
| 4 | Expansion-valve outlet, liquid–vapor mixture at 5 °C | 3.73075 | 269.85 | Vapor mass fraction 0.3959 |

<details>
<summary>Handwritten state table</summary>
<figure>
<img src="{{ '/assets/images/refrigerant-work/b-state-table.png' | relative_url }}" alt="Original handwritten five-row state table with the ideal and actual compressor outlet labels reversed." width="1295" height="606" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The handwritten table reverses the labels on its second and third rows. Read the 50 °C mixture as state 2s and the superheated vapor as state 2. The typed table gives the corrected labels and the full inlet enthalpy of 366.52 kJ/kg.</figcaption>
</figure>
</details>

## C. Delivering 6.50 kW of cooling

| Quantity | Calculation for R-1234yf | Result |
|:---|:---|---:|
| Heat absorbed per kilogram in the evaporator | 366.52 − 269.85 | 96.67 kJ/kg |
| Required mass flow | 6.50 / 96.67 | 0.067239 kg/s |
| Compressor power transferred to the refrigerant | 0.067239 × (395.9433 − 366.52) | 1.9784 kW |
| Cooling coefficient of performance (COP) | 6.50 / 1.9784 | 3.2855 |
| Heat rejected by the condenser | 6.50 + 1.9784 | 8.4784 kW |
| Compressor inlet volume flow | 0.067239 × 0.048235 | 0.0032433 m³/s, or 11.6758 m³/h |

As an energy check, the enthalpy drop across the condenser gives 0.067239 × (395.9433 − 269.85) = 8.4784 kW. This agrees with the sum of the heat absorbed from the cabin and the work supplied by the compressor.

<details>
<summary>Handwritten work on mass flow, power, COP and heat rejection</summary>
<figure>
<img src="{{ '/assets/images/refrigerant-work/c-cycle-performance.png' | relative_url }}" alt="Six calculations for cooling, refrigerant flow, compressor power, COP, heat rejection and compressor inlet volume flow." width="1077" height="1591" style="max-width:100%;height:auto" loading="lazy">
<figcaption>The cooling load is 6.50 kJ/s. The mass flow boxed in item 2 is correct. In items 3 and 6, the factor should read 0.06724 kg/s in both substitutions. This gives 1.98 kW and 11.68 m³/h. Using 1.9784 kW gives a cooling COP of 3.29, while using the already rounded 1.98 kW gives 3.28.</figcaption>
</figure>
</details>

## D. What changes in the car?

| Quantity | R-134a baseline | R-1234yf redesign | Change from baseline |
|:---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | Fixed |
| Evaporator pressure (bar absolute) | 3.626 | 3.73075 | +0.105 bar (+2.89%) |
| Condenser pressure (bar absolute) | 13.189 | 13.023 | −0.166 bar (−1.26%) |
| Compressor pressure ratio | 3.64 | 3.491 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Refrigerant mass flow (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Vapor mass fraction at valve outlet | 0.329 | 0.396 | +6.7 percentage points |
| Actual compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | See note below |
| Compressor power (kW) | 1.79 | 1.98 | +0.19 kW (+10.52%) |
| Cooling COP | 3.63 | 3.29 | −0.34 (−9.49%) |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +0.19 kW (+2.27%) |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | +1.49 m³/h (+14.58%) |

The R-134a figures are the baseline supplied in the assignment. Percentage changes use the workbook’s stored precision for R-1234yf before rounding. The discharge enthalpies are listed for reference. The power calculation uses the enthalpy rise from inlet to outlet within each refrigerant.

**Compressor sizing.** Each kilogram of R-1234yf removes 96.67 kJ from the cabin, down from 129.20 kJ. Delivering the same cooling therefore takes 33.65% more mass flow. The new vapor occupies less space per kilogram at the inlet (0.048235 versus 0.05625 m³/kg), so the increase in inlet volume flow is smaller. At fixed compressor speed and volumetric efficiency, the required displacement ratio is 11.6758 / 10.19 = **1.1458**, or **14.58% more displacement per revolution**.

<details>
<summary>Handwritten comparison of flow and compressor displacement</summary>
<figure>
<img src="{{ '/assets/images/refrigerant-work/d-flow-and-displacement.png' | relative_url }}" alt="Comparison of the refrigerant mass flows, inlet volume flows and required displacement at the same compressor speed." width="1201" height="1151" style="max-width:100%;height:auto" loading="lazy">
<figcaption>Items 2 and 3 describe the same percentage change. Using 11.68 m³/h gives 14.62%. Keeping 11.6758 m³/h gives 14.58% for both inlet volume flow and displacement.</figcaption>
</figure>
</details>

**Expansion valve and condenser.** The valve must meter 33.65% more refrigerant mass while its pressure drop falls from 9.563 to 9.292 bar. The valve’s flow rating and control setting would need to be checked at those conditions before deciding whether to resize or replace it. The compressor also draws about 0.19 kW more power in this model. With cabin cooling held fixed, that same extra 0.19 kW must leave through the condenser.

<details>
<summary>Handwritten comparison of power, COP and pressures</summary>
<figure>
<img src="{{ '/assets/images/refrigerant-work/d-power-cop-and-pressures.png' | relative_url }}" alt="Original calculations for the percentage changes in compressor power, cooling COP, condenser heat rejection and operating pressures." width="936" height="910" style="max-width:100%;height:auto" loading="lazy">
<figcaption>Item 4 should read (1.978397 − 1.79) / 1.79 × 100 = +10.52%. In item 7, divide the evaporator pressure change by the original 3.626 bar. Using both tabulated pressures gives (3.73075 − 3.626) / 3.626 × 100 = +2.89%. The comparison table uses full precision for the redesign before rounding.</figcaption>
</figure>
</details>

*Course data from the MAE 2210 Automobile Air-Conditioning System assignment, sections 1–6, and its R-1234yf workbook, Temperature Table, rows 13 and 22. Handwritten calculations by Russell Tan.*
