🇬🇧 [English version](Mixed-providers-and-job-output)

# Gemischte Anbieter und Auftrags-Ausgabe

> [!NOTE]
> Braucht die Forschung „UTL: Ladesteuerung“, oder die Map-Einstellung „UTL-Funktionen brauchen
> Forschung“ ist aus.

Ein Anbieter darf mehrere Waren anbieten, auch aus einer einzigen Kiste. Damit ein Zug trotzdem nur
mitnimmt, was sein Auftrag verlangt, gibt es zwei Werkzeuge, die zusammenspielen:

1. **Wagenfilter** wirken sofort, ohne Kabel.
2. **Die Auftrags-Ausgabe** gibt den laufenden Auftrag als Signale für eigene Schaltungen aus.

## 1. Wagenfilter („Nur den Auftrag laden“)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="40" height="40" alt="">

Während einer Lieferung stellt UTL die Slots der Güterwagen auf die Waren des Auftrags und sperrt den
Rest. Ein normaler Greifarm an einer gemischten Kiste lädt dann nur das Bestellte, weil anderes nicht
hineinpasst.

- Standardmäßig an. Abschalten kannst du es je Station (Reiter „Werte“, „Nur den Auftrag laden“) oder
  für die ganze Karte (Map-Einstellung „Nur den Auftrag laden (Wagenfilter)“).
- Jeder Wagen bekommt Filter für die Waren des Auftrags. Wie viel geladen wird, hängt von der
  Wartebedingung ab; laden alle Greifarme gleichzeitig, kann es am Ende etwas mehr sein als bestellt.
- Wagen, die du selbst gefiltert hast, fasst UTL nie an.
- Nach der Lieferung gibt UTL die Slots wieder frei.
- Für Flüssigkeiten geht das nicht. Dafür gibt es die Auftrags-Ausgabe.

Beispiel: eine Kiste mit Eisenplatten, Kupferplatten und Zahnrädern und ein Greifarm zum Wagen. Bei
einem Auftrag über 1000 Kupfer nimmt der Wagen nur Kupfer, also lädt der Greifarm nur Kupfer.

> [!TIP]
> Hält ein Greifarm schon etwas in der Hand, das der Wagen nicht nimmt, wartet er damit. Wechseln die
> Aufträge oft, ist je Ware eine Kiste mit eigenem Greifarm am sichersten, geschaltet über die
> Auftrags-Ausgabe (siehe unten). So ist auch das Szenario „UTL-Beispiele“ gebaut.

## 2. Die Auftrags-Ausgabe

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="40" height="40" alt="">

Neben jeder Haltestelle steht eine kleine Auftrags-Ausgabe, ein kleiner blauer Schaltkasten (die
Depot-Ausgabe ist grün; ein paar ältere Bilder auf dieser Seite zeigen noch das alte Aussehen). UTL
setzt und entfernt sie zusammen mit der Station; selbst bauen oder abbauen kannst du sie nicht. Sie
gibt den Auftrag des Zugs, der gerade an der Station steht, als Signale aus. Fahren mehrere Züge hierher,
zählt immer nur der am Bahnsteig:

| | Signal | Wann | Wert |
|---|---|---|---|
| | Ware (Gegenstand oder Flüssigkeit) | beim Anbieter, solange ein Zug hier lädt | positiv: so viel soll dieser Zug hier laden |
| | Ware (Gegenstand oder Flüssigkeit) | beim Abnehmer, solange ein Zug hier entlädt | negativ: so viel bringt dieser Zug |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-id.png" width="24" height="24" alt=""> | UTL: Zug-Nummer | solange ein Lieferzug am Bahnsteig steht | die Nummer des Zugs |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-length.png" width="24" height="24" alt=""> | UTL: Zuglänge (Teile) | ebenso | Loks + Wagen |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-locos.png" width="24" height="24" alt=""> | UTL: Loks im Zug | ebenso | Anzahl Loks |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-wagons.png" width="24" height="24" alt=""> | UTL: Wagen im Zug | ebenso | Anzahl Wagen |
| | UTL: Zug lädt hier | ebenso, beim Anbieter | 1 |
| | UTL: Zug entlädt hier | ebenso, beim Abnehmer | 1 |
| | UTL: Züge unterwegs hierher | solange Lieferzüge hierher fahren (zum Anbieter vor dem Laden, zum Abnehmer danach) | Anzahl Züge |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-paused.png" width="24" height="24" alt=""> | UTL: Pausiert | solange die Station pausiert ist – selbst, über ihr Netz oder alles (siehe [Netzwerke](Netzwerke#pausieren)) | 1 |

