🇬🇧 [English version](Mixed-providers-and-job-output)

# Gemischte Anbieter und Auftrags-Ausgabe

> [!NOTE]
> Braucht die Forschung **„UTL: Ladesteuerung“** (oder die Map-Einstellung „UTL-Funktionen brauchen
> Forschung“ = aus).

Ein Anbieter darf mehrere Waren anbieten – auch aus **einer** Kiste. Damit ein Zug trotzdem nur das
mitnimmt, was sein Auftrag verlangt, gibt es zwei Werkzeuge, die zusammenspielen:

1. **Wagenfilter** – ohne Kabel, wirkt sofort.
2. **Auftrags-Ausgabe** – der laufende Auftrag als Schaltsignal, für eigene Schaltungen.

## 1. Wagenfilter („Nur den Auftrag laden“)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-filter-load.png" width="40" height="40" alt="">

Während einer Lieferung stellt UTL die Slots der Güterwagen auf die Waren des Auftrags und sperrt
den Rest. Ein gewöhnlicher Greifarm an einer gemischten Kiste lädt dann nur das Bestellte – alles
andere passt schlicht nicht hinein.

- Standard: **an**. Abschaltbar je Station (Reiter „Werte“, Häkchen **„Nur den Auftrag laden“**)
  oder für die ganze Karte (Map-Einstellung „Nur den Auftrag laden (Wagenfilter)“).
- Jeder Wagen bekommt Filter für die Waren des Auftrags. Wie viel geladen wird, entscheidet die
  Ladebedingung – laden alle Greifarme gleichzeitig, kann es am Ende etwas mehr sein als bestellt.
- Wagen, an denen **du** selbst Filter gesetzt hast, fasst UTL nie an.
- Nach der Lieferung gibt UTL die Slots wieder frei.
- Für **Flüssigkeiten** wirkt das nicht – dafür gibt es die Auftrags-Ausgabe.

**Beispiel:** Eine Kiste mit Eisenplatten, Kupferplatten und Zahnrädern, ein Greifarm zum Wagen. Ein
Auftrag über 1000 Kupfer → der Wagen nimmt nur Kupfer an, der Greifarm lädt nur Kupfer.

> [!TIP]
> **Hinweis zur Greifarm-Hand:** Ein Greifarm, der schon eine Ware in der Hand hält, die der Wagen
> nicht annimmt, wartet mit ihr. Bei stark wechselnden Aufträgen ist deshalb **je Ware eine Kiste
> mit eigenem Greifarm** am sichersten, den die Auftrags-Ausgabe freigibt (siehe unten). So ist es
> auch im Szenario „UTL-Beispiele“ gebaut.

## 2. Die Auftrags-Ausgabe

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-station-output.png" width="40" height="40" alt="">

Neben jeder Haltestelle steht eine kleine **Auftrags-Ausgabe**, seit 0.0.21 ein kleiner blauer Schaltkasten
(die Depot-Ausgabe ist grün; ältere Bilder auf dieser Seite zeigen noch das alte Aussehen). UTL setzt und
entfernt sie zusammen mit der Station; sie ist nicht baubar und nicht abbaubar. Dort liegen die laufenden Aufträge dieser
Station als Signale an:

| | Signal | Wann | Wert |
|---|---|---|---|
| | Ware (Item oder Flüssigkeit) | beim **Anbieter**, solange Lieferungen offen sind | **positiv**: so viel soll hier geladen werden |
| | Ware (Item oder Flüssigkeit) | beim **Abnehmer**, solange Lieferungen unterwegs sind | **negativ**: so viel kommt hier an |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-id.png" width="24" height="24" alt=""> | UTL: Zug-Nummer | solange ein Lieferzug am Bahnsteig steht | die Nummer des Zugs |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-length.png" width="24" height="24" alt=""> | UTL: Zuglänge (Teile) | dito | Loks + Wagen |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-locos.png" width="24" height="24" alt=""> | UTL: Loks im Zug | dito | Anzahl Loks |
| <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-wagons.png" width="24" height="24" alt=""> | UTL: Wagen im Zug | dito | Anzahl Wagen |
| | UTL: Zug lädt hier | dito, beim Anbieter | 1 |
| | UTL: Zug entlädt hier | dito, beim Abnehmer | 1 |
| | UTL: Züge unterwegs hierher | solange Lieferzüge zu dieser Station fahren (zum Anbieter vor dem Laden, zum Abnehmer nach dem Laden) | Anzahl Züge |

