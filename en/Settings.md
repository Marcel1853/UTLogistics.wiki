🇩🇪 [Deutsche Version](Einstellungen)

# Settings

All settings are under **Settings → Mod settings**. Most apply to the whole map (“Map”), some only to
you (“Per player”), one at game start (“Startup”).

## Map

> [!NOTE]
> In multiplayer only an admin may change them.

| Setting | Default | Effect |
|---|---|---|
| Heartbeat (ticks) | 10 | How many ticks between UTL work steps (1–60). Each step only does a small, fixed amount of work. Higher = less CPU, but slower reactions. |
| Stations per heartbeat | 20 | This many stations are read per heartbeat; all are covered in turn. |
| New deliveries per cycle | 2 | At most this many trains per dispatcher cycle (every 3 heartbeats, so up to 4 per second). Lower = smoother CPU load. |
| Next job right away | on | After unloading (or after a fuel station/cleanup) a train takes a matching delivery right away instead of returning to the depot first. |
| Load only the current job (wagon filters) | on | Wagon filters during a delivery, see [mixed providers](Mixed-providers-and-job-output). Can be switched off per station. |
| Job output at the train stop | on | The small output next to every stop. Off: it disappears. |
| UTL features need research | on | Loading control, network links and storage only after research. Off: everything available right away, up to 3 partners per network. |
| Refuel below (%) | 40 | If a locomotive is below this, the train goes to a fuel station. 0 = off. |
| Minimum fuel (%) | 10 | Below this a train takes no more jobs (except with a fuel stop) and stays in the depot, with an alert. 0 = off. |
| “No train” alert after (minutes) | 5 | How long a request may stay unserved before an alert. 0 = immediately. |
| “Train stuck” alert after (minutes) | 5 | If a delivery train stands this long without progress (signal, no path, destination full), an alert appears. UTL does not cancel anything. 0 = off. New in 0.0.10. |
| Default supply threshold | 1000 | Initial value for new stations. |
| Default demand threshold | 1000 | Initial value for new stations. |
| Loading inactivity (s) | 30 | Seconds without any change to the cargo at the provider, 0 = no condition. |
| Unloading inactivity (s) | 30 | The same at the requester. |
| Cargo and/or inactivity | or | “or”: also leave once nothing has happened for that long – with what is on board. “and”: only leave when full or empty **and** nothing has happened for that long. |
| Top up while loading | off | see [How trains run](How-trains-run#topping-up-off-by-default) |
| Minimum load per trip (% of train) | 0 | A train only leaves if at least this percentage of its cargo space gets filled – all goods the same provider hands over count. No trips for small leftovers. 0 = off. New in 0.0.11. |
| Second provider | off | If one provider is not enough, the train picks up the rest at a second one, see [How trains run](How-trains-run#second-provider-off-by-default). New in 0.0.10. |
| Second provider: maximum detour (%) | 50 | Only if the detour via the second provider is at most this percentage of the direct distance (straight line). 0 = any detour. New in 0.0.10. |
| Cleanup may offer its contents again | on | Allows the checkbox “Offer contents again” at cleanups, see [cleanup gives back](Fuel-cleanup-and-depots#cleanup-gives-back). Off: no cleanup offers anything. |
| Allow storage stations | on | Allows the role [Storage](Storage). Off: storages neither offer nor request anything. |
| Drop team leaders after … days offline | 3 | A leader who has not been online this long loses the rights. 0 = never. |
| Debug log | off | Additional messages in `factorio-current.log`. Only for troubleshooting. |

What inactivity does exactly is explained under
[How trains run](How-trains-run#when-the-train-leaves-inactivity).

Saves in which “Unified Train Logistics” was already researched get newly added UTL research
automatically.

## Per player

| Setting | Default | Effect |
|---|---|---|
| Alert: no suitable train | on | Alert when a station needs something and a provider has it, but there is no free or no fitting train. |
| Alert: leftover and missing cargo | on | Train with leftover cargo in the depot, not empty at the requester, loaded less at the provider. |
| Alert: train problems | on | No path, no free depot, refueling failed, delivery cancelled, train stuck. |
| Update notes in chat | on | After a UTL update, one short chat line about what is new, with a link to the tips & tricks page “New in UTL”. |

## Startup

| Setting | Default | Effect |
|---|---|---|
| “Trains” tab | Automatic | **Automatic:** rails, elevated rails, signals, train stops, locomotives, wagons and train combinators – including other mods' – get their own tab in the crafting menu. If another mod already has its own train tab, the UTL items go there and UTL does not re-sort anything. **Always UTL tab:** UTL moves all train items into its tab. **Off:** nothing is re-sorted. The former switch “Own tab” no longer counts. |
| UTL signal style | Classic | **Classic:** the previous icons (vanilla picture with a small sign). **Flat:** own flat icons in the style of the vanilla signals. Only the look changes. |
| Colored train stop lamps | off | The two small lamps on top of UTL train stops light up in the color of the status display, see [Stations and roles](Stations-and-roles#status-display-at-the-station). They sit where the vanilla train stop has them, so they go with the Vanilla look. |
| UTL train stop look | Vanilla | **Vanilla:** the graphics of the normal train stop. **UTL:** own model with lattice mast, control cabinet and cables, see [Stations and roles](Stations-and-roles#train-stop-look). The station color can still be chosen freely. |

## Loading values in the UTL Manager

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-einstellungen.jpg" width="760" alt="Manager, Settings tab">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-einstellungen-unten.jpg" width="760" alt="Settings tab scrolled down: all map values (admins only)">

The three **loading values** (loading inactivity, unloading inactivity, cargo and/or inactivity) and
topping up can also be changed in the **UTL Manager, “Settings” tab** – without leaving the game.
Below them, **admins** also see all other map values (“Map / server”); other players do not see that
part.

### Without teams

All players are in one team. The tab shows the values for everyone; only an admin may change them. A
value changed there applies instead of the value from the mod settings (the tab shows both); changing
it in the settings menu again makes the menu win.

### With teams

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-einstellungen-team.jpg" width="760" alt="Settings tab with teams: own team and team leader">

As soon as players are on several forces (or in an own one), **each team has its own values**.

- Whoever joins a team first is its **team leader**.
- Leaders (and admins) may change the values, appoint further leaders and take the rights away again –
  one leader always stays.
- When the last leader leaves the team, the longest-serving member takes over.
- A leader who has not been online for **3 days** (setting “Drop team leaders after … days offline”;
  game time while the server runs; 0 = never) loses the rights, and the longest-serving active member
  takes over.
- Without an own value the map value applies.

### For admins: /utl-admin

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/admin-fenster.jpg" width="760" alt="Window /utl-admin with team rot">

The command **`/utl-admin`** opens a window in which an admin can pick any team and change its
leaders and values – for when a team is stuck.

## Commands

| Command | Who | Effect |
|---|---|---|
| `/utl-status` | everyone | version, heartbeat, stations, trains in depot, running deliveries |
| `/utl-admin` | admins | window for team leaders and team values |

## Performance

Measured headless (no graphics, so no FPS) with the load test scenario:

| Network | Run | UTL per tick (avg.) | whole game per tick (avg.) | ticks below 60 UPS |
|---|---|---|---|---|
| 9 × 9, 180 trains, 340 stations | 40 min, ~1300 deliveries | 0.045 ms | – | 0 |
| 12 × 12, 384 trains (24 fluid), 496 stations | 10 min | 0.067 ms | 3.6 ms | 36 of 36,000 |

UTL itself peaks at about 15 ms when it sends trains (sending triggers the game's pathfinding). Most of
the time is spent by the game's own trains.

> [!IMPORTANT]
> The test map is otherwise **almost empty** – no factory, no biters. In a real save the factory costs
> extra; the numbers show what UTL and the trains themselves need.

> [!TIP]
> **Tuning for very large networks:** a higher “Heartbeat” (e.g. 20) and a low “New deliveries per
> cycle” spread the work even more evenly – UTL then reacts a bit more slowly.
