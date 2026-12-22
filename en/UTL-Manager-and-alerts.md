🇩🇪 [Deutsche Version](UTL-Manager-und-Warnungen)

# UTL Manager and alerts

## Opening the manager

- the locomotive button in the shortcut bar,
- or Ctrl + Shift + U,
- or Ctrl + Alt + U (on Linux, IBus sometimes grabs Ctrl + Shift + U).

> [!TIP]
> You can change the keys under Settings → Controls.

## The tabs

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-depots.jpg" width="760" alt="Manager, Depots tab">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-stationen.jpg" width="760" alt="Manager, Stations tab">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-inventar.jpg" width="760" alt="Manager, Inventory tab with a good selected">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-statistik.jpg" width="760" alt="Manager, Statistics tab (German UI)">

| Tab | What it shows |
|---|---|
| **Depots** | every depot with free and total trains; for each train its makeup (e.g. `<LCCL>` = locomotive, two wagons, locomotive), what it's doing and its cargo |
| **Stations** | buttons at the top show only certain roles (provider, requester, depot …); for each station its role, “(paused)” if it is paused, what it offers (green) and requests (red), what's on the way (blue = coming in, yellow = being picked up) and the number of trains |
| **Networks** | every network on the map with its station count, free trains and running deliveries; on the right the partners of the selected network (add, remove) and the stations in its star |
| **Inventory** | everything offered, requested and on the way in the network; click a good to see its stations and trains |
| **History** | the last 500 deliveries and how long they took, 100 per page; cancelled ones in red with the reason. If the filter or the search hides entries, the tab says so (“Filter active”) and “Clear filter” removes both |
| **Statistics** | throughput per good (delivered in the last 10 minutes and the last hour), and per train its deliveries and utilization (share of time with a job); “Reset statistics” starts over |
| **Alerts** | the last 100 alerts, with repeats merged (“×3”); “Show” jumps to the spot, also for alerts you turned off as Factorio alerts |
| **Settings** | the loading values (inactivity, how they combine, topping up); admins also see all map values below, see [Settings](Settings) |
| **Rights** | only for admins and team leaders: the team leaders, and which members may pause, link networks or change team values, see [below](#rights) |

How to use it:

- The magnifier searches station names.
- The Filter button left of the magnifier filters by one good (item or fluid, any quality). Stations,
  depot trains, inventory, history and statistics then only show what has to do with that good.
  Right-click the button to clear the filter. It works together with the search and the planet
  selection.
- The window size can be set in Settings → Mod settings → Per player (“UTL Manager: width” and
  “height”). If the window doesn't fit on the screen, it gets smaller.
- Click a good's icon (Stations, Depots, History, Statistics) to filter by that good.
- The pipette (Q) on a good's icon puts that good in your hand. Click the Filter button with it, and the manager
  filters by it. If you're already holding something, Q puts that away first. If you
  don't carry the good, you get a ghost as usual, and for fluids just the icon – both are enough for filters and
  request slots. It also works in the station window
  and the network combinator.
- The manager remembers tab, filter and search when you close it.
- Click a station name to see the station on the map. Hover over it to see its coordinates; the Stations tab
  shows them under the name.
- In the Networks tab, a warning sign marks networks without a depot, without trains or with requested goods
  nobody offers; the box at the top right says what's missing (can be turned off with “Show hints”).
- In the Alerts tab, **Report a problem** helps you report a bug, see [FAQ](FAQ-and-troubleshooting#reporting-bugs).
- Click a train to follow it.
- The pin at the top right keeps the manager open when you open another window.
- Long lists are split into pages of 200 rows (History: 100), with buttons below the list.
- If a station's network isn't `default`, it's shown in brackets after the name.

![Ware filter set to copper plate: the Stations tab only shows the two stations with copper plates](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-manager-ware-filter.png)

![Ware filter set to copper plate: the inventory only shows this good, with its details already open](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-manager-ware-filter-inventory.png)

![Pipette in the manager: Q on the train's iron plate, then a click on the filter – only this train stays in the list](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-pipette-filter.png)

### Train states

| Shown | What it means |
|---|---|
| Waiting in depot | free, waiting for a job |
| Heading to: … / Loading at: … | on the way to the provider or loading there |
| Delivering to: … / Unloading at: … | on the way to the requester or unloading there |
| Going to refuel | on the way to a fuel station |
| Going to cleanup (leftover cargo) | still has cargo |
| Moving to matching depot | the depot didn't fit (length, missing role) |
| Returning to depot | job done |
| Manual control | you're driving |
| No path! | the pathfinder can't find a route |
| Stuck for … min, destination: … | a delivery train has been standing too long without getting anywhere (see alerts) |

### Several planets (Space Age only)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-vulcanus.jpg" width="760" alt="Manager on Vulcanus: shows only this planet">

A drop-down next to the magnifier picks what's shown:

- **Automatic** (default): the planet you're on or looking at. It's empty while that planet has no UTL
  stations.
- **All planets**.
- Or one specific planet, including planets from other mods.

Depots with the same name on different planets stay separate, and the inventory only counts the chosen
planet. Without Space Age the drop-down is hidden.

### Rights

Admins and team leaders (“managers”) may do everything. Everyone else may only use the normal UTL features
until a manager gives them a right. The **Rights** tab is only visible to managers:

- **Team leaders:** add and remove them here (before, this was in the Settings tab). Leaders only exist with
  teams; without teams only admins manage.
- **Team** (admins only): choose which team to manage.
- **Members:** pick a member on the left, set the rights on the right:

| Right | Meaning |
|---|---|
| Pause networks | pause and resume networks – for all networks or certain ones |
| Pause all deliveries | use the pause button in the shortcut bar for the whole team |
| Link networks | link and unlink networks in the manager and the station window – all or certain ones |
| Change team values | change the loading values in the Settings tab |

Rights belong to a team: they are gone when a player changes team or leaves the game. Station settings are
not affected; who may open which window is up to Factorio's permission groups.

### Teams

With several teams, each team only sees its own stuff in the manager, see
[Teams and surfaces](Teams-and-surfaces).

## Alerts

UTL reports problems as normal Factorio alerts (bottom right; click one to see the spot). They come in
three groups:

| Group | When |
|---|---|
| **No suitable train** | Requests have been waiting for a train for 5 minutes (map setting). If there aren't enough free trains, you get one alert per network (“37 requests have been waiting …”). If there are free trains but none fits (length or cargo space), the single station is named. While a train with the good is on its way, the request counts as served. |
| **Leftover and missing cargo** | A train with leftover cargo is in the depot, a train didn't get empty at the requester, or it loaded less than ordered at the provider. |
| **Train problems** | A delivery train finds no path, no free depot was found, refueling failed, a delivery was cancelled, or a train is stuck. |

- Each player can turn each group off: Settings → Mod settings → Per player.
- The same alert repeats at most every 10 seconds.
- The manager's Alerts tab keeps the last 100, including the ones you turned off.

### What the alerts mean

| Alert | What to do |
|---|---|
| “network “…”: … requests have been waiting for a free train for over … minutes” | put more trains in this network's depot, or check that the depot is in the right network |
| “… from … to … – the free trains in network “…” do not fit” | check the train length at provider and requester, or you need a cargo train instead of a fluid train (or the other way round) |
| “… loaded only … of … at …” | the provider had less in its chest than it offered (inactivity ran out) |
| “… did not get empty at …” | the target chest is full; the train goes to a cleanup |
| “… finds no path to …” | check tracks, signals and which way the stop faces |
| “… has been stuck for … minutes (destination: …)” | the train is waiting at a signal, finds no path, or its destination is full. Check signals, tracks and traffic. UTL doesn't cancel anything. You can change the time in the map settings (default 5 minutes, 0 = off). |
| “… could not refuel completely” | is the fuel station empty? |
| “… has leftover …, but no fitting cleanup” | build or free up a cleanup for this good |

## The /utl-status command

Type `/utl-status` in the console to see the version, heartbeat, stations, trains in depots and running
deliveries. It's a quick way to check that UTL is working. “sleeping (no work)” just means there are no
stations or deliveries yet.
