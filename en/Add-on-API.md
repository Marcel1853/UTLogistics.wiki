🇩🇪 [Deutsche Version](Add-on-Schnittstelle)

# Add-on API

> [!NOTE]
> New in 0.0.16. Interface level: `remote.call("utl", "api_version")` returns **3**.

With these functions another mod can build on UTL: its own station roles, its own trips, its own data
on stations, its own parts in the station window and in the manager. A few examples of what it is
good for:

- **Shunting and coupling:** wagons stay in loading bays, shunting locomotives fetch and bring them.
- **Own kinds of stations:** sidings, workshops, passenger stations.
- **Train building mods:** trains are rebuilt without losing their delivery.
- **Statistics and display mods:** arrival and departure at every UTL station.

**The split is always the same: the add-on plans and calculates, UTL runs schedules and reports what
happens.** UTL never couples anything itself and does not manage wagons.

Stations are addressed by their `unit_number` as on the page [For mod authors](For-mod-authors),
trains by `train.id`. Everything UTL returns is a copy.

## Registering

Roles, window sections, manager tabs and train filters are registered in `on_init` **and**
`on_configuration_changed` (they live in UTL's `storage`; registering again replaces the old entry).
When the add-on is removed, UTL cleans up: stations with its role become stations without a task, its
jobs end, held trains are released. The data on the stations stays, in case it comes back.

UTL calls callbacks via `remote.call` and catches errors: an error in the add-on is written once to
the log (`factorio-current.log`), UTL carries on without that callback.

```lua
local function register()
  remote.call("utl", "register_role", { mod = "my-mod", name = "siding",
    caption = { "my-mod.siding" } })
end
script.on_init(register)
script.on_configuration_changed(register)
```

## Own roles

| Function | Effect |
|---|---|
| `register_role{ mod, name, caption, tooltip, base, own_trains }` | Register a role. It shows up as a checkbox in the station window (label `caption`, preferably a LocalisedString). Key of the role: `"mod/name"`. |
| `set_station_role(unit, key)` | Put a station on role `"mod/name"`; `nil` = back to "no task". |

`base` decides how the station behaves for UTL's dispatcher:

| `base` | Behaviour |
|---|---|
| `nil` | Own role: UTL dispatches nothing here, it only reports arrival and departure. For sidings, workshops … |
| `"provider"`, `"requester"`, `"provider_requester"` | like provider, requester or both – with all values and sections |
| `"depot"`, `"fuel"`, `"cleanup"`, `"storage"` | like depot, fuel station, cleanup or storage |

**`own_trains = true`** (only with `base = "depot"`): trains in this depot belong to the add-on. UTL's
dispatcher never takes them, and UTL does not send them to refuel either. The add-on finds free trains
with `get_idle_trains{ role = "mod/name" }` and through the event `on_train_idle` (field `role`).

`get_stations{ addon_role = "mod/name" }` lists all stations with this role; every station has the
field `addon_role` in `get_stations` and in `get_station(unit).config`.

## Jobs

| Function | Effect |
|---|---|
| `send_job(train_id, mod, stops)` | Send a train over the add-on's own stops. Returns the job id or `nil` and a reason (`"unknown-train"`, `"busy"`, `"held-by-other"`, `"no-stops"`, `"bad-target"`, `"no-schedule"`). |
| `cancel_job(id)` | Cancel a job; its stops disappear. |
| `get_job(id)` | `{ id, mod, train_id, stops, started }` or `nil` |
| `create_delivery{ provider, requester, type, name, quality, amount, train }` | Start a **normal** UTL delivery (reservations, loading filters, statistics as always). `train` is optional, otherwise the nearest free UTL train. Returns the delivery id or `nil` and a reason (`"bad-spec"`, `"bad-station"`, `"not-enough"`, `"no-train"`, `"unreachable"`, `"schedule"`). |

A **job** has nothing to do with goods: `stops` is a list of stops with any wait conditions.

```lua
remote.call("utl", "send_job", train_id, "my-mod", {
  { station = siding_unit, wait = { { type = "time", ticks = 600 } } },
  { stop = train_stop },                       -- LuaEntity or unit_number of a train stop
  { rail = rail, rail_direction = defines.rail_direction.front,
    wait = { { type = "circuit", condition = { … } } } },
})
```

During the job the train is **held** (see below): UTL does not dispatch it and cancels nothing. When
it has passed all stops, `on_job_finished` is raised and it carries on with its own schedule, usually
back to the depot.

## Data per station

| Function | Effect |
|---|---|
| `set_station_data(unit, mod, key, value)` | store a value on a station; `value` = number, string, boolean or a table of those, `nil` deletes |
| `get_station_data(unit, mod)` | all values of the mod on this station (copy) or `nil` |

The data travels with **blueprints** and with **copying settings** (shift-click).

## Rebuilding and holding trains

| Function | Effect |
|---|---|
| `begin_train_change(ids)` | A rebuild starts (coupling or uncoupling wagons): train id or list of ids that are about to disappear. Until the end UTL does not cancel their deliveries. |
| `end_train_change(old_ids, train)` | Rebuild done: delivery, depot entry, hold and job move to `train`. If the UTL stops are missing afterwards, UTL sets them again; if the train has no schedule at all, it gets the old one back. If several old trains had a delivery, `train` keeps the first. |
| `forget_train(train_id)` | Make UTL forget a train, e.g. the uncoupled part. A delivery on it is cancelled. |
| `hold_train(train_id, mod)` | Hold a train: no dispatcher, no chained delivery, no refuelling, no cancelling – not even in manual mode. A running delivery stays. Returns `false` if another mod already holds it. |
| `release_train(train_id)` | release it again; standing in a depot without a delivery, it is free right away |
| `is_held(train_id)` | name of the mod holding it, or `nil` |
| `remeasure_train(train_id)` | measure the cargo space of a free train again (after a rebuild that kept the train id) |

`train_transfer_started` / `train_transfer_finished` still exist (like `begin`/`end` with one id).

```lua
-- uncouple wagons without losing the delivery
local old_id = train.id
local front, last = train.front_stock, train.back_stock
remote.call("utl", "begin_train_change", { old_id })
front.disconnect_rolling_stock(defines.rail_direction.back)
remote.call("utl", "end_train_change", { old_id }, front.train)   -- this part carries on
remote.call("utl", "forget_train", last.train.id)                 -- the rest stays behind
```

## Extending deliveries and having a say

| Function | Effect |
|---|---|
| `add_delivery_stop(delivery_id, spec)` | Insert a stop into a running delivery. `spec.where` = `"before_provider"`, `"after_provider"` (default) or `"after_requester"`; target as with `send_job` (`station`, `stop` or `rail`), `wait` = wait conditions. Returns `true` or `false` and a reason. |
| `register_train_filter{ mod, interface, filter }` | have a say in choosing the train, see below |
| `get_trains_at_station(unit)` | `{ here = { ids of trains waiting there }, coming = { ids of trains whose delivery goes there next } }` |

**Train filter:** only when the provider or requester of a trip has an add-on role, UTL calls
`remote.call(interface, filter, train_ids, info)` – once per dispatch with all candidates, best first.
`info` = `{ provider, requester, key, provider_role, requester_role }`. Return the allowed train ids in
the order you prefer (an empty list rejects all, `nil` leaves everything as it is).

## Window and manager

| Function | Effect |
|---|---|
| `register_gui_section{ mod, interface, build }` | own section in the station window: UTL calls `remote.call(interface, build, flow, station_unit, player_index)` with an empty flow. If it stays empty, it disappears. |
| `register_manager_tab{ mod, interface, build, caption }` | own tab in the UTL Manager: when it is selected (or ⟲ is pressed), UTL calls `remote.call(interface, build, flow, player_index)` with the cleared content. |

The add-on handles clicks and input in its own elements itself (its own GUI events).

## Train events

These events come on top (ids as usual via `get_event_ids()`, register in `on_init` and `on_load`):

| Event | When | Fields |
|---|---|---|
| `on_train_arrived` | a train waits at a UTL station | `train`, `train_id`, `station`, `stop`, `mode`, `roles`, `delivery_id`, `job_id`, `held_by` |
| `on_train_departed` | a train leaves a UTL station | as above |
| `on_train_idle` | a train stands free in a depot | `train`, `train_id`, `station`, `stop`, `network`, `role` (add-on depot) |
| `on_train_rebuilt` | a train UTL knew was rebuilt | `train`, `old_train_ids`, `canceled` (cancelled deliveries), `changing` (rebuild was announced) |
| `on_job_finished` | a job is done or cancelled | `job_id`, `mod`, `train`, `train_id`, `canceled`, `reason` |

## Performance

UTL keeps the interface cheap; the add-on is responsible for its own performance.

- **Without an add-on none of this costs anything**: callbacks only happen when something is registered.
- **Events only happen when a train changes state**, never every tick. A handler that does a lot of
  work on each event still slows the game down – better remember it and work through it in small
  portions in your own `on_nth_tick`.
- **Train filters** only run for trips with an add-on role, but then on every dispatch attempt (if no
  train is found, the next attempt comes a few seconds later). Go through the list quickly, no path
  finding inside the filter.
- **Window and manager** call `build` only when opening or selecting the tab, not on a timer.
- `get_stations`, `get_idle_trains` and the like go through all entries – do not call them every
  tick, use the events instead.
