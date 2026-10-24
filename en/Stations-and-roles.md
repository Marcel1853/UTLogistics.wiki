🇩🇪 [Deutsche Version](Stationen-und-Rollen)

# Stations and roles

## Two station types, same logic

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/combinator-fenster.jpg" width="700" alt="Window of the UTL station combinator">

UTL has two building blocks that do the same thing. Which one you use is a matter of taste.

| | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-stop.png" width="32" height="32" alt=""><br>UTL train stop | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-combinator.png" width="32" height="32" alt=""><br>UTL station combinator |
|---|---|---|
| Setup | replaces the normal train stop; can be built directly over an existing one | stands next to a **normal** train stop |
| Wires | chests and tanks to the **stop** | chests and tanks to the **input**, the **output** (red or green) to the stop |
| Window | UTL panel to the left of the train stop window, tabs “Station” and “Values” | own window |
| Power | no | no |

The combinator is handy for existing stations: place it next to the stop, wire its output to the
stop, chests to the input – done. As long as the output is not connected to a stop, its window says
“No train stop: wire the output to a normal train stop”.

### Ports (Cargo Ships)

Only with the [Cargo Ships](https://mods.factorio.com/mod/cargo-ships) mod: ports
become UTL stations, and ships run deliveries like trains. The **UTL port** is unlocked by the
research “Unified Train Logistics”; a normal port works with a station combinator next to it. Ports
and train stops may share one network – UTL only sends a vehicle that can reach both provider and
requester. Ships need their own depot (a port with the depot role). Ships cannot turn around: lay
out ports and depot so the ship reaches them in its direction of travel (e.g. on a loop).

The **“Blueprint: rail ↔ waterway”** button in the shortcut bar swaps, in the blueprint you hold,
rails ↔ waterways, signals ↔ buoys and train stops ↔ ports; a second click swaps back.

## Roles

Every station has exactly one kind: **station** (provider or active provider and/or requester), **depot**, **fuel
station**, **cleanup** or **storage**.

| Role | Meaning |
|---|---|
| **Provider** | Goods with a **positive** value on the input are offered and picked up. |
| **Active provider** | Like the active provider chest: the station is meant to be **emptied**, even without a request – see below. |
| **Requester** | Goods with a **negative** value on the input or from the request slots are delivered. |
| Provider + requester | Buffer: both at the same station. |
| **Depot** | Free trains wait here for jobs. |
| **Fuel station** | Trains low on fuel come here; inserters fill the locomotives. |
| **Cleanup** | Trains with leftover cargo are emptied here. |
| **Storage** | Takes in and gives out: minimum and maximum stock per good – see [Storage](Storage). |

Depot, fuel station and cleanup exclude each other and provider/requester. The three special roles
are explained under [Fuel, cleanup and depots](Fuel-cleanup-and-depots).
“Provider” and “Active provider” exclude each other as well – one checkbox is enough.

### Active provider

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/station-aktiver-anbieter.jpg" width="440" alt="Roles in the station window: Active provider ticked">

An active provider gives away its goods even if nobody requests them – handy to keep a station empty
or to clear something out. The goods go, in this order:

1. to **requesters** – ahead of all other providers,
2. to **storage stations** up to their **maximum**, even if they are already above their minimum
   (normal providers only fill a storage below its minimum),
3. finally to **cleanup** stations that accept the goods.

The provide threshold and “Minimum load per trip” still apply. The scenario
[UTL active provider](Scenarios-and-tips) shows it round by round.

### What a station “sees”

UTL reads all signals on the input (for the UTL train stop: on the stop itself) and subtracts the
request slots. For every good this gives a net amount:

- **positive** and at least the **provide threshold** → offer (only with the provider role),
- **negative** and at least the **request threshold** → demand (only with the requester role).

So instead of the request slots you can also create negative signals yourself, for example with a
constant combinator or your own circuit.

## Requests are a target stock

The **Requests** section has **20 slots**. Left-click picks the good or edits the amount (in items or
in stacks), right-click clears the slot. It works like a constant combinator with negative values on
the input – just without wires.

The amount is the **stock you want to have**. Only what is missing is delivered:

> [!IMPORTANT]
> **demand = target − in stock − already in transit**

Example: target 8000, 1536 in the chests → 6464 are missing. If one train holds 8000, **one** train
goes and brings everything. If you want several trains at the same time, set a higher target (for
example 32000). A train is only sent once the demand reaches the **request threshold**.

> [!TIP]
> “Already in transit” prevents several trains from being sent for the same demand: UTL counts what a
> train is currently bringing.

## Values (“Values” tab)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/station-werte.jpg" alt="Values tab of a provider">

Which values appear depends on the role. The grey ⟲ button resets a value to its default.

| | Value | Effect |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-min-train-length.png" width="24" height="24" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-train-length.png" width="24" height="24" alt=""> | Min./max. train length | Only trains with this many carriages (locomotives included). 0 = any. Applies to provider, requester, fuel station, cleanup **and depot**. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-trains.png" width="24" height="24" alt=""> | Max. trains | At most this many trains here or on their way at once – at providers, requesters, storages, fuel stations, cleanups and depots. 0 = unlimited (depot: one train). The stop's train limit (vanilla) applies as well; use either one or both. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="24" height="24" alt=""> | Job output | The small output next to the stop on/off (see [job output](Mixed-providers-and-job-output)). |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-threshold.png" width="24" height="24" alt=""> | Provide threshold | A good is only offered from this amount. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-stack-threshold.png" width="24" height="24" alt=""> | Provide stack threshold | Threshold in stacks (items only). Applies when it is higher than the provide threshold. 0 = off. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-priority.png" width="24" height="24" alt=""> | Provide priority | Providers with higher priority are used first. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="24" height="24" alt=""> | Locked slots per wagon | This many slots per cargo wagon stay empty when loading. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="24" height="24" alt=""> | Load only the current job | Wagon filters during a delivery (see [mixed providers](Mixed-providers-and-job-output)). |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-threshold.png" width="24" height="24" alt=""> | Request threshold | A train is only sent from this demand. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-stack-threshold.png" width="24" height="24" alt=""> | Request stack threshold | As above, in stacks. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-priority.png" width="24" height="24" alt=""> | Request priority | Requesters with higher priority are served first. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-depot-priority.png" width="24" height="24" alt=""> | Depot priority | reserved for later versions |

The default thresholds for new stations come from the map settings (1000). The icons are the same as
in the station window.

> [!TIP]
> **Math in number fields:** every number field can calculate, for example `4000*2`, `8000/4`,
> `(1+2)*3`, `2^3` or `1e3`. **`s`** is the stack size of the selected good – `10*s` is ten
> stacks. Enter applies the result.

### Threshold examples

- **Only full trains:** a wagon holds 40 stacks. Set the request stack threshold to 40, and a train
  is only sent once at least one wagon can be filled.
- **Don't offer small amounts:** provide threshold 500 – with only 200 plates in the chest, the good
  does not show up as an offer at all.
- **Important requester first:** request priority 10 for research, 0 for everything else.

## Copying settings and blueprints

- **Shift + right-click** a configured station and **Shift + left-click** another one copies all UTL
  settings – stop ↔ stop, combinator ↔ combinator, as with assemblers.
- **Blueprints** and Ctrl + C / Ctrl + V keep the UTL settings, including role, network and requests.

## The station window

- **Header:** state of the station (“Ready”, “No task”, or a hint about what is missing).
- **Network:** name of the home network and the linked networks, see [Networks](Networks).
- **Role** and the values of that role.
- **Current:** what the station provides (green) and needs (red) right now.
- **In transit:** what is coming by train (blue) and what is reserved for trains, i.e. about to be
  picked up (yellow), plus the number of trains.

## Status display at the station

*New in 0.0.19.*

Wire a normal **display panel** (red or green wire) directly to a UTL train stop or station combinator – the
same wire as the chests is fine, the panel only reads. UTL takes it over and shows the state:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-status-display.png" width="900" alt="Display panels at UTL stations: blue = train on its way, green = train stopped, cyan = train waiting in the depot, yellow = nothing going on, red = disabled">

From left to right: **blue** = a train is on its way (here train #14), **green** = a train is stopped, **cyan** =
a train waits in the depot (#20), **yellow** = nothing going on, **red** = train stop disabled. Above the panel
you see the train and its number, for UTL deliveries also the goods.

- The colors can be changed in the map settings (“Display: …”).
- Panels with your own messages are left alone; remove the wire and UTL clears the panel again.
- Optional: the startup setting “Colored train stop lamps” (off by default) colors the two small lamps on top of
  UTL train stops the same way – best seen at night. They sit where the vanilla train stop has them, so they go
  with the Vanilla look.
- Without a panel at a station it costs nothing; with a panel at each of 880 stations the load test needed about
  0.04 ms more per tick.


## Train stop look

*New in 0.0.21.*

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-stop-look.png" width="900" alt="The UTL look of the train stop in all four directions, on the right the order output (blue) and the depot output (green)">

By default UTL train stops look like normal train stops. In the **startup settings** you can switch
**“UTL train stop look”** to **UTL**: an own model with a lattice mast, a control cabinet with signal lamps and
wire terminals, and braided cables into a cable duct next to the track.

- The station color can still be chosen freely; the arm lies above the trains, they run underneath.
- Red and green wires connect to the two terminals on the cabinet.
- Needs a restart of the game; you can switch back to Vanilla at any time.
- The order output and the depot output always have their own look: a small switch box, blue for the order
  output and green for the depot output.
