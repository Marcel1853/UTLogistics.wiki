🇬🇧 [English version](Networks)

# <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-network.png" width="40" height="40" alt=""> Netzwerke

## Ein Name je Station

Jede Station hat **einen Netzwerknamen** (Feld „Netzwerk“ oben im Stationsfenster). Leer bedeutet
`default`. Zwei Stationen arbeiten nur zusammen, wenn der Name **genau gleich** ist – es gibt keine
Nummern und keine Bitmaske, nur Namen. Wie viele Netze du anlegst, ist nicht begrenzt.

Das gilt für **alle Rollen**:

| Rolle | Wirkung des Netzwerks |
|---|---|
| Anbieter | wird nur Abnehmern mit demselben Namen angeboten |
| Abnehmer | wird nur von Anbietern mit demselben Namen beliefert |
| Depot | gibt seine Züge nur an dieses Netzwerk |
| Tankstelle | ein Zug tankt nur in seinem eigenen Netzwerk |
| Cleanup | ein Zug wird nur in seinem eigenen Netzwerk geleert |

Wer nur ein großes Netz will, lässt das Feld überall leer.

**Netz wählen:** Das Auswahlfeld zeigt alle Netze, die es auf der Karte schon gibt. Mit dem
Stift-Knopf benennst du das Heimatnetz um oder tippst einen neuen Namen ein (Enter übernimmt).

### Beispiel: zwei getrennte Systeme

| Station | Netzwerk |
|---|---|
| Erzabbau, Erzverhüttung, Depot „Erz-Depot“ | `Erze` |
| Plattenlager, Plattenverbraucher, Depot „Platten-Depot“ | `Platten` |

Erz-Züge nehmen nie einen Platten-Auftrag an und umgekehrt. Jedes System braucht dann **eigenes
Depot, eigene Tankstelle und eigenes Cleanup** – es sei denn, du verbindest die Netze.

## Netze verbinden (Netzverbund)

> [!NOTE]
> Braucht Forschung: **„UTL: Netzverbund I“, II und III** erlauben 1, 2 und 3 Partner je Netz. Mit der
> Map-Einstellung „UTL-Funktionen brauchen Forschung“ = aus sind sofort 3 Partner möglich.

Verbundene Netze **helfen sich gegenseitig**: Züge, Depots, Tankstellen und Cleanups des einen
bedienen auch den anderen. Ein Verbund ist ein **Stern**:

- Ein Netz ist das **Zentrum**, die damit verbundenen Netze sind seine **Partner**.
- Zentrum und Partner helfen sich in **beide Richtungen**.
- **Partner helfen sich nicht untereinander.** Sie teilen sich nur das Zentrum.
- Ein Netz gehört zu **höchstens einem Stern**: Ein Partner kann keine eigenen Partner bekommen und
  nicht zusätzlich mit einem zweiten Zentrum verbunden werden. So entstehen keine Ketten, über die
  versehentlich die halbe Karte zu einem Netz wird.
- Verbindungen gelten **je Oberfläche** und **je Team**. Netze auf Nauvis und auf Vulcanus werden
  getrennt verbunden, auch wenn sie gleich heißen.

### Beispiel: Zentrum mit drei Partnern

(braucht „Netzverbund III“)

| Netz | Rolle | hilft / bekommt Hilfe von |
|---|---|---|
| `Eisen` | Zentrum | `Kupfer`, `Kohle`, `Stein` |
| `Kupfer` | Partner | nur `Eisen` |
| `Kohle` | Partner | nur `Eisen` |
| `Stein` | Partner | nur `Eisen` |

Ein freier Zug aus dem Eisen-Depot nimmt Kupfer-, Kohle- und Stein-Aufträge an. Ein Kupfer-Zug darf
einen Eisen-Auftrag übernehmen – aber ein Kupfer-Zug nimmt **nie** einen Kohle-Auftrag.

### Beispiel: Reserve-Depot

Ein Depot in ein eigenes Netz `Reserve` stellen und `Erze` und `Platten` damit verbinden (`Reserve`
ist das Zentrum). Die Reserve-Züge bedienen beide Systeme, während Erz- und Platten-Stationen
einander weiterhin nicht kennen.

### Beispiel: Netz ohne eigene Züge

