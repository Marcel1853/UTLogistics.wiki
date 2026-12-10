🇩🇪 [Deutsche Version](Für-Mod-Autoren)

# For mod authors

UTL offers the remote interface **`utl`** for other mods, scenarios and the console. With it you can
query data, configure stations, receive events – and build whole mods **on top of** UTL (add-ons: own
station roles, own trips, rebuilding trains, own parts in the windows).

```lua
/c game.print(serpent.line(remote.call("utl", "get_station", 123)))
```

## Pages

| Page | Contents |
|---|---|
| [Queries](API-Queries) | stations, deliveries, trains, networks, statistics, alerts |
| [Configuring](API-Configuring) | stations and requests, network links, team and map values, blueprints, cancelling a delivery |
| [Events](API-Events) | all events: deliveries, arrival and departure, free trains, rebuilds, jobs, stations, alerts |
| [Windows and helpers](API-Windows-and-helpers) | opening and closing UTL windows, timing, Cargo Ships blueprints |
| [Add-ons: roles and data](API-Add-on-roles-and-data) | registering, own station roles, own depot, data per station, signals for network combinators |
| [Add-ons: trips](API-Add-on-trips) | jobs over own stops, starting and extending deliveries, train filter |
| [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) | coupling and uncoupling without cancelling, holding trains |
| [Add-ons: windows](API-Add-on-windows) | own section in the station window, own tab in the manager |
| [Performance](API-Performance) | what is called when and what it costs |
| [Signal icons](API-Signal-icons) | replacing the icons of UTL signals (data stage) |
| [Examples](API-Examples) | station by script, blueprint, events, a small add-on |

## Basics

- **Stations** are addressed by their `unit_number` – for the UTL train stop the stop's, for the
  station combinator the **combinator's**.
- **Trains** by `train.id`, **teams** by the name of the force (default `"player"`), **surfaces** by
  their index.
- **Goods keys** have the form `"type|name|quality"`, e.g. `"item|iron-plate|normal"` or
  `"fluid|water|normal"`.
- Everything UTL returns is a **copy** – changing it does not affect UTL.
- Every function may also be called before UTL's `on_init` (scenario scripts start first).
- **Interface level:** `remote.call("utl", "api_version")` returns a number that rises when functions
  or events are added. If the function does not exist (`remote.interfaces.utl.api_version` is `nil`),
  UTL does not have the add-on interface yet (before 0.0.20).

> [!IMPORTANT]
> Build stations by script with **`raise_built = true`**, otherwise UTL does not learn about them.
> UTL assigns a **station combinator** to its train stop through the wire on its output – so build it
> without `raise_built`, connect the wire, then `script.raise_script_built({ entity = combinator })`.

## What stays stable

Other mods build on these things. UTL won't change them without a note in the changelog and on this page:

- **Crafting tab:** item group `utl-trains` with order `"ab"`. Its rows (subgroups) can change; place your own
  tab relative to the group, not to the rows. The group is missing only if the setting “Trains” tab is
  *Automatic* and another mod already has a train tab – then the UTL items are in that tab. So check
  `data.raw["item-group"]["utl-trains"]` in `data-final-fixes` before using it.
- **Fuel stop:** UTL adds the fuel station as a *temporary* stop with the wait conditions `fuel_full` OR
  `inactivity` 30 s (1800 ticks). For partial refuelling, use the map setting `utl-fuel-target`
  (“Refuel up to (%)”) instead of changing the wait condition yourself.
- **Settings and values:** `get_team_config(force, key)` for `fuel_threshold`, `fuel_minimum` and
  `fuel_target` (map values, the same for every team), `get_station(unit).config.mode` (`"station"`,
  `"depot"`, `"fuel"`, `"cleanup"` …), the setting names `utl-…` and the signal names `utl-…`.
