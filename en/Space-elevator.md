🇩🇪 [Deutsche Version](Weltraumaufzug)

# Space elevator (Space Exploration)

> [!NOTE]
> Only with the mod Space Exploration, which runs without Space Age. Without it this part doesn't exist
> and the checkbox below stays hidden.

UTL can deliver through a finished space elevator between a planet and its orbit, in both directions.
The train sets off at the provider, goes through the elevator to the requester on the other side, and
comes back through the elevator to its depot.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-schleife.jpg" width="760" alt="Planet: loop from the elevator exit back to its entrance, with depots, provider and requester">

## Turning it on

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/aufzug-station.jpg" width="300" alt="Station window, network section: Deliver via space elevator"> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/aufzug-manager.jpg" width="450" alt="UTL Manager, tab Networks: the same checkbox, both sides of network Aufzug">

The checkbox “Deliver via space elevator” is set per network and is off by default. You find it

- in the station window, network section, or
- in the UTL Manager, “Networks” tab, below the link bar.

It applies to the network with the same name on both sides. If the network on the planet is called
“Iron”, it delivers to requesters in the network “Iron” in orbit and the other way round.

## What you need

| What | Why |
|---|---|
| The elevator fully built and powered | Only then can trains pass. If it fails, UTL plans no new trips through it. |
| Provider and requester in networks with the same name | The network name is what connects the two sides. |
| A depot with trains on the provider's side | The train starts on the side where it loads. For deliveries in both directions you need depots on both sides. |
| Tracks to the entrance and from the exit | The elevator has an entrance and an exit on opposite sides. The easiest is a loop on each side from the exit back to the entrance. |

## How it runs

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-nah.jpg" width="460" alt="Space elevator with entrance on the left and exit on the right">

1. UTL finds a provider on the other side of the elevator and a free train on that provider's side.
2. The train loads at the provider and drives to the stop inside the elevator.
3. The elevator takes it to the other side. On the way the game makes a new train with a new number;
   UTL just carries on with the delivery.
4. It unloads at the requester.
5. It goes back through the elevator to its depot. If it needs fuel first or has leftover cargo, it uses
   a fuel station or cleanup on the side it's on.

If a delivery is cancelled while the train is on the other side, it also comes back through the
elevator.

## Good to know

- UTL can't check the route on the other side of the elevator in advance, because it's a different rail
  network. If the route is missing, you get the “finds no path” alert over there.
- If a train gets split in the elevator (for example when the power fails), UTL cancels the delivery.
  Space Exploration puts both parts into manual mode.
- A [second provider](How-trains-run#second-provider-off-by-default) is only used on the same side,
  never across the elevator.
- Other mods that move trains in a similar way can tell UTL through the interface, see
  [For mod authors](For-mod-authors).