Ein kleines Netz `Kupfer` bekommt kein eigenes Depot, sondern wird Partner von `Eisen`. Die
Eisen-Züge fahren dann auch alle Kupfer-Aufträge. Tankstelle und Cleanup von `Eisen` gelten für
diese Züge ebenfalls.

### Wo man es einstellt

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/netz-verbunden-mit.jpg" alt="Stationsfenster: Netz Kupfer, verbunden mit Eisen (Zentrum)">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-netzwerke.jpg" width="760" alt="Manager, Reiter Netzwerke">

Beide Wege machen dasselbe. Eine Verbindung gilt immer für das **ganze Netz** auf dieser Oberfläche,
nicht nur für die eine Station.

- **Stationsfenster:** der Kasten „Verbunden mit“ unter dem Heimatnetz.
  - Ein Netz aus der Liste wählen (dort stehen nur Netze, die noch frei sind) oder mit **„Neu“** ein
    neues anlegen und gleich verbinden.
  - Jeder Partner steht als Knopf darunter; ein Klick löst die Verbindung.
  - Ist das eigene Netz selbst Partner, zeigt der Knopf sein Zentrum („… (Zentrum) ×“), und ein Klick
    tritt aus dem Stern aus.
- **UTL-Manager, Reiter „Netzwerke“:** links ein Netz wählen; über der Stationsliste fügst du
  Partner genauso hinzu oder löst sie.

Der Zähler zeigt, wie viele Partner belegt und erlaubt sind, zum Beispiel `Verbunden mit (2 / 3)`.
Ist die Grenze erreicht, nennt der Tooltip die Forschung, die mehr erlaubt.

Im UTL-Manager steht das Netzwerk in eckigen Klammern hinter dem Stationsnamen, sobald es nicht
`default` ist; Verbindungen erscheinen als `[Eisen ↔ Kupfer, Kohle]` beim Zentrum und
`[Kupfer → Eisen]` beim Partner.

### Warum eine Verbindung abgelehnt wird

| Meldung | Bedeutung |
|---|---|
| „Dieses Netz ist Partner von „…“ – Partner können keine eigenen Partner haben.“ | Erst aus dem Stern austreten, dann kann das Netz Zentrum werden. |
| „Dieses Netz ist schon Partner eines anderen Netzes und kann keine eigenen Partner haben.“ | Wie oben. |
| „„…“ ist schon mit einem anderen Netz verbunden.“ | Das gewünschte Netz gehört schon zu einem Stern. |
| „„…“ hat schon eigene Partner und kann nicht Partner werden.“ | Ein Zentrum kann nicht selbst Partner werden. |
| „Mehr Partner erlaubt die Forschung noch nicht.“ | Nächste Stufe „UTL: Netzverbund“ erforschen. |
| „Ein Netz kann nicht mit sich selbst verbunden werden.“ | – |
| „Kein freies Netz vorhanden – mit „Neu“ eins anlegen.“ | Alle anderen Netze gehören schon zu Sternen. |

## Über den Weltraumaufzug (Space Exploration)

Mit Space Exploration kann ein Netz auch über einen fertigen **Weltraumaufzug** liefern: dann gilt
das gleichnamige Netz auf dem Planeten und im Orbit als ein Netz. Einschalten mit dem Häkchen
**„Über den Weltraumaufzug liefern“** im Stationsfenster (Abschnitt Netzwerk) oder im UTL-Manager,
Reiter „Netzwerke“. Alles Weitere: [Weltraumaufzug](Weltraumaufzug).

## Typische Fehler

> [!WARNING]
> Ein Tippfehler oder ein anderer Großbuchstabe ist ein **anderes Netzwerk**. Am sichersten wählst du
> das Netz aus der Liste, statt es einzutippen.

- **Depot im falschen Netzwerk** → Warnung „Netzwerk „…“: … Anfragen warten seit über … Minuten auf einen freien Zug“, obwohl Züge dastehen.
- **Tankstelle im falschen Netzwerk** → knappe Züge fahren nicht los (siehe
  [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots)).
- **Tippfehler oder Großbuchstabe** → ein anderes Netzwerk: `Erze` und `erze` gehören nicht zusammen.
- **Zwei Sterne verbinden wollen** → geht nicht; ein Netz gehört zu höchstens einem Stern.
