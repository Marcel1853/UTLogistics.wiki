🇩🇪 [Deutsche Version](Teams-und-Oberflächen)

# Teams and surfaces

UTL keeps teams and surfaces apart.

## Teams (forces)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/admin-fenster.jpg" width="760" alt="Window /utl-admin: pick a team, set leaders and values">

Each team works on its own:

- Trains, depots, fuel stations and cleanups only work with stations of their own team.
- Network links count per team. A star of team Red has nothing to do with team Blue.
- The UTL Manager only shows your own team.
- Two teams can use the same network and station names without getting in each other's way. That
  matters because schedules in the game only know names, not teams.
- A train that ends up at another team's depot doesn't count as free there. It moves to a depot of its
  own team.
- Team leaders give members rights (pause, link networks, team values) in the manager’s Rights tab, see
  [UTL Manager](UTL-Manager-and-alerts#rights). Pausing everything applies to your own team only.
- Each team can have its own loading values, managed by its team leaders, see
  [Settings](Settings#with-teams).

> [!NOTE]
> The team separation is covered by tests and the scenario “UTL teams”, but hasn't been tried in a real
> multiplayer game yet. Feedback is welcome.

To try it, load the scenario “UTL teams (four teams)”: four teams with the same station names. Switch
teams with `/utl-team rot` (only in that scenario), see [Scenarios and tips](Scenarios-and-tips).

## Surfaces (Space Age)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/en/vulcanus.jpg" width="760" alt="The same network on Vulcanus">

Each surface works on its own. Only things on the same surface are matched:

- Nauvis and Vulcanus each need their own depots and trains.
- Network links count per surface, even if the networks have the same name.
- Fuel stations and cleanups on another surface don't count.
- In the UTL Manager you pick the planet next to the magnifier, see
  [UTL Manager and alerts](UTL-Manager-and-alerts#several-planets-space-age-only).

> [!IMPORTANT]
> With Space Age there are no deliveries between surfaces, because trains can't change planets. With
> Space Exploration, trains do travel through the space elevator between a planet and its orbit, see
> [Space elevator](Space-elevator).
