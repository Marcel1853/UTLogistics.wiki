🇬🇧 [English version](For-mod-authors)

# Für Mod-Autoren

UTL bietet die Remote-Schnittstelle **`utl`** für andere Mods, Szenarien und die Konsole. Damit lassen
sich Daten abfragen, Stationen einstellen, Ereignisse empfangen – und ganze Mods **auf** UTL aufbauen
(Add-ons: eigene Bahnhofsrollen, eigene Fahrten, Züge umbauen, eigene Teile im Fenster).

```lua
/c game.print(serpent.line(remote.call("utl", "get_station", 123)))
```

## Seiten

| Seite | Inhalt |
|---|---|
| [Abfragen](API-Abfragen) | Stationen, Lieferungen, Züge, Netze, Statistik, Warnungen |
| [Einstellen](API-Einstellen) | Stationen und Anforderungen, Netzverbund, Team- und Kartenwerte, Blaupausen, Lieferung abbrechen |
| [Ereignisse](API-Ereignisse) | alle Ereignisse: Lieferungen, Ankunft und Abfahrt, freie Züge, Umbau, Aufträge, Stationen, Warnungen |
| [Fenster und Hilfen](API-Fenster-und-Hilfen) | UTL-Fenster öffnen und schließen, Zeitmessung, Cargo-Ships-Blaupausen |
| [Add-ons: Rollen und Daten](API-Add-on-Rollen-und-Daten) | anmelden, eigene Bahnhofsrollen, eigenes Depot, Daten je Station, Signale für Netz-Kombinatoren |
| [Add-ons: Fahrten](API-Add-on-Fahrten) | Aufträge über eigene Halte, Lieferungen anstoßen und ergänzen, Zugfilter |
| [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) | an- und abkuppeln ohne Abbruch, Züge festhalten |
| [Add-ons: Fenster](API-Add-on-Fenster) | eigener Abschnitt im Stationsfenster, eigener Reiter im Manager |
| [Leistung](API-Leistung) | was wann aufgerufen wird und was es kostet |
| [Signal-Symbole](API-Signal-Symbole) | Symbole der UTL-Signale ersetzen (Daten-Stufe) |
| [Beispiele](API-Beispiele) | Station per Script, Blaupause, Ereignisse, ein kleines Add-on |

## Grundlagen

- **Stationen** werden über die `unit_number` angesprochen – bei der UTL-Haltestelle die der
  Haltestelle, beim Stations-Kombinator die des **Kombinators**.
- **Züge** über `train.id`, **Teams** über den Namen der Force (Standard `"player"`), **Oberflächen**
  über ihren Index.
- **Waren-Schlüssel** haben die Form `"Typ|Name|Qualität"`, z. B. `"item|iron-plate|normal"` oder
  `"fluid|water|normal"`.
- Alles, was UTL zurückgibt, ist eine **Kopie** – Änderungen daran wirken nicht auf UTL.
- Jede Funktion darf auch vor UTLs `on_init` aufgerufen werden (Szenario-Scripte starten zuerst).
- **Stand der Schnittstelle:** `remote.call("utl", "api_version")` liefert eine Zahl, die steigt, wenn
  Funktionen oder Ereignisse dazukommen. Gibt es die Funktion nicht (`remote.interfaces.utl.api_version`
  ist `nil`), hat UTL die Add-on-Schnittstelle noch nicht (vor 0.0.20).

> [!IMPORTANT]
> Per Script gebaute Stationen mit **`raise_built = true`** setzen, sonst erfährt UTL nichts von
> ihnen. Einen **Stations-Kombinator** ordnet UTL über das Kabel an seinem Ausgang der Haltestelle
> zu – also ohne `raise_built` setzen, verkabeln, dann `script.raise_script_built({ entity = combinator })`.

## Was stabil bleibt

Andere Mods bauen auf diese Dinge. UTL ändert sie nicht ohne Hinweis im Changelog und auf dieser Seite:

