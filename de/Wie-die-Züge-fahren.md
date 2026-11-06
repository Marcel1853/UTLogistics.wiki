🇬🇧 [English version](How-trains-run)

# Wie die Züge fahren

## Dein Fahrplan bleibt deiner

> [!NOTE]
> UTL überschreibt keinen Fahrplan. Bekommt ein Zug einen Auftrag, fügt UTL Anbieter und Abnehmer als
> vorübergehende Halte in seinen Fahrplan ein. Nach der Abfahrt verschwinden sie von selbst. Zuggruppen
> und Interrupts funktionieren weiter; die vorübergehenden Halte gelten nur für diesen einen Zug, auch in
> einer Gruppe.

UTL setzt außerdem vor jede Haltestelle einen Schienen-Wegpunkt. So fährt der Zug genau die richtige
Haltestelle an, auch wenn mehrere gleich heißen. Du kannst also viele Bahnhöfe „Eisen“ nennen.

## Ablauf einer Lieferung

1. **Bedarf:** Einem Abnehmer fehlt mindestens seine Bedarfs-Schwelle (siehe
   [Stationen und Rollen](Stationen-und-Rollen)). Warten mehrere, kommt der mit der höchsten
   Bedarfs-Priorität zuerst dran, bei Gleichstand der, der am längsten wartet.
2. **Anbieter:** Aus den Anbietern im selben Netz (oder Stern) nimmt UTL den mit der höchsten
   Angebots-Priorität. Bei Gleichstand den mit mehr Ware, dann den näheren.
3. **Zug:** Aus den freien Zügen einen, der möglichst viel auf einmal schafft und in der Nähe ist. Züge,
   deren Länge nicht zu Anbieter oder Abnehmer passt, fallen raus. Ob es wirklich einen Weg gibt, fragt
   UTL die Wegsuche des Spiels.
4. **Reservieren:** Die Menge wird beim Anbieter reserviert und beim Abnehmer als „unterwegs“ gezählt.
   So fährt für denselben Bedarf kein zweiter Zug.
5. **Laden:** Der Zug wartet beim Anbieter, bis jede bestellte Ware drin ist.
6. **Entladen:** Beim Abnehmer wartet er, bis er leer ist.
7. **Danach:** gleich zum nächsten Auftrag, zur Tankstelle, zum Cleanup oder zurück ins Depot.

UTL schickt je Durchlauf nur wenige neue Züge los (Map-Einstellung „Neue Lieferungen pro Durchlauf“,
Standard 2, ein Durchlauf alle 3 Takte). So verteilt sich die Arbeit. Bei vielen offenen Anfragen kann es
ein paar Sekunden dauern, bis alle Züge unterwegs sind.

## Mehrere Waren und Flüssigkeiten

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/welt-werkstatt.jpg" width="760" alt="Abnehmer, der zwei Waren in einer Fahrt bekommt">

- **Mehrere Waren je Zug:** Hat derselbe Anbieter noch andere Waren, die derselbe Abnehmer braucht,
  lädt der Zug sie mit, solange Platz ist.
- **Flüssigkeiten:** Züge mit Tankwagen liefern Flüssigkeiten, eine Sorte je Lieferung. Güterzüge
  bekommen keine Flüssigkeitsaufträge und umgekehrt.

## Wann der Zug abfährt: Inaktivität

Normalerweise fährt der Zug beim Anbieter ab, wenn alles geladen ist, und beim Abnehmer, wenn er leer
ist. Damit er nicht ewig wartet, wenn eine Kiste leer oder das Ziel voll ist, gibt es die Inaktivität:
Sekunden ohne Änderung an der Ladung, wie bei der Wartebedingung im Spiel.

| Einstellung | Standard | Was sie macht |
|---|---|---|
| Inaktivität beim Laden (s) | 30 | beim Anbieter; 0 = keine Bedingung |
| Inaktivität beim Entladen (s) | 30 | beim Abnehmer; 0 = keine Bedingung |
| Fracht und/oder Inaktivität | oder | wie beides verknüpft wird |

- **Fracht oder Inaktivität** (Standard): Der Zug fährt auch, wenn sich so lange nichts getan hat, mit
  dem, was er hat.
  - Beim Anbieter wird die Lieferung auf das gekürzt, was wirklich geladen ist, und der Abnehmer bestellt
    den Rest neu. Hat der Zug gar nichts geladen, wird die Lieferung abgebrochen und er fährt zurück ins
    Depot.
  - Beim Abnehmer fährt er einfach weiter. Was übrig ist, bringt er zum
    [Cleanup](Tanken-Cleanup-und-Depots).
