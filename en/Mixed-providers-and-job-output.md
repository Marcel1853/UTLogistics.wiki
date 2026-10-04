🇩🇪 [Deutsche Version](Gemischte-Anbieter-und-Auftrags-Ausgabe)

# Mixed providers and job output

> [!NOTE]
> Needs the research **“UTL: Loading control”** (or the map setting “UTL features need research” =
> off).

A provider may offer several goods – even from **one** chest. So that a train still only takes what
its job asks for, there are two tools that work together:

1. **Wagon filters** – no wiring, works right away.
2. **Job output** – the running job as circuit signals, for your own circuits.

## 1. Wagon filters (“Load only the current job”)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="40" height="40" alt="">

While a delivery runs, UTL sets the cargo wagon slots to the goods of that job and locks the rest. A
plain inserter at a mixed chest then loads only what was ordered – everything else simply does not
fit.

- Default: **on**. Can be switched off per station (“Values” tab, checkbox **“Load only the current
  job”**) or for the whole map (map setting “Load only the current job (wagon filters)”).
- Every wagon gets filters for the goods of the job (since 0.0.12; before, only the first wagon did, and
  goods at the rear wagons never got into the train). How much is loaded is decided by the load
  condition – if all inserters load at once, it can end up slightly more than ordered.
- Wagons where **you** set filters yourself are never touched.
- After the delivery UTL frees the slots again.
- It does not work for **fluids** – that is what the job output is for.

**Example:** one chest with iron plates, copper plates and gears, one inserter to the wagon. A job for
1000 copper → the wagon only accepts copper, the inserter only loads copper.

> [!TIP]
> **About the inserter's hand:** an inserter already holding a good that the wagon does not accept
> waits with it. With frequently changing jobs, **one chest per good with its own inserter**, enabled
> by the job output (see below), is the safest build. The scenario “UTL examples” is built that way.

## 2. The job output

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="40" height="40" alt="">

Next to every train stop sits a small **job output**. UTL places and removes it together with the
station; it cannot be built or mined. It carries the running jobs of this station as signals:

| | Signal | When | Value |
|---|---|---|---|
| | Good (item or fluid) | at the **provider**, while deliveries are open | **positive**: this much is to be loaded here |
| | Good (item or fluid) | at the **requester**, while deliveries are on their way | **negative**: this much is arriving here |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-id.png" width="24" height="24" alt=""> | UTL: Train number | while a delivery train stands at the stop | the train's number |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-length.png" width="24" height="24" alt=""> | UTL: Train length (carriages) | same | locomotives + wagons |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-locos.png" width="24" height="24" alt=""> | UTL: Locomotives in the train | same | number of locomotives |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-wagons.png" width="24" height="24" alt=""> | UTL: Wagons in the train | same | number of wagons |
| | UTL: train loading here | same, at the provider | 1 |
| | UTL: train unloading here | same, at the requester | 1 |
| | UTL: Trains on their way here | while delivery trains are heading to this station (to the provider before loading, to the requester after loading) | number of trains |

### Depot output

Depots have no deliveries. Instead of the job output they get the green **depot output**
(switched on and off as “Depot output” in the “Values” tab). It carries:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/depot-ausgabe.jpg" width="600" alt="Green depot output next to the depot">

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/depot-werte.jpg" width="600" alt="Values tab at a depot with the Depot output switch (German UI)">

| Signal | Value |
|---|---|
| UTL: Train number, train length, locomotives, wagons | while a train stands here |
| UTL: Trains low on fuel | 1 if the train standing here should refuel – e.g. for a coal inserter that only runs when needed |
| UTL: Trains free in depot | free trains of all depots with this name |
| UTL: Trains on their way here | trains heading to this stop |

The last two signals of the first table (new in 0.0.8) switch inserters that load **and** unload at the same stop – for
example at a [storage](Storage#inserters-in-both-directions).

The output can be switched off per station (“Values” tab, “Job output”) or for the whole map (map
setting “Job output at the train stop”); it then disappears.

> [!CAUTION]
> Do **not** wire the output to the station's input – the job would then feed back into the station
> as stock.

### Example: one inserter per good

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/welt-mischlager.jpg" width="760" alt="Mixed storage: three chests, three inserters at the job output">

Three chests (iron, copper, gears), each with an inserter to the wagon. Wire the job output with a
**red** wire to all three inserters (the green one already carries the chest contents to the
station). Each inserter gets the condition “*its good* > 0”. Then only the inserter whose good is
currently ordered runs.

### Example: pumps for fluids

A provider with two tanks (water and crude oil), each with a pump to the wagon. Connect the job output
to both pumps, condition “water > 0” and “crude oil > 0”. That way only the ordered fluid flows into
the wagon. At the requester use “water < 0” – the value is negative there.

A delivery always brings only **one** kind of fluid. Leftover fluid goes to a cleanup for
that fluid, see [cleanup](Fuel-cleanup-and-depots).

### Example: display at the station

Connect the output to a display panel and show “train number > 0” – so you can see which train is at
the platform. Or use the train length to run only some of the inserters for short trains.

## Locked slots

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="40" height="40" alt="">

With **“Locked slots per wagon”** (“Values” tab, at the provider), this many slots per wagon stay empty
when loading. UTL counts the train's capacity as smaller accordingly.
