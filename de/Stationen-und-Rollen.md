🇬🇧 [English version](Stations-and-roles)

# Stationen und Rollen

## Zwei Bauarten, gleiche Funktion

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/combinator-fenster.jpg" width="700" alt="Fenster des UTL-Stations-Kombinators">

UTL kennt zwei Bauteile, die dasselbe können. Welches du nimmst, ist Geschmackssache.

| | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-stop.png" width="32" height="32" alt=""><br>UTL-Haltestelle | <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-combinator.png" width="32" height="32" alt=""><br>UTL-Stations-Kombinator |
|---|---|---|
| Aufbau | ersetzt die normale Haltestelle; lässt sich direkt über eine bestehende bauen | steht neben einer **normalen** Haltestelle |
| Kabel | Kisten und Tanks an die **Haltestelle** | Kisten und Tanks an den **Eingang**, der **Ausgang** (rot oder grün) an die Haltestelle |
| Fenster | UTL-Panel links neben dem Haltestellenfenster, Reiter „Station“ und „Werte“ | eigenes Fenster |
| Strom | nein | nein |

Der Kombinator ist praktisch für bestehende Bahnhöfe: danebenstellen, Ausgang mit der Haltestelle
verkabeln, Kisten an den Eingang – fertig. Solange der Ausgang nicht mit einer Haltestelle verbunden
ist, zeigt sein Fenster „Keine Haltestelle: Ausgang mit einer normalen Haltestelle verkabeln“.

### Häfen (Cargo Ships)

