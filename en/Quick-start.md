🇩🇪 [Deutsche Version](Schnellstart)

# Quick start

Your first automatic train in five steps. After that, read [Stations and roles](Stations-and-roles)
and [Networks](Networks).

## What you need

- Factorio 2.1 and the mod [flib](https://mods.factorio.com/mod/flib). Space Age works but isn't needed.
- The research “UTL: Station combinator”. It comes after “Automated rail transportation” and
  “Circuit network” and unlocks the UTL station combinator (75 red and green science packs). The UTL
  train stop comes with “Unified Train Logistics” after it, which also needs blue science (150 packs).
  For a start without blue science, use a normal train stop with a station combinator next to it.
- A train, a chest with goods and a chest to deliver into.

> [!TIP]
> The UTL items are in the **“Trains” tab** of the crafting menu, together with rails, signals, locomotives
> and wagons (also from other mods). You can turn this sorting off: Settings → Mod settings → Startup →
> “Trains” tab → Off, see [Settings](Settings).

> [!NOTE]
> The later research (“UTL: Loading control”, “UTL: Network links I–III”) isn't needed to get started.
> If you turn off the map setting “UTL features need research”, everything is available right away,
> see [Settings](Settings).

## 1. Build a depot

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-stop.png" width="48" height="48" alt="">

Place a **UTL train stop** on a track where trains can wait. Open it and pick the role **Depot** in
the station window. The name can be anything, for example “Depot”.

## 2. Prepare the train

- Give the train a schedule with only the depot stop. The wait condition doesn't matter, for example
  “inactivity 5 s”.
- Set it to automatic. It has to be empty; a train with cargo goes to a cleanup first (see
  [Fuel, cleanup and depots](Fuel-cleanup-and-depots)).
- Once it stops at the depot, it counts as free and waits for jobs.

> [!TIP]
> For more trains, put more trains with the same schedule into the depot. Several depot tracks can
> share a name, but each one needs the Depot role.

UTL doesn't overwrite your schedule. Provider and requester are added later as temporary stops and
removed again when the train leaves.

## 3. Build a provider

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/station-anbieter.jpg" alt="Station window of a provider">

- Place a UTL train stop and tick **Provider**.
- Connect the chest with the goods to the stop with a red or green wire.
- Put inserters between chest and wagon. They load the train when it arrives.

What's in the chest is offered once the amount reaches the provide threshold (1000 by default, you
can change it in the “Values” tab).

## 4. Build a requester

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/station-abnehmer.jpg" alt="Requester with a request">

- Place a UTL train stop and tick **Requester**.
- Under “Requests”, click a slot, pick the good and enter the amount, for example 8000 iron plates.
- Wire the target chest to the stop so UTL can see what's already there.
- Put inserters between wagon and chest. They unload the train.

> [!IMPORTANT]
> The amount is the stock you want, not an order. UTL only delivers what's missing. More under
> [Stations and roles](Stations-and-roles#requests-are-a-target-stock).

## 5. Watch

When the requester is short by at least the request threshold (1000 by default), a free train sets
off. It drives from the depot to the provider, loads, brings the goods to the requester, unloads and
goes back to the depot or straight to the next job.

In the station window, “Current” shows what the station offers (green) or needs (red), and “In
transit” shows what's on the way. The [UTL Manager](UTL-Manager-and-alerts) (Ctrl + Shift + U) shows
everything at once.

## Next steps

- **Copy settings:** Shift + right-click a station, then Shift + left-click another one. Blueprints and
  Ctrl + C / Ctrl + V keep the UTL settings too.
- **Use existing stations:** put a UTL station combinator next to a normal stop instead, see
  [Stations and roles](Stations-and-roles).
- **Fuel and leftovers:** add a fuel station and a cleanup, see
  [Fuel, cleanup and depots](Fuel-cleanup-and-depots).
- **Separate systems:** give your stations network names, see [Networks](Networks).
- **Try it first:** the [scenarios](Scenarios-and-tips) and the in-game tips & tricks.

> [!IMPORTANT]
> UTL has an automated self test, a load test with 384 trains, and every update is checked with a save
> from the previous version. Real games so far have been on small networks. Make a backup before
> adding it to a long-running base, and please report problems in the
> [discussion](https://mods.factorio.com/mod/UTLogistics/discussion).
