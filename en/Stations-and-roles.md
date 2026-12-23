🇩🇪 [Deutsche Version](Stationen-und-Rollen)

# Stations and roles

## Two station types

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/combinator-fenster.jpg" width="700" alt="Window of the UTL station combinator">

UTL has two building blocks that do the same thing. Use whichever you like.

| | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-stop.png" width="32" height="32" alt=""><br>UTL train stop | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-combinator.png" width="32" height="32" alt=""><br>UTL station combinator |
|---|---|---|
| Setup | replaces the normal train stop; you can build it over an existing one | stands next to a normal train stop |
| Wires | chests and tanks to the stop | chests and tanks to the input, the output (red or green) to the stop |
| Window | own window like Factorio's train stop window, tabs “Goods”, “Values”, “Options” and “Trains” | own window, tabs “Station”, “Values” and “Options” |
| Power | none | none |

The combinator is handy for stations you already have: put it next to the stop, wire its output to the
stop and the chests to its input. Until the output is connected to a stop, its window says “No train
stop: wire the output to a normal train stop”. Like a train stop, it opens with a click from far away.

### Ports (Cargo Ships)

With the [Cargo Ships](https://mods.factorio.com/mod/cargo-ships) mod, ports become UTL stations and
ships deliver like trains. The UTL port comes with the research “Unified Train Logistics”; a normal port
works too if you put a station combinator next to it. Ports and train stops can share a network, because
UTL only sends a vehicle that can reach both provider and requester. Ships need their own depot (a port
with the Depot role). Ships can't turn around, so place ports and the depot so the ship reaches them
going forward, for example on a loop.

The “Blueprint: rail ↔ waterway” button in the shortcut bar swaps rails and waterways, signals and buoys,
and train stops and ports in the blueprint you're holding. Click again to swap back.

## Roles

Each station has one kind: a normal station (provider or active provider and/or requester), depot, fuel
station, cleanup or storage.

| Role | What it does |
|---|---|
| **Provider** | Goods with a positive value on the input are offered and picked up. |
| **Active provider** | The station gets emptied even if nobody asks for the goods, like the active provider chest. See below. |
| **Requester** | Goods with a negative value on the input or in the request slots are delivered. |
| Provider + requester | A buffer: both at the same station. |
| **Depot** | Free trains wait here for jobs. |
| **Fuel station** | Trains low on fuel come here and inserters fill the locomotives. |
| **Cleanup** | Trains with leftover cargo are emptied here. |
| **Storage** | Takes goods in and gives them out, between a minimum and a maximum per good. See [Storage](Storage). |

Depot, fuel station and cleanup can't be combined with each other or with provider/requester. They're
explained under [Fuel, cleanup and depots](Fuel-cleanup-and-depots). Provider and active provider can't
be combined either.

### Active provider

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/station-aktiver-anbieter.jpg" width="440" alt="Roles in the station window: Active provider ticked">

An active provider gives its goods away even if nobody requests them. Use it to keep a station empty
or to clear something out. The goods go in this order:

1. to requesters, ahead of all normal providers,
2. to storage stations up to their maximum, even if they are already above their minimum (normal
   providers only fill a storage that is below its minimum),
3. to cleanup stations that accept the goods.

Small rests go too: for an active provider its own provide threshold counts, not the request threshold
of the requester. Lower it (for example to 1) if the station should really get empty. A rest only goes to a
storage once the stock has not changed for 5 minutes, so a running mine still sends full trains.
“Minimum load per trip” still counts; a rest below it stays, but the next provider still delivers. The scenario
[UTL active provider](Scenarios-and-tips) shows it round by round.

### What a station sees

UTL reads all signals on the input (on a UTL train stop: on the stop itself) and subtracts the request
slots. That gives one net amount per good:

- positive and at least the provide threshold: an offer (only with the Provider role),
- negative and at least the request threshold: a demand (only with the Requester role).

So you can also skip the request slots and make the negative signals yourself, with a constant
combinator or your own circuit.

## Requests are a target stock

The Requests section has 20 slots. Left-click picks the good or changes the amount (in items or
stacks), right-click clears the slot. It works like a constant combinator with negative values on the
input, without the wires.

The pipette (Q) puts the good of a filled slot in your hand. It works the other way round too: click an empty
slot while holding a good, and it's entered there.

![Pipette in the station window: hover over a good, press Q, and it's in your hand](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-pipette.png)

The amount is the stock you want to have, and only what's missing gets delivered:

> [!IMPORTANT]
> **demand = target − in stock − already on the way**

Example: target 8000, and 1536 are in the chests, so 6464 are missing. If one train holds 8000, one
train goes and brings it all. If you want several trains at once, set a higher target, say 32000. A
train only leaves once the demand reaches the request threshold.

> [!TIP]
> Because UTL counts what is already on the way, it doesn't send a second train for the same demand.

## Values (“Values” tab)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/station-werte.jpg" alt="Values tab of a provider">

Which values you see depends on the role. The grey ⟲ button resets a value.

| | Value | What it does |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-min-train-length.png" width="24" height="24" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-train-length.png" width="24" height="24" alt=""> | Min./max. train length | Only trains with this many carriages, locomotives included. 0 = any. Works for provider, requester, fuel station, cleanup and depot. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-trains.png" width="24" height="24" alt=""> | Max. trains | At most this many trains at the station or on the way at the same time. Works for every role. 0 = no limit (depot: one train). The vanilla train limit of the stop counts as well; use one or both. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="24" height="24" alt=""> | Job output | Turns the small output next to the stop on or off (see [job output](Mixed-providers-and-job-output)). Now in the “Options” tab, see below. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-threshold.png" width="24" height="24" alt=""> | Provide threshold | A good is only offered from this amount on. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-stack-threshold.png" width="24" height="24" alt=""> | Provide stack threshold | The same in stacks (items only). Counts when it's higher than the provide threshold. 0 = off. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-priority.png" width="24" height="24" alt=""> | Provide priority | Providers with a higher priority are used first. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="24" height="24" alt=""> | Locked slots per wagon | This many slots per cargo wagon and per good stay free when loading, so inserters can empty their hands. With “Load only the current job” they stay filtered to the good. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-min-load.png" width="24" height="24" alt=""> | Minimum load at this station (%) | Own value of the station: trains loading here only leave once at least this share of their cargo space gets filled. 0 = off. The map setting “Minimum load per trip” stays and is checked separately. If the provider never has that much, no train comes. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="24" height="24" alt=""> | Load only the current job | Sets wagon filters during a delivery (see [mixed providers](Mixed-providers-and-job-output)). |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-threshold.png" width="24" height="24" alt=""> | Request threshold | A train is only sent from this demand on. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-stack-threshold.png" width="24" height="24" alt=""> | Request stack threshold | The same in stacks. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-priority.png" width="24" height="24" alt=""> | Request priority | Requesters with a higher priority are served first. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-min-load.png" width="24" height="24" alt=""> | Minimum load at this station (%) | Own value of the station: deliveries here only start once the train gets at least this share of its cargo space filled. 0 = off. The map setting stays and is checked separately. If the station never needs that much, no delivery comes. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-depot-priority.png" width="24" height="24" alt=""> | Depot priority | not used yet |

New stations start with the thresholds from the map settings (1000). The icons are the same as in the
station window.

> [!TIP]
> Every number field can do math: `4000*2`, `8000/4`, `(1+2)*3`, `2^3` or `1e3`. `s` is the stack size
> of the selected good, so `10*s` means ten stacks. Press Enter to apply.

### Threshold examples

- **Only full trains:** a wagon holds 40 stacks. With a request stack threshold of 40, a train only
  leaves once it can fill at least one wagon.
- **No small amounts:** with a provide threshold of 500, 200 plates in the chest don't show up as an
  offer at all.
- **Important requester first:** request priority 10 for research, 0 for everything else.

## Options (“Options” tab)

- **Job output** (depot: **Depot output**) on or off, see [job output](Mixed-providers-and-job-output).
- **Position of the output:** beside the train stop (as before), or behind it – on the second tile from the
  rail or directly at the rail, so the platform can stay two tiles wide. The wires stay connected when you
  change it. If the new spot is taken, the output stays where it is and you get a hint.
- **Station paused:** no new deliveries from or to this station, see [Networks](Networks#pausing).

## Copying settings and blueprints

- Shift + right-click a station, then Shift + left-click another one to copy all UTL settings (stop to
  stop, combinator to combinator), just like with assemblers.
- Blueprints and Ctrl + C / Ctrl + V keep the UTL settings, including role, network and requests.

## The station window

The UTL train stop has its own window instead of Factorio's. It is laid out like the original: name,
colour, preview, train limit and priority on the left, next to it network, roles and the tabs “Goods”,
“Values”, “Options” and “Trains” (the trains heading here, with their next stop). The button with the arrow in the
title bar still opens Factorio's own window. Other train stops keep Factorio's window.

- **Rename** (pencil next to the name): opens a small window with the list of all stop names, as in Factorio.
  Typing filters the list; Enter takes the typed name, a click takes one from the list.
- **Circuit connection** (button in the title bar): Factorio's switches for the stop, plus the wire
  colours. **R** and **G** at the input say which wire UTL reads as stock; a colour that is not ticked
  doesn't count. At the output they say which wire gets the signals (for example the train contents).
- **Logistic connection:** like in Factorio.

- **Header:** the station's state, for example “Ready”, “No task”, or a hint what's missing.
- **Next step** (yellow, can be turned off with “Show hints”): what's still missing, e.g. a wire to the chests or a
  depot in the network.
- **Why a good waits:** up to three lines with the reason, e.g. “provider “Mine” only has 1200, request threshold
  10000”.
- **Network:** the home network and linked networks, see [Networks](Networks).
- **Role** and the values for that role.
- **Current:** what the station offers (green) and needs (red) right now.
- **In transit:** what's coming by train (blue), what's reserved and about to be picked up (yellow), and
  how many trains.

## Status display at the station

Wire a normal display panel to a UTL train stop or station combinator with a red or green wire. The same
wire as the chests is fine, the panel only reads. UTL takes it over and shows the state:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-status-display.png" width="900" alt="Display panels at UTL stations: blue = train on its way, green = train stopped, cyan = train waiting in the depot, yellow = nothing going on, red = disabled">

From left to right: blue = a train is on its way (here train #14), green = a train is at the stop,
cyan = a train is waiting in the depot (#20), yellow = nothing to do, red = stop disabled. Above the
panel you see the train number, and for UTL deliveries the cargo too.

- You can change the colors in the map settings (“Display: …”).
- Panels showing your own messages are left alone. Remove the wire and UTL clears the panel.
- The startup setting “Colored train stop lamps” (off by default) colors the two small lamps on top of
  UTL train stops the same way. It's easiest to see at night. The lamps sit where the vanilla stop has
  them, so this goes with the vanilla look.
- A station without a panel costs nothing extra. With a panel at each of 880 stations, the load test
  needed about 0.04 ms more per tick.

## Train stop look

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-stop-look.png" width="900" alt="The UTL look of the train stop in all four directions, on the right the order output (blue) and the depot output (green)">

UTL train stops look like normal ones by default. In the startup settings you can set “UTL train stop
look” to UTL: a lattice mast with a control cabinet, signal lamps, wire terminals and braided cables
running into a cable duct next to the track.

- You can still pick any station color. The arm is above the trains, they run underneath.
- Red and green wires connect to the two terminals on the cabinet.
- Changing it needs a game restart. You can switch back to vanilla any time.
- The order output and the depot output always use their own look: a small switch box, blue for the
  order output and green for the depot output.
