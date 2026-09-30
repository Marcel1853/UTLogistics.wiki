🇬🇧 [English version](How-trains-run)

# Wie die Züge fahren

## Dein Fahrplan bleibt deiner

> [!NOTE]
> UTL **überschreibt keinen Fahrplan**. Bekommt ein Zug einen Auftrag, fügt UTL Anbieter und Abnehmer
> als **temporäre Halte** in den vorhandenen Fahrplan ein. Sie verschwinden nach der Abfahrt von
> selbst. **Zuggruppen und Interrupts** bleiben erhalten; temporäre Halte gelten nur für diesen einen
> Zug, auch wenn er in einer Gruppe ist.

Vor jede Haltestelle setzt UTL zusätzlich einen **Schienen-Wegpunkt**. So fährt der Zug genau die
richtige Haltestelle an, auch wenn mehrere gleich heißen – du kannst also viele Bahnhöfe „Eisen“
nennen.

## Ablauf einer Lieferung

1. **Bedarf entsteht:** Ein Abnehmer braucht mindestens so viel, wie seine Bedarfs-Schwelle
   verlangt (siehe [Stationen und Rollen](Stationen-und-Rollen)). Warten mehrere Abnehmer, kommt der
   mit der **höchsten Bedarfs-Priorität** zuerst; bei Gleichstand der, der **am längsten wartet**.
2. **Anbieter wählen:** Aus den Anbietern im selben Netzwerk (oder im verbundenen Stern) nimmt UTL
   den mit der **höchsten Angebots-Priorität**; bei Gleichstand den mit **mehr Ware**, dann den
   **näheren**.
3. **Zug wählen:** unter den freien Zügen einen, der **möglichst viel auf einmal** mitnimmt (wenige
   Fahrten) und **nah** ist. Züge, deren Länge nicht zu Anbieter oder Abnehmer passt, fallen weg. Ob
   der Weg wirklich existiert, prüft UTL mit der Pfadsuche des Spiels.
4. **Reservieren:** Die Menge wird beim Anbieter reserviert und beim Abnehmer als „unterwegs“
   gezählt. So fährt für denselben Bedarf kein zweiter Zug los.
5. **Laden:** Der Zug wartet beim Anbieter, bis die bestellte Menge jeder Ware im Zug ist.
6. **Entladen:** Beim Abnehmer wartet er, bis er leer ist.
7. **Weiter:** direkt zum nächsten Auftrag, zur Tankstelle, zum Cleanup oder zurück ins Depot.

Pro Durchlauf schickt UTL nur wenige neue Züge los (Map-Einstellung „Neue Lieferungen pro
Durchlauf“, Standard 2, Durchlauf alle 3 Takte). Das hält die Rechenlast gleichmäßig; bei vielen
offenen Anfragen dauert es daher ein paar Sekunden, bis alle Züge unterwegs sind.

## Mehrere Waren und Flüssigkeiten

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/welt-werkstatt.jpg" width="760" alt="Abnehmer, der zwei Waren in einer Fahrt bekommt">

- **Mehrere Waren in einem Zug:** Hat derselbe Anbieter weitere Waren, die derselbe Abnehmer
  braucht, lädt der Zug sie mit, solange Platz ist.
- **Flüssigkeiten:** Züge mit Flüssigkeitswagen liefern Flüssigkeiten, **eine Sorte je
  Lieferung**. Güterzüge bekommen keine Flüssigkeitsaufträge und umgekehrt.

## Wann der Zug abfährt: Inaktivität

Normalerweise fährt der Zug beim Anbieter, wenn alles geladen ist, und beim Abnehmer, wenn er leer
ist. Damit er nicht ewig wartet (Kiste leer, Zielkiste voll), gibt es die **Inaktivität** – Sekunden
ohne Änderung an der Ladung, wie die Wartebedingung im Spiel:

| Einstellung | Standard | Wirkung |
|---|---|---|
| Inaktivität beim Laden (s) | 30 | beim Anbieter; 0 = keine Bedingung |
| Inaktivität beim Entladen (s) | 30 | beim Abnehmer; 0 = keine Bedingung |
| Fracht und/oder Inaktivität | oder | wie beides verknüpft wird |

- **Fracht oder Inaktivität** (Standard): Der Zug fährt auch, sobald sich so lange nichts getan hat
  – mit dem, was er hat.
  - Beim Anbieter wird die Lieferung auf das tatsächlich Geladene **gekürzt**; der Abnehmer bestellt
    den Rest neu. Hat der Zug gar nichts geladen, wird die Lieferung abgebrochen und er fährt zurück
    ins Depot.
  - Beim Abnehmer fährt er nach Ablauf weiter; was übrig ist, bringt er zum
    [Cleanup](Tanken-Cleanup-und-Depots).