- Everything in [All functions](#all-functions) and the events, see `api_version`.

## All functions

| Function | Short | Page |
|---|---|---|
| `add_delivery_stop` | insert a stop into a running delivery | [Add-ons: trips](API-Add-on-trips) |
| `api_version` | interface level | above |
| `begin_train_change` | a train rebuild starts | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `cancel_delivery` | cancel a delivery | [Configuring](API-Configuring) |
| `cancel_job` | cancel a job | [Add-ons: trips](API-Add-on-trips) |
| `chained_count` | number of chained deliveries | [Queries](API-Queries) |
| `close_windows` | close a player's UTL windows | [Windows and helpers](API-Windows-and-helpers) |
| `configure_readout` | configure a network combinator | [Configuring](API-Configuring) |
| `configure_station` | configure a station | [Configuring](API-Configuring) |
| `convert_blueprint_water` | blueprint rails ↔ waterways (Cargo Ships) | [Windows and helpers](API-Windows-and-helpers) |
| `copy_settings` | copy settings | [Configuring](API-Configuring) |
| `create_delivery` | start a normal delivery | [Add-ons: trips](API-Add-on-trips) |
| `delivery_count` | number of running deliveries | [Queries](API-Queries) |
| `end_train_change` | a train rebuild is done | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `forget_train` | make UTL forget a train | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `get_alerts` | latest alerts | [Queries](API-Queries) |
| `get_deliveries` | running deliveries | [Queries](API-Queries) |
| `get_delivery` | one delivery | [Queries](API-Queries) |
| `get_elevators` | space elevators (Space Exploration) | [Queries](API-Queries) |
| `get_event_ids` | ids of the events | [Events](API-Events) |
| `get_idle_trains` | free trains | [Queries](API-Queries) |
| `get_job` | one job | [Add-ons: trips](API-Add-on-trips) |
| `get_network_star` | star of a network | [Queries](API-Queries) |
| `get_network_signals` | extra signals of a network | [Add-ons: roles and data](API-Add-on-roles-and-data) |
| `get_networks` | network names | [Queries](API-Queries) |
| `get_readout` | network combinator | [Queries](API-Queries) |
| `get_station` | one station | [Queries](API-Queries) |
| `get_station_data` | an add-on's data on a station | [Add-ons: roles and data](API-Add-on-roles-and-data) |
| `get_stations` | stations by filter | [Queries](API-Queries) |
| `get_statistics` | statistics | [Queries](API-Queries) |
| `get_team_config` | team value | [Queries](API-Queries) |
| `get_rights` | rights of a player | [Queries](API-Queries) |
| `get_train` | what UTL knows about a train | [Queries](API-Queries) |
| `get_trains_at_station` | trains at or heading to a station | [Queries](API-Queries) |
| `hold_train` | hold a train | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `idle_train_count` | number of free trains | [Queries](API-Queries) |
| `is_held` | who holds a train | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `link_networks` | link networks | [Configuring](API-Configuring) |
| `open_manager` | open the UTL Manager | [Windows and helpers](API-Windows-and-helpers) |
| `open_readout` | open a network combinator window | [Windows and helpers](API-Windows-and-helpers) |
| `open_station` | open a station window | [Windows and helpers](API-Windows-and-helpers) |
| `pending_trains` | trains sent by waypoint to a train stop | [Queries](API-Queries) |
| `perf` | timing into the log | [Windows and helpers](API-Windows-and-helpers) |
| `register_gui_section` | section in the station window | [Add-ons: windows](API-Add-on-windows) |
| `register_manager_tab` | tab in the manager | [Add-ons: windows](API-Add-on-windows) |
| `register_role` | own station role | [Add-ons: roles and data](API-Add-on-roles-and-data) |
| `register_train_filter` | have a say in choosing the train | [Add-ons: trips](API-Add-on-trips) |
| `release_train` | release a train | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `remeasure_train` | measure cargo space again | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `send_job` | send a train over own stops | [Add-ons: trips](API-Add-on-trips) |
| `set_elevator_network` | deliver via the space elevator | [Configuring](API-Configuring) |
| `set_map_config` | set a map value | [Configuring](API-Configuring) |
| `set_network_signals` | extra signals for network combinators | [Add-ons: roles and data](API-Add-on-roles-and-data) |
| `set_request` | set a request slot | [Configuring](API-Configuring) |
| `set_station_data` | an add-on's data on a station | [Add-ons: roles and data](API-Add-on-roles-and-data) |
| `set_station_role` | put a station on an add-on role | [Add-ons: roles and data](API-Add-on-roles-and-data) |
| `set_team_config` | set a team value | [Configuring](API-Configuring) |
| `show_recipe_notice` | show the "recipes changed" notice | [Windows and helpers](API-Windows-and-helpers) |
| `station_count` | number of stations | [Queries](API-Queries) |
| `tag_blueprint` | write UTL settings into a blueprint | [Configuring](API-Configuring) |
| `train_transfer_started` / `train_transfer_finished` | a train moves (older form of `begin`/`end_train_change`) | [Add-ons: rebuilding trains](API-Add-on-rebuilding-trains) |
| `unlink_networks` | unlink networks | [Configuring](API-Configuring) |
| `set_rights` | give or take a right | [Configuring](API-Configuring) |

> [!NOTE]
> The source is on [GitHub](https://github.com/Marcel1853/UTLogistics) in `scripts/api/`
> (`remote.lua`, `remote-more.lua`, `remote-addons.lua`).
