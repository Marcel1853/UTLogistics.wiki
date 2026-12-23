🇬🇧 [English version](Stations-and-roles)

# Stationen und Rollen

## Zwei Bauarten

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/combinator-fenster.jpg" width="700" alt="Fenster des UTL-Stations-Kombinators">

UTL hat zwei Bauteile, die dasselbe können. Nimm, was dir besser gefällt.

| | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-stop.png" width="32" height="32" alt=""><br>UTL-Haltestelle | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-combinator.png" width="32" height="32" alt=""><br>UTL-Stations-Kombinator |
|---|---|---|
| Aufbau | ersetzt die normale Haltestelle; lässt sich über eine vorhandene bauen | steht neben einer normalen Haltestelle |
| Kabel | Kisten und Tanks an die Haltestelle | Kisten und Tanks an den Eingang, der Ausgang (rot oder grün) an die Haltestelle |
| Fenster | eigenes Fenster wie Factorios Haltestellenfenster, Reiter „Waren“, „Werte“, „Optionen“ und „Züge“ | eigenes Fenster, Reiter „Station“, „Werte“ und „Optionen“ |
| Strom | keiner | keiner |

Der Kombinator ist praktisch für Bahnhöfe, die du schon hast: daneben stellen, den Ausgang mit der
Haltestelle verbinden und die Kisten an den Eingang. Solange der Ausgang an keiner Haltestelle hängt,
steht im Fenster „Keine Haltestelle: Ausgang mit einer normalen Haltestelle verkabeln“. Er öffnet sich wie eine Haltestelle auch von weitem per Klick.

### Häfen (Cargo Ships)

