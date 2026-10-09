🇬🇧 [English version](Add-on-API)

# Add-on-Schnittstelle

> [!NOTE]
> Neu in 0.0.16. Stand der Schnittstelle: `remote.call("utl", "api_version")` liefert **3**.

Mit diesen Funktionen kann eine andere Mod auf UTL aufbauen: eigene Bahnhofsrollen, eigene
Fahrten, eigene Daten an Stationen, eigene Teile im Stationsfenster und im Manager. Ein paar
Beispiele, wofür das taugt:

- **Rangieren und Kuppeln:** Wagen bleiben in Ladebuchten stehen, Rangierloks holen und bringen sie.
- **Eigene Bahnhofsarten:** Abstellgleise, Werkstätten, Personenbahnhöfe.
- **Zug-Bau-Mods:** Züge werden umgebaut, ohne dass ihre Lieferung abbricht.
- **Statistik- und Anzeige-Mods:** Ankunft und Abfahrt an jeder UTL-Station.

**Die Aufteilung ist immer gleich: Das Add-on plant und rechnet, UTL führt Fahrpläne aus und meldet,
was passiert.** UTL kuppelt selbst nie und verwaltet keine Wagen.

Stationen werden über die `unit_number` angesprochen wie auf der Seite [Für Mod-Autoren](Für-Mod-Autoren),
Züge über `train.id`. Alles, was UTL zurückgibt, ist eine Kopie.

## Anmelden

Rollen, Fenster-Abschnitte, Manager-Reiter und Zugfilter meldet das Add-on in `on_init` **und**
`on_configuration_changed` an (sie liegen in UTLs `storage`; ein erneutes Anmelden überschreibt
den alten Eintrag). Wird das Add-on entfernt, räumt UTL alles auf: Stationen mit seiner Rolle werden
zu Stationen ohne Aufgabe, seine Aufträge enden, festgehaltene Züge werden frei. Die Daten an den
Stationen bleiben, falls es zurückkommt.

Rückrufe ruft UTL per `remote.call` auf und fängt Fehler ab: Ein Fehler im Add-on steht einmal im
Log (`factorio-current.log`), UTL macht ohne den Rückruf weiter.

```lua
local function register()
  remote.call("utl", "register_role", { mod = "meine-mod", name = "abstellgleis",
    caption = { "meine-mod.abstellgleis" } })
end
script.on_init(register)
script.on_configuration_changed(register)
```

## Eigene Rollen

| Funktion | Wirkung |
|---|---|
| `register_role{ mod, name, caption, tooltip, base, own_trains }` | Rolle anmelden. Sie erscheint als Häkchen im Stationsfenster (Beschriftung `caption`, gern als LocalisedString). Schlüssel der Rolle: `"mod/name"`. |
| `set_station_role(unit, key)` | Station auf die Rolle `"mod/name"` setzen; `nil` = zurück auf „ohne Aufgabe“. |

`base` bestimmt, wie sich die Station für UTLs Dispatcher verhält:

| `base` | Verhalten |
|---|---|
| `nil` | Eigene Rolle: UTL vermittelt hier nichts, meldet nur Ankunft und Abfahrt. Für Abstellgleise, Werkstätten … |
| `"provider"`, `"requester"`, `"provider_requester"` | wie Anbieter, Abnehmer oder beides – mit allen Werten und Abschnitten |
| `"depot"`, `"fuel"`, `"cleanup"`, `"storage"` | wie Depot, Tankstelle, Cleanup oder Lager |

**`own_trains = true`** (nur mit `base = "depot"`): Züge in diesem Depot gehören dem Add-on. UTLs
Dispatcher nimmt sie nie, UTL schickt sie auch nicht zum Tanken. Freie Züge findet das Add-on mit
`get_idle_trains{ role = "mod/name" }` und über das Ereignis `on_train_idle` (Feld `role`).

`get_stations{ addon_role = "mod/name" }` listet alle Stationen mit dieser Rolle; jede Station hat
in `get_stations` und `get_station(unit).config` das Feld `addon_role`.

## Aufträge

