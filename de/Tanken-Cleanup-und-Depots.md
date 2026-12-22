🇬🇧 [English version](Fuel-cleanup-and-depots)

# Tanken, Cleanup und Depots

## Depots

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/welt-abstellbahnhof.jpg" width="760" alt="Abstellbahnhof mit Depots">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/depot-station.jpg" alt="Stationsfenster eines Depots">

Freie Züge warten leer an Haltestellen mit der Rolle Depot.

> [!IMPORTANT]
> Jede Depot-Haltestelle braucht die Rolle, der Name allein reicht nicht. Am einfachsten stellst du eine
> Depot-Haltestelle ein und kopierst sie mit Umschalt + Rechtsklick / Umschalt + Linksklick auf die
> anderen.

- Im Fahrplan des Zugs steht nur der Depot-Halt (Wartebedingung egal). Mehrere Depots dürfen gleich
  heißen. Ein Abstellbahnhof mit vielen gleichnamigen Depot-Gleisen ist der übliche Aufbau.
- Ein Zug ist frei, wenn er an einem Depot hält, leer ist und auf Automatik steht.
- Kommt ein Zug im Depot an, entfernt UTL alle anderen Halte aus seinem Fahrplan, zum Beispiel einen, den du
  von Hand eingetragen hast. Unterbrechungen bleiben.
- Du kannst an Depot-Haltestellen in Factorio ein Zuglimit setzen, zum Beispiel 2 für ein Depot mit Wartegleis.
  Die Züge fahren dann nach Stationsnamen heim, und das Spiel sucht ein Depot, das noch Platz hat.
- Das Netz des Depots legt fest, für welches Netz seine Züge fahren (siehe [Netzwerke](Netzwerke)).

### Haltestelle mit Depot-Namen, aber ohne Rolle

Landet ein Zug an einer Haltestelle, die wie ein Depot heißt, aber keine Depot-Rolle hat (zum Beispiel
eine normale Vanilla-Haltestelle), fährt er von selbst zu einem freien echten Depot mit diesem Namen.
Gibt es keins, bleibt er stehen, und es kommt die Warnung „… steht an „…“, einer Haltestelle ohne
Depot-Rolle – kein freies Depot mit diesem Namen gefunden“. Dann fehlt irgendwo die Rolle.

### Zuglänge am Depot

Min./max. Zuglänge gelten auch am Depot. Kommt ein Zug an einem Depot an, das nicht zu seiner Länge
passt, fährt er zu einem freien passenden Depot mit gleichem Namen. Gibt es keins, bleibt er stehen und
ist trotzdem verfügbar.

Beispiel: ein Abstellbahnhof „Depot“ mit Gleisen für kurze Züge (max. Zuglänge 3) und für lange (min.
Zuglänge 4). Alle Züge haben „Depot“ im Fahrplan und sortieren sich selbst.

## Tankstelle

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/welt-tankstelle.jpg" width="760" alt="Tankstelle">

Fällt irgendeine Lok eines Zugs unter 40 % (Map-Einstellung „Tanken unter (%)“, 0 = aus), fährt der Zug
zur nächsten passenden Tankstelle:

- vor dem nächsten Auftrag, gleich nach dem Entladen oder aus dem Depot,
- nur im eigenen Netz (oder Stern),
- nur zu Tankstellen, deren Zuglänge passt.

Dort wartet er, bis alle Loks voll sind, höchstens 30 s ohne Nachschub, und fährt dann weiter. Mit der
Map-Einstellung „Tanken bis (%)“ fährt er weiter, sobald seine leerste Lok diesen Stand erreicht, zum Beispiel
70 %. Das spart Zeit an langsamen Tankstellen. UTL hält immer mindestens „Tanken unter“ + 10 ein, damit ein Zug
nicht knapp unter der Grenze im Depot ankommt und gleich wieder tanken muss.

