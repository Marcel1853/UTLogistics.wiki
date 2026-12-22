🇩🇪 [Deutsche Version](Gemischte-Anbieter-und-Auftrags-Ausgabe)

# Mixed providers and job output

> [!NOTE]
> Needs the research “UTL: Loading control”, or the map setting “UTL features need research” turned off.

A provider can offer several goods, even from one chest. So that a train still takes only what its job
asks for, there are two tools that work together:

1. **Wagon filters** work right away, no wiring needed.
2. **The job output** puts the current job on the circuit network for your own circuits.

## 1. Wagon filters (“Load only the current job”)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="40" height="40" alt="">

During a delivery, UTL sets the cargo wagon slots to the goods of that job and locks the rest. A plain
inserter at a mixed chest then only loads what was ordered, because nothing else fits.

- It's on by default. You can turn it off per station (“Values” tab, “Load only the current job”) or
  for the whole map (map setting “Load only the current job (wagon filters)”).
- Every wagon gets filters for the goods of the job. How much gets loaded depends on the wait
  condition; if all inserters load at once, it can end up a little more than ordered.
- Wagons you filtered yourself are never touched.
- After the delivery, UTL frees the slots again.
- It doesn't work for fluids. Use the job output for those.

Example: one chest with iron plates, copper plates and gears, and one inserter to the wagon. For a job
of 1000 copper, the wagon only takes copper, so the inserter only loads copper.

> [!TIP]
> If an inserter is already holding something the wagon won't take, it waits with it. When jobs change
> often, the safest build is one chest per good with its own inserter, switched by the job output (see
> below). The scenario “UTL examples” is built like that.

## 2. The job output

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="40" height="40" alt="">

Next to every train stop there is a small job output, a small blue switch box (the depot output is
green; some older pictures on this page still show the old look). UTL places and removes it together
with the station; you can't build or mine it yourself. It carries the job of the train standing at the
station as signals. If several trains are heading here, only the one at the platform counts:

| | Signal | When | Value |
|---|---|---|---|
| | Good (item or fluid) | at the provider, while a train is loading here | positive: this much is to be loaded by this train |
| | Good (item or fluid) | at the requester, while a train is unloading here | negative: this much this train brings |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-id.png" width="24" height="24" alt=""> | UTL: Train number | while a delivery train is at the stop | the train's number |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-length.png" width="24" height="24" alt=""> | UTL: Train length (carriages) | same | locomotives + wagons |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-locos.png" width="24" height="24" alt=""> | UTL: Locomotives in the train | same | number of locomotives |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-wagons.png" width="24" height="24" alt=""> | UTL: Wagons in the train | same | number of wagons |
| | UTL: train loading here | same, at the provider | 1 |
| | UTL: train unloading here | same, at the requester | 1 |
| | UTL: Trains on their way here | while delivery trains are heading here (to the provider before loading, to the requester after) | number of trains |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-paused.png" width="24" height="24" alt=""> | UTL: Paused | while the station is paused – itself, its network or everything (see [Networks](Networks#pausing)) | 1 |

### Depot output

Depots have no deliveries. Instead of the job output they get the green depot output, which you turn on
and off with “Depot output” in the “Options” tab. It carries:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/depot-ausgabe.jpg" width="600" alt="Green depot output next to the depot">

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/depot-werte.jpg" width="600" alt="Values tab at a depot with the Depot output switch (German UI)">

| Signal | Value |
|---|---|
| UTL: Train number, train length, locomotives, wagons | while a train is here |
| UTL: Trains low on fuel | 1 if the train here should refuel, for example for a coal inserter that only runs when needed |
| UTL: Trains free in depot | free trains in all depots with this name |
| UTL: Trains on their way here | trains heading to this stop |
| UTL: Paused | 1 while the depot, its network or everything is paused |

The “loading here” and “unloading here” signals from the first table are for inserters that load and
unload at the same stop, for example at a [storage](Storage#inserters-in-both-directions).

You can turn the output off per station (“Options” tab, “Job output”) or for the whole map (map setting
“Job output at the train stop”). It then disappears. In the same tab you choose its position: beside the
train stop, or behind it (second tile from the rail, or directly at the rail). The wires stay connected.

> [!CAUTION]
> Don't wire the output to the station's input. The job would feed back into the station as stock.

### Example: one inserter per good

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/welt-mischlager.jpg" width="760" alt="Mixed storage: three chests, three inserters at the job output">

Three chests (iron, copper, gears), each with an inserter to the wagon. Connect the job output with a
red wire to all three inserters (the green wire already carries the chest contents to the station).
Give each inserter the condition “its good > 0”. Then only the inserter whose good is ordered right now
runs.

### Example: pumps for fluids

A provider with two tanks, water and crude oil, each with a pump to the wagon. Connect the job output to
both pumps with the conditions “water > 0” and “crude oil > 0”, so only the ordered fluid goes into the
wagon. At the requester use “water < 0”, because the value is negative there.

A delivery only ever carries one kind of fluid. Leftover fluid goes to a cleanup for that fluid, see
[cleanup](Fuel-cleanup-and-depots).

### Example: display at the station

Connect the output to a display panel and show “train number > 0” to see which train is at the
platform. Or use the train length to run only some of the inserters for short trains.

## Locked slots

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="40" height="40" alt="">

With “Locked slots per wagon” (“Values” tab, at the provider), this many slots per wagon and per good
stay empty when loading. UTL counts the train as that much smaller. Inserters use them to empty their hands.

Example: a wagon with 40 slots, 2 of them locked. With one good UTL orders at most 38 slots, with two goods at
most 36.
