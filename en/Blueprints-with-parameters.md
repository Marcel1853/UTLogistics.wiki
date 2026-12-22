🇩🇪 [Deutsche Version](Blaupausen-mit-Parametern)

# Blueprints with parameters

You can make a blueprint that asks, when you place it, which good, how much and which role a station
should get. There are two ways to do it.

## 1. Like in the base game

In the blueprint's Parameters tab, turn goods, amounts or the role into parameters; Factorio asks for
the values when you place it. For this to work with UTL, every station has an invisible combinator
called “UTL settings”. It holds the requests, the role and every value that differs from the default.
The role is the signal “UTL: Role”: 1 provider, 2 active provider, 3 requester, 4 provider + requester,
5 depot, 6 fuel station, 7 cleanup, 8 storage, 9 active provider + requester. After building, UTL uses
what you picked.

> [!IMPORTANT]
> Factorio matches number parameters by value, so equal numbers become the same parameter. Enter
> different numbers in the station window first, and keep the role number in mind too.

## 2. UTL parameter planner

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/parameter-allgemein.jpg" width="300" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/parameter-waren.jpg" width="300" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/parameter-werte.jpg" width="300" alt="">

The easier way is the UTL parameter planner, a button in the shortcut bar (UTL logo with a parameter
sign):

1. Drag over the station or stations. The tool leaves your hand.
2. Tick what should be asked when placing and click “Create blueprint”. The blueprint is now in your
   hand and in the clipboard (Ctrl + V).
3. Place it. The blueprint leaves your hand and a small window opens with the tabs General, Goods and
   Values. It only shows what belongs to the chosen role; if you change the role, the window adjusts.
4. Click “Apply”. It applies to every station placed with this blueprint. The train stops keep their names.

You can ask for: role, network (existing or new), requests (several goods with + / −, amount pre-filled
with one stack), train lengths, max. trains, job/depot output, thresholds, priorities, locked slots,
“Load only the current job”, “Request fuel” at fuel stations, cleanup goods (all or single, offer
contents again), and storage limits and leftover cargo.

The questions stay with the blueprint, also in the library. A normal blueprint of a station built this
way doesn't ask anything; use the planner again for that.