### Depot-Ausgabe

Depots haben keine Lieferungen. Statt der Auftrags-Ausgabe steht dort die grüne Depot-Ausgabe, die du
im Reiter „Optionen“ mit „Depot-Ausgabe“ an- und ausschaltest. Sie gibt aus:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/depot-ausgabe.jpg" width="600" alt="Grüne Depot-Ausgabe neben dem Depot">

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/depot-werte.jpg" width="600" alt="Reiter Werte am Depot mit dem Schalter Depot-Ausgabe">

| Signal | Wert |
|---|---|
| UTL: Zug-Nummer, Zuglänge, Loks im Zug, Wagen im Zug | solange ein Zug hier steht |
| UTL: Züge knapp an Treibstoff | 1, wenn der Zug hier tanken sollte, zum Beispiel für einen Kohle-Greifarm, der nur bei Bedarf läuft |
| UTL: Züge frei im Depot | freie Züge in allen Depots mit diesem Namen |
| UTL: Züge unterwegs hierher | Züge auf dem Weg zu dieser Haltestelle |
| UTL: Pausiert | 1, solange das Depot, sein Netz oder alles pausiert ist |

Die Signale „Zug lädt hier“ und „Zug entlädt hier“ aus der ersten Tabelle sind für Greifarme, die an
derselben Haltestelle laden und entladen, zum Beispiel an einem [Lager](Lager#greifarme-in-beide-richtungen).

Die Ausgabe lässt sich je Station (Reiter „Optionen“, „Auftrags-Ausgabe“) oder für die ganze Karte
(Map-Einstellung „Auftrags-Ausgabe an der Haltestelle“) abschalten. Dann verschwindet sie. Im selben Reiter wählst du ihren Platz: neben der
Haltestelle oder dahinter (zweites Feld vom Gleis oder direkt am Gleis). Die Kabel bleiben dran.

> [!CAUTION]
> Verbinde die Ausgabe nicht mit dem Eingang der Station. Sonst liefe der Auftrag als Bestand zurück in
> die Station.

### Beispiel: je Ware ein Greifarm

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/welt-mischlager.jpg" width="760" alt="Mischlager: drei Kisten, drei Greifarme an der Auftrags-Ausgabe">

Drei Kisten (Eisen, Kupfer, Zahnräder) mit je einem Greifarm zum Wagen. Verbinde die Auftrags-Ausgabe
per rotem Kabel mit allen drei Greifarmen (das grüne Kabel bringt schon den Kisteninhalt zur Station).
Jeder Greifarm bekommt die Bedingung „seine Ware > 0“. Dann läuft nur der Greifarm, dessen Ware gerade
bestellt ist.

### Beispiel: Pumpen bei Flüssigkeiten

Ein Anbieter mit zwei Tanks, Wasser und Rohöl, und je einer Pumpe zum Wagen. Die Auftrags-Ausgabe kommt
an beide Pumpen, mit den Bedingungen „Wasser > 0“ und „Rohöl > 0“. So fließt nur die bestellte
Flüssigkeit in den Wagen. Beim Abnehmer nimmst du „Wasser < 0“, weil der Wert dort negativ ist.

Eine Lieferung bringt immer nur eine Sorte Flüssigkeit. Was übrig bleibt, bringt der Zug zu einem
Cleanup für diese Flüssigkeit, siehe [Cleanup](Tanken-Cleanup-und-Depots).

### Beispiel: Anzeige am Bahnhof

Häng die Ausgabe an ein Anzeigefeld und lass „Zug-Nummer > 0“ anzeigen. Dann siehst du, welcher Zug
gerade am Bahnsteig steht. Oder nutz die Zuglänge, damit bei kurzen Zügen nur ein Teil der Greifarme
läuft.

## Gesperrte Slots

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="40" height="40" alt="">

Mit „Gesperrte Slots pro Wagen“ (Reiter „Werte“, beim Anbieter) bleiben beim Beladen so viele Slots je
Wagen und je Ware frei. UTL rechnet den Zug entsprechend kleiner. Dort legt ein Greifarm ab, was er noch in der
Hand hat.

Beispiel: ein Wagen mit 40 Slots, 2 gesperrt. Mit einer Ware bestellt UTL höchstens 38 Slots, mit zwei Waren
höchstens 36.