Ist keine Tankstelle frei oder erreicht der Zug keine (zum Beispiel, weil das Netz nur eine Tankstelle
für Schiffe hat), fährt er seinen Auftrag trotzdem. Erst unter dem Mindest-Treibstoff (Map-Einstellung
„Mindest-Treibstoff (%)“, Standard 10 %) bleibt er im Depot. Dann kommt die Warnung „Treibstoff fehlt“,
und die Depot-Ausgabe zeigt „UTL: Züge ohne Treibstoff“ = 1.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/treibstoff-fehlt.jpg" width="760" alt="Fast leerer Zug im Depot, unten das Warnsymbol Treibstoff fehlt">

So baust du eine: Rolle Tankstelle, dazu Greifarme aus einer Kiste mit Brennstoff in die Loks.

> [!TIP]
> Denk an jede Lok im Zug, auch an eine hinten, die nach vorn schaut, denn die verbraucht auch
> Brennstoff. Der Zug wartet, bis alle Loks voll sind (oder „Tanken bis (%)“ erreicht ist).

- Ist gerade keine Tankstelle frei, bekommt ein Zug mit wenig Brennstoff keinen Auftrag und wartet im
  Depot. UTL versucht es alle 10 Sekunden neu.
- Hat das Netz gar keine UTL-Tankstelle (weil du per Interrupt oder von Hand tankst), fahren Züge mit
  wenig Brennstoff ganz normal.
- Kleine und große Züge trennst du so: Tankstelle für kleine Züge mit max. Zuglänge 2, für große mit
  min. Zuglänge 3. Sie dürfen gleich heißen.
- Konnte ein Zug nicht ganz volltanken, kommt die Warnung „… konnte nicht volltanken (Tankstelle
  leer?)“.

### Tankstelle fordert Treibstoff an

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/tankstelle-treibstoff.jpg" width="380" alt="Tankstelle mit „Treibstoff anfordern“">

Im Reiter Werte der Tankstelle gibt es „Treibstoff anfordern“ (Standard aus). Dann funktionieren die
Anforderungs-Slots wie bei einem Abnehmer: UTL bringt den Treibstoff mit normalen Lieferzügen, und
Bedarfs-Schwelle und -Priorität gelten. Wählen kannst du nur, was Loks verbrennen können (keine
Uran-Brennelemente). Zum Aufbau stellst du Entlade-Greifarme in eine Kiste, aus der die Tank-Greifarme
nehmen, und verbindest die Kiste mit der Haltestelle, damit UTL den Bestand sieht.

### Tankstelle bietet Treibstoff an

„Treibstoff anbieten“ (ab Werk aus) lässt andere Züge an der Tankstelle Lok-Treibstoff abholen, wie bei einem
Anbieter, während dort weiter Züge tanken. Angebots-Schwelle und Priorität zählen, angeboten wird nur, was Loks
verbrennen. Ist auch „Treibstoff anfordern“ an, bleibt die angeforderte Menge an der Station. Die Wagen eines
tankenden Zugs sind solange gesperrt, und „Max. Züge“ zählt beide Arten von Zügen.

## Cleanup (Restladung)

Ein Zug mit Restladung fährt zur nächsten passenden Cleanup-Station und danach weiter, zum nächsten
Auftrag oder zurück ins Depot. Das passiert, wenn

- ein Zug mit Ladung ins Depot kommt (auch wenn du ihn dort von Hand beladen hast),
- eine Lieferung abgebrochen wurde, zum Beispiel weil die Station abgerissen wurde,
- ein Zug beim Abnehmer nicht leer wurde (die Entlade-Inaktivität ist abgelaufen).

Ein Zug mit Ladung bekommt keinen neuen Auftrag, bis er leer ist. Eine Ausnahme: Ist die Restladung eine einzige
Ware und wird genau diese Ware irgendwo gebraucht, bleibt der Zug im Depot und liefert sie mit seinem nächsten
Auftrag.

### Was ein Cleanup annimmt

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/cleanup-werte.jpg" alt="Cleanup-Abschnitt im Reiter Werte">

Das stellst du im Fenster ein (Reiter „Werte“, Abschnitt „Cleanup: was hier hin darf“), nicht über den
Namen der Haltestelle:

