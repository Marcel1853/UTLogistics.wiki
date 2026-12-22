🇬🇧 [English version](Networks)

# <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-network.png" width="40" height="40" alt=""> Netzwerke

## Ein Name je Station

Jede Station hat einen Netzwerk-Namen, oben im Stationsfenster im Feld „Netzwerk“. Leer heißt
`default`. Zwei Stationen arbeiten nur zusammen, wenn der Name genau gleich ist. Es gibt keine Nummern
und keine Bitmasken, nur Namen, und du kannst so viele Netze anlegen, wie du willst.

Das gilt für jede Rolle:

| Rolle | Was das Netzwerk bewirkt |
|---|---|
| Anbieter | bietet nur Abnehmern mit demselben Namen an |
| Abnehmer | wird nur von Anbietern mit demselben Namen beliefert |
| Depot | gibt seine Züge nur an dieses Netz |
| Tankstelle | ein Zug tankt nur in seinem eigenen Netz |
| Cleanup | ein Zug wird nur in seinem eigenen Netz geleert |

Willst du ein großes Netz, lass das Feld überall leer.

Ein Netz wählst du im Auswahlfeld; dort stehen alle Netze, die es auf der Karte schon gibt. Mit dem
Stift-Knopf benennst du das Heimatnetz um oder tippst einen neuen Namen ein (Enter übernimmt).

### Beispiel: zwei getrennte Systeme

| Station | Netzwerk |
|---|---|
| Erzabbau, Erzverhüttung, Depot „Erz-Depot“ | `Erze` |
| Plattenlager, Plattenverbraucher, Depot „Platten-Depot“ | `Platten` |

Erz-Züge nehmen nie einen Platten-Auftrag und umgekehrt. Jedes System braucht dann ein eigenes Depot,
eine eigene Tankstelle und ein eigenes Cleanup, außer du verbindest die Netze.

## Netze verbinden (Netzverbund)

> [!NOTE]
> Das braucht Forschung: „UTL: Netzverbund I“, II und III erlauben 1, 2 und 3 Partner je Netz. Ist die
> Map-Einstellung „UTL-Funktionen brauchen Forschung“ aus, gehen sofort 3 Partner.

Verbundene Netze helfen sich gegenseitig: Züge, Depots, Tankstellen und Cleanups des einen bedienen
auch das andere. Ein Verbund hat die Form eines Sterns:

- Ein Netz ist das Zentrum, die damit verbundenen Netze sind seine Partner.
- Zentrum und Partner helfen sich in beide Richtungen.
- Partner helfen sich nicht untereinander. Sie teilen sich nur das Zentrum.
- Ein Netz kann nur in einem Stern sein. Ein Partner kann keine eigenen Partner haben und nicht noch mit
  einem zweiten Zentrum verbunden werden. So wird nicht aus Versehen die halbe Karte zu einem Netz.
- Verbindungen gelten je Oberfläche und je Team. Netze auf Nauvis und auf Vulcanus werden getrennt
  verbunden, auch wenn sie gleich heißen.

### Beispiel: Zentrum mit drei Partnern

Das braucht „Netzverbund III“.

| Netz | Rolle | hilft und bekommt Hilfe von |
|---|---|---|
| `Eisen` | Zentrum | `Kupfer`, `Kohle`, `Stein` |
| `Kupfer` | Partner | nur `Eisen` |
| `Kohle` | Partner | nur `Eisen` |
| `Stein` | Partner | nur `Eisen` |

Ein freier Zug aus dem Eisen-Depot nimmt Kupfer-, Kohle- und Stein-Aufträge. Ein Kupfer-Zug darf einen
Eisen-Auftrag nehmen, aber nie einen Kohle-Auftrag.

### Beispiel: Reserve-Depot

Stell ein Depot in ein eigenes Netz `Reserve` und verbinde `Erze` und `Platten` damit, mit `Reserve`
als Zentrum. Die Reserve-Züge bedienen beide Systeme, und Erz- und Platten-Stationen kennen sich
weiterhin nicht.

### Beispiel: Netz ohne eigene Züge

Ein kleines Netz `Kupfer` hat kein Depot, ist aber Partner von `Eisen`. Dann fahren die Eisen-Züge auch
alle Kupfer-Aufträge und nutzen Tankstelle und Cleanup von `Eisen`.

### Wo man es einstellt

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/netz-verbunden-mit.jpg" alt="Stationsfenster: Netz Kupfer, verbunden mit Eisen (Zentrum)">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-netzwerke.jpg" width="760" alt="Manager, Reiter Netzwerke">

Es gibt zwei Stellen, beide machen dasselbe. Eine Verbindung gilt immer für das ganze Netz auf dieser
Oberfläche, nicht nur für eine Station.