- **Crafting-Registerkarte:** Item-Gruppe `utl-trains` mit Sortierung `"ab"`. Ihre Zeilen (Untergruppen) können
  sich ändern; richte eine eigene Registerkarte an der Gruppe aus, nicht an den Zeilen. Mit der Einstellung
  Registerkarte „Züge“ = *Automatisch* fehlt die Gruppe nur, wenn eine andere Mod schon eine Zug-Registerkarte hat –
  dann liegen die UTL-Sachen dort. Also in `data-final-fixes` erst `data.raw["item-group"]["utl-trains"]` prüfen.
- **Tankhalt:** UTL setzt die Tankstelle als *temporären* Halt mit den Wartebedingungen `fuel_full` ODER
  `inactivity` 30 s (1800 Ticks). Für Teil-Tanken die Karteneinstellung `utl-fuel-target` („Tanken bis (%)“)
  nehmen, statt die Wartebedingung selbst zu ändern.
- **Einstellungen und Werte:** `get_team_config(force, key)` für `fuel_threshold`, `fuel_minimum` und
  `fuel_target` (Kartenwerte, für jedes Team gleich), `get_station(unit).config.mode` (`"station"`, `"depot"`,
  `"fuel"`, `"cleanup"` …), die Einstellungsnamen `utl-…` und die Signalnamen `utl-…`.
