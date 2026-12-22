🇩🇪 [Deutsche Version](Netzwerke)

# <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-network.png" width="40" height="40" alt=""> Networks

## One name per station

Every station has one network name, set in the “Network” field at the top of the station window. Empty
means `default`. Two stations only work together if the name is exactly the same. There are no numbers
or bitmasks, just names, and you can have as many networks as you like.

This counts for every role:

| Role | What the network does |
|---|---|
| Provider | offers only to requesters with the same name |
| Requester | is only served by providers with the same name |
| Depot | gives its trains only to that network |
| Fuel station | a train only refuels in its own network |
| Cleanup | a train is only emptied in its own network |

If you want one big network, leave the field empty everywhere.

To pick a network, use the drop-down; it lists every network already on the map. The pencil button
renames the home network or lets you type a new name (Enter applies).

### Example: two separate systems

| Station | Network |
|---|---|
| Iron mine, iron smelter, depot “Ore depot” | `Ore` |
| Plate storage, plate consumers, depot “Plate depot” | `Plates` |

Ore trains never take a plate job and the other way round. Each system needs its own depot, fuel
station and cleanup, unless you link the networks.

## Linking networks

> [!NOTE]
> This needs research: “UTL: Network links I”, II and III allow 1, 2 and 3 partners per network. If the
> map setting “UTL features need research” is off, you get 3 partners right away.

Linked networks help each other: the trains, depots, fuel stations and cleanups of one also serve the
other. A link is shaped like a star:

- One network is the center, and the networks linked to it are its partners.
- Center and partners help each other in both directions.
- Partners don't help each other. They only share the center.
- A network can be in only one star. A partner can't have partners of its own and can't be linked to a
  second center. That way half the map can't end up as one network by accident.
- Links count per surface and per team. Networks on Nauvis and on Vulcanus are linked separately, even
  if they have the same name.

### Example: a center with three partners

This needs “Network links III”.

| Network | Role | helps and gets help from |
|---|---|---|
| `Iron` | center | `Copper`, `Coal`, `Stone` |
| `Copper` | partner | only `Iron` |
| `Coal` | partner | only `Iron` |
| `Stone` | partner | only `Iron` |

A free train from the iron depot takes copper, coal and stone jobs. A copper train can take an iron
job, but never a coal job.

### Example: reserve depot

Put a depot in its own network `Reserve` and link `Ore` and `Plates` to it, with `Reserve` as the
center. The reserve trains serve both systems, and ore and plate stations still ignore each other.

### Example: a network without its own trains

A small network `Copper` has no depot but is a partner of `Iron`. The iron trains then do all the
copper jobs too, and they use the fuel station and cleanup of `Iron`.

### Where to set it up

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/netz-verbunden-mit.jpg" alt="Station window: network Kupfer, linked with Eisen (centre)">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-netzwerke.jpg" width="760" alt="Manager, Networks tab">

There are two places, and both do the same. A link always counts for the whole network on that
surface, not just for one station.

- **Station window:** the box “Linked with” below the home network.
  - Pick a network from the list (it only shows networks that are still free), or make a new one with
    “New” and link it right away.
  - Each partner shows up as a button below. Click it to remove the link.
  - If your network is itself a partner, the button shows its center (“… (centre) ×”). Click it to
    leave the star.
- **UTL Manager, “Networks” tab:** pick a network on the left, then add and remove partners above the
  station list the same way.

The counter shows how many partners you use and how many you're allowed, for example
`Linked with (2 / 3)`. When you reach the limit, the tooltip names the research for more.

The UTL Manager shows the network in brackets after the station name when it isn't `default`. Links
look like `[Iron ↔ Copper, Coal]` for a center and `[Copper → Iron]` for a partner.

### Why a link is refused

| Message | What it means |
|---|---|
| “This network is a partner of “…” – partners cannot have partners of their own.” | Leave the star first, then the network can become a center. |
| “This network is already a partner of another network and cannot have partners of its own.” | Same as above. |
| ““…” is already linked with another network.” | The network you picked is already in a star. |
| ““…” already has partners of its own and cannot become a partner.” | A center can't become a partner. |
| “Research does not allow more partners yet.” | Research the next “UTL: Network links” tier. |
| “A network cannot be linked with itself.” | – |
| “No free network – create one with “New”.” | All other networks are already in stars. |

## Pausing

Before rebuilding, it helps to let a network or a station run empty. There are three switches:

- **Everything:** <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-pause-all.png" width="24" height="24" alt=""> the pause button in the shortcut bar (UTL logo with a red pause sign). One click pauses all
  networks, a second click resumes. The UTL Manager then shows “ALL PAUSED” in its title bar.
- **One network:** UTL Manager, tab “Networks”, select the network and click “Pause network”. The button turns
  red (“Resume network”), and the list marks the network as paused.
- **One station:** switch “Station paused” in the station window, “Options” tab. It also works with the signal
  “UTL: Station paused” on a settings combinator or in a blueprint.

Pausing a network or everything is for admins, team leaders and members with the right (UTL Manager, tab
[Rights](UTL-Manager-and-alerts#rights)); “everything” means everything of your own team.

Paused means: no new deliveries. Running deliveries finish, then the trains go to the depot and wait there.
Trains from a paused depot don't get new jobs either. The station window shows why a station is paused, and
the job output carries the signal “UTL: Paused” (1), for example for a lamp.

## Through the space elevator (Space Exploration)

With Space Exploration, a network can also deliver through a finished space elevator. The network with
the same name on the planet and in orbit then counts as one. Turn it on with “Deliver via space
elevator” in the station window (network section) or in the UTL Manager, “Networks” tab. Details:
[Space elevator](Space-elevator).

## Common mistakes

> [!WARNING]
> A typo or a different capital letter makes a different network. Picking the network from the list
> is safer than typing it.

- **Depot in the wrong network:** you get the alert “network “…”: … requests have been waiting for a
  free train for over … minutes”, even though trains are waiting.
- **Fuel station in the wrong network:** trains low on fuel aren't sent (see
  [Fuel, cleanup and depots](Fuel-cleanup-and-depots)).
- **Typo or capital letter:** `Ore` and `ore` are different networks and don't work together.
- **Linking two stars:** that isn't possible, a network can be in only one star.
