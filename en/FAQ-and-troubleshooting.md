🇩🇪 [Deutsche Version](Häufige-Fragen-und-Fehlersuche)

# FAQ and troubleshooting

> [!TIP]
> When something's wrong, check `/utl-status` in the console and the Alerts tab in the
> [UTL Manager](UTL-Manager-and-alerts) first. Most problems are a wrong network, a missing role or a
> train length that doesn't fit.

## No train runs at all

1. **Is the train free?** It has to stop at a stop with the Depot role, be empty and be in automatic
   mode. The manager's Depots tab then shows it as “Waiting in depot”.
2. **Is the network right?** Depot, provider and requester need the same network name (or a
   [network link](Networks)).
3. **Is there a demand?** In the requester's station window the good has to show up in red under
   “Current”. If it doesn't: is the request threshold reached, is the target chest wired, and maybe the
   target stock is already there?
4. **Is there an offer?** At the provider the good has to show up in green. If it doesn't: is the chest
   wired to the stop (or to the combinator's input), and is the provide threshold reached?
5. **Does the train length fit?** Check min./max. train length at provider and requester. If it doesn't
   fit, you get the alert “the free trains … do not fit” after 5 minutes.
6. **Is the train low on fuel?** If the network has a UTL fuel station, UTL sends trains low on fuel
   there first. If it can't reach the fuel station or the length doesn't fit, the train waits.

The quickest help is the station window of the requester: under the status line it shows **why** a good is
waiting (no provider, offer below the request threshold, no path, no free train, minimum load not reached …), and
a **next step** while something basic is missing (no role, chests not wired, nothing requested, no depot in the
network). The next steps can be turned off: Settings → Mod settings → Per player → “Show hints”.

Two alerts tell you more precisely what's wrong:

- **"… only has …, below the request threshold …":** trains are free, but no provider has enough for a trip. A
  train only goes once the request threshold is reached or it can be filled completely. Lower the threshold if
  smaller trips are fine (common with rare qualities).
- **"… the free trains find no path to …":** the station can't be reached from the depot. Check tracks and signals
  there.

## Only one train runs

Probably one is enough. The target stock is a stock, not an order: if one train can carry the whole
demand, only one goes. For several trains at once, set a higher target stock. Or there are no more free
trains; `/utl-status` shows “Trains in depot”.

## A depot train isn't used

- Does the stop have the Depot role? The name alone isn't enough.
- Is the train empty and in automatic mode? A train with cargo goes to a cleanup first.
- Does its length fit provider and requester?
- Is it a fluid train while items are needed, or the other way round?

## A train doesn't refuel

Is there a fuel station in the same network that the train can reach and whose train length fits? And
is “Refuel below (%)” set to something other than 0?

## A train waits at the provider and doesn't leave

It waits until the ordered amount is loaded. If the chest ran empty (because the goods were used
somewhere else), it leaves after the loading inactivity (default 30 s) with what it has, unless you set
“cargo and inactivity” or set inactivity to 0. See
[How trains run](How-trains-run#when-the-train-leaves-inactivity).

## A train is stuck

The alert “… has been stuck for … minutes” comes when a delivery train waits too long at a signal,
finds no path, or its destination is full. Usually it's a queue in front of a station (train limit,
blocks too short), a missing piece of track, or a signal facing the wrong way. UTL doesn't cancel the
delivery; once the obstacle is gone, the train carries on. You can set the time in the map settings
(0 = off).

## A train doesn't get empty at the requester

The target chest is full. After the unloading inactivity the train takes the rest to a cleanup. Bigger
chests or a smaller target stock help.

## The train goes to the wrong stop

UTL puts a waypoint in front of every stop so the train goes to exactly the right one, even with
matching names. If it still goes somewhere else, an interrupt in its schedule has probably taken over.

## No fitting cleanup

For the alert “… has leftover …, but no fitting cleanup is free or reachable”: build a cleanup in the
same network that accepts this good (section “Cleanup: what may come here”), or empty a full cleanup.

## Wagon filters, job output or network links are missing

These need research: “UTL: Loading control” for wagon filters and the job output, “UTL: Network links
I–III” for partners. Or turn off the map setting “UTL features need research”.

## The “Trains” tab in the crafting menu

UTL sorts rails, signals, train stops, locomotives, wagons and train combinators, also from other mods,
into its own “Trains” tab. If another mod already has a train tab, the UTL items go there and UTL doesn't
re-sort anything else. You don't want the tab or another mod sorts things differently? Settings → Mod
settings → Startup → **“Trains” tab**:

- **Automatic** (default): as described above.
- **Always UTL tab:** UTL moves all train items into its tab, even if another mod has one.
- **Off:** nothing is re-sorted; only the UTL items themselves are in the UTL tab.

It's a startup setting, so the game restarts after changing it. Details: [Settings](Settings).

## Ctrl + Shift + U doesn't work

On Linux, IBus sometimes grabs it. Use Ctrl + Alt + U or the locomotive button in the shortcut bar
instead.

## Can I add UTL to an existing save?

Yes. Put a UTL station combinator next to your existing stations, or build a UTL train stop over the old
one. Give your trains a schedule with only the depot. Make a backup first.

## Can I remove UTL again?

Yes, but the UTL train stops and combinators disappear along with their settings, and trains lose their
temporary stops. Make a backup first.

## Can I contribute or suggest something?

Yes, please! Anyone may open a pull request or an issue on [GitHub](https://github.com/Marcel1853/UTLogistics), or
write in the [discussion](https://mods.factorio.com/mod/UTLogistics/discussion) on the mod page. I keep thinking about
what could be changed, made simpler or added to UTL, but I don't see everything myself.

## Reporting bugs

In the game: UTL Manager → tab **Alerts** → **Report a problem**, or type `/utl-report`.

1. The window first lists what is often just a setting (missing wire, request below the threshold, no path,
   network without a depot …). Please check these first.
2. Tick “I checked the hints and the FAQ”. Then the report appears, already selected – Ctrl + C copies it. Only
   what you tick goes into it, never player names or paths.
3. Copy the link below it into your browser. It opens a GitHub issue form; paste the report there.
4. Attach `factorio-current.log` and, if you can, your save (the .zip from the `saves` folder).
5. Trains waiting or stuck? Type `/utl-log` (or click “Write log” in the same window). UTL writes all trains
   with a job to a file in `script-output` – what they wait for, their cargo and what the provider has. Attach
   it too. It contains station names, but no player names.

No GitHub account? The [discussion on the mod portal](https://mods.factorio.com/mod/UTLogistics/discussion)
works too. With the map setting “Debug log” on, UTL writes extra messages into the log.

### After a crash

If the game stops with an error that mentions UTL, UTL itself can't do anything anymore. Then:

- Copy the error text from the Factorio window.
- After restarting, the crash is in **`factorio-previous.log`** (not `factorio-current.log`).
- Folders: Windows `%APPDATA%\Factorio`, Linux `~/.factorio`, macOS `~/Library/Application Support/factorio`.
- Use the [crash form](https://github.com/Marcel1853/UTLogistics/issues/new?template=crash_report.yml) and attach
  the log and, if possible, a save from shortly before the crash.