- **Fracht und Inaktivität:** Der Zug fährt erst, wenn er voll bzw. leer ist **und** sich so lange
  nichts mehr getan hat.

> [!TIP]
> Die drei Werte lassen sich auch im UTL-Manager, Reiter „Einstellungen“, ändern – mit Teams je Team,
> siehe [Einstellungen](Einstellungen).

## Direkt der nächste Auftrag

Nach dem Entladen (und nach Tankstelle oder Cleanup) übernimmt ein Zug sofort eine passende
Lieferung in seiner Nähe, statt erst leer ins Depot zu fahren. Das spart Leerfahrten. Abschaltbar
mit der Map-Einstellung „Direkt der nächste Auftrag“.

## Nachladen (Standard aus)

Wächst der Bedarf eines Abnehmers, während ein Zug für ihn noch **zum Anbieter fährt oder dort
lädt**, kommt die zusätzliche Menge auf die **laufende Ladeliste** statt in eine zweite Fahrt.

Bedingungen: derselbe Anbieter hat die Ware noch frei, im Zug ist Platz, und die Menge lohnt sich
(Bedarfs-Schwelle des Abnehmers – oder der Zug wird damit voll). Items dürfen dazukommen, bei
Flüssigkeiten nur dieselbe Sorte.

Das spart Züge, hält den Zug aber länger am Anbieter – deshalb ist es **von Haus aus aus**.
Einschalten in den Map-Einstellungen oder im UTL-Manager unter „Einstellungen“: *Nachladen, während
der Zug lädt*. Zum Anschauen: Szenario „UTL-Nachladen“.

> [!NOTE]
> Nachladen **vergrößert** eine Ladeliste nur. Sinkt der Bedarf, während der Zug unterwegs ist,
> bringt er trotzdem die bestellte Menge. Passt beim Abnehmer nicht alles hinein, fährt der Rest nach
> der Entlade-Inaktivität zum Cleanup.

## Zweiter Anbieter (Standard aus)

> [!NOTE]
> Neu in 0.0.10.

Hat der beste Anbieter **nicht genug** für den Bedarf, holt der Zug den Rest bei einem **zweiten
Anbieter** im selben Netz: eine Fahrt mit zwei Ladehalten statt zwei Fahrten. Am ersten Halt lädt er
dessen Anteil, am zweiten bis zur ganzen Menge.

Bedingungen:
- Der zweite Anbieter steht auf **derselben Oberfläche** (nicht hinter einem
  [Weltraumaufzug](Weltraumaufzug)); höchstens **zwei** Anbieter.
- Der **Umweg** über ihn ist höchstens so groß, wie die Map-Einstellung *Zweiter Anbieter: höchster
  Umweg* erlaubt (Standard 50 % der direkten Strecke, Luftlinie). Liegt er weiter ab, fährt lieber
  ein zweiter Zug.
- Der Zug passt zu beiden Anbietern (Zuglänge) und erreicht vom ersten den zweiten und von dort den
  Abnehmer. Sonst bleibt es bei einem Anbieter.

Lädt der erste Anbieter weniger als geplant (Inaktivität), wartet der Zug am zweiten nur noch auf
das, was dort für ihn reserviert ist. Nachladen und „direkt der nächste Auftrag“ gibt es für solche
Fahrten nicht.

Einschalten in den Map-Einstellungen oder im UTL-Manager unter „Einstellungen“: *Zweiter Anbieter*.

## Zuglimit und „max. Züge“

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-trains.png" width="40" height="40" alt="">

- Das **Zuglimit** der Haltestelle (Vanilla) wird beachtet.
- **„Max. Züge“** im Reiter „Werte“ begrenzt zusätzlich, wie viele Züge gleichzeitig zu dieser
  Station unterwegs sein dürfen.
- Auch Züge, die per Wegpunkt zu Depot, Tankstelle oder Cleanup fahren, zählen gegen das Zuglimit
  der Ziel-Haltestelle.

## Wann eine Lieferung abgebrochen wird

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-verlauf.jpg" width="760" alt="Manager, Reiter Verlauf">

| Grund | Was passiert |
|---|---|
| Station abgerissen oder ohne Haltestelle | Lieferung weg; ein Zug mit Ladung fährt zum Cleanup. |
| Zug auf Handsteuerung gestellt | Lieferung weg; der Zug gehört wieder dir. |
| Zug umgebaut (Wagen an- oder abgekoppelt) | Lieferung weg. |
| Beim Anbieter nichts geladen (Inaktivität) | Lieferung weg, Zug zurück ins Depot. |

Abgebrochene Lieferungen stehen rot mit Grund im Reiter „Verlauf“ des
[UTL-Managers](UTL-Manager-und-Warnungen) und als Warnung.