- **Stationsfenster:** der Kasten „Verbunden mit“ unter dem Heimatnetz.
  - Wähl ein Netz aus der Liste (dort stehen nur Netze, die noch frei sind) oder leg mit „Neu“ ein
    neues an und verbinde es gleich.
  - Jeder Partner steht als Knopf darunter. Ein Klick löst die Verbindung.
  - Ist dein Netz selbst Partner, zeigt der Knopf sein Zentrum („… (Zentrum) ×“). Ein Klick tritt aus
    dem Stern aus.
- **UTL-Manager, Reiter „Netzwerke“:** links ein Netz wählen, dann über der Stationsliste Partner
  genauso hinzufügen oder lösen.

Der Zähler zeigt, wie viele Partner belegt und erlaubt sind, zum Beispiel `Verbunden mit (2 / 3)`. Ist
die Grenze erreicht, nennt der Tooltip die Forschung für mehr.

Im UTL-Manager steht das Netz in eckigen Klammern hinter dem Stationsnamen, wenn es nicht `default`
ist. Verbindungen sehen so aus: `[Eisen ↔ Kupfer, Kohle]` beim Zentrum und `[Kupfer → Eisen]` beim
Partner.

### Warum eine Verbindung abgelehnt wird

| Meldung | Was sie heißt |
|---|---|
| „Dieses Netz ist Partner von „…“ – Partner können keine eigenen Partner haben.“ | Erst aus dem Stern austreten, dann kann das Netz Zentrum werden. |
| „Dieses Netz ist schon Partner eines anderen Netzes und kann keine eigenen Partner haben.“ | Wie oben. |
| „„…“ ist schon mit einem anderen Netz verbunden.“ | Das gewählte Netz ist schon in einem Stern. |
| „„…“ hat schon eigene Partner und kann nicht Partner werden.“ | Ein Zentrum kann kein Partner werden. |
| „Mehr Partner erlaubt die Forschung noch nicht.“ | Die nächste Stufe „UTL: Netzverbund“ erforschen. |
| „Ein Netz kann nicht mit sich selbst verbunden werden.“ | – |
| „Kein freies Netz vorhanden – mit „Neu“ eins anlegen.“ | Alle anderen Netze sind schon in Sternen. |

## Pausieren

Vor einem Umbau hilft es, ein Netz oder eine Station leerlaufen zu lassen. Dafür gibt es drei Schalter:

- **Alles:** <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-pause-all.png" width="24" height="24" alt=""> der Pause-Knopf in der Shortcut-Leiste (UTL-Logo mit rotem Pause-Zeichen). Ein Klick pausiert alle
  Netze, ein zweiter setzt sie fort. Im UTL-Manager steht dann „ALLES PAUSIERT“ in der Titelleiste.
- **Ein Netz:** UTL-Manager, Reiter „Netzwerke“, Netz auswählen und „Netz pausieren“ klicken. Der Knopf wird rot
  („Netz fortsetzen“), und die Liste zeigt das Netz als pausiert.
- **Eine Station:** Schalter „Station pausiert“ im Stationsfenster, Reiter „Optionen“. Das geht auch mit dem Signal
  „UTL: Station pausiert“ am Einstellungs-Kombinator oder in einer Blaupause.

Netze oder alles pausieren dürfen Admins, Team-Leiter und Mitglieder mit dem Recht (UTL-Manager, Reiter
[Rechte](UTL-Manager-und-Warnungen#rechte)); „alles“ heißt alles im eigenen Team.

Pausiert heißt: keine neuen Lieferungen. Laufende Lieferungen fahren zu Ende, danach fahren die Züge ins Depot
und warten dort. Züge aus einem pausierten Depot bekommen ebenfalls keine Aufträge. Das Stationsfenster zeigt,
warum eine Station pausiert ist, und an der Auftrags-Ausgabe liegt das Signal „UTL: Pausiert“ (1), zum Beispiel
für eine Lampe.

## Über den Weltraumaufzug (Space Exploration)

Mit Space Exploration kann ein Netz auch durch einen fertigen Weltraumaufzug liefern. Das gleichnamige
Netz auf dem Planeten und im Orbit zählt dann als eins. Einschalten mit „Über den Weltraumaufzug
liefern“ im Stationsfenster (Abschnitt Netzwerk) oder im UTL-Manager, Reiter „Netzwerke“. Mehr dazu:
[Weltraumaufzug](Weltraumaufzug).

## Typische Fehler

> [!WARNING]
> Ein Tippfehler oder ein anderer Großbuchstabe ergibt ein anderes Netz. Das Netz aus der Liste zu
> wählen ist sicherer als es einzutippen.

- **Depot im falschen Netz:** Es kommt die Warnung „Netzwerk „…“: … Anfragen warten seit über …
  Minuten auf einen freien Zug“, obwohl Züge dastehen.
- **Tankstelle im falschen Netz:** Züge mit wenig Brennstoff fahren nicht los (siehe
  [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots)).
- **Tippfehler oder Großbuchstabe:** `Erze` und `erze` sind verschiedene Netze und arbeiten nicht
  zusammen.
- **Zwei Sterne verbinden:** Das geht nicht, ein Netz kann nur in einem Stern sein.
