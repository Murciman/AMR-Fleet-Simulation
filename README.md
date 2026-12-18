# Autonomous Mobile Robot Retrieval System: AnyLogic Simulation Study

How many robots does a goods-to-person warehouse need, and how should they be assigned? This AnyLogic model rebuilds a real footwear warehouse and its order history, then tests four robot assignment strategies at six fleet sizes (24 runs) to find the setup that moves the most orders with the least congestion.

![3D view of the AnyLogic model: storage racks, mobile robots and drop-off conveyors](docs/images/model-3d-overview.jpg)

## Key results

- **Recommendation: 21 robots using Nearest Available dispatch.** That setup had the highest throughput of all 24 runs (29.0 units per hour, 145 of 157 orders completed), the fastest average fulfillment at 21 robots (27.6 min) and the fewest traffic events.
- **Throughput levels off at about 21 robots.** Adding robots beyond that adds no output, and no setup keeps up with the 31.4 orders per hour arriving.
- **Strategy matters most when the fleet is small.** With 9–15 robots, Fixed Zones gives the best output. At 21 or more robots the four strategies end up within about 1–2 units per hour of each other.
- **Congestion scales fast.** Going from 9 to 24 robots raises traffic events up to 8x. Free Roam is the worst at 24 robots (4,208 events), and Nearest Available is the lowest (2,456).

## The problem

