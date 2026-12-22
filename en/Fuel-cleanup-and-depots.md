🇩🇪 [Deutsche Version](Tanken-Cleanup-und-Depots)

# Fuel, cleanup and depots

## Depots

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/welt-abstellbahnhof.jpg" width="760" alt="Train yard with depots">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/depot-station.jpg" alt="Station window of a depot">

Free trains wait empty at stops with the Depot role.

> [!IMPORTANT]
> Every depot stop needs the role; the name alone isn't enough. Easiest way: set up one depot stop and
> copy it to the others with Shift + right-click / Shift + left-click.

- The train's schedule only has the depot stop (any wait condition). Several depots can share a name.
  A train yard with lots of depot tracks of the same name is the usual setup.
- A train is free when it's stopped at a depot, empty and in automatic mode.
- When a train arrives at the depot, UTL removes all other stops from its schedule, for example a stop you
  added by hand. Interrupts stay.
- You can set a train limit on depot stops in Factorio, for example 2 for a depot with a waiting track. The
  trains then drive home by station name, and the game picks a depot that still has room.
- The depot's network decides which network its trains work for (see [Networks](Networks)).

### A stop with a depot's name but without the role

If a train ends up at a stop that has a depot's name but no Depot role (a normal vanilla stop, for
example), it moves on by itself to a free real depot with that name. If there isn't one, it stays and
you get the alert “… stopped at “…”, a stop without the depot role – no free depot with this name
found”. That means the role is missing somewhere.

### Train length at the depot

Min./max. train length count at depots too. If a train arrives at a depot that doesn't fit its length,
it moves to a free depot with the same name that fits. If there isn't one, it stays and is still
available.

Example: a train yard “Depot” with tracks for short trains (max. train length 3) and long ones (min.
train length 4). All trains have “Depot” in their schedule and sort themselves.

## Fuel station

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/welt-tankstelle.jpg" width="760" alt="Fuel station">

If any locomotive of a train drops below 40 % (map setting “Refuel below (%)”, 0 = off), the train goes
to the nearest fitting fuel station:

- before its next job, right after unloading, or from the depot,
- only in its own network (or linked star),
- only to fuel stations whose train length fits.

There it waits until all locomotives are full, at most 30 s without fuel coming in, and then moves on.
With the map setting “Refuel up to (%)” it moves on as soon as its emptiest locomotive reaches that level,
for example 70 %. That saves time at slow fuel stations. UTL always keeps at least “Refuel below” + 10, so a
train doesn't arrive at the depot just below the limit and get sent back right away.

If no fuel station is free or the train can't reach one (for example, the network only has a fuel
station for ships), it does its job anyway. Only below the minimum fuel (map setting “Minimum fuel (%)”,
default 10 %) does it stay in the depot. Then you get the alert “fuel missing”, and the depot output
shows “UTL: Trains out of fuel” = 1.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/treibstoff-fehlt.jpg" width="760" alt="Almost empty train in the depot, the fuel alert icon at the bottom">

To build one: give a stop the role Fuel station and put inserters from a fuel chest into the locomotives.

> [!TIP]
> Remember every locomotive in the train, including one at the back that faces forward, since it burns
> fuel too. The train waits until all locomotives are full (or “Refuel up to (%)” is reached).

- If no fuel station is free right now, a train low on fuel gets no job and waits in the depot. UTL
  tries again every 10 seconds.
- If the network has no UTL fuel station at all (because you refuel with interrupts or by hand), trains
  low on fuel run as usual.
- To keep small and large trains apart, give the fuel station for small trains max. train length 2 and
  the one for large trains min. train length 3. They can share a name.
- If a train couldn't fill up completely, you get the alert “… could not refuel completely (fuel
  station empty?)”.

### Fuel station requests fuel

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/tankstelle-treibstoff.jpg" width="380" alt="Fuel station with “Request fuel”">

