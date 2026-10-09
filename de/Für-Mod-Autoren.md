🇬🇧 [English version](For-mod-authors)

# Für Mod-Autoren

UTL bietet die Remote-Schnittstelle **`utl`** für andere Mods, Szenarien und die Konsole.

```lua
/c game.print(serpent.line(remote.call("utl", "get_station", 123)))
```

> [!TIP]
> Wer eine Mod **auf** UTL aufbauen will – eigene Bahnhofsrollen, eigene Fahrten, Züge umbauen,
> Daten an Stationen, eigene Teile im Stationsfenster und im Manager –, findet das auf der Seite
> [Add-on-Schnittstelle](Add-on-Schnittstelle) (ab 0.0.16).

Stationen werden über die `unit_number` angesprochen – bei der UTL-Haltestelle die der Haltestelle,
beim Kombinator die des **Kombinators**.

## Abfragen

| Funktion | Ergebnis |
|---|---|
| `station_count()` | Anzahl UTL-Stationen |
| `idle_train_count()` | Anzahl freier Züge in Depots |
| `delivery_count()` | Anzahl laufender Lieferungen |
| `get_station(unit)` | Kopie der Stationsdaten: `unit`, `kind`, `stop_name`, `config`, `provide`, `request`, `version`; `nil`, wenn unbekannt |
| `get_deliveries()` | Liste laufender Lieferungen: `id`, `train_id`, `provider`, `requester`, `from`, `to`, `network`, `manifest`, `state`, `started`, `chained`; mit zweitem Anbieter zusätzlich `second` (Station) und `leg` (1 oder 2) |
| `get_delivery(id)` | eine laufende Lieferung (Felder wie bei `get_deliveries`) oder `nil` |
| `get_train(train_id)` | was UTL über einen Zug weiß: `id`, `idle` (frei im Depot), `network`, `depot` (Name), `depot_stop`, `delivery` (id), `service` (`"fuel"`, `"cleanup"`, `"both"`, `"relocate"` …), `stuck_minutes`; `nil`, wenn UTL ihn nicht kennt |
| `get_idle_trains(filter?)` | freie Züge in Depots: `id`, `network`, `depot`, `length`, `surface`, `force`; `filter` = `{ surface = Index, force = Name, network = Name }` |
| `get_stations(filter?)` | UTL-Stationen: `unit`, `stop`, `stop_name`, `network`, `roles`, `surface`, `force`; `filter` wie oben, dazu `role` (`"provider"`, `"requester"`, `"depot"`, `"fuel"`, `"cleanup"`, `"storage"`) |
| `get_networks(surface_index, force?)` | Netznamen auf einer Oberfläche für ein Team, sortiert |
| `get_event_ids()` | IDs der UTL-Ereignisse, siehe unten |
| `get_elevators()` | Weltraumaufzüge (nur mit Space Exploration): je Seite `unit`, `stop`, `opposite`, `surface`, `ok` (fertig und mit Strom) |
| `get_alerts()` | letzte Warnungen, neueste zuerst: `key`, `group`, `icon`, `count`, `tick` |
| `get_network_star(surface_index, name, force?)` | Stern eines Netzes: `role`, `center`, `partners` |
| `get_readout(unit)` | Netz-Kombinator: `config` (`network`, `mode`, `star`, `transit`) und `values` (zuletzt ausgegebene Signale je Waren-Schlüssel); `nil`, wenn unbekannt |
| `get_statistics()` | Statistik wie im Manager: `since`, `deliveries`, `goods` (je Ware `ten`, `hour`), `trains` (je Zug `deliveries`, `utilization`) |
| `get_team_config(force_name, key)` | gültiger Team-Wert (eigener Wert oder Kartenwert) |

Waren-Schlüssel in `provide`, `request` und `manifest` haben die Form
`"Typ|Name|Qualität"`, zum Beispiel `"item|iron-plate|normal"` oder `"fluid|water|normal"`. Der `state` einer Lieferung ist `to_provider`,
`loading`, `to_requester` oder `unloading`.

## Einstellen

