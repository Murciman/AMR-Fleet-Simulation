# Robotic Order Picking Simulation (AnyLogic)

An AnyLogic simulation of a goods-to-person warehouse where mobile robots retrieve parts from storage racks and deliver them to drop-off conveyors. It uses real order history to compare four ways of dispatching a robot fleet.

![Warehouse floor plan used as the model layout](docs/images/floor-plan.jpg)

## The question

When an order line arrives, which robot should get it? A robot assigned to a fixed zone travels less, but it can sit idle while another zone is overloaded. A robot that roams the whole floor stays busy, but it travels farther and gets in other robots' way. This model runs the same month of demand through four dispatch policies so they can be compared on the same metrics.

## Dispatch strategies

Each strategy is a separate model in [`FinalModels/`](FinalModels):

| Strategy | Fleet | How a robot is chosen |
|---|---|---|
| [`regularZoning`](FinalModels/regularZoning) | 10 robots, one drop-off conveyor | Picks are released while fewer than 10 are in progress, and the next free robot takes each one |
| [`zoningWithFloaters`](FinalModels/zoningWithFloaters) | 9 zone-dedicated robots (3 per zone) + 3 floaters | A robot dedicated to the item's zone gets the job first. A floater takes it only when every robot in that zone is busy |
| [`nearestAvailableRobot`](FinalModels/nearestAvailableRobot) | 12 robots | The idle robot with the shortest path to the item gets the job |
| [`freeRoaming`](FinalModels/freeRoaming) | 12 robots | Any idle robot can take any job anywhere on the floor |

In all three multi-conveyor strategies, each robot unloads at whichever of the three drop-off conveyors is closest to the item's storage location.

## The model at a glance

| | |
|---|---|
| **Storage** | 2,292 storage locations on 4 shelf levels across 25 rack rows, split into 3 pick zones |
| **Inventory** | 1,581 SKUs (part reference + size) slotted into 1,963 stocked locations |
| **Demand** | 17,687 pick lines from 6,339 customer orders over 30 working days (8-hour shifts starting 07:00) |
| **Strategy runs** | A 25% sample of that demand (4,422 pick lines), released at their original timestamps |
| **Drop-off** | 3 conveyors feeding pick stations; robot unload time is triangular(3.9, 4.9, 5.9) s |
| **Scope** | Retrieval only. Racks start full and a picked slot is restocked immediately, so inbound replenishment is not modeled |

![Storage locations colored by pick zone](docs/images/zone-map.png)

## How it works

1. **Load the layout.** `warehouse_cell_mapping.csv` maps every rack location ID (for example `R-13-11`) to a cell in AnyLogic's storage system, with its SKU and zone. On startup the model checks each cell's rack, bay, shelf and coordinates against the mapping, so a layout change can't silently misplace inventory.
2. **Release orders.** Pick lines from the order file enter the queue at their real timestamps, converted to simulation time.
3. **Dispatch.** For each waiting line, the dispatcher finds a stocked, unreserved unit of the SKU, reserves it and assigns a robot using the strategy's rule.
4. **Retrieve and deliver.** The robot drives to the rack, retrieves the unit and carries it to the nearest drop-off conveyor, which takes it to a pick station.
5. **Record.** When the item reaches a pick station, the model records its total fulfillment time, and the robot returns to the pool.

![Storage location grid generated from the mapping file](docs/images/storage-location-grid.jpg)

## Metrics tracked

- Throughput (units per hour) and average fulfillment time, from order arrival to pick station
- Wait for robot assignment (average and maximum)
- Robot task time, travel distance per pick and fleet utilization
- Robot-blocking events, where one robot is stopped behind another (the three 12-robot strategies)
- Picks in progress per zone

<!--
## Results
Add a comparison table here once runs are final, e.g.:
| Strategy | Throughput (units/hr) | Avg fulfillment (min) | Max wait (min) | Utilization | Distance per pick (m) |
-->

## Repository layout

```
FinalModels/            The four strategy models compared in the study
  <strategy>/
    <strategy>.alp                    AnyLogic model
    warehouse_cell_mapping.csv        Location -> storage cell, SKU and zone
    Customer_Order_30_*.csv           Demand input
    3d/                               3D assets used by the model
data/
  Customer_Order_full.csv             Full raw order history the 30-day inputs were drawn from
docs/images/            Figures used in this README
archive/                Earlier development iterations (first ASRS trial, case-study and no-inbound models)
```

## Running a model

1. Install **AnyLogic 8.9.10**. Everyone on the team should use the same version, because older versions may not open files saved by newer ones.
2. Clone the repo and open one of the `.alp` files in `FinalModels/`.
3. Keep the CSV files in the same folder as the `.alp` file. The model reads them by relative path.
4. Run the `Simulation` experiment. The dashboard on `Main` shows the metrics listed above while the model runs.

## Team

Built by [@Murciman](https://github.com/Murciman), [@dcdean3326-netizen](https://github.com/dcdean3326-netizen) and [@nolannicassio](https://github.com/nolannicassio).

Working on the model? Read [CONTRIBUTING.md](CONTRIBUTING.md) first. AnyLogic files don't merge well, so the team has a few rules for avoiding conflicts.