In the fuel station's Values tab there is “Request fuel” (off by default). With it, the request slots
work like a requester's: UTL brings the fuel with normal delivery trains, and request threshold and
priority count. You can only pick things locomotives can burn (no uranium fuel cells). To build it, put
unloading inserters into a chest that the refuel inserters take from, and wire the chest to the stop so
UTL sees the stock.

### Fuel station offers fuel

“Offer fuel” (off by default) lets other trains pick up locomotive fuel at the fuel station, like at a
provider, while trains still refuel there. Provide threshold and priority count, and only fuel that
locomotives burn is offered. With “Request fuel” also on, the requested amount stays at the station. The
wagons of a refuelling train are locked meanwhile, and “Max. trains” counts both kinds of trains.

## Cleanup (leftover cargo)

A train with leftover cargo goes to the nearest fitting cleanup station and then moves on, to the next
job or back to the depot. That happens when

- a train arrives at the depot with cargo (also if you loaded it there by hand),
- a delivery was cancelled, for example because the station was removed,
- a train didn't get empty at the requester (the unloading inactivity ran out).

A train with cargo gets no new job until it's empty. One exception: if the leftover is a single good and
exactly this good is requested somewhere, the train stays in the depot and delivers it with its next job.

### What a cleanup accepts

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/cleanup-werte.jpg" alt="Cleanup section in the Values tab">

You set this in the window (“Values” tab, section “Cleanup: what may come here”), not with the stop
name:

- the switches “All items” and “All fluids” (both on by default),
- or single goods: up to 10 items and 5 fluids in the slots.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-cleanup-all-items.png" width="24" height="24" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-cleanup-all-fluids.png" width="24" height="24" alt=""> are the icons for “All items” and “All fluids”.

From this, UTL plans a route:

- Goods entered one by one come before “All …”. For coal, a cleanup that only takes coal is picked over
  one that takes everything.
- If one station isn't enough (coal and water in the same train, say), the train visits several
  cleanups in a row.
- At each one it waits until that station's goods are out, at most 30 s without movement in case the
  chest is full. The rest stays in the train for the next station.

Whatever ends up in a cleanup stays in its chests, and you use it yourself, by hand or with inserters
into your factory. The normal game can't delete items, so plan enough chests.

Empty fluids with pumps at the wagon into a storage tank.

> [!CAUTION]
> A tank and its pipes only ever hold one fluid. So a cleanup with “All fluids” can only take the kind
> that's already in the tank. With any other fluid nothing flows, and the train leaves with the rest
> after 30 s. It's better to have one cleanup per fluid that only accepts that fluid (a slot in
> “Cleanup: what may come here”), each with its own tank.

### When no cleanup fits

If there's no free cleanup that fits a good, the train stays in the depot and you get the alert “… has
leftover …, but no fitting cleanup is free or reachable”. UTL tries again every 10 seconds. If a train
still has cargo in the depot after the cleanup (chest full?), UTL warns you as well.

### Cleanup gives back

What ends up in a cleanup doesn't have to stay there. Tick “Offer contents again” at a cleanup station
and it offers its chest contents to the network like a provider. The chests have to be wired to the stop
or combinator. Pick how:

| Level | What it means |
|---|---|
| **Only as a fallback** (default) | normal providers go first |
| **Like any provider** | priority, amount and distance decide |
| **Empty first** | this cleanup is picked up before any normal provider |

Leftovers from a requester aren't brought back to that same requester for 5 minutes, so nothing goes
round in circles. The cleanup has to load and unload at the same stop, so build it like a
[storage](Storage#inserters-in-both-directions). The map setting “Cleanup may offer its contents again”
(on by default) turns it off for the whole map.

## A good setup

- Depots together in a train yard, all with the Depot role and the same name.
- One fuel station on the way out of the train yard, with inserters at every locomotive.
- One cleanup for everything (“All items” on) with several large chests. Empty it yourself now and then.
- One cleanup per fluid with a pump and a tank, if you run fluid trains.
- Stations on sidings, with waiting bays in front and “max. trains” set to match.
