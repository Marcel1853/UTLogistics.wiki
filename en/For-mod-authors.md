🇩🇪 [Deutsche Version](Für-Mod-Autoren)

# For mod authors

UTL provides the remote interface **`utl`** for other mods, scenarios and the console.

```lua
/c game.print(serpent.line(remote.call("utl", "get_station", 123)))
```

> [!TIP]
> If you want to build a mod **on top of** UTL – own station roles, own trips, rebuilding trains,
> data on stations, own parts in the station window and in the manager –, see the page
> [Add-on API](Add-on-API) (from 0.0.16).

Stations are addressed by their `unit_number` – for the UTL train stop the stop's, for the combinator
the **combinator's**.

## Queries

| Function | Result |
|---|---|
| `station_count()` | number of UTL stations |
| `idle_train_count()` | number of free trains in depots |
| `delivery_count()` | number of running deliveries |
| `get_station(unit)` | copy of the station data: `unit`, `kind`, `stop_name`, `config`, `provide`, `request`, `version`; `nil` if unknown |
| `get_deliveries()` | list of running deliveries: `id`, `train_id`, `provider`, `requester`, `from`, `to`, `network`, `manifest`, `state`, `started`, `chained`; with a second provider also `second` (station) and `leg` (1 or 2) |
| `get_delivery(id)` | one running delivery (fields as in `get_deliveries`) or `nil` |
| `get_train(train_id)` | what UTL knows about a train: `id`, `idle` (free in a depot), `network`, `depot` (name), `depot_stop`, `delivery` (id), `service` (`"fuel"`, `"cleanup"`, `"both"`, `"relocate"` …), `stuck_minutes`; `nil` if UTL does not know it |
| `get_idle_trains(filter?)` | free trains in depots: `id`, `network`, `depot`, `length`, `surface`, `force`; `filter` = `{ surface = index, force = name, network = name }` |
| `get_stations(filter?)` | UTL stations: `unit`, `stop`, `stop_name`, `network`, `roles`, `surface`, `force`; `filter` as above, plus `role` (`"provider"`, `"requester"`, `"depot"`, `"fuel"`, `"cleanup"`, `"storage"`) |
| `get_networks(surface_index, force?)` | network names on a surface for a team, sorted |
| `get_event_ids()` | IDs of the UTL events, see below |
| `get_elevators()` | space elevators (Space Exploration only): per side `unit`, `stop`, `opposite`, `surface`, `ok` (built and powered) |
| `get_alerts()` | latest alerts, newest first: `key`, `group`, `icon`, `count`, `tick` |
| `get_network_star(surface_index, name, force?)` | star of a network: `role`, `center`, `partners` |
| `get_readout(unit)` | network combinator: `config` (`network`, `mode`, `star`, `transit`) and `values` (last output signals per goods key); `nil` if unknown |
| `get_statistics()` | statistics as in the manager: `since`, `deliveries`, `goods` (per good `ten`, `hour`), `trains` (per train `deliveries`, `utilization`) |
| `get_team_config(force_name, key)` | effective team value (own value or map value) |

Good keys in `provide`, `request` and `manifest` have the form `"type|name|quality"`, for example
`"item|iron-plate|normal"` or `"fluid|water|normal"`. A delivery's `state` is `to_provider`,
`loading`, `to_requester` or `unloading`.

## Changing things