Mit der Mod [Cargo Ships](https://mods.factorio.com/mod/cargo-ships) werden Häfen zu UTL-Stationen,
und Schiffe liefern wie Züge. Den UTL-Hafen gibt es mit der Forschung „Unified Train Logistics“; ein
normaler Hafen geht auch, wenn ein Stations-Kombinator daneben steht. Häfen und Haltestellen dürfen im
selben Netz sein, weil UTL nur ein Fahrzeug schickt, das Anbieter und Abnehmer auch erreicht. Schiffe
brauchen ein eigenes Depot (ein Hafen mit der Rolle Depot). Schiffe können nicht wenden, also leg Häfen
und Depot so an, dass das Schiff sie vorwärts erreicht, zum Beispiel auf einem Rundkurs.

Der Knopf „Blaupause: Gleis ↔ Wasserweg“ in der Shortcut-Leiste tauscht in der Blaupause in deiner Hand
Gleise und Wasserwege, Signale und Bojen, Haltestellen und Häfen. Noch ein Klick tauscht zurück.

## Rollen

Jede Station hat eine Art: normale Station (Anbieter oder aktiver Anbieter und/oder Abnehmer), Depot,
Tankstelle, Cleanup oder Lager.

| Rolle | Was sie macht |
|---|---|
| **Anbieter** | Waren mit positivem Wert am Eingang werden angeboten und abgeholt. |
| **Aktiver Anbieter** | Die Station wird geleert, auch wenn keiner die Ware anfordert, wie bei der aktiven Anbieterkiste. Siehe unten. |
| **Abnehmer** | Waren mit negativem Wert am Eingang oder in den Anforderungs-Slots werden geliefert. |
| Anbieter + Abnehmer | Ein Puffer: beides an derselben Station. |
| **Depot** | Hier warten freie Züge auf Aufträge. |
| **Tankstelle** | Züge mit wenig Brennstoff kommen her, und Greifarme füllen die Loks. |
| **Cleanup** | Züge mit Restladung werden hier geleert. |
| **Lager** | Nimmt Waren an und gibt sie ab, zwischen Minimum und Maximum je Ware. Siehe [Lager](Lager). |

Depot, Tankstelle und Cleanup lassen sich weder miteinander noch mit Anbieter/Abnehmer kombinieren.
Erklärt sind sie unter [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots). Anbieter und aktiver
Anbieter gehen auch nicht zusammen.

### Aktiver Anbieter

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-aktiver-anbieter.jpg" width="440" alt="Rollen im Stationsfenster: Aktiver Anbieter angehakt">

Ein aktiver Anbieter gibt seine Ware ab, auch wenn keiner sie anfordert. Damit hältst du einen Bahnhof
leer oder räumst etwas aus. Die Ware geht in dieser Reihenfolge:

1. an Abnehmer, vor allen normalen Anbietern,
2. an Lager bis zu ihrem Maximum, auch wenn sie schon über dem Minimum sind (normale Anbieter füllen
   ein Lager nur, solange es unter dem Minimum ist),
3. an Cleanup-Stationen, die die Ware annehmen.

Auch kleine Reste gehen weg: Beim aktiven Anbieter zählt seine eigene Angebots-Schwelle, nicht die
Bedarfs-Schwelle des Abnehmers. Stell sie niedrig (zum Beispiel 1), wenn die Station wirklich leer werden
soll. Ins Lager fährt ein Rest erst, wenn sich der Bestand 5 Minuten nicht geändert hat; eine laufende Mine
schickt also weiter volle Züge. „Mindestladung je Fahrt“ gilt weiter; ein Rest darunter bleibt, der nächste
Anbieter liefert trotzdem. Das Szenario
[UTL-Aktiver-Anbieter](Szenarien-und-Tipps) zeigt es Runde für Runde.

### Was die Station sieht

UTL liest alle Signale am Eingang (bei der UTL-Haltestelle: an der Haltestelle selbst) und zieht die
Anforderungen ab. Das ergibt je Ware eine Netto-Menge:

- positiv und mindestens die Angebots-Schwelle: ein Angebot (nur mit der Rolle Anbieter),
- negativ und mindestens die Bedarfs-Schwelle: ein Bedarf (nur mit der Rolle Abnehmer).

Du kannst die Anforderungs-Slots also auch weglassen und die negativen Signale selbst machen, mit
einem Konstant-Kombinator oder einer eigenen Schaltung.

## Anforderungen: Zielbestand, keine Bestellung

Der Abschnitt Anforderungen hat 20 Slots. Linksklick wählt die Ware oder ändert die Menge (in Stück
oder Stapeln), Rechtsklick leert den Slot. Das wirkt wie ein Konstant-Kombinator mit negativen Werten
am Eingang, nur ohne Kabel.

Mit der Pipette (Q) nimmst du die Ware eines gefüllten Slots in die Hand. Andersherum geht es auch: Klick mit
einer Ware in der Hand auf einen leeren Slot, und sie ist eingetragen.

![Pipette im Stationsfenster: Maus auf die Ware, Q drücken, und sie ist in der Hand](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-pipette.png)

Die Menge ist der Bestand, den du haben willst, und geliefert wird nur, was fehlt:

> [!IMPORTANT]
> **Bedarf = Zielbestand − vorhanden − schon unterwegs**

Beispiel: Ziel 8000, in den Kisten liegen 1536, also fehlen 6464. Fasst ein Zug 8000, fährt ein Zug und
bringt alles. Sollen mehrere Züge gleichzeitig fahren, stell einen höheren Zielbestand ein, etwa 32000.
Ein Zug fährt erst, wenn der Bedarf die Bedarfs-Schwelle erreicht.

> [!TIP]
> Weil UTL mitzählt, was schon unterwegs ist, schickt es für denselben Bedarf keinen zweiten Zug.

## Werte (Reiter „Werte“)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-werte.jpg" alt="Reiter Werte eines Anbieters">

Welche Werte du siehst, hängt von der Rolle ab. Der graue ⟲-Knopf setzt einen Wert zurück.

| | Wert | Was er macht |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-min-train-length.png" width="24" height="24" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-train-length.png" width="24" height="24" alt=""> | Min./max. Zuglänge | Nur Züge mit so vielen Teilen, Loks mitgezählt. 0 = egal. Gilt für Anbieter, Abnehmer, Tankstelle, Cleanup und Depot. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-trains.png" width="24" height="24" alt=""> | Max. Züge | Höchstens so viele Züge gleichzeitig an der Station oder auf dem Weg dorthin. Gilt für jede Rolle. 0 = unbegrenzt (Depot: ein Zug). Das Vanilla-Zuglimit der Haltestelle gilt auch; nimm eins davon oder beide. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="24" height="24" alt=""> | Auftrags-Ausgabe | Schaltet die kleine Ausgabe neben der Haltestelle an oder aus (siehe [Auftrags-Ausgabe](Gemischte-Anbieter-und-Auftrags-Ausgabe)).  Jetzt im Reiter „Optionen“, siehe unten. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-threshold.png" width="24" height="24" alt=""> | Angebots-Schwelle | Eine Ware wird erst ab dieser Menge angeboten. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-stack-threshold.png" width="24" height="24" alt=""> | Angebots-Stack-Schwelle | Dasselbe in Stapeln (nur Gegenstände). Zählt, wenn sie höher ist als die Angebots-Schwelle. 0 = aus. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-priority.png" width="24" height="24" alt=""> | Angebots-Priorität | Anbieter mit höherer Priorität kommen zuerst dran. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="24" height="24" alt=""> | Gesperrte Slots pro Wagen | So viele Slots je Güterwagen und je Ware bleiben beim Beladen frei, damit Greifarme ihre Hand leeren können. Mit „Nur den Auftrag laden“ sind sie weiter auf die Ware gefiltert. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-min-load.png" width="24" height="24" alt=""> | Mindestladung an diesem Bahnhof (%) | Eigener Wert des Bahnhofs: Züge, die hier laden, fahren erst los, wenn mindestens so viel Prozent ihres Laderaums voll werden. 0 = aus. Die Karteneinstellung „Mindestladung je Fahrt“ bleibt und wird getrennt geprüft. Hat der Anbieter nie so viel, kommt kein Zug. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="24" height="24" alt=""> | Nur den Auftrag laden | Setzt während einer Lieferung Wagenfilter (siehe [Gemischte Anbieter](Gemischte-Anbieter-und-Auftrags-Ausgabe)). |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-threshold.png" width="24" height="24" alt=""> | Bedarfs-Schwelle | Ein Zug fährt erst ab diesem Bedarf. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-stack-threshold.png" width="24" height="24" alt=""> | Bedarfs-Stack-Schwelle | Dasselbe in Stapeln. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-priority.png" width="24" height="24" alt=""> | Bedarfs-Priorität | Abnehmer mit höherer Priorität werden zuerst beliefert. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-min-load.png" width="24" height="24" alt=""> | Mindestladung an diesem Bahnhof (%) | Eigener Wert des Bahnhofs: Lieferungen hierher starten erst, wenn der Zug mindestens so viel Prozent seines Laderaums voll bekommt. 0 = aus. Die Karteneinstellung bleibt und wird getrennt geprüft. Braucht der Bahnhof nie so viel, kommt keine Lieferung. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-depot-priority.png" width="24" height="24" alt=""> | Depot-Priorität | noch ohne Wirkung |

Neue Stationen starten mit den Schwellen aus den Map-Einstellungen (1000). Die Symbole sind dieselben
wie im Stationsfenster.

> [!TIP]
> In jedem Zahlenfeld kannst du rechnen: `4000*2`, `8000/4`, `(1+2)*3`, `2^3` oder `1e3`. `s` ist die
> Stapelgröße der gewählten Ware, `10*s` sind also zehn Stapel. Enter übernimmt das Ergebnis.

### Beispiele für Schwellen

- **Nur volle Züge:** Ein Wagen fasst 40 Stapel. Mit einer Bedarfs-Stack-Schwelle von 40 fährt ein Zug
  erst, wenn er mindestens einen Wagen voll bekommt.
- **Keine Kleinmengen:** Mit einer Angebots-Schwelle von 500 tauchen 200 Platten in der Kiste gar nicht
  erst als Angebot auf.
- **Wichtiger Abnehmer zuerst:** Bedarfs-Priorität 10 für die Forschung, 0 für alles andere.

## Optionen (Reiter „Optionen“)

- **Auftrags-Ausgabe** (Depot: **Depot-Ausgabe**) an oder aus, siehe [Auftrags-Ausgabe](Gemischte-Anbieter-und-Auftrags-Ausgabe).
- **Platz der Ausgabe:** neben der Haltestelle (wie bisher) oder dahinter – auf dem zweiten Feld vom Gleis oder
  direkt am Gleis, damit der Bahnsteig zwei Felder breit bleiben kann. Die Kabel bleiben beim Umstellen dran. Ist
  der neue Platz belegt, bleibt die Ausgabe stehen und du bekommst einen Hinweis.
- **Station pausiert:** keine neuen Lieferungen von oder zu dieser Station, siehe [Netzwerke](Netzwerke).

## Einstellungen kopieren und Blaupausen

- Umschalt + Rechtsklick auf eine Station, dann Umschalt + Linksklick auf eine andere kopiert alle
  UTL-Einstellungen (Haltestelle auf Haltestelle, Kombinator auf Kombinator), genau wie bei Maschinen.
- Blaupausen und Strg + C / Strg + V behalten die UTL-Einstellungen, auch Rolle, Netzwerk und
  Anforderungen.

## Das Stationsfenster

Die UTL-Haltestelle hat ein eigenes Fenster statt des Fensters von Factorio. Es ist aufgebaut wie das
Original: links Name, Farbe, Vorschau, Zuglimit und Priorität, daneben Netzwerk, Rollen und die Reiter
„Waren“, „Werte“, „Optionen“ und „Züge“ (die Züge auf dem Weg hierher, mit ihrem nächsten Halt). Der Knopf mit dem
Pfeil in der Titelleiste öffnet weiter das Fenster von Factorio. Andere Haltestellen behalten Factorios Fenster.

- **Name ändern** (Stift neben dem Namen): öffnet wie bei Factorio ein kleines Fenster mit der Liste aller
  Haltestellennamen. Tippen filtert die Liste; Enter übernimmt den getippten Namen, ein Klick einen aus der Liste.
- **Schaltungsnetz** (Knopf in der Titelleiste): die Schalter von Factorio für die Haltestelle und dazu die
  Kabelfarben. **R** und **G** am Eingang sagen, welches Kabel UTL als Bestand liest; eine Farbe ohne Haken
  zählt nicht. Am Ausgang sagen sie, auf welches Kabel die Signale gehen (zum Beispiel der Zuginhalt).
- **Logistiknetz:** wie in Factorio.

- **Kopfzeile:** der Zustand der Station, zum Beispiel „Bereit“, „Keine Aufgabe“ oder ein Hinweis, was
  fehlt.
- **Nächster Schritt** (gelb, abschaltbar über „Hilfen anzeigen“): was noch fehlt, zum Beispiel ein Kabel zu den
  Kisten oder ein Depot im Netz.
- **Warum eine Ware wartet:** bis zu drei Zeilen mit dem Grund, zum Beispiel „Anbieter „Mine“ hat nur 1200,
  Bedarfs-Schwelle 10000“.
- **Netzwerk:** das Heimatnetz und die verbundenen Netze, siehe [Netzwerke](Netzwerke).
- **Rolle** und die Werte dieser Rolle.
- **Aktuell:** was die Station gerade anbietet (grün) und braucht (rot).
- **Unterwegs:** was per Zug kommt (blau), was reserviert ist und gleich abgeholt wird (gelb), und wie
  viele Züge.

## Zustandsanzeige an der Station

Verbinde ein normales Anzeigefeld mit rotem oder grünem Kabel mit einer UTL-Haltestelle oder einem
Stations-Kombinator. Dasselbe Kabel wie für die Kisten geht auch, das Feld liest nur mit. UTL übernimmt
es und zeigt den Zustand:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-status-display.png" width="900" alt="Anzeigefelder an UTL-Stationen: blau = Zug kommt, grün = Zug steht da, türkis = Zug wartet im Depot, gelb = nichts los, rot = ausgeschaltet">

Von links nach rechts: blau = ein Zug ist unterwegs (hier Zug #14), grün = ein Zug steht an der
Haltestelle, türkis = ein Zug wartet im Depot (#20), gelb = nichts zu tun, rot = Haltestelle aus. Über
dem Feld steht die Zugnummer, bei UTL-Lieferungen auch die Ladung.

- Die Farben stellst du in den Map-Einstellungen ein („Anzeige: …“).
- Felder mit eigenen Nachrichten lässt UTL in Ruhe. Nimmst du das Kabel ab, leert UTL das Feld.
- Die Start-Einstellung „Farbige Haltestellen-Lampen“ (Standard aus) färbt die zwei kleinen Lampen oben
  an UTL-Haltestellen genauso. Nachts sieht man das am besten. Die Lampen sitzen dort, wo die
  Vanilla-Haltestelle sie hat, das passt also zum Vanilla-Aussehen.
- Eine Station ohne Anzeigefeld kostet nichts extra. Mit einem Feld an jeder von 880 Stationen brauchte
  der Lasttest etwa 0,04 ms mehr je Tick.

## Aussehen der Haltestelle

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-stop-look.png" width="900" alt="Das UTL-Aussehen der Haltestelle in allen vier Richtungen, rechts Auftrags-Ausgabe (blau) und Depot-Ausgabe (grün)">

UTL-Haltestellen sehen normal wie Vanilla-Haltestellen aus. In den Start-Einstellungen kannst du
„Aussehen der UTL-Haltestelle“ auf UTL stellen: ein Gittermast mit Schaltschrank, Meldeleuchten,
Anschlussklemmen und geflochtenen Kabeln in einen Kabelkanal neben dem Gleis.

- Die Stationsfarbe kannst du weiter frei wählen. Der Ausleger hängt über den Zügen, sie fahren drunter
  durch.
- Rote und grüne Kabel kommen an die zwei Klemmen auf dem Schaltschrank.
- Zum Umstellen muss das Spiel neu starten. Zurück auf Vanilla geht jederzeit.
- Auftrags-Ausgabe und Depot-Ausgabe haben immer ihr eigenes Aussehen: einen kleinen Schaltkasten, blau
  für die Auftrags-Ausgabe und grün für die Depot-Ausgabe.
