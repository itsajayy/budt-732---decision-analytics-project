# Retail Store Optimization

## Overview

This project develops a supply chain optimization model for a retail distribution network. The goal was to maximize total daily net profit by optimizing three major business decisions:

1. Product pricing
2. Warehouse facility selection
3. Vehicle routing and delivery planning

The project was completed for **BUDT732 Project 6** and builds on the retail distribution network from an earlier project. The final solution achieved a daily profit of **$55,261.43**, exceeding the baseline profit of **$48,000** and surpassing the 10% improvement benchmark of **$52,800**.

## Business Problem

A retail company operates a network of candidate warehouses and potential retail stores. The company must decide which warehouses to open, which stores to serve, how to price products, and how to route delivery vehicles while satisfying operational constraints.

The central business question is:

**How can the retailer maximize daily profit while satisfying pricing, warehouse capacity, store demand, and vehicle routing constraints?**

## Project Objective

The objective of this project was to create a feasible and profitable daily operations plan that determines:

* The optimal selling price
* Which warehouses should be opened
* Which stores should operate
* How stores should be assigned to warehouses
* How much stock each warehouse should hold
* Which delivery routes vehicles should follow

## Optimization Approach

The original problem required simultaneous decisions across pricing, facility location, store selection, inventory allocation, and vehicle routing. To make the problem more tractable, the project used a **decomposition approach**.

The optimization was broken into three sequential stages:

1. **Pricing Optimization**
2. **Facility Location Optimization**
3. **Vehicle Routing Optimization**

This approach allowed each stage to produce feasible inputs for the next stage.

## Step 1: Pricing Strategy

Initial attempts to optimize prices individually for each store created complications because neighboring stores had to satisfy price-gap constraints.

To guarantee feasibility, the project used a **uniform pricing strategy**.

```text id="u5f74x"
Uniform price = $38.00 per unit
```

By setting the same price across all stores, the price difference between neighboring stores became zero, automatically satisfying all neighbor price-gap constraints.

This also simplified demand estimation because store-level demand could be calculated as a fixed value using the provided linear demand functions.

## Step 2: Store Demand and Profit Calculation

After fixing the price at $38.00, demand was calculated for each store using the linear demand model provided in the project.

Store profit contribution was then calculated using:

```text id="dbvs6h"
Store Profit = Revenue - Product Cost - Transportation Cost
```

This helped identify whether each store generated positive value and allowed the optimization model to decide which stores should be served.

## Step 3: Facility Location Optimization

A **Mixed Integer Linear Programming (MILP)** model was formulated and solved using **Gurobi**.

The MILP model determined:

* Which warehouses to open
* Which stores to operate
* Which warehouse should serve each store
* Whether warehouse capacity constraints were satisfied

The model balanced revenue potential against:

* Warehouse rental costs
* Transportation costs
* Capacity limitations
* Store assignment feasibility

A key assumption was that each selected store must be served by a warehouse that can complete the delivery within the operational time constraint.

## Step 4: Vehicle Routing

After warehouse and store assignments were determined, a network-based vehicle route planning algorithm was used to construct delivery routes.

Because exact vehicle routing can be computationally difficult, the project used a **greedy heuristic** to build feasible delivery routes efficiently.

The routing algorithm respected:

* Truck capacity limit of 500 units
* Store unloading service time of 30 minutes
* Maximum route duration of 480 minutes per driver
* Warehouse-to-store travel times

The routing cost was subtracted from the MILP profit to calculate final retailer daily profit.

## Key Constraints

The optimization model considered the following business and operational constraints:

* Neighboring store prices must be within the allowed price gap
* If a store is opened, full demand must be satisfied
* Warehouse outbound volume cannot exceed capacity
* Stores can only be assigned to opened warehouses
* Each open store must be assigned to exactly one warehouse
* Each delivery truck can carry a maximum of 500 units
* Each route must be completed within 480 minutes
* Routes must start and end at the same warehouse

## Final Results

The final optimized solution achieved:

```text id="gbhaz7"
Maximum daily profit = $55,261.43
```

This represents an improvement over the current baseline profit:

```text id="ktwpg8"
Baseline profit = $48,000
```

The model exceeded the 10% improvement benchmark:

```text id="udv0ps"
10% improvement benchmark = $52,800
```

## Final Network Design

The solution opened **4 warehouses** and served **all 40 stores**.

### Warehouses Opened

| Warehouse   |  Capacity Used |
| ----------- | -------------: |
| Warehouse 3 | 1,159.16 units |
| Warehouse 4 | 1,298.01 units |
| Warehouse 6 | 1,214.05 units |
| Warehouse 7 | 1,328.71 units |

### Stores Operated

All 40 stores were operated:

```text id="nhxk2w"
Store IDs: 0–39
```

### Total Units Distributed

```text id="vaqn9i"
Total volume distributed = 4,999.93 units
```

### Total Delivery Routes

```text id="zi3du9"
Total delivery routes = 22
```

## Warehouse Assignments and Delivery Routes

### Warehouse 3

