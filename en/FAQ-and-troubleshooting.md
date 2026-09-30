🇩🇪 [Deutsche Version](Häufige-Fragen-und-Fehlersuche)

# FAQ and troubleshooting

> [!TIP]
> First look when something is wrong: **`/utl-status`** in the console and the **Alerts** tab in the
> [UTL Manager](UTL-Manager-and-alerts). Most problems are a wrong network, a missing role or a train
> length that does not fit.

## No train runs at all

1. **Is the train free?** It must stop at a stop with the **Depot** role, be **empty** and in
   **automatic mode**. The manager's “Depots” tab then shows it as “Waiting in depot”.
2. **Is the network right?** Depot, provider and requester need the same network name (or a
   [network link](Networks)).
3. **Is there a demand?** In the requester's station window, the good must be shown in **red** under
   “Current”. If not: is the request threshold reached? Is the target chest wired? Is the target
   stock perhaps already there?
4. **Is there an offer?** At the provider the good must be shown in **green**. If not: is the chest
   wired to the stop (or to the combinator **input**)? Is the provide threshold reached?
5. **Does the train length fit?** Check min./max. train length at provider and requester. You then get
   the alert “the free trains … do not fit” after 5 minutes.
6. **Is the train low on fuel?** If the network has a UTL fuel station, UTL sends low trains to refuel
   first; if the fuel station cannot be reached or its length does not fit, the train waits.

## Only one train runs

Probably one is enough: the target stock is a **stock, not an order**. If one train holds the whole
demand, only one goes. For several trains at once, set a higher target stock. Or there are no more free
trains – `/utl-status` shows “Trains in depot”.

## A depot train is not used

- Does the stop have the **Depot** role? The name alone is not enough.
- Is the train **empty** and in **automatic mode**? A train with cargo goes to a cleanup first.
- Does its **length** fit provider and requester?
- Is it a **fluid train** while items are needed (or the other way round)?

## A train does not refuel

Is there a fuel station in the **same network** whose **train length** fits and that is **reachable**?
Is “Refuel below (%)” not set to 0?

## A train waits at the provider and does not leave

It waits until the ordered amount is loaded. If the chest ran empty (goods used elsewhere), it leaves
after the **loading inactivity** (default 30 s) with what it has – unless you set “cargo **and**
inactivity” or set inactivity to 0. See
[How trains run](How-trains-run#when-the-train-leaves-inactivity).

## A train is stuck

The alert “… has been stuck for … minutes” appears when a delivery train waits too long at a signal,
finds no path or its destination is full. Usually: a queue in front of a station (train limit, blocks
too short), a missing piece of track or a signal facing the wrong way. UTL does not cancel the
delivery – once the obstacle is gone, the train continues. Set the time in the map settings (0 = off).

## A train does not get empty at the requester

The target chest is full. After the **unloading inactivity** the train takes the rest to a cleanup.
Bigger chests or a smaller target stock help.

## The train goes to the wrong stop

UTL puts a waypoint in front of every stop so the train goes to exactly the right one – even with the
same names. If it still goes elsewhere, an **interrupt** in its schedule has probably taken over.

## No fitting cleanup

Alert “… has leftover …, but no fitting cleanup is free or reachable”: build a cleanup in the same
network that accepts this good (section “Cleanup: what may come here”), or empty a full cleanup.

## Wagon filters, job output or network links are missing

The upgrades need research: “UTL: Loading control” for wagon filters and the job output, “UTL:
Network links I–III” for partners. Or turn off the map setting “UTL features need research”.

## The Ctrl + Shift + U shortcut does not work

On Linux, IBus sometimes grabs it. Use **Ctrl + Alt + U** or the locomotive button in the shortcut
bar instead.

## Can I add UTL to an existing save?

Yes. Existing stations get a **UTL station combinator** next to them, or you build a UTL train stop
over the old one. Trains get a schedule with only the depot. Keep a backup first.

## Can I remove UTL again?

Yes, but UTL train stops and combinators then disappear with their settings, and trains lose their
temporary stops. Keep a backup first.

## Reporting bugs

Please use the [discussion on the mod portal](https://mods.factorio.com/mod/UTLogistics/discussion),
ideally with the **save**, the **mod list** and what you did. The file `factorio-current.log` helps
as well; with the map setting “Debug log”, UTL writes extra messages into it.
