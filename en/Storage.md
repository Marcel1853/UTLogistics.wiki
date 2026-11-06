🇩🇪 [Deutsche Version](Lager)

# Storage (for advanced players)

> [!NOTE]
> Needs the research “UTL: Storage” (after “UTL: Loading control”) and the map setting “Allow storage
> stations” (on by default).

A storage is a station that takes goods in and gives them out again, a buffer close to the consumers.
Instead of every requester fetching from a provider far away, trains fill the storage now and then, and
nearby requesters get their goods from there.

## Minimum and maximum

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/lager-zwei-spalten.jpg" width="380" alt="Storage with more than eight goods in two columns">

Pick the role Storage in the station window. The Storage section holds up to eight goods (12, 16 or 20
with the research “UTL: Storage II–IV”; more than eight are shown in two columns), each with a minimum
and a maximum:

| Stock | What the storage does |
|---|---|
| **below the minimum** | it requests up to the maximum, so it doesn't refill in lots of small trips |
| **between minimum and maximum** | it offers what's above the minimum |
| **above the maximum** | it also offers what's above the minimum |

Its offer counts like a normal provider's: with the same amount the closer station delivers, and at the
same distance a normal provider goes first. So a storage near the consumers beats a provider far away,
and if that provider is busy, the storage helps out.

> [!IMPORTANT]
> Minimum and maximum are the storage's thresholds. The normal provide and request thresholds don't
> apply here.

Two storages never push goods back and forth: one only offers what's above its minimum, the other only
requests when it's below its own.

## Leftover cargo

With “Accept leftover cargo” (on by default), trains can drop their leftovers here, like at a cleanup.
Which goods it takes is set in the cleanup section of the same window. Goods without limits are offered
completely, but only as a fallback; normal providers go first.

## Inserters in both directions

A storage has to load and unload at the same stop. The usual vanilla way, all on one side of the track,
per wagon:

unloading inserter (wagon → chest) → transfer inserter (chest → chest) → loading inserter (chest → wagon)

Wire the stop's job output (red wire) to the unloading and loading inserters and give them these
conditions:

| Inserter | Condition |
|---|---|
| loading inserter | **[UTL: train loading here] > 0** |
| unloading inserter | **[UTL: train loading here] = 0** |

The job output sends “UTL: train loading here” and “UTL: train unloading here” while a delivery train
is at the stop (see [job output](Mixed-providers-and-job-output#2-the-job-output)). Leftover cargo has
no job, so “= 0” unloads it too. The transfer inserter always runs. Wire all chests (green) to the stop
or combinator so the storage knows its stock.

The same build works for a [cleanup that gives back](Fuel-cleanup-and-depots#cleanup-gives-back).

## See it in action

- Scenario “UTL storage”: a storage on a loop with two trains, a cleanup that gives back, and four small
  example lines (two storages, a storage taking leftovers, cleanup levels side by side, a storage with
  two goods). A window explains each part.
- Tips & tricks: “Storage (advanced)”.
