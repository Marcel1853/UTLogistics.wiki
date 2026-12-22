🇩🇪 [Deutsche Version](Einstellungen)

# Settings

All settings are under Settings → Mod settings. Most apply to the whole map (“Map”), a few only to you
(“Per player”), and some only at game start (“Startup”).

## Map

> [!NOTE]
> In multiplayer only an admin can change these.

| Setting | Default | What it does |
|---|---|---|
| Heartbeat (ticks) | 10 | Ticks between UTL's work steps (1–60). Each step only does a small, fixed amount of work. Higher means less CPU but slower reactions. |
| Stations per heartbeat | 20 | How many stations are read per heartbeat; they all get their turn. |
| New deliveries per cycle | 2 | At most this many trains per dispatcher cycle (every 3 heartbeats, so up to 4 per second). Lower means a smoother CPU load. |
| Next job right away | on | After unloading (or after a fuel station or cleanup), a train takes a matching delivery instead of going back to the depot first. |
| Load only the current job (wagon filters) | on | Wagon filters during a delivery, see [mixed providers](Mixed-providers-and-job-output). Can also be turned off per station. |
| Job output at the train stop | on | The small output next to every stop. Off: it disappears. |
| UTL features need research | on | Loading control, network links and storage need research first. Off: everything is available right away, with up to 3 partners per network. |
| Refuel below (%) | 40 | If a locomotive drops below this, the train goes to a fuel station. 0 = off. |
| Refuel up to (%) | 100 | At the fuel station the train moves on once its emptiest locomotive has this much. 100 = fill up. Always at least “Refuel below” + 10. |
| Minimum fuel (%) | 10 | Below this, a train takes no more jobs (unless it can stop for fuel on the way) and stays in the depot with an alert. 0 = off. |
| “No train” alert after (minutes) | 5 | How long a request can wait before you get an alert. 0 = right away. |
| “Train stuck” alert after (minutes) | 5 | If a delivery train stands this long without getting anywhere (signal, no path, destination full), you get an alert. UTL doesn't cancel anything. 0 = off. |
| Default supply threshold | 1000 | Starting value for new stations. |
| Default demand threshold | 1000 | Starting value for new stations. |
| Loading inactivity (s) | 30 | Seconds without any change to the cargo at the provider. 0 = no condition. |
| Unloading inactivity (s) | 30 | The same at the requester. |
| Cargo and/or inactivity | or | “or”: the train also leaves when nothing has happened for that long, with what it has. “and”: it only leaves when it's full (or empty) and nothing has happened for that long. |
| Top up while loading | off | see [How trains run](How-trains-run#topping-up-off-by-default) |
| Minimum load per trip (% of train) | 0 | A train only leaves if at least this share of its cargo space gets filled; everything the same provider hands over counts. That stops trips for small leftovers. Each station also has its own, separate value (see [Stations and roles](Stations-and-roles)). 0 = off. |
| Second provider | off | If one provider doesn't have enough, the train picks up the rest at a second one, see [How trains run](How-trains-run#second-provider-off-by-default). |
| Second provider: maximum detour (%) | 50 | Only if the detour through the second provider is at most this share of the direct distance (straight line). 0 = any detour. |
| Cleanup may offer its contents again | on | Allows “Offer contents again” at cleanups, see [cleanup gives back](Fuel-cleanup-and-depots#cleanup-gives-back). Off: no cleanup offers anything. |
| Allow storage stations | on | Allows the [Storage](Storage) role. Off: storages neither offer nor request anything. |
| Drop team leaders after … days offline | 3 | A leader who hasn't been online this long loses the rights. 0 = never. |
| Lower the order to the stock on arrival | off | When a train arrives at the provider and there is less than ordered, it takes what is there instead of waiting for the rest; the requester orders the rest again. Nothing is lowered if no good would reach the request threshold or the minimum load would be missed. |
| Alert when wagons are loaded unevenly | off | When a train leaves a provider and one cargo wagon got more than one slot less of a good than another although it still had room, the station raises an alert – usually a missing inserter or a chest that ran empty. |
| Debug log | off | Extra messages in `factorio-current.log`. Only for troubleshooting. |

How inactivity works is explained under
[How trains run](How-trains-run#when-the-train-leaves-inactivity).

In saves where “Unified Train Logistics” is already researched, new UTL research is added automatically.

## Per player

| Setting | Default | What it does |
|---|---|---|
| Alert: no suitable train | on | Alert when a station needs something and a provider has it, but there's no free or no fitting train. |
| Alert: leftover and missing cargo | on | A train with leftover cargo in the depot, not empty at the requester, or loaded less at the provider. |
| Alert: train problems | on | No path, no free depot, refueling failed, delivery cancelled, train stuck. |
| Update notes in chat | on | After a UTL update, one short chat line about what's new, with a link to the tips & tricks page “New in UTL”. |
| Show hints | on | “Next step” hints in the station window and warning signs in the manager's Networks tab. Why a train doesn't come is always shown. |
| UTL Manager: width | 1040 | Width of the UTL Manager in pixels (at 100 % UI scale). Smaller if it doesn't fit on the screen. |
| UTL Manager: height | 620 | Height of the UTL Manager in pixels (at 100 % UI scale). Smaller if it doesn't fit on the screen. |

## Startup

| Setting | Default | What it does |
|---|---|---|
| “Trains” tab | Automatic | **Automatic:** rails, elevated rails, signals, train stops, locomotives, wagons and train combinators, from other mods too, get their own tab in the crafting menu. If another mod already has a train tab, the UTL items go there and UTL doesn't re-sort anything. **Always UTL tab:** UTL moves all train items into its tab. **Off:** nothing is re-sorted. The old “Own tab” switch no longer does anything. |
| UTL signal style | Classic | **Classic:** the original icons (vanilla picture with a small sign). **Flat:** flat icons in the style of the vanilla signals. Only the look changes. |
| Colored train stop lamps | off | The two small lamps on top of UTL train stops light up in the color of the status display, see [Stations and roles](Stations-and-roles#status-display-at-the-station). They sit where the vanilla stop has them, so this goes with the vanilla look. |
| UTL train stop look | Vanilla | **Vanilla:** the normal train stop graphics. **UTL:** a lattice mast with control cabinet and cables, see [Stations and roles](Stations-and-roles#train-stop-look). You can still pick any station color. |

## Loading values in the UTL Manager

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-einstellungen.jpg" width="760" alt="Manager, Settings tab">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-einstellungen-unten.jpg" width="760" alt="Settings tab scrolled down: all map values (admins only)">

You can also change the three loading values (loading inactivity, unloading inactivity, cargo and/or
inactivity) and topping up in the UTL Manager, “Settings” tab, without leaving the game. Admins also see
all the other map values below (“Map / server”); other players don't see that part.

### Without teams

Everyone is in one team. The tab shows the values for everyone, and only an admin can change them. A
value changed there is used instead of the one from the mod settings (the tab shows both). If you change
it in the settings menu again, the menu wins.

### With teams

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/manager-einstellungen-team.jpg" width="760" alt="Settings tab with teams: own team and team leader">

As soon as players are on several forces (or one has its own), each team has its own values.

- The first player to join a team becomes its team leader.
- Leaders (and admins) can change the values, make other players leaders and take the rights away again.
  There's always at least one leader.
- When the last leader leaves the team, the member who has been in it longest takes over.
- A leader who hasn't been online for 3 days loses the rights, and the longest-serving active member
  takes over. This is the setting “Drop team leaders after … days offline”; it counts game time while
  the server runs, 0 = never.
- If a team hasn't set a value, the map value counts.

### For admins: /utl-admin

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/admin-fenster.jpg" width="760" alt="Window /utl-admin with team rot">

The command `/utl-admin` opens a window where an admin can pick any team and change its leaders and
values, for when a team is stuck.

## Commands

| Command | Who | What it does |
|---|---|---|
| `/utl-status` | everyone | version, heartbeat, stations, trains in depots, running deliveries |
| `/utl-admin` | admins | window for team leaders and team values |
| `/utl-report` | everyone | window “Report a problem” |
| `/utl-log` | everyone | writes all trains with a job of your team to a file for a GitHub issue, see [FAQ](FAQ-and-troubleshooting#reporting-bugs) |
| `/utl-debug` | admins | window “Debug log”: the same live in the game, stuck and waiting trains first |

## Performance

Measured headless (no graphics, so no FPS) with the load test scenario:

| Network | Run | UTL per tick (avg.) | whole game per tick (avg.) | ticks below 60 UPS |
|---|---|---|---|---|
| 9 × 9, 180 trains, 340 stations | 40 min, ~1300 deliveries | 0.045 ms | – | 0 |
| 12 × 12, 384 trains (24 fluid), 496 stations | 10 min | 0.067 ms | 3.6 ms | 36 of 36,000 |

UTL peaks at about 15 ms when it sends trains, because sending starts the game's pathfinding. Most of
the time goes to the game's own trains.

> [!IMPORTANT]
> Apart from the trains, the test map is almost empty: no factory, no biters. In a real save the factory
> costs extra. The numbers show what UTL and the trains themselves need.

> [!TIP]
> For very large networks, a higher “Heartbeat” (say 20) and a low “New deliveries per cycle” spread the
> work out even more. UTL then reacts a little slower.
