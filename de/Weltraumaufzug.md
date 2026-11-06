🇬🇧 [English version](Space-elevator)

# Weltraumaufzug (Space Exploration)

> [!NOTE]
> Nur mit der Mod Space Exploration, die ohne Space Age läuft. Ohne sie gibt es diesen Teil nicht, und
> das Häkchen unten bleibt unsichtbar.

UTL kann durch einen fertigen Weltraumaufzug zwischen einem Planeten und seinem Orbit liefern, in beide
Richtungen. Der Zug fährt beim Anbieter los, durch den Aufzug zum Abnehmer auf der anderen Seite und
durch den Aufzug zurück in sein Depot.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-schleife.jpg" width="760" alt="Planet: Schleife von der Ausfahrt des Aufzugs zurück zur Einfahrt, mit Depots, Anbieter und Abnehmer">

## Einschalten

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-station.jpg" width="300" alt="Stationsfenster, Abschnitt Netzwerk: Über den Weltraumaufzug liefern"> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-manager.jpg" width="450" alt="UTL-Manager, Reiter Netzwerke: dasselbe Häkchen, beide Seiten des Netzes Aufzug">

Das Häkchen „Über den Weltraumaufzug liefern“ gibt es je Netz, standardmäßig ist es aus. Du findest es

- im Stationsfenster im Abschnitt Netzwerk, oder
- im UTL-Manager im Reiter „Netzwerke“, unter der Verbindungsleiste.

Es gilt für das gleichnamige Netz auf beiden Seiten. Heißt das Netz auf dem Planeten „Eisen“, liefert es
an Abnehmer im Netz „Eisen“ im Orbit und umgekehrt.

## Was du brauchst

| Was | Warum |
|---|---|
| Den Aufzug fertig gebaut und mit Strom | Nur dann kommen Züge durch. Fällt er aus, plant UTL keine neuen Fahrten hindurch. |
| Anbieter und Abnehmer in gleichnamigen Netzen | Der Netzname verbindet die beiden Seiten. |
| Ein Depot mit Zügen auf der Seite des Anbieters | Der Zug startet auf der Seite, auf der er lädt. Für Lieferungen in beide Richtungen brauchst du Depots auf beiden Seiten. |
| Gleise zur Einfahrt und von der Ausfahrt | Der Aufzug hat Einfahrt und Ausfahrt auf gegenüberliegenden Seiten. Am einfachsten ist auf jeder Seite eine Schleife von der Ausfahrt zurück zur Einfahrt. |

## Ablauf

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-nah.jpg" width="460" alt="Weltraumaufzug mit Einfahrt links und Ausfahrt rechts">

1. UTL findet einen Anbieter auf der anderen Seite des Aufzugs und einen freien Zug auf dessen Seite.
2. Der Zug lädt beim Anbieter und fährt zur Haltestelle im Aufzug.
3. Der Aufzug bringt ihn auf die andere Seite. Dabei macht das Spiel einen neuen Zug mit neuer Nummer
   daraus; UTL führt die Lieferung einfach weiter.
4. Er entlädt beim Abnehmer.
5. Er fährt durch den Aufzug zurück in sein Depot. Braucht er vorher Treibstoff oder hat er Restladung,
   nimmt er eine Tankstelle oder ein Cleanup auf der Seite, auf der er gerade ist.

Wird eine Lieferung abgebrochen, während der Zug auf der anderen Seite ist, kommt er auch durch den
Aufzug zurück.

## Gut zu wissen

- Den Weg auf der anderen Seite des Aufzugs kann UTL nicht vorher prüfen, weil das ein anderes Gleisnetz
  ist. Fehlt der Weg, kommt drüben die Warnung „findet keinen Weg“.
- Wird ein Zug im Aufzug getrennt (zum Beispiel weil der Strom ausfällt), bricht UTL die Lieferung ab.
  Space Exploration stellt beide Teile auf Handsteuerung.
- Ein [zweiter Anbieter](Wie-die-Züge-fahren#zweiter-anbieter-standard-aus) kommt nur auf derselben
  Seite infrage, nie über den Aufzug hinweg.
- Andere Mods, die Züge ähnlich versetzen, können das UTL über die Schnittstelle melden, siehe
  [Für Mod-Autoren](Für-Mod-Autoren).
