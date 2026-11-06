# Unified Train Logistics (UTL)

A train dispatcher for Factorio 2.1. Your stations say what they have and what they need, and UTL
sends the trains. Depots, fuel stops, cleanup of leftover cargo and an overview window are built in.

Ein Zug-Dispatcher für Factorio 2.1. Deine Stationen sagen, was sie haben und was sie brauchen, und
UTL schickt die Züge. Depots, Tankstellen, das Leeren von Restladung und ein Übersichtsfenster sind
schon dabei.

| 🇬🇧 English | 🇩🇪 Deutsch |
|---|---|
| [Quick start](Quick-start) | [Schnellstart](Schnellstart) |
| [Stations and roles](Stations-and-roles) | [Stationen und Rollen](Stationen-und-Rollen) |
| [Networks](Networks) | [Netzwerke](Netzwerke) |
| [Mixed providers and job output](Mixed-providers-and-job-output) | [Gemischte Anbieter und Auftrags-Ausgabe](Gemischte-Anbieter-und-Auftrags-Ausgabe) |
| [How trains run](How-trains-run) | [Wie die Züge fahren](Wie-die-Züge-fahren) |
| [Fuel, cleanup and depots](Fuel-cleanup-and-depots) | [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots) |
| [Storage](Storage) | [Lager](Lager) |
| [Blueprints with parameters](Blueprints-with-parameters) | [Blaupausen mit Parametern](Blaupausen-mit-Parametern) |
| [Network combinator](Network-combinator) | [Netz-Kombinator](Netz-Kombinator) |
| [UTL Manager and alerts](UTL-Manager-and-alerts) | [UTL-Manager und Warnungen](UTL-Manager-und-Warnungen) |
| [Settings](Settings) | [Einstellungen](Einstellungen) |
| [Teams and surfaces](Teams-and-surfaces) | [Teams und Oberflächen](Teams-und-Oberflächen) |
| [Space elevator](Space-elevator) | [Weltraumaufzug](Weltraumaufzug) |
| [Scenarios and tips](Scenarios-and-tips) | [Szenarien und Tipps](Szenarien-und-Tipps) |
| [FAQ and troubleshooting](FAQ-and-troubleshooting) | [Häufige Fragen und Fehlersuche](Häufige-Fragen-und-Fehlersuche) |
| [For mod authors](For-mod-authors) | [Für Mod-Autoren](Für-Mod-Autoren) |

Download: [mods.factorio.com/mod/UTLogistics](https://mods.factorio.com/mod/UTLogistics) ·
Source / Quelltext: [github.com/Marcel1853/UTLogistics](https://github.com/Marcel1853/UTLogistics) ·
Bugs / Fehler melden: [discussion](https://mods.factorio.com/mod/UTLogistics/discussion)

### How UTL is made · Wie UTL entsteht

I'm Marcel. I tried to build a train dispatcher a few times on my own and it never quite worked. Then
the YouTuber fiftyshadesofgames was fed up with the existing ones, so I started again, this time with
Claude Code. The code and most of the texts, this wiki too, are written with AI (Claude by Anthropic).
I decide what UTL should do and test every version myself in the game before it goes online. On top of
that there are automated tests: a self test, the tips & tricks scenes, a load test with 384 trains and
an update test. They are in [`tools/`](https://github.com/Marcel1853/UTLogistics/tree/main/tools). My
PC is a Ryzen 3 2200G with no graphics card, so if UTL runs well here it should run well for you.
Ideas and bug reports help a lot, please post them in the
[discussion](https://mods.factorio.com/mod/UTLogistics/discussion).

Ich bin Marcel. Ich hatte ein paarmal versucht, selbst einen Zug-Dispatcher zu bauen, und es hat nie
richtig geklappt. Dann war der YouTuber fiftyshadesofgames von den vorhandenen genervt, also habe ich
noch einmal angefangen, diesmal mit Claude Code. Der Code und die meisten Texte, auch dieses Wiki,
entstehen mit KI (Claude von Anthropic). Ich lege fest, was UTL können soll, und teste jede Version
selbst im Spiel, bevor sie online geht. Dazu kommen automatische Tests: ein Selbsttest, die Szenen
aus Tipps & Tricks, ein Lasttest mit 384 Zügen und ein Update-Test. Sie liegen in
[`tools/`](https://github.com/Marcel1853/UTLogistics/tree/main/tools). Mein PC ist ein Ryzen 3 2200G
ohne Grafikkarte – was hier gut läuft, sollte bei dir auch laufen. Ideen und Fehlerberichte helfen
sehr, am besten in der [Diskussion](https://mods.factorio.com/mod/UTLogistics/discussion).

### License · Lizenz

[Apache 2.0](https://github.com/Marcel1853/UTLogistics/blob/main/LICENSE). If you pass UTL on, keep `LICENSE` and `NOTICE` and name the original.

[Apache 2.0](https://github.com/Marcel1853/UTLogistics/blob/main/LICENSE). Wenn du UTL weitergibst, gib `LICENSE` und `NOTICE` mit und nenne das Original.

This wiki describes version **0.0.27**.
Dieses Wiki beschreibt Version **0.0.27**.
