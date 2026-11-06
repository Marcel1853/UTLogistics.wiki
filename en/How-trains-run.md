🇩🇪 [Deutsche Version](Wie-die-Züge-fahren)

# How trains run

## Your schedule stays yours

> [!NOTE]
> UTL doesn't overwrite schedules. When a train gets a job, UTL adds provider and requester as temporary
> stops to the schedule it already has. They disappear on their own after the train leaves. Train groups
> and interrupts keep working; temporary stops only apply to this one train, even in a group.

UTL also puts a rail waypoint in front of each stop. That way the train goes to exactly the right stop,
even if several stops share a name, so you can call many stations “Iron”.

## How a delivery works

1. **Demand:** a requester needs at least its request threshold (see
   [Stations and roles](Stations-and-roles)). If several are waiting, the one with the highest request
   priority goes first; on a tie, the one that has waited longest.
2. **Provider:** from the providers in the same network (or linked star), UTL takes the one with the
   highest provide priority. On a tie, the one with more goods, then the closer one.
3. **Train:** from the free trains, one that carries as much as possible in one trip and is close by.
   Trains whose length doesn't fit provider or requester are skipped. UTL asks the game's pathfinder
   whether there really is a path.
4. **Reserve:** the amount is reserved at the provider and counted as “in transit” at the requester, so
   no second train is sent for the same demand.
5. **Load:** the train waits at the provider until every ordered good is on board.
6. **Unload:** at the requester it waits until it's empty.
7. **Then:** straight to the next job, to a fuel station, to a cleanup, or back to the depot.

UTL only sends a few new trains per cycle (map setting “New deliveries per cycle”, default 2, one cycle
every 3 heartbeats). That spreads the work out. With a lot of open requests it can take a few seconds
until all trains are on their way.

## Several goods and fluids

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/welt-werkstatt.jpg" width="760" alt="Requester that gets two goods in one trip">

- **Several goods per train:** if the same provider has other goods the same requester needs, the train
  loads those too while there's room.
- **Fluids:** trains with fluid wagons carry fluids, one kind per delivery. Cargo trains get no fluid
  jobs and the other way round.

## When the train leaves: inactivity

Normally the train leaves the provider when everything is loaded and the requester when it's empty. So
that it doesn't wait forever when a chest runs empty or the target is full, there's inactivity: seconds
without any change to the cargo, like the vanilla wait condition.

| Setting | Default | What it does |
|---|---|---|
| Loading inactivity (s) | 30 | at the provider; 0 = no condition |
| Unloading inactivity (s) | 30 | at the requester; 0 = no condition |
| Cargo and/or inactivity | or | how the two are combined |

- **Cargo or inactivity** (default): the train also leaves when nothing has changed for that long, with
  whatever it has.
  - At the provider, the delivery is cut down to what was really loaded and the requester orders the rest
    again. If the train loaded nothing at all, the delivery is cancelled and it goes back to the depot.
  - At the requester it just moves on. Anything left goes to a [cleanup](Fuel-cleanup-and-depots).
- **Cargo and inactivity:** the train only leaves when it's full (or empty) and nothing has changed for
  that long.

> [!TIP]
> You can also change these three values in the UTL Manager, “Settings” tab. With teams, each team has
> its own, see [Settings](Settings).

## Next job right away

After unloading, and after a fuel station or cleanup, a train takes a matching delivery nearby instead of
going back to the depot empty. That saves empty trips. You can turn it off with the map setting “Next
job right away”.

## Topping up (off by default)

If a requester needs more while its train is still on the way to the provider or loading there, the
extra amount goes onto that train's load list instead of starting a second trip.

This only happens if the same provider still has the goods, there's room in the train, and the amount is
worth it (at least the requester's request threshold, or enough to fill the train). Items can always be
added, fluids only of the same kind.

It saves trains but keeps the train at the provider longer, which is why it's off by default. Turn it on
in the map settings or in the UTL Manager under “Settings”: *Top up while loading*. The scenario “UTL top
up” shows it.

> [!NOTE]
> Topping up only ever makes a load list bigger. If the demand drops while the train is on its way, it
> still brings the ordered amount. Whatever doesn't fit at the requester goes to a cleanup after the
> unloading inactivity.

## Second provider (off by default)

If the best provider doesn't have enough, the train picks up the rest at a second provider in the same
network: one trip with two loading stops instead of two trips. At the first stop it loads that provider's
share, at the second it fills up to the full amount.

Conditions:
- The second provider is on the same surface (not on the other side of a
  [space elevator](Space-elevator)). There are never more than two providers.
- The detour is no longer than the map setting *Second provider: maximum detour* allows (default 50 % of
  the direct distance, measured in a straight line). If it's further, a second train goes instead.
- The train fits both providers (train length) and can drive from the first to the second and on to the
  requester. Otherwise it sticks with one provider.

If the first provider loads less than planned (inactivity), the train only waits at the second for what
was reserved there. Topping up and “next job right away” don't apply to these trips.

Turn it on in the map settings or in the UTL Manager under “Settings”: *Second provider*.

## Train limit and “max. trains”

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-trains.png" width="40" height="40" alt="">

- UTL respects the vanilla train limit of the stop.
- “Max. trains” in the “Values” tab also limits how many trains can be heading to the station at once.
- Trains that UTL sends to a depot, fuel station or cleanup by waypoint count against that stop's train
  limit too.

## When a delivery is cancelled

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-verlauf.jpg" width="760" alt="Manager, History tab">

| Reason | What happens |
|---|---|
| Station removed or has no train stop | The delivery is dropped; a train with cargo goes to a cleanup. |
| Train set to manual | The delivery is dropped and the train is yours again. |
| Train rebuilt (wagons coupled or uncoupled) | The delivery is dropped. |
| Nothing loaded at the provider (inactivity) | The delivery is dropped and the train goes back to the depot. |

Cancelled deliveries show up in red with the reason in the “History” tab of the
[UTL Manager](UTL-Manager-and-alerts), and as an alert.
