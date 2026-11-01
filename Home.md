# Unified Train Logistics (UTL)

**Automatic train logistics for Factorio 2.1** – providers, requesters, depots, fuel stations,
cleanup and an overview window in one mod, built for high UPS.

**Automatischer Zugverkehr für Factorio 2.1** – Anbieter, Abnehmer, Depots, Tankstellen, Cleanup
und Übersichtsfenster in einem Mod, gebaut für hohe UPS.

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

**Download:** [mods.factorio.com/mod/UTLogistics](https://mods.factorio.com/mod/UTLogistics) ·
**Source / Quelltext:** [github.com/Marcel1853/UTLogistics](https://github.com/Marcel1853/UTLogistics) ·
**Bugs / Fehler melden:** [discussion](https://mods.factorio.com/mod/UTLogistics/discussion)

### How UTL is made · Wie UTL entsteht

After several attempts of his own that never quite worked out – and a YouTuber,
**fiftyshadesofgames**, who was a bit frustrated with the other train dispatchers 😄 –
Marcel started over with Claude Code. UTL is written with the help of AI (Claude by Anthropic) –
code and most texts, this wiki included.
Marcel decides what UTL should do and tests every release himself in the game (more than 60 bugs
and findings reported so far, with about 35 screenshots), next to the automated
tests (self test with 214 checks, tips & tricks scenes, load test with 384 trains, update test; the tools
are in [`tools/`](https://github.com/Marcel1853/UTLogistics/tree/main/tools)). Up to 27 September 2026 the
self test ran about 270 times, the load test about 90 times, plus more than 300 other headless runs. His
PC: AMD Ryzen 3 2200G, 14 GB usable RAM, no graphics card, Linux Mint. Ideas and bug reports from
other players make UTL better – please post them in the
[discussion](https://mods.factorio.com/mod/UTLogistics/discussion).
Along the way a **Factorio modding skill** for Claude came out of UTL (checked knowledge and test
tools for any Factorio mod) – public: [factorio-modding-skill](https://github.com/Marcel1853/MySkillsAi-s/tree/main/factorio-modding-skill).

Nach mehreren eigenen Versuchen, die nie ganz geklappt haben – und einem YouTuber,
**fiftyshadesofgames**, der ein bisschen frustriert von den anderen Zug-Dispatchern war 😄 – hat
Marcel mit Claude Code neu angefangen. UTL entsteht mit Hilfe von KI (Claude von Anthropic) – Code
und die meisten Texte, auch dieses Wiki.
Marcel legt fest, was UTL können soll, und testet jede Version selbst im Spiel (bisher über 60
gemeldete Fehler und Befunde, mit rund 35 Screenshots), zusätzlich zu den
automatischen Tests (Selbsttest mit 214 Prüfungen, Szenen aus Tipps & Tricks, Lasttest mit 384
Zügen, Update-Test; die Werkzeuge liegen in [`tools/`](https://github.com/Marcel1853/UTLogistics/tree/main/tools)). Bis zum 27.
September 2026 lief der Selbsttest rund 270-mal, der Lasttest rund 90-mal, dazu über 300 weitere
headless-Läufe. Sein PC: AMD Ryzen 3 2200G, 14 GB nutzbarer Arbeitsspeicher, keine
Grafikkarte, Linux Mint. Ideen und Fehlerberichte anderer Spieler machen UTL besser – bitte in der
[Diskussion](https://mods.factorio.com/mod/UTLogistics/discussion) melden.
Nebenbei ist dabei ein **Factorio-Modding-Skill** für Claude entstanden (geprüftes Wissen und
Test-Werkzeuge für jede Factorio-Mod) – öffentlich: [factorio-modding-skill](https://github.com/Marcel1853/MySkillsAi-s/tree/main/factorio-modding-skill).

License: [Apache 2.0](https://github.com/Marcel1853/UTLogistics/blob/main/LICENSE) – keep `LICENSE` and `NOTICE` and name the original when passing UTL on. · Lizenz: [Apache 2.0](https://github.com/Marcel1853/UTLogistics/blob/main/LICENSE) – bei Weitergabe `LICENSE` und `NOTICE` mitgeben und das Original nennen.

This wiki describes version **0.0.22**. · Dieses Wiki beschreibt Version **0.0.22**.