| Function | Effect |
|---|---|
| `configure_station(unit, changes)` | apply settings, e.g. `{ mode = "station", provide = true, request = false, request_priority = 5 }`. Only known keys with a matching type. `mode`: `"station"`, `"depot"`, `"fuel"`, `"cleanup"`, `"storage"`. Nested tables are merged one level deep, e.g. `{ cleanup = { offer = "first" } }` keeps the goods list; storage: `{ mode = "storage", storage = { limits = { { signal = { type = "item", name = "iron-plate" }, min = 1000, max = 4000 } }, accept_leftover = true } }`. Cleanup `offer`: `false`, `"reserve"`, `"normal"`, `"first"`. |
| `set_request(unit, slot, signal, count)` | set a request slot, e.g. `set_request(unit, 1, { type = "item", name = "iron-plate" }, 400)`; `signal = nil` clears the slot. |
| `configure_readout(unit, changes)` | set up a network combinator, e.g. `{ network = "Iron", mode = "shortage", star = true }`. `mode`: `"stock"`, `"storage"`, `"shortage"`, `"trains"`. |
| `copy_settings(from_unit, to_unit)` | copy all settings, like shift-click |
| `tag_blueprint(blueprint, mapping, surface)` | write UTL settings into a blueprint created by script |
| `link_networks(surface_index, center, partner, force?)` | link two networks into a star; limit from the force's research as in the game. Returns `true` or the reason as text. |
| `unlink_networks(surface_index, a, b, force?)` | remove a link |
| `set_team_config(force_name, key, value)` | set a team value: `load_timeout`, `unload_timeout` (seconds), `timeout_mode` (`"and"`/`"or"`); `nil` = map value. Team values only count when there are teams. |
| `cancel_delivery(id)` | cancel a delivery; the train continues with its own schedule (cleanup/fuel, otherwise depot). Returns `true` if it existed. |
| `set_elevator_network(force_name, network, on)` | set the switch “Deliver via space elevator” for a network (only has an effect with Space Exploration) |
| `train_transfer_started(old_id)` / `train_transfer_finished(old_id, train)` | For mods that move trains and rebuild them on the way (new train ID): report before and after, and the running delivery moves to the new ID instead of being cancelled as “train rebuilt”. UTL detects the SE space elevator itself. |
| `set_map_config(setting, value)` | set a map value like in the UTL Manager, e.g. `set_map_config("utl-load-timeout", 10)`; `nil` = back to the mod settings value. Checks type and limits. |

`force` is the force's name, default `"player"`.

## Events

> [!NOTE]
> New in 0.0.10.

UTL reports deliveries as events. Get the IDs with `get_event_ids()` – register them in `on_init`
**and** `on_load`:

| Event | When |
|---|---|
| `on_delivery_created` | delivery created, train sent |
| `on_delivery_state_changed` | new state: `loading`, `to_requester`, `unloading` (with a second provider also `to_provider` again) |
| `on_delivery_completed` | unloaded at the requester and departed |
| `on_delivery_canceled` | cancelled; field `reason`: `"station-lost"`, `"manual"`, `"rebuilt"`, `"provider-empty"`, `"remote"` |

Events for trains (arrival, departure, free in the depot, rebuilt, jobs) are on the page
[Add-on API](Add-on-API#train-events).

The data has the same fields as `get_delivery`, plus `train` (the `LuaTrain`).

```lua
local function listen()
  local ids = remote.call("utl", "get_event_ids")
  script.on_event(ids.on_delivery_completed, function(event)
    game.print("Delivery " .. event.id .. " done: " .. event.from .. " → " .. event.to)
  end)
end
script.on_init(listen)
script.on_load(listen)
```

## Example: blueprint with UTL settings

```lua
local mapping = stack.create_blueprint({ surface = surface, force = force, area = area })
remote.call("utl", "tag_blueprint", stack, mapping, surface)
```

## Example: set up a station by script

```lua
local stop = surface.create_entity({ name = "utl-train-stop", position = pos, direction = defines.direction.east,
  force = "player", raise_built = true })
remote.call("utl", "configure_station", stop.unit_number, { mode = "station", provide = false, request = true })
remote.call("utl", "set_request", stop.unit_number, 1, { type = "item", name = "iron-plate" }, 4000)
```

## Own icons for UTL signals (data stage)

Other mods may replace the icons of the UTL signals. For this UTL creates the prototype `mod-data`
named **`utl-signal-icons`**. In your mod's `data.lua` or `data-updates.lua` (with a dependency on
UTLogistics) just add:

```lua
data.raw["mod-data"]["utl-signal-icons"].data["utl-max-trains"] = {
  { icon = "__my-mod__/graphics/max-trains.png", icon_size = 64 },
}
```

Key = name of a UTL signal (`utl-…`), value = an `icons` list as for any prototype. UTL applies the
entries in `data-final-fixes.lua`; unknown signals or invalid lists are skipped with a note in the log.
The entries apply in both signal styles.

> [!IMPORTANT]
> Build stations by script with **`raise_built = true`**, otherwise UTL does not learn about them.
> A **station combinator** is assigned to its stop through the wire on its output – so create it
> without `raise_built`, connect the wire, then call `script.raise_script_built({ entity = combinator })`.

> [!NOTE]
> The interface grows with new versions. The source is on
> [GitHub](https://github.com/Marcel1853/UTLogistics) in `scripts/api/remote.lua`.
