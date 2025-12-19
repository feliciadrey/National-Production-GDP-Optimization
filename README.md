# Prescriptive Data Science – National Production Structure Optimization (LP & MILP)

## Project Overview
This repository implements two optimization models (Linear Programming and Mixed-Integer Linear Programming) in Pyomo to maximize national GDP across four key sectors: Agriculture (A), Manufacturing (M), Services (S), and Infrastructure (I). The first model (Scheme 1) incorporates an inter-sector input–output system, while the second model (Scheme 2) ignores input–output linkages and introduces binary decisions to switch sectors on or off based on their contribution to GDP.[1]

### Problem formulation – Scheme 1 (LP)
Scheme 1 formulates a Linear Programming model to maximize GDP as the sum of sectoral value added:
- Value added coefficients: A = 0.6, M = 0.8, S = 0.75, I = 0.9.[1]
- Decision variables: sector outputs \(p_A, p_M, p_S, p_I\) and export quantities per sector.[1]
- Objective:  
  \(\max \text{GDP} = 0.6 p_A + 0.8 p_M + 0.75 p_S + 0.9 p_I\).[1]

The model includes:
- Input–output constraints for all four sectors, ensuring sectoral output covers inter-industry demand plus final domestic demand (dA = 50, dM = 75, dS = 50, dI = 40).[1]
- Labor constraint: 2·pA + 3·pM + 1·pS + 3·pI ≤ 1000.[1]
- Capital constraint: 1.1·pA + 2.0·pM + 0.8·pS + 2.5·pI ≤ 1200.[1]
- Emissions constraint: 0.5·pA + 0.9·pM + 0.3·pS + 1.1·pI ≤ 400.[1]
- Export capacity constraints per sector (percentage and absolute caps).[1]
- Fiscal constraint: pI ≤ 120 (government budget for infrastructure).[1]

### Key results – Scheme 1 (LP)
Using the `highs` solver, the LP model produces the following optimal solution:[1]

- Agriculture (pA): ≈ 98.43  
- Manufacturing (pM): ≈ 142.05  
- Services (pS): ≈ 192.21  
- Infrastructure (pI): ≈ 61.60  
- Maximum GDP: ≈ 372.29.[1]

The Services sector becomes the largest GDP contributor due to a combination of relatively high output and a strong value added coefficient (0.75), suggesting that policies that support services can provide strong leverage for national growth. Labor and capital constraints are binding in shaping the optimal solution, indicating that relaxing these resources would likely increase feasible sectoral outputs and overall GDP, while tightening them would reduce economic capacity.[1]

***

## Scheme 2 – MILP without Input–Output System

### Problem formulation – Scheme 2 (MILP)
Scheme 2 models a Mixed-Integer Linear Program that removes the input–output structure and instead assumes a 60% increase in final demand for all sectors, while allowing some sectors to be completely shut down if they are not economically attractive.[1]

- Binary variables: yA, yM, yS, yI ∈ {0,1} to indicate whether each sector is active.[1]
- Continuous variables: sector outputs pA, pM, pS, pI ≥ 0.[1]
- If a sector is active, its output must at least meet the scaled final demand, e.g.:  
  - pA ≥ 1.6·50·yA  
  - pM ≥ 1.6·120·yM  
  - pS ≥ 1.6·80·yS  
  - pI ≥ 1.6·64·yI.[1]
- Big-M style upper bounds ensure p = 0 when a sector is off (p ≤ 1000·y).[1]
- Resource constraints (labor, capital, emissions), export capacities, and infrastructure budget remain in place.[1]
- Objective: maximize GDP with the same value added coefficients as in Scheme 1.[1]

### Base results – Scheme 2 (MILP)
With the original labor (1000) and emissions (400) limits, the optimal MILP solution is:[1]

- Active sectors: Agriculture, Services, Infrastructure (yA = 1, yS = 1, yI = 1)  
- Inactive sector: Manufacturing (yM = 0, pM = 0).[1]
- Outputs:  
  - pA = 200.00  
  - pM = 0.00  
  - pS = 200.00  
  - pI = 120.00.[1]
- Maximum GDP: ≈ 378.00 (higher than Scheme 1 because the model can shut down inefficient sectors and reallocate resources).[1]

Contribution to GDP (base MILP):

| Sector        | Active? | Output | Value Added Coef. | GDP Contribution |
|--------------|:-------:|-------:|------------------:|-----------------:|
| Agriculture   | 1       | 200.00 | 0.60              | 120.00           |
| Manufacturing | 0       | 0.00   | 0.80              | 0.00             |
| Services      | 1       | 200.00 | 0.75              | 150.00           |
| Infrastructure| 1       | 120.00 | 0.90              | 108.00           |
| **Total**     |         |        |                   | **378.00**       |[1]

This solution shows that, under the given constraints, Manufacturing is not activated because its resource usage versus value added is less attractive than other sectors, so the model concentrates labor, capital, and emissions on Agriculture, Services, and Infrastructure.[1]

***

## Scenario analysis – Emissions and Labor Tightening

### Stricter emissions cap
When the national emissions limit is tightened from 400 to 250, while keeping other constraints unchanged, the optimal solution becomes:[1]

- Active sectors: Agriculture, Services, Infrastructure (same set as base MILP).[1]
- Outputs:  
  - pA ≈ 154.72  
  - pM = 0.00  
  - pS = 200.00  
  - pI ≈ 102.40.[1]
- Maximum GDP: ≈ 334.99.[1]

The reduction in output for Agriculture and Infrastructure (both relatively emission-intensive) indicates that a tighter emissions cap forces the system to scale down high-emission sectors and prioritize more emission-efficient activities, with an inevitable reduction in total GDP.[1]

### Stricter labor cap
When the labor constraint is tightened from 1000 to 500 (with emissions back at 400), the optimal MILP solution changes structure:[1]

- Active sectors: Agriculture and Services only (yA = 1, yS = 1), Manufacturing and Infrastructure are shut down (yM = 0, yI = 0).[1]
- Outputs:  
  - pA = 150.00  
  - pM = 0.00  
  - pS = 200.00  
  - pI = 0.00.[1]
- Maximum GDP: ≈ 240.00.[1]

Under a tight labor market, the model drops labor-intensive sectors (especially Infrastructure and Manufacturing) and concentrates on Agriculture and Services, which provide better GDP per unit of labor, but at the cost of substantially lower total GDP compared to both the LP and base MILP scenarios.[1]