| Funktion | Wirkung |
|---|---|
| `send_job(train_id, mod, stops)` | Zug über eigene Halte schicken. Liefert die Auftrags-ID oder `nil` und einen Grund (`"unknown-train"`, `"busy"`, `"held-by-other"`, `"no-stops"`, `"bad-target"`, `"no-schedule"`). |
| `cancel_job(id)` | Auftrag abbrechen; die Halte verschwinden. |
| `get_job(id)` | `{ id, mod, train_id, stops, started }` oder `nil` |
| `create_delivery{ provider, requester, type, name, quality, amount, train }` | eine **normale** UTL-Lieferung anstoßen (Reservierungen, Ladefilter, Statistik wie immer). `train` optional, sonst der nächste freie UTL-Zug. Liefert die Lieferungs-ID oder `nil` und einen Grund (`"bad-spec"`, `"bad-station"`, `"not-enough"`, `"no-train"`, `"unreachable"`, `"schedule"`). |

Ein **Auftrag** hat nichts mit Waren zu tun: `stops` ist eine Liste von Halten mit beliebigen
Wartebedingungen.

```lua
remote.call("utl", "send_job", train_id, "meine-mod", {
  { station = abstellgleis_unit, wait = { { type = "time", ticks = 600 } } },
  { stop = haltestelle },                      -- LuaEntity oder unit_number einer Haltestelle
  { rail = gleis, rail_direction = defines.rail_direction.front,
    wait = { { type = "circuit", condition = { … } } } },
})
```

Während des Auftrags ist der Zug **festgehalten** (siehe unten): UTL vermittelt ihn nicht und bricht
nichts ab. Hat er alle Halte abgefahren, kommt `on_job_finished` und er fährt mit seinem eigenen
Fahrplan weiter, in der Regel zurück ins Depot.

## Daten je Station

| Funktion | Wirkung |
|---|---|
| `set_station_data(unit, mod, key, value)` | eigenen Wert an einer Station speichern; `value` = Zahl, Text, Wahrheitswert oder Tabelle daraus, `nil` löscht |
| `get_station_data(unit, mod)` | alle Werte des Mods an dieser Station (Kopie) oder `nil` |

Die Daten reisen in **Blaupausen** und beim **Einstellungen-Kopieren** (Umschalt-Klick) mit.

## Züge umbauen und festhalten

| Funktion | Wirkung |
|---|---|
| `begin_train_change(ids)` | Umbau beginnt (Wagen an- oder abkuppeln): Zug-ID oder Liste der IDs, die gleich verschwinden. Bis zum Ende bricht UTL deren Lieferungen nicht ab. |
| `end_train_change(old_ids, train)` | Umbau fertig: Lieferung, Depot-Eintrag, Festhalten und Auftrag ziehen auf `train` um. Fehlen danach die UTL-Halte, setzt UTL sie neu; steht der Zug ganz ohne Fahrplan da, bekommt er den alten zurück. Hatten mehrere alte Züge eine Lieferung, behält `train` die erste. |
| `forget_train(train_id)` | Zug für UTL vergessen, z. B. den abgekuppelten Teil. Eine Lieferung daran wird abgebrochen. |
| `hold_train(train_id, mod)` | Zug festhalten: kein Dispatcher, keine Anschlussfahrt, kein Tanken, kein Abbruch – auch nicht im Handbetrieb. Eine laufende Lieferung bleibt. Liefert `false`, wenn ein anderer Mod ihn schon hält. |
| `release_train(train_id)` | wieder freigeben; steht er ohne Lieferung im Depot, ist er sofort wieder frei |
| `is_held(train_id)` | Name des Mods, der ihn hält, oder `nil` |
| `remeasure_train(train_id)` | Laderaum eines freien Zugs neu messen (nach einem Umbau ohne neue Zug-ID) |

`train_transfer_started` / `train_transfer_finished` gibt es weiter (wie `begin`/`end` mit einer ID).

```lua
-- Wagen abkuppeln, ohne die Lieferung zu verlieren
local old_id = train.id
local front, last = train.front_stock, train.back_stock
remote.call("utl", "begin_train_change", { old_id })
front.disconnect_rolling_stock(defines.rail_direction.back)
remote.call("utl", "end_train_change", { old_id }, front.train)   -- dieser Teil fährt weiter
remote.call("utl", "forget_train", last.train.id)                 -- der Rest bleibt stehen
```