### Depot-Ausgabe

An Depots gibt es keine Lieferungen. Statt der Auftrags-Ausgabe steht dort die grüne
**Depot-Ausgabe** (im Reiter „Werte“ als „Depot-Ausgabe“ ein- und ausschaltbar). An ihr liegen an:

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/depot-ausgabe.jpg" width="600" alt="Grüne Depot-Ausgabe neben dem Depot">

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/depot-werte.jpg" width="600" alt="Reiter Werte am Depot mit dem Schalter Depot-Ausgabe">

| Signal | Wert |
|---|---|
| UTL: Zug-Nummer, Zuglänge, Loks im Zug, Wagen im Zug | solange ein Zug hier steht |
| UTL: Züge knapp an Treibstoff | 1, wenn der Zug, der hier steht, tanken sollte – z. B. für einen Kohle-Greifarm, der nur bei Bedarf läuft |
| UTL: Züge frei im Depot | freie Züge aller Depots mit diesem Namen |
| UTL: Züge unterwegs hierher | Züge auf dem Weg zu dieser Haltestelle |

Die letzten beiden Signale der ersten Tabelle schalten Greifarme, die an derselben Haltestelle laden **und**
entladen – zum Beispiel an einem [Lager](Lager#greifarme-in-beide-richtungen).

Die Ausgabe lässt sich je Station (Reiter „Werte“, „Auftrags-Ausgabe“) oder für die ganze Karte
(Map-Einstellung „Auftrags-Ausgabe an der Haltestelle“) abschalten; dann verschwindet sie.

> [!CAUTION]
> Die Ausgabe **nicht** an den Eingang der Station kabeln – der Auftrag liefe sonst als
> Bestand zurück in die Station.

### Beispiel: je Ware ein Greifarm

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/welt-mischlager.jpg" width="760" alt="Mischlager: drei Kisten, drei Greifarme an der Auftrags-Ausgabe">

Drei Kisten (Eisen, Kupfer, Zahnräder) mit je einem Greifarm zum Wagen. Die Auftrags-Ausgabe per
**rotem** Kabel an alle drei Greifarme (das grüne trägt schon den Kisteninhalt zur Station). Jeder
Greifarm bekommt die Bedingung „*seine Ware* > 0“. Dann läuft immer nur der Greifarm, dessen Ware
gerade bestellt ist.

### Beispiel: Pumpen bei Flüssigkeiten

Ein Anbieter mit zwei Tanks (Wasser und Rohöl) und je einer Pumpe zum Wagen. Die Auftrags-Ausgabe an
beide Pumpen, Bedingung „Wasser > 0“ bzw. „Rohöl > 0“. So fließt nur die bestellte Flüssigkeit in
den Wagen. Beim Abnehmer entsprechend „Wasser < 0“ – dort ist der Wert negativ.

Eine Lieferung bringt bei Flüssigkeiten immer nur **eine** Sorte. Übrig gebliebene Flüssigkeit
bringt der Zug zu einem Cleanup für diese Flüssigkeit, siehe [Cleanup](Tanken-Cleanup-und-Depots).

### Beispiel: Anzeige am Bahnhof

Die Ausgabe an ein Anzeigefeld hängen und „Zug-Nummer > 0“ anzeigen lassen – so sieht man, welcher
Zug gerade am Bahnsteig steht. Oder die Zuglänge nutzen, um bei kurzen Zügen nur einen Teil der
Greifarme laufen zu lassen.

## Gesperrte Slots

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-locked-slots.png" width="40" height="40" alt="">

Mit **„Gesperrte Slots pro Wagen“** (Reiter „Werte“, beim Anbieter) bleiben beim Beladen so viele
Slots je Wagen leer. UTL rechnet den Laderaum eines Zugs entsprechend kleiner.