Nur mit der Mod [Cargo Ships](https://mods.factorio.com/mod/cargo-ships): Häfen
werden zu UTL-Stationen, Schiffe fahren Lieferungen wie Züge. Den **UTL-Hafen** schaltet die
Forschung „Unified Train Logistics“ frei; ein normaler Hafen geht mit einem Stations-Kombinator
daneben. Häfen und Haltestellen dürfen im selben Netz liegen – UTL schickt nur, wer Anbieter und
Abnehmer auch erreicht. Schiffe brauchen ein eigenes Depot (ein Hafen mit der Rolle Depot). Schiffe
können nicht wenden: Häfen und Depot so anlegen, dass das Schiff sie in Fahrtrichtung erreicht
(z. B. auf einem Rundkurs).

Der Knopf **„Blaupause: Gleis ↔ Wasserweg“** in der Shortcut-Leiste tauscht in der Blaupause in der
Hand Gleise ↔ Wasserwege, Signale ↔ Bojen und Haltestellen ↔ Häfen; ein zweiter Klick tauscht zurück.

## Rollen

Jede Station hat genau eine Art: **Station** (Anbieter oder aktiver Anbieter und/oder Abnehmer), **Depot**,
**Tankstelle**, **Cleanup** oder **Lager**.

| Rolle | Bedeutung |
|---|---|
| **Anbieter** | Waren mit **positivem** Wert am Eingang werden angeboten und abgeholt. |
| **Aktiver Anbieter** | Wie die aktive Anbieterkiste: Die Station soll **leer werden**, auch ohne Anforderung – siehe unten. |
| **Abnehmer** | Waren mit **negativem** Wert am Eingang oder aus den Anforderungs-Slots werden geliefert. |
| Anbieter + Abnehmer | Puffer: beides gleichzeitig an einer Station. |
| **Depot** | Hier warten freie Züge auf Aufträge. |
| **Tankstelle** | Züge mit wenig Treibstoff fahren hierher; Greifarme füllen die Loks. |
| **Cleanup** | Züge mit Restladung werden hier geleert. |
| **Lager** | Nimmt an und gibt ab: Mindest- und Höchstbestand je Ware – siehe [Lager](Lager). |

Depot, Tankstelle und Cleanup schließen sich gegenseitig und Anbieter/Abnehmer aus. Details zu den
drei Sonderrollen stehen unter [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots).
„Anbieter“ und „Aktiver Anbieter“ schließen sich ebenfalls aus – es reicht ein Haken.

### Aktiver Anbieter

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-aktiver-anbieter.jpg" width="440" alt="Rollen im Stationsfenster: Aktiver Anbieter angehakt">

Ein aktiver Anbieter gibt seine Ware ab, auch wenn niemand sie anfordert – praktisch, um einen
Bahnhof leer zu halten oder etwas auszuräumen. Die Ware geht der Reihe nach:

1. an **Abnehmer** – vor allen anderen Anbietern,
2. an **Lager** bis zu deren **Höchstbestand**, auch wenn sie schon über dem Mindestbestand liegen
   (von normalen Anbietern füllt sich ein Lager nur unter dem Mindestbestand),
3. zuletzt an **Cleanup**-Stationen, die die Ware annehmen.

Angebots-Schwelle und „Mindestladung je Fahrt“ gelten weiter. Das Szenario
[UTL-Aktiver-Anbieter](Szenarien-und-Tipps) zeigt es Runde für Runde.

### Was die Station „sieht“

UTL liest alle Signale am Eingang (bei der UTL-Haltestelle: an der Haltestelle selbst) und zieht die
Anforderungs-Slots davon ab. Für jede Ware ergibt das eine Netto-Menge:

- **positiv** und mindestens so groß wie die **Angebots-Schwelle** → Angebot (nur mit Rolle Anbieter),
- **negativ** und mindestens so groß wie die **Bedarfs-Schwelle** → Bedarf (nur mit Rolle Abnehmer).

Du kannst also statt der Anforderungs-Slots auch selbst negative Signale anlegen, zum Beispiel mit
einem Konstant-Kombinator oder einer eigenen Schaltung.

## Anforderungen: Zielbestand, keine Bestellung

Im Abschnitt **Anforderungen** gibt es **20 Slots**. Linksklick wählt die Ware oder ändert die
Menge (in Stück oder in Stapeln), Rechtsklick leert den Slot. Das wirkt wie ein Konstant-Kombinator
mit negativen Werten am Eingang – nur ohne Kabel.

Die Menge ist der **Bestand, den du haben willst**. Geliefert wird nur, was fehlt:

> [!IMPORTANT]
> **Bedarf = Zielbestand − vorhanden − schon unterwegs**

Beispiel: Ziel 8000, in den Kisten 1536 → es fehlen 6464. Fasst ein Zug 8000, fährt **ein** Zug und
bringt alles. Willst du, dass mehrere Züge gleichzeitig fahren, stell einen höheren Zielbestand ein
(zum Beispiel 32000). Ein Zug fährt erst, wenn der Bedarf die **Bedarfs-Schwelle** erreicht.

> [!TIP]
> „Schon unterwegs“ verhindert, dass für denselben Bedarf mehrere Züge losfahren: Was ein Zug gerade
> bringt, zählt UTL mit.

## Werte (Reiter „Werte“)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-werte.jpg" alt="Reiter Werte eines Anbieters">

Welche Werte erscheinen, hängt von der Rolle ab. Der graue ⟲-Knopf setzt einen Wert auf den Standard
zurück.

| | Wert | Wirkung |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-min-train-length.png" width="24" height="24" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-train-length.png" width="24" height="24" alt=""> | Min./max. Zuglänge | Nur Züge mit so vielen Teilen (Loks mitgezählt). 0 = egal. Gilt für Anbieter, Abnehmer, Tankstelle, Cleanup **und Depot**. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-trains.png" width="24" height="24" alt=""> | Max. Züge | Höchstens so viele Züge gleichzeitig hier oder auf dem Weg hierher – bei Anbieter, Abnehmer, Lager, Tankstelle, Cleanup und Depot. 0 = unbegrenzt (Depot: ein Zug). Das Zuglimit der Haltestelle (Vanilla) gilt zusätzlich; eins von beiden oder beide, wie du magst. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="24" height="24" alt=""> | Auftrags-Ausgabe | Die kleine Ausgabe neben der Haltestelle an/aus (siehe [Auftrags-Ausgabe](Gemischte-Anbieter-und-Auftrags-Ausgabe)). |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-threshold.png" width="24" height="24" alt=""> | Angebots-Schwelle | Erst ab dieser Menge wird eine Ware angeboten. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-stack-threshold.png" width="24" height="24" alt=""> | Angebots-Stack-Schwelle | Schwelle in Stapeln (nur Items). Gilt, wenn sie höher ist als die Angebots-Schwelle. 0 = aus. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-provide-priority.png" width="24" height="24" alt=""> | Angebots-Priorität | Anbieter mit höherer Priorität werden zuerst genommen. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="24" height="24" alt=""> | Gesperrte Slots pro Wagen | So viele Slots je Güterwagen bleiben beim Beladen leer. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="24" height="24" alt=""> | Nur den Auftrag laden | Wagenfilter während einer Lieferung (siehe [Gemischte Anbieter](Gemischte-Anbieter-und-Auftrags-Ausgabe)). |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-threshold.png" width="24" height="24" alt=""> | Bedarfs-Schwelle | Erst ab diesem Bedarf fährt ein Zug. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-stack-threshold.png" width="24" height="24" alt=""> | Bedarfs-Stack-Schwelle | Wie oben, in Stapeln. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-request-priority.png" width="24" height="24" alt=""> | Bedarfs-Priorität | Abnehmer mit höherer Priorität werden zuerst beliefert. |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-depot-priority.png" width="24" height="24" alt=""> | Depot-Priorität | für spätere Versionen vorgesehen |

Die Standardwerte der Schwellen für neue Stationen kommen aus den Map-Einstellungen (1000). Die Symbole
sind dieselben wie im Stationsfenster.

> [!TIP]
> **Rechnen in Feldern:** In allen Zahlenfeldern kannst du rechnen, zum Beispiel `4000*2`, `8000/4`,
> `(1+2)*3`, `2^3` oder `1e3`. **`s`** steht für die Stapelgröße der gewählten Ware – `10*s` sind
> zehn Stapel. Enter übernimmt das Ergebnis.

### Beispiele für Schwellen

- **Nur ganze Züge:** Ein Wagen fasst 40 Stapel. Stell die Bedarfs-Stack-Schwelle auf 40, dann
  fährt ein Zug erst, wenn mindestens ein Wagen voll gemacht werden kann.
- **Kleinkram nicht anbieten:** Angebots-Schwelle 500 – liegen nur 200 Platten in der Kiste, taucht
  die Ware gar nicht erst als Angebot auf.
- **Wichtiger Abnehmer zuerst:** Bedarfs-Priorität 10 für die Forschung, 0 für alles andere.

## Einstellungen kopieren und Blaupausen

- **Shift + Rechtsklick** auf eine fertige Station, **Shift + Linksklick** auf eine andere überträgt
  alle UTL-Einstellungen – Haltestelle ↔ Haltestelle, Kombinator ↔ Kombinator, wie bei Maschinen.
- **Blaupausen** sowie Strg + C / Strg + V nehmen die UTL-Einstellungen mit, auch Rolle,
  Netzwerk und Anforderungen.

## Das Stationsfenster

- **Kopfzeile:** Zustand der Station („Bereit“, „Keine Aufgabe“ oder ein Hinweis, was fehlt).
- **Netzwerk:** Name des Heimatnetzes und die verbundenen Netze, siehe [Netzwerke](Netzwerke).
- **Rolle** und die Werte der Rolle.
- **Aktuell:** was die Station gerade anbietet (grün) und braucht (rot).
- **Unterwegs:** was per Zug kommt (blau) und was für Züge reserviert ist, also gleich abgeholt wird
  (gelb), dazu die Zahl der Züge.

## Zustandsanzeige an der Station

*Neu in 0.0.19.*

Verbinde ein normales **Anzeigefeld** per Kabel (rot oder grün) direkt mit einer UTL-Haltestelle oder einem
Stations-Kombinator – dasselbe Kabel wie für die Kisten geht auch, das Feld liest nur mit. UTL übernimmt es und
zeigt den Zustand:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-status-display.png" width="900" alt="Anzeigefelder an UTL-Stationen: blau = Zug kommt, grün = Zug steht da, türkis = Zug wartet im Depot, gelb = nichts los, rot = ausgeschaltet">

Von links nach rechts: **blau** = ein Zug ist unterwegs hierher (hier Zug #14), **grün** = ein Zug steht da,
**türkis** = ein Zug wartet im Depot (#20), **gelb** = nichts los, **rot** = Haltestelle ausgeschaltet. Über dem
Feld stehen Zug und Nummer, bei UTL-Lieferungen auch die Ware.

- Die Farben stellst du in den Karten-Einstellungen ein („Anzeige: …“).
- Felder mit eigenen Nachrichten lässt UTL in Ruhe; Kabel ab, und UTL leert das Feld wieder.
- Optional: Die Start-Einstellung „Farbige Haltestellen-Lampen“ (Standard aus) färbt die zwei kleinen Lampen oben
  an UTL-Haltestellen genauso ein – am besten nachts zu sehen. Sie sitzen dort, wo die Vanilla-Haltestelle sie
  hat, passen also zum Vanilla-Aussehen.
- Ohne Feld an einer Station kostet es nichts; mit einem Feld an jedem von 880 Bahnhöfen brauchte der Lasttest
  etwa 0,04 ms mehr pro Tick.


## Aussehen der Haltestelle

*Neu in 0.0.21.*

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-stop-look.png" width="900" alt="Das UTL-Aussehen der Haltestelle in allen vier Richtungen, rechts Auftrags-Ausgabe (blau) und Depot-Ausgabe (grün)">

Standardmäßig sehen UTL-Haltestellen aus wie normale Haltestellen. In den **Start-Einstellungen** kannst du
**„Aussehen der UTL-Haltestelle“** auf **UTL** stellen: ein eigenes Modell mit Gittermast, einem Steuerschrank
mit Meldeleuchten und Anschlussklemmen und geflochtenen Kabeln in einen Kabelkanal neben dem Gleis.

- Die Stationsfarbe ist weiter frei wählbar; der Ausleger liegt über den Zügen, sie fahren darunter durch.
- Rote und grüne Kabel hängen an den zwei Klemmen auf dem Steuerschrank.
- Braucht einen Neustart des Spiels; zurück auf Vanilla geht jederzeit.
- Auftrags-Ausgabe und Depot-Ausgabe haben immer ein eigenes Aussehen: einen kleinen Schaltkasten, blau die
  Auftrags-Ausgabe, grün die Depot-Ausgabe.