## Lieferungen ergänzen und mitreden

| Funktion | Wirkung |
|---|---|
| `add_delivery_stop(delivery_id, spec)` | Halt in eine laufende Lieferung einfügen. `spec.where` = `"before_provider"`, `"after_provider"` (Standard) oder `"after_requester"`; Ziel wie bei `send_job` (`station`, `stop` oder `rail`), `wait` = Wartebedingungen. Liefert `true` oder `false` und einen Grund. |
| `register_train_filter{ mod, interface, filter }` | Bei der Zugwahl mitreden, siehe unten |
| `get_trains_at_station(unit)` | `{ here = { Zug-IDs, die dort warten }, coming = { Zug-IDs, deren Lieferung als Nächstes dorthin fährt } }` |

**Zugfilter:** Nur wenn Anbieter oder Abnehmer einer Fahrt eine Add-on-Rolle haben, ruft UTL
`remote.call(interface, filter, train_ids, info)` auf – einmal je Vermittlung mit allen Kandidaten,
beste zuerst. `info` = `{ provider, requester, key, provider_role, requester_role }`. Rückgabe: die
erlaubten Zug-IDs in Wunschreihenfolge (eine leere Liste lehnt alle ab, `nil` lässt alles, wie es ist).

## Fenster und Manager

| Funktion | Wirkung |
|---|---|
| `register_gui_section{ mod, interface, build }` | eigener Abschnitt im Stationsfenster: UTL ruft `remote.call(interface, build, flow, station_unit, player_index)` mit einem leeren Flow. Bleibt er leer, verschwindet er. |
| `register_manager_tab{ mod, interface, build, caption }` | eigener Reiter im UTL-Manager: Wird er gewählt (oder ⟲ gedrückt), ruft UTL `remote.call(interface, build, flow, player_index)` mit dem geleerten Inhalt. |

Klicks und Eingaben in den eigenen Elementen behandelt das Add-on selbst (eigene GUI-Ereignisse).

## Ereignisse für Züge

Dazu kommen diese Ereignisse (IDs wie gewohnt über `get_event_ids()`, in `on_init` und `on_load` anmelden):

| Ereignis | Wann | Felder |
|---|---|---|
| `on_train_arrived` | Zug wartet an einer UTL-Station | `train`, `train_id`, `station`, `stop`, `mode`, `roles`, `delivery_id`, `job_id`, `held_by` |
| `on_train_departed` | Zug verlässt eine UTL-Station | wie oben |
| `on_train_idle` | Zug steht frei im Depot | `train`, `train_id`, `station`, `stop`, `network`, `role` (Add-on-Depot) |
| `on_train_rebuilt` | ein Zug, den UTL kannte, wurde umgebaut | `train`, `old_train_ids`, `canceled` (abgebrochene Lieferungen), `changing` (Umbau war gemeldet) |
| `on_job_finished` | Auftrag fertig oder abgebrochen | `job_id`, `mod`, `train`, `train_id`, `canceled`, `reason` |

## Leistung

UTL hält die Schnittstelle billig; für die Leistung des eigenen Add-ons ist das Add-on zuständig.

- **Ohne Add-on kostet nichts davon etwas**: Rückrufe gibt es nur, wenn etwas angemeldet ist.
- **Ereignisse entstehen nur bei einem Zustandswechsel** eines Zugs, nie in jedem Tick. Ein
  Empfänger, der bei jedem Ereignis viel rechnet, bremst das Spiel aber trotzdem – lieber merken
  und im eigenen `on_nth_tick` in kleinen Portionen abarbeiten.
- **Zugfilter** laufen nur bei Fahrten mit Add-on-Rolle, dann aber bei jedem Vermittlungsversuch
  (findet sich kein Zug, kommt der nächste Versuch einige Sekunden später). Die Liste schnell
  durchgehen, keine Pfadsuche im Filter.
- **Fenster und Manager** rufen `build` nur beim Öffnen bzw. beim Wählen des Reiters auf, nicht im Takt.
- `get_stations`, `get_idle_trains` & Co. gehen durch alle Einträge – nicht in jedem Tick aufrufen,
  besser die Ereignisse nutzen.