- Alles unter [Alle Funktionen](#alle-funktionen) und die Ereignisse, siehe `api_version`.

## Alle Funktionen

| Funktion | Kurz | Seite |
|---|---|---|
| `add_delivery_stop` | Halt in eine laufende Lieferung einfügen | [Add-ons: Fahrten](API-Add-on-Fahrten) |
| `api_version` | Stand der Schnittstelle | oben |
| `begin_train_change` | Umbau eines Zugs beginnt | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `cancel_delivery` | Lieferung abbrechen | [Einstellen](API-Einstellen) |
| `cancel_job` | Auftrag abbrechen | [Add-ons: Fahrten](API-Add-on-Fahrten) |
| `chained_count` | Anzahl Anschlussfahrten | [Abfragen](API-Abfragen) |
| `close_windows` | UTL-Fenster eines Spielers schließen | [Fenster und Hilfen](API-Fenster-und-Hilfen) |
| `configure_readout` | Netz-Kombinator einstellen | [Einstellen](API-Einstellen) |
| `configure_station` | Station einstellen | [Einstellen](API-Einstellen) |
| `convert_blueprint_water` | Blaupause Gleise ↔ Wasserwege (Cargo Ships) | [Fenster und Hilfen](API-Fenster-und-Hilfen) |
| `copy_settings` | Einstellungen kopieren | [Einstellen](API-Einstellen) |
| `create_delivery` | normale Lieferung anstoßen | [Add-ons: Fahrten](API-Add-on-Fahrten) |
| `delivery_count` | Anzahl laufender Lieferungen | [Abfragen](API-Abfragen) |
| `end_train_change` | Umbau eines Zugs fertig | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `forget_train` | Zug für UTL vergessen | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `get_alerts` | letzte Warnungen | [Abfragen](API-Abfragen) |
| `get_deliveries` | laufende Lieferungen | [Abfragen](API-Abfragen) |
| `get_delivery` | eine Lieferung | [Abfragen](API-Abfragen) |
| `get_elevators` | Weltraumaufzüge (Space Exploration) | [Abfragen](API-Abfragen) |
| `get_event_ids` | IDs der Ereignisse | [Ereignisse](API-Ereignisse) |
| `get_idle_trains` | freie Züge | [Abfragen](API-Abfragen) |
| `get_job` | ein Auftrag | [Add-ons: Fahrten](API-Add-on-Fahrten) |
| `get_network_star` | Stern eines Netzes | [Abfragen](API-Abfragen) |
| `get_network_signals` | zusätzliche Signale eines Netzes | [Add-ons: Rollen und Daten](API-Add-on-Rollen-und-Daten) |
| `get_networks` | Netznamen | [Abfragen](API-Abfragen) |
| `get_readout` | Netz-Kombinator | [Abfragen](API-Abfragen) |
| `get_station` | eine Station | [Abfragen](API-Abfragen) |
| `get_station_data` | Daten eines Add-ons an einer Station | [Add-ons: Rollen und Daten](API-Add-on-Rollen-und-Daten) |
| `get_stations` | Stationen nach Filter | [Abfragen](API-Abfragen) |
| `get_statistics` | Statistik | [Abfragen](API-Abfragen) |
| `get_team_config` | Team-Wert | [Abfragen](API-Abfragen) |
| `get_rights` | Rechte eines Spielers | [Abfragen](API-Abfragen) |
| `get_train` | was UTL über einen Zug weiß | [Abfragen](API-Abfragen) |
| `get_trains_at_station` | Züge an bzw. unterwegs zu einer Station | [Abfragen](API-Abfragen) |
| `hold_train` | Zug festhalten | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `idle_train_count` | Anzahl freier Züge | [Abfragen](API-Abfragen) |
| `is_held` | wer einen Zug festhält | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `link_networks` | Netze verbinden | [Einstellen](API-Einstellen) |
| `open_manager` | UTL-Manager öffnen | [Fenster und Hilfen](API-Fenster-und-Hilfen) |
| `open_readout` | Netz-Kombinator-Fenster öffnen | [Fenster und Hilfen](API-Fenster-und-Hilfen) |
| `open_station` | Stationsfenster öffnen | [Fenster und Hilfen](API-Fenster-und-Hilfen) |
| `pending_trains` | Züge per Wegpunkt unterwegs zu einer Haltestelle | [Abfragen](API-Abfragen) |
| `perf` | Zeitmessung ins Log | [Fenster und Hilfen](API-Fenster-und-Hilfen) |
| `register_gui_section` | Abschnitt im Stationsfenster | [Add-ons: Fenster](API-Add-on-Fenster) |
| `register_manager_tab` | Reiter im Manager | [Add-ons: Fenster](API-Add-on-Fenster) |
| `register_role` | eigene Bahnhofsrolle | [Add-ons: Rollen und Daten](API-Add-on-Rollen-und-Daten) |
| `register_train_filter` | bei der Zugwahl mitreden | [Add-ons: Fahrten](API-Add-on-Fahrten) |
| `release_train` | Zug freigeben | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `remeasure_train` | Laderaum neu messen | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `send_job` | Zug über eigene Halte schicken | [Add-ons: Fahrten](API-Add-on-Fahrten) |
| `set_elevator_network` | über den Weltraumaufzug liefern | [Einstellen](API-Einstellen) |
| `set_map_config` | Kartenwert setzen | [Einstellen](API-Einstellen) |
| `set_network_signals` | zusätzliche Signale für Netz-Kombinatoren | [Add-ons: Rollen und Daten](API-Add-on-Rollen-und-Daten) |
| `set_request` | Anforderungs-Slot setzen | [Einstellen](API-Einstellen) |
| `set_station_data` | Daten eines Add-ons an einer Station | [Add-ons: Rollen und Daten](API-Add-on-Rollen-und-Daten) |
| `set_station_role` | Station auf eine Add-on-Rolle setzen | [Add-ons: Rollen und Daten](API-Add-on-Rollen-und-Daten) |
| `set_team_config` | Team-Wert setzen | [Einstellen](API-Einstellen) |
| `show_recipe_notice` | Hinweis „Rezepte geändert“ zeigen | [Fenster und Hilfen](API-Fenster-und-Hilfen) |
| `station_count` | Anzahl Stationen | [Abfragen](API-Abfragen) |
| `tag_blueprint` | UTL-Einstellungen in eine Blaupause schreiben | [Einstellen](API-Einstellen) |
| `train_transfer_started` / `train_transfer_finished` | Zug zieht um (ältere Form von `begin`/`end_train_change`) | [Add-ons: Züge umbauen](API-Add-on-Züge-umbauen) |
| `unlink_networks` | Netzverbindung lösen | [Einstellen](API-Einstellen) |
| `set_rights` | Recht geben oder entziehen | [Einstellen](API-Einstellen) |

> [!NOTE]
> Der Quelltext steht auf [GitHub](https://github.com/Marcel1853/UTLogistics) in `scripts/api/`
> (`remote.lua`, `remote-more.lua`, `remote-addons.lua`).