Order picking accounts for roughly 55% of warehouse operating costs ([Tavira et al., 2024](#references), citing De Koster et al.). Goods-to-person robots cut the walking, but how much faster the operation gets depends on fleet size and on how robots are assigned to picks. Add too few robots and orders queue up. Add too many and the robots block each other in the aisles. Simulation lets you test both without disrupting a live floor.

## The warehouse

| | |
|---|---|
| **Site** | Footwear manufacturing warehouse in Sherbrooke, Quebec ([de Assis et al., 2025](#references)) |
| **Storage** | 3,384 storage bins, 4 levels tall, in 3 storage zones |
| **Inventory** | 1,581 SKUs, each in a fixed bin from the case study's layout |
| **Demand** | Peak month (Jan–Feb): 17,687 picks. Each run uses a 5-hour window of 157 orders (about 31.4 per hour) |
| **Robots** | 1.5 m/s travel speed ([HAI Robotics](#references)); pick time triangular(3.9, 4.9, 5.9) s |
| **Drop-off** | 3 conveyors; each robot unloads at the one nearest the item |
| **Scope** | Outbound only. Racks stay stocked, so receiving and restocking traffic isn't modeled |

![Storage locations colored by pick zone](docs/images/zone-map.png)

<details>
<summary>Floor plan and storage location grid</summary>

![Warehouse floor plan](docs/images/floor-plan.jpg)
![Storage location grid generated from the mapping file](docs/images/storage-location-grid.jpg)

</details>

## Robot assignment strategies

Each strategy is its own model in [`FinalModels/`](FinalModels) and was run at 9, 12, 15, 18, 21 and 24 robots.

| Strategy | Folder | How a robot gets a pick |
|---|---|---|
| **Fixed Zones** | [`regularZoning`](FinalModels/regularZoning) | Each robot works one zone only |
| **Zoning + Floaters** | [`zoningWithFloaters`](FinalModels/zoningWithFloaters) | Zoned robots, plus 3–6 floaters that help any zone once that zone's own robots are busy |
| **Nearest Available** | [`nearestAvailableRobot`](FinalModels/nearestAvailableRobot) | The closest idle robot takes each pick (shortest-path dispatch) |
| **Free Roam** | [`freeRoaming`](FinalModels/freeRoaming) | Any idle robot can take any pick; there are no zones |

## How the model works

![AnyLogic process flow](docs/images/process-flow.jpg)

1. **An order enters the queue** at its real timestamp from the order history.
2. **The SKU is matched to its bin.** `warehouse_cell_mapping.csv` maps every rack location (for example `R-13-11`) to a cell in AnyLogic's storage system. On startup the model checks each cell's rack, bay, shelf and coordinates against the mapping, so a layout change can't silently misplace inventory.
3. **A robot is dispatched** when one is free, using the strategy's rule.
4. **The robot retrieves the item** and delivers it to the nearest of the three drop-off conveyors.
5. **The bin is restocked and the times are logged.**

![Mobile robots retrieving from the racks](docs/images/model-3d-robots.jpg)

## Results

### Head to head at 21 robots

21 robots is where throughput levels off for every strategy.

| Strategy | Orders done | Units / hr | Avg fulfillment | Utilization | Traffic events |
|---|---|---|---|---|---|
| Fixed Zones | 139 / 157 | 27.8 | 31.1 min | 90.5% | 2,563 |
| Zoning + Floaters | 141 / 157 | 28.2 | 31.2 min | 90.7% | 2,867 |
| **Nearest Available** | **145 / 157** | **29.0** | **27.6 min** | 88.2% | **2,528** |
| Free Roam | 140 / 157 | 28.0 | 33.7 min | **93.8%** | 3,150 |

Nearest Available leads on output, speed and traffic, but only by 1.2 units per hour. Some orders are still open at the end of every run because the 5-hour window closes while robots are still carrying them.

### Throughput

Output climbs until about 21 robots, then levels off near 28–29 units per hour, below the 31.4 per hour arrival rate.

![Throughput by fleet size](docs/images/throughput.png)

### Fulfillment time

Average order time falls by half or more as the fleet grows from 9 to 24 robots. With 9–12 robots Fixed Zones is fastest. Past 18 robots the strategies are close, and the fastest average overall is Nearest Available at 24 robots (25.7 min).

![Average fulfillment time by fleet size](docs/images/fulfillment-time.png)

### Congestion

More robots means far more blocking. Free Roam spreads dense traffic across more aisles, while Nearest Available keeps robots on shorter paths.

![Traffic interference events by fleet size](docs/images/traffic.png)

![Robot density on each path segment, Free Roam vs Nearest Available (blue = low, red = high)](docs/images/congestion-map.jpg)

### Validation

- **Flow balance:** requests = completed + outstanding in every run
- **Throughput match:** simulated picks checked against historical picks
- **Visual check:** robot routes checked against the real floor plan

## Tradeoffs

| Choice | Gains | Costs |
|---|---|---|
| More robots | Output rises to about 28–29/hr by 21 robots | Traffic events rise up to 8x |
| Fixed Zones | Best output with 9–15 robots | Lowest output at 21 robots |
| Zoning + Floaters | Tracks Fixed Zones closely | Never the top throughput |
| Nearest Available | Fastest at 21–24 robots | Lowest output with 9–12 robots |
| Free Roam | Highest utilization at 24 robots (91%) | Most traffic at 24 robots (4,208 events) |

## Limitations and next steps

**Limitations:** only a 5-hour window (157 orders), the AnyLogic Personal Learning Edition run limit. No inbound or restocking traffic. Robot speed and pick time are assumed, not measured. One unit per order line. Each configuration was run once.

**Next steps:**
- test other dispatch rules (FIFO, SPT, EDD)
- run replications to get confidence intervals
- simulate longer windows with a full license
- test extra drop-off stations, since output levels off below the arrival rate

## Repository layout

```
FinalModels/            The four strategy models
  <strategy>/
    <strategy>.alp                    AnyLogic model
    warehouse_cell_mapping.csv        Bin -> storage cell, SKU and zone
    Customer_Order_30_*.csv           Demand input
    3d/                               3D assets used by the model
data/
  Customer_Order_full.csv             Full raw order history the inputs were drawn from
docs/images/            Figures used in this README
archive/                Earlier development models (first ASRS trial, case-study and no-inbound versions)
```

## Running a model

1. Install **AnyLogic 8.9.10**. The Personal Learning Edition works within its run-time limit.
2. Clone the repo and open one of the `.alp` files in `FinalModels/`.
3. Keep the CSV files in the same folder as the `.alp` file, because the model reads them by relative path.
4. Set the fleet size on `Main` (`numRobots` / `totalRobots`), then run the `Simulation` experiment. The dashboard on `Main` shows throughput, fulfillment time, robot utilization, distance per pick and traffic events while the model runs.

## Team

Demetri Dean, Nolan Nicassio and Akarsh Sharma.

Working on the model? Read [CONTRIBUTING.md](CONTRIBUTING.md) first. AnyLogic files don't merge well, so the team has a few rules for avoiding conflicts.

## References

- de Assis, R. F., de Paula Ferreira, W., & Ouhimmou, M. (2025). Order picking dataset from a warehouse of a footwear manufacturing company. *Data in Brief, 61*, 111837. https://doi.org/10.1016/j.dib.2025.111837
- Qin, Z., Yang, P., Gong, Y., & de Koster, R. B. M. (2024). Performance analysis of multi-tote storage and retrieval autonomous mobile robot systems. *Transportation Science, 58*(5), 1033–1055. https://doi.org/10.1287/trsc.2023.0397
- Tavira, N., Jr., Sharotry, A., Jimenez, J. A., Marolt, J., & Lerher, T. (2024). Multi-method modeling and simulation of a vertical lift module with an integrated buffer system using AnyLogic. In *Proceedings of the 2024 Winter Simulation Conference*. IEEE. https://informs-sim.org/wsc24papers/con315.pdf
- HAI Robotics. (n.d.). HaiPick A42T autonomous case-handling robot: Up to 1.5 m/s travel speed. Mobile-Robots.com. https://www.mobile-robots.com/?p=326
