🇩🇪 [Deutsche Fassung](Netz-Kombinator)

# Network combinator

> [!NOTE]
> Needs the research “UTL: Network combinator” (after “UTL: Loading control”, with chemical science).

The UTL network combinator puts the state of a UTL network on the circuit network as signals. It doesn't
control anything by itself; what the signals do (a lamp, a display, a cargo landing pad …) is up to your
wiring.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/netz-kombinator.jpg" width="760" alt="Network combinator window, mode Demand (German UI)">

## Settings

Click the combinator to open its window:

| Field | What it does |
|---|---|
| **Network** | which network it reads, on its own surface and for its own team |
| **Include linked networks** | also counts linked networks (star), see [Networks](Networks) |
| **Output** | one of the five modes below |
| **Count goods on the way** | stock also counts goods that are in trains on their way to requesters |

At the bottom the window shows what it's putting out right now.

## The five modes

| Mode | Signals |
|---|---|
| **Stock** | per good, what providers in the network offer (storages: what's above the minimum) |
| **Storage stock** | per good, what's in the network's [storage stations](Storage) |
| **Demand** | per good, what requesters in the network are asking for, whether it's offered or not |
| **Shortage** | per good, what requesters need and nobody in the network offers |
| **Trains** | UTL signals, see below |

In Trains mode it counts the trains whose home depot is in this network:

| Signal | What it means |
|---|---|
| UTL: Trains in total | all trains of the network |
| UTL: Trains free in depot | waiting for a job |
| UTL: Trains on the way | doing a job |
| UTL: Running deliveries | jobs in the network |
| UTL: Trains low on fuel | should refuel soon |
| UTL: Trains without path | can't find a path |
| UTL: Trains from linked networks working here | trains from other networks helping out here |
| UTL: Trains of this network working elsewhere | own trains helping out somewhere else |

The values update about once a second.

## Examples

- **Lamp:** mode “Shortage” and a lamp with the condition **[Copper plate] > 0**. It lights up as soon
  as copper is missing.
- **Too few trains:** mode “Trains” with the condition **[UTL: Trains free in depot] = 0**. Time for
  more trains.
- **Space Age:** wire mode “Shortage” to a cargo landing pad and turn on “Set requests” there. Whatever
  the rail network is missing gets requested from orbit. UTL itself never sends anything to platforms.

## See it in action

- Scenario “UTL examples”: at the start there's a network combinator in Trains mode with a lamp. It
  lights up while a train is on a delivery.
- Tips & tricks: “Network combinator”.
