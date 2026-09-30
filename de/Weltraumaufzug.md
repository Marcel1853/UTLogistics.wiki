🇬🇧 [English version](Space-elevator)

# Weltraumaufzug (Space Exploration)

> [!NOTE]
> Neu in 0.0.10. Nur mit der Mod **Space Exploration**, die ohne Space Age läuft. Ohne sie gibt es
> diesen Teil nicht, und das Häkchen unten bleibt unsichtbar.

UTL liefert durch einen fertigen **Weltraumaufzug** zwischen einem Planeten und **seinem Orbit** –
in beide Richtungen. Der Zug fährt beim Anbieter los, durch den Aufzug zum Abnehmer auf der anderen
Seite und durch den Aufzug zurück in sein Depot.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-schleife.jpg" width="760" alt="Planet: Schleife von der Ausfahrt des Aufzugs zurück zur Einfahrt, mit Depots, Anbieter und Abnehmer">

## Einschalten

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-station.jpg" width="300" alt="Stationsfenster, Abschnitt Netzwerk: Über den Weltraumaufzug liefern"> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-manager.jpg" width="450" alt="UTL-Manager, Reiter Netzwerke: dasselbe Häkchen, beide Seiten des Netzes Aufzug">

Das Häkchen **„Über den Weltraumaufzug liefern“** gibt es je Netz, **Standard aus**:

- im Stationsfenster, Abschnitt **Netzwerk**, oder
- im **UTL-Manager**, Reiter **„Netzwerke“**, unter der Verbindungsleiste.

Es gilt für das **gleichnamige Netz auf beiden Seiten**: Heißt das Netz auf dem Planeten „Eisen“,
liefert es an Abnehmer im Netz „Eisen“ im Orbit und umgekehrt.

## Was es braucht

| Was | Warum |
|---|---|
| Aufzug **fertig gebaut** und **mit Strom** | Nur dann fahren Züge hindurch. Fällt er aus, plant UTL keine neuen Fahrten hindurch. |
| Anbieter und Abnehmer im **gleichnamigen Netz** | Das Netz ist die Verbindung über den Aufzug. |
| **Depot mit Zügen auf der Anbieter-Seite** | Der Zug kommt von der Seite, auf der geladen wird. Für Lieferungen in beide Richtungen: Depots auf beiden Seiten. |
| **Gleise zur Einfahrt und von der Ausfahrt** | Der Aufzug hat eine Einfahrt und eine Ausfahrt auf gegenüberliegenden Seiten. Am einfachsten ist auf jeder Seite eine Schleife, die von der Ausfahrt zurück zur Einfahrt führt. |

## Ablauf

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/aufzug-nah.jpg" width="460" alt="Weltraumaufzug mit Einfahrt links und Ausfahrt rechts">

1. UTL findet einen Anbieter hinter dem Aufzug und einen freien Zug auf dessen Seite.
2. Der Zug lädt beim Anbieter und fährt zur **Haltestelle im Aufzug**.
3. Der Aufzug bringt ihn auf die andere Seite. Dabei entsteht ein neuer Zug (mit neuer Nummer) –
   UTL führt die Lieferung einfach weiter.
4. Er entlädt beim Abnehmer.
5. Zurück durch den Aufzug in sein Depot. Braucht er vorher Treibstoff oder hat Restladung, fährt
   er auf der Seite, auf der er gerade ist, zur Tankstelle bzw. zum Cleanup.

Wird eine Lieferung abgebrochen, während der Zug auf der anderen Seite ist, fährt er ebenfalls durch
den Aufzug zurück.

## Gut zu wissen

- Den Weg **hinter** dem Aufzug kann UTL vorab nicht prüfen (anderes Gleisnetz). Fehlt er, kommt
  drüben die Warnung „findet keinen Weg“.
- Wird ein Zug im Aufzug zerrissen (zum Beispiel, weil der Strom ausfällt), bricht UTL die Lieferung
  ab; SE schaltet beide Teile auf Handsteuerung.
- Ein [zweiter Anbieter](Wie-die-Züge-fahren#zweiter-anbieter-standard-aus) kommt nur auf derselben
  Seite infrage, nicht hinter dem Aufzug.
- Andere Mods, die Züge ähnlich versetzen, können das über die Schnittstelle melden, siehe
  [Für Mod-Autoren](Für-Mod-Autoren).