- die Schalter „Alle Items“ und „Alle Flüssigkeiten“ (standardmäßig beide an),
- oder einzelne Waren: bis zu 10 Items und 5 Flüssigkeiten in den Slots.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-cleanup-all-items.png" width="24" height="24" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-cleanup-all-fluids.png" width="24" height="24" alt=""> sind die Symbole für „Alle Items“ und „Alle Flüssigkeiten“.

Daraus plant UTL eine Route:

- Einzeln eingetragene Waren gehen vor „Alle …“. Für Kohle nimmt UTL lieber ein Cleanup nur für Kohle
  als eins für alles.
- Reicht eine Station nicht (etwa Kohle und Wasser im selben Zug), fährt der Zug mehrere Cleanups
  nacheinander an.
- An jedem wartet er, bis die Waren dieser Station draußen sind, höchstens 30 s ohne Bewegung, falls
  die Kiste voll ist. Der Rest bleibt für die nächste Station im Zug.

Was im Cleanup landet, bleibt in seinen Kisten, und du verwendest es selbst weiter, von Hand oder mit
Greifarmen in die Fabrik. Löschen kann man im normalen Spiel nichts, plane also genug Kisten ein.

Flüssigkeiten leerst du mit Pumpen am Wagen in einen Lagertank.

> [!CAUTION]
> Ein Tank und seine Rohre fassen immer nur eine Flüssigkeit. Ein Cleanup mit „Alle Flüssigkeiten“ kann
> deshalb nur die Sorte aufnehmen, die schon im Tank ist. Bei jeder anderen fließt nichts, und der Zug
> fährt nach 30 s mit dem Rest weiter. Besser ist je Flüssigkeit ein eigenes Cleanup, das nur diese
> annimmt (ein Slot in „Cleanup: was hier hin darf“), mit eigenem Tank.

### Wenn kein Cleanup passt

Gibt es für eine Ware kein freies passendes Cleanup, bleibt der Zug im Depot, und es kommt die Warnung
„… hat Restladung …, aber kein passendes Cleanup ist frei oder erreichbar“. UTL versucht es alle 10
Sekunden neu. Steht ein Zug nach dem Cleanup noch mit Ladung im Depot (Kiste voll?), warnt UTL auch.

### Cleanup gibt zurück

Was im Cleanup landet, muss dort nicht bleiben. Setz bei einer Cleanup-Station den Haken „Inhalt wieder
anbieten“, dann bietet sie ihren Kisteninhalt dem Netz an wie ein Anbieter. Die Kisten müssen dafür an
der Haltestelle bzw. am Kombinator hängen. Die Stufe wählst du:

| Stufe | Was sie heißt |
|---|---|
| **Nur als Reserve** (Standard) | normale Anbieter gehen vor |
| **Wie ein Anbieter** | Priorität, Menge und Weg entscheiden |
| **Zuerst leeren** | dieses Cleanup wird vor allen normalen Anbietern abgeholt |

Was bei einem Abnehmer übrig blieb, bringt UTL diesem Abnehmer 5 Minuten lang nicht zurück, damit nichts
im Kreis fährt. Das Cleanup muss an derselben Haltestelle laden und entladen, also bau es wie ein
[Lager](Lager#greifarme-in-beide-richtungen). Die Map-Einstellung „Cleanup darf Inhalt wieder anbieten“
(Standard an) schaltet es für die ganze Karte ab.

## Ein guter Aufbau

- Depots zusammen in einem Abstellbahnhof, alle mit Rolle Depot und gleichem Namen.
- Eine Tankstelle auf dem Weg aus dem Abstellbahnhof, mit Greifarmen an jeder Lok.
- Ein Cleanup für alles („Alle Items“ an) mit mehreren großen Kisten. Ab und zu selbst leeren.
- Je Flüssigkeit ein Cleanup mit Pumpe und Tank, wenn Flüssigkeitszüge fahren.
- Bahnhöfe auf Nebengleise, Warteplätze davor und „max. Züge“ passend einstellen.