- **Fracht und Inaktivität:** Der Zug fährt erst, wenn er voll (oder leer) ist und sich so lange nichts
  mehr getan hat.

> [!TIP]
> Die drei Werte kannst du auch im UTL-Manager im Reiter „Einstellungen“ ändern. Mit Teams hat jedes Team
> seine eigenen, siehe [Einstellungen](Einstellungen).

## Direkt der nächste Auftrag

Nach dem Entladen, und auch nach Tankstelle oder Cleanup, nimmt ein Zug eine passende Lieferung in der
Nähe, statt erst leer ins Depot zu fahren. Das spart Leerfahrten. Abschalten geht mit der Map-Einstellung
„Direkt der nächste Auftrag“.

## Nachladen (Standard aus)

Braucht ein Abnehmer mehr, während sein Zug noch zum Anbieter fährt oder dort lädt, kommt die zusätzliche
Menge auf die Ladeliste dieses Zugs, statt dass eine zweite Fahrt startet.

Das passiert nur, wenn derselbe Anbieter die Ware noch hat, im Zug Platz ist und die Menge sich lohnt
(mindestens die Bedarfs-Schwelle des Abnehmers, oder der Zug wird damit voll). Gegenstände dürfen immer
dazukommen, Flüssigkeiten nur von derselben Sorte.

Das spart Züge, hält den Zug aber länger am Anbieter fest, deshalb ist es standardmäßig aus. Einschalten
in den Map-Einstellungen oder im UTL-Manager unter „Einstellungen“: *Nachladen, während der Zug lädt*. Das
Szenario „UTL-Nachladen“ zeigt es.

> [!NOTE]
> Nachladen macht eine Ladeliste nur größer. Sinkt der Bedarf, während der Zug unterwegs ist, bringt er
> trotzdem die bestellte Menge. Was beim Abnehmer nicht reinpasst, fährt nach der Entlade-Inaktivität zum
> Cleanup.

## Zweiter Anbieter (Standard aus)

Hat der beste Anbieter nicht genug, holt der Zug den Rest bei einem zweiten Anbieter im selben Netz: eine
Fahrt mit zwei Ladehalten statt zwei Fahrten. Am ersten Halt lädt er dessen Anteil, am zweiten füllt er
bis zur ganzen Menge auf.

Bedingungen:
- Der zweite Anbieter ist auf derselben Oberfläche (nicht auf der anderen Seite eines
  [Weltraumaufzugs](Weltraumaufzug)). Mehr als zwei Anbieter gibt es nie.
- Der Umweg ist höchstens so lang, wie die Map-Einstellung *Zweiter Anbieter: höchster Umweg* erlaubt
  (Standard 50 % der direkten Strecke, Luftlinie). Liegt er weiter weg, fährt lieber ein zweiter Zug.
- Der Zug passt zu beiden Anbietern (Zuglänge) und kommt vom ersten zum zweiten und weiter zum Abnehmer.
  Sonst bleibt es bei einem Anbieter.

Lädt der erste Anbieter weniger als geplant (Inaktivität), wartet der Zug beim zweiten nur auf das, was
dort für ihn reserviert ist. Nachladen und „direkt der nächste Auftrag“ gibt es bei solchen Fahrten nicht.

Einschalten in den Map-Einstellungen oder im UTL-Manager unter „Einstellungen“: *Zweiter Anbieter*.

## Zuglimit und „max. Züge“

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-max-trains.png" width="40" height="40" alt="">

- UTL hält sich an das Vanilla-Zuglimit der Haltestelle.
- „Max. Züge“ im Reiter „Werte“ begrenzt zusätzlich, wie viele Züge gleichzeitig zur Station unterwegs
  sein dürfen.
- Züge, die UTL per Wegpunkt zu Depot, Tankstelle oder Cleanup schickt, zählen auch beim Zuglimit dieser
  Haltestelle mit.

## Wann eine Lieferung abgebrochen wird

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-verlauf.jpg" width="760" alt="Manager, Reiter Verlauf">

| Grund | Was passiert |
|---|---|
| Station abgerissen oder ohne Haltestelle | Die Lieferung fällt weg; ein Zug mit Ladung fährt zum Cleanup. |
| Zug auf Handsteuerung gestellt | Die Lieferung fällt weg, und der Zug gehört wieder dir. |
| Zug umgebaut (Wagen an- oder abgekoppelt) | Die Lieferung fällt weg. |
| Beim Anbieter nichts geladen (Inaktivität) | Die Lieferung fällt weg, und der Zug fährt zurück ins Depot. |

Abgebrochene Lieferungen stehen rot mit dem Grund im Reiter „Verlauf“ des
[UTL-Managers](UTL-Manager-und-Warnungen) und kommen als Warnung.
