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

## Ctrl + Shift + U doesn't work

On Linux, IBus sometimes grabs it. Use Ctrl + Alt + U or the locomotive button in the shortcut bar
instead.

## Can I add UTL to an existing save?

Yes. Put a UTL station combinator next to your existing stations, or build a UTL train stop over the old
one. Give your trains a schedule with only the depot. Make a backup first.

## Can I remove UTL again?

Yes, but the UTL train stops and combinators disappear along with their settings, and trains lose their
temporary stops. Make a backup first.

## Reporting bugs

Please use the [discussion on the mod portal](https://mods.factorio.com/mod/UTLogistics/discussion),
ideally with the save, your mod list and what you did. The file `factorio-current.log` helps too; with
the map setting “Debug log” on, UTL writes extra messages into it.