Warehouse 3 served 7 stores across 4 routes.

```text id="m8c3jz"
Route 1: W3 → Store 14 → Store 11 → Store 12 → W3
Route 2: W3 → Store 9 → Store 17 → Store 18 → W3
Route 3: W3 → Store 22 → Store 26 → W3
Route 4: W3 → Store 37 → W3
```

Total volume handled:

```text id="j1wgc4"
1,159.16 units
```

### Warehouse 4

Warehouse 4 served 9 stores across 5 routes.

```text id="mt546g"
Route 1: W4 → Store 15 → Store 16 → Store 19 → Store 24 → W4
Route 2: W4 → Store 2 → W4
Route 3: W4 → Store 23 → Store 20 → Store 25 → W4
Route 4: W4 → Store 32 → Store 30 → W4
Route 5: W4 → Store 36 → W4
```

Total volume handled:

```text id="xmhpkf"
1,298.01 units
```

### Warehouse 6

Warehouse 6 served 10 stores across 6 routes.

```text id="pbsddb"
Route 1: W6 → Store 21 → Store 29 → Store 28 → W6
Route 2: W6 → Store 8 → Store 4 → Store 1 → W6
Route 3: W6 → Store 27 → W6
Route 4: W6 → Store 34 → W6
Route 5: W6 → Store 7 → W6
Route 6: W6 → Store 39 → W6
```

Total volume handled:

```text id="hjrv8f"
1,214.05 units
```

### Warehouse 7

Warehouse 7 served 14 stores across 7 routes.

```text id="mmfw93"
Route 1: W7 → Store 33 → Store 38 → W7
Route 2: W7 → Store 13 → Store 5 → Store 6 → W7
Route 3: W7 → Store 31 → W7
Route 4: W7 → Store 3 → W7
Route 5: W7 → Store 10 → W7
Route 6: W7 → Store 0 → W7
Route 7: W7 → Store 35 → W7
```

Total volume handled:

```text id="gx3008"
1,328.71 units
```

## Key Findings

* The optimized solution opens all four candidate warehouses.
* All 40 stores are profitable and included in the final operating plan.
* Each warehouse operates near capacity, showing efficient facility utilization.
* The uniform price of $38.00 satisfies price-gap constraints while maintaining profitability.
* The routing heuristic successfully creates feasible delivery routes under truck capacity and driver time limits.
* Warehouse 7 serves the largest number of stores, while volume is balanced across all warehouses.
* The model provides an actionable daily operating plan that can be implemented immediately.

## Output Files

The optimization code generates three main output files:

```text id="es93ax"
warehouse.txt
store.txt
route.txt
```

### warehouse.txt

Lists the opened warehouses and the total stock required at each warehouse.

### store.txt

Lists every active store and the uniform selling price of $38.00.

### route.txt

Provides the vehicle delivery routes, including stop sequence and quantity delivered to each store.

## Tools & Technologies

* Python
* Google Colab
* Gurobi
* Mixed Integer Linear Programming
* Greedy heuristic algorithms
* Vehicle route planning
* Supply chain optimization
* Facility location modeling
* Network optimization
* Operations research

## Project Structure

```text id="mfed21"
732 finalized project/
│
├── README.md
├── .gitignore
│
├── BUDT732 Course Project.pdf
│
├── storedata.xlsx
├── whdata.xlsx
├── storett.xlsx
├── whtt.xlsx
│
├── storedata.pdf
├── whdata.pdf
├── storett.pdf
├── whtt.pdf
├── map.pdf
│
├── writing warehouse.txt
├── writing store.txt
└── writing route.txt
```

## Limitations

The model uses a decomposition approach rather than solving pricing, facility location, and routing as one fully integrated optimization problem. This makes the solution more practical and computationally manageable, but it may not guarantee a globally optimal solution across all decisions simultaneously.

Additional limitations include:

* Uniform pricing may leave some store-specific pricing profit unrealized.
* The greedy routing heuristic may not produce the absolute shortest possible routes.
* Routing feasibility is handled after facility assignment rather than fully integrated into the MILP.
* Demand is treated as deterministic once price is fixed.
* Real-world uncertainty such as traffic delays, demand variation, and labor availability is not included.

## Future Improvements

Future versions of this project could include:

* Integrated pricing, facility location, and routing optimization
* Store-specific dynamic pricing
* Stochastic demand modeling
* Exact or metaheuristic vehicle routing methods
* Sensitivity analysis on warehouse capacity and rental costs
* Scenario analysis for fuel cost increases
* Real-time traffic-adjusted routing
* Dashboard visualization of warehouse assignments and routes

## Conclusion

This project demonstrates how operations research can improve retail supply chain profitability. By combining uniform pricing, MILP-based warehouse selection, and heuristic vehicle routing, the model produced a feasible daily operations plan that increased profit from $48,000 to $55,261.43.

The final solution opens four warehouses, serves all 40 stores, distributes nearly 5,000 units, and creates 22 feasible delivery routes. The result is a practical and profitable network design that satisfies pricing, capacity, assignment, and vehicle routing constraints.