| Funktion | Wirkung |
|---|---|
| `configure_station(unit, changes)` | Einstellungen übernehmen, z. B. `{ mode = "station", provide = true, request = false, request_priority = 5 }`. Nur bekannte Schlüssel mit passendem Typ. `mode`: `"station"`, `"depot"`, `"fuel"`, `"cleanup"`, `"storage"`. Verschachtelte Tabellen werden eine Ebene tief zusammengeführt, z. B. behält `{ cleanup = { offer = "first" } }` die Warenliste; Lager: `{ mode = "storage", storage = { limits = { { signal = { type = "item", name = "iron-plate" }, min = 1000, max = 4000 } }, accept_leftover = true } }`. Cleanup-`offer`: `false`, `"reserve"`, `"normal"`, `"first"`. |
| `set_request(unit, slot, signal, count)` | Anforderungs-Slot setzen, z. B. `set_request(unit, 1, { type = "item", name = "iron-plate" }, 400)`; `signal = nil` leert den Slot. |
| `configure_readout(unit, changes)` | Netz-Kombinator einstellen, z. B. `{ network = "Eisen", mode = "shortage", star = true }`. `mode`: `"stock"`, `"storage"`, `"shortage"`, `"trains"`. |
| `copy_settings(from_unit, to_unit)` | alle Einstellungen kopieren, wie Shift-Klick |
| `tag_blueprint(blueprint, mapping, surface)` | UTL-Einstellungen in eine per Script erstellte Blaupause schreiben |
| `link_networks(surface_index, center, partner, force?)` | zwei Netze zu einem Stern verbinden; Grenze wie im Spiel aus der Forschung. Liefert `true` oder den Grund als Text. |
| `unlink_networks(surface_index, a, b, force?)` | Verbindung lösen |
| `set_team_config(force_name, key, value)` | Team-Wert setzen: `load_timeout`, `unload_timeout` (Sekunden), `timeout_mode` (`"and"`/`"or"`); `nil` = Kartenwert. Team-Werte zählen nur, wenn es Teams gibt. |
| `cancel_delivery(id)` | Lieferung abbrechen; der Zug fährt mit seinem eigenen Fahrplan weiter (Cleanup/Tanken, sonst Depot). Liefert `true`, wenn es sie gab. |
| `set_elevator_network(force_name, network, on)` | Schalter „Über den Weltraumaufzug liefern“ für ein Netz setzen (nur mit Space Exploration wirksam) |
| `train_transfer_started(old_id)` / `train_transfer_finished(old_id, train)` | Für Mods, die Züge versetzen und dabei neu bauen (neue Zug-ID): vorher und nachher melden, dann zieht die laufende Lieferung auf die neue ID um, statt als „Zug umgebaut“ abgebrochen zu werden. Den SE-Weltraumaufzug erkennt UTL selbst. |
| `set_map_config(setting, value)` | Kartenwert setzen wie im UTL-Manager, z. B. `set_map_config("utl-load-timeout", 10)`; `nil` = wieder der Wert aus den Mod-Einstellungen. Prüft Typ und Grenzen. |

`force` ist der Name der Force, Standard `"player"`.

## Ereignisse

> [!NOTE]
> Neu in 0.0.10.

UTL meldet Lieferungen als Ereignisse. Die IDs holst du mit `get_event_ids()` – in `on_init` **und**
`on_load` anmelden:

| Ereignis | Wann |
|---|---|
| `on_delivery_created` | Lieferung angelegt, Zug losgeschickt |
| `on_delivery_state_changed` | neuer Zustand: `loading`, `to_requester`, `unloading` (mit zweitem Anbieter auch wieder `to_provider`) |
| `on_delivery_completed` | beim Abnehmer entladen und abgefahren |
| `on_delivery_canceled` | abgebrochen; Feld `reason`: `"station-lost"`, `"manual"`, `"rebuilt"`, `"provider-empty"`, `"remote"` |

Ereignisse zu Zügen (Ankunft, Abfahrt, frei im Depot, Umbau, Aufträge) stehen auf der Seite
[Add-on-Schnittstelle](Add-on-Schnittstelle#ereignisse-für-züge).

Die Daten haben dieselben Felder wie `get_delivery`, dazu `train` (der `LuaTrain`).

```lua
local function listen()
  local ids = remote.call("utl", "get_event_ids")
  script.on_event(ids.on_delivery_completed, function(event)
    game.print("Lieferung " .. event.id .. " fertig: " .. event.from .. " → " .. event.to)
  end)
end
script.on_init(listen)
script.on_load(listen)
```

## Beispiel: Blaupause mit UTL-Einstellungen

```lua
local mapping = stack.create_blueprint({ surface = surface, force = force, area = area })
remote.call("utl", "tag_blueprint", stack, mapping, surface)
```

## Beispiel: Station per Script einrichten

```lua
local stop = surface.create_entity({ name = "utl-train-stop", position = pos, direction = defines.direction.east,
  force = "player", raise_built = true })
remote.call("utl", "configure_station", stop.unit_number, { mode = "station", provide = false, request = true })
remote.call("utl", "set_request", stop.unit_number, 1, { type = "item", name = "iron-plate" }, 4000)
```

## Eigene Symbole für UTL-Signale (Daten-Stufe)

Andere Mods dürfen die Symbole der UTL-Signale ersetzen. UTL legt dafür den Prototyp
`mod-data` mit dem Namen **`utl-signal-icons`** an. In `data.lua` oder `data-updates.lua` der eigenen
Mod (mit Abhängigkeit auf UTLogistics) einfach eintragen:

```lua
data.raw["mod-data"]["utl-signal-icons"].data["utl-max-trains"] = {
  { icon = "__meine-mod__/graphics/max-trains.png", icon_size = 64 },
}
```

Schlüssel = Name eines UTL-Signals (`utl-…`), Wert = `icons`-Liste wie bei jedem Prototyp. UTL übernimmt
die Einträge in `data-final-fixes.lua`; unbekannte Signale oder ungültige Listen werden mit Hinweis im
Log übergangen. Die Einträge gelten in beiden Signal-Stilen.

> [!IMPORTANT]
> Per Script gebaute Stationen mit **`raise_built = true`** setzen, sonst erfährt UTL nichts von
> ihnen. Einen **Stations-Kombinator** ordnet UTL über das Kabel an seinem Ausgang der Haltestelle
> zu – also ohne `raise_built` setzen, verkabeln, dann `script.raise_script_built({ entity = combinator })`.

> [!NOTE]
> Die Schnittstelle wächst mit den Versionen. Der Quelltext steht auf [GitHub](https://github.com/Marcel1853/UTLogistics) in `scripts/api/remote.lua`.
