🇬🇧 [English version](Scenarios-and-tips)

# Szenarien und Tipps

## Szenarien

Du findest sie unter Neues Spiel → Szenarien. Alles ist erforscht und der Cheat-Modus ist an, du kannst
also einfach zuschauen und ausprobieren. Anzeigefelder neben den Bahnhöfen erklären in deiner
Spielsprache, was passiert. Alle Szenarien laufen ohne Space Age, nur der Planeten-Test braucht es.

Die Szenarien sind Übungs- und Prüfkarten, keine Spielinhalte. Werden es zu viele, fliegen ältere raus;
es bleiben die, die eine Funktion zeigen oder prüfen.

### UTL-Beispiele (gemischter Anbieter)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/welt-mischlager.jpg" width="700" alt="UTL-Beispiele: Mischlager">

Ein kleines Netz auf einem Rundkurs mit Ausbuchtungen und zwei Zügen:

- Ein Mischlager hat Eisenplatten, Kupferplatten und Zahnräder in drei Kisten mit drei Greifarmen. Die
  Auftrags-Ausgabe schaltet immer nur den Greifarm ein, dessen Ware bestellt ist.
- Eine Werkstatt braucht Eisen und Kupfer und bekommt beides in einer Fahrt.
- Ein Tanklager mit zwei Tanks: Öl und Wasser haben eigene Abnehmer, und die Auftrags-Ausgabe schaltet
  die Pumpen.
- Zwei Depots, eine Tankstelle und ein Cleanup.
- Am Start ein Netz-Kombinator im Modus Züge mit einer Lampe, die leuchtet, solange ein Zug einen
  Auftrag fährt.

### UTL-Netzverbund (2 × 2 City Blocks)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/szenario-netzverbund.jpg" width="700" alt="UTL-Netzverbund">

Vier Netze, jedes in seinem Teil der Karte:

- `Eisen` (in der Mitte) ist das Zentrum eines Sterns, mit Depot (4 Züge), Tankstelle und Cleanup.
- `Kupfer` ist Partner ohne eigene Züge. Die Eisen-Züge fahren seine Aufträge.
- `Kohle` ist Partner mit eigenem Depot (2 Züge). Seine Züge helfen Eisen, aber nie Kupfer, weil Partner
  sich nicht untereinander helfen.
- `Stein` ist mit nichts verbunden.

Lös im UTL-Manager im Reiter Netzwerke eine Verbindung oder nimm `Stein` dazu und schau im Verlauf, wer
wohin fährt.

### UTL-Teams (vier Teams, je 2 × 2 City Blocks)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/szenario-teams.jpg" width="700" alt="UTL-Teams">

Vier Teams, Standard, Rot, Blau und Grün, jedes mit eigenem Raster. Die Raster sind getrennt, kein Gleis
verbindet sie. Alle benutzen dieselben Stationsnamen und denselben Netznamen `Eisen`, und genau da
könnten Züge zum falschen Team fahren. Mit `/utl-team rot` (oder `blau`, `gruen`, `standard`) wechselst
du das Team, auch allein. Im UTL-Manager sieht jedes Team nur sich selbst.

### UTL-Nachladen (zum Anschauen)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/szenario-nachladen.jpg" width="700" alt="UTL-Nachladen mit Erklärfenster">

Zeigt, was Nachladen bringt. Ein Zug fährt los, um 1000 Eisen zu holen, und unterwegs steigt der Bedarf
auf 3000. Mit Nachladen kommt der Rest auf die Ladeliste desselben Zugs; ohne braucht er eine zweite
Fahrt. Die Runden wechseln sich ab, per Knopf geht auch „immer an“ oder „immer aus“. Ein Fenster erklärt
jeden Schritt, und eine Kamera folgt dem Zug. Über dem Zug steht seine Ladeliste, über dem Abnehmer sein
Bedarf, und ein Zähler vergleicht die Fahrten.

### UTL-Aktiver-Anbieter (zum Anschauen)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/szenario-aktiver-anbieter.jpg" width="700" alt="UTL-Aktiver-Anbieter mit Erklärfenster">

Zeigt die Rolle Aktiver Anbieter. Der Anbieter bekommt 6000 Eisen und wird geleert, obwohl keiner alles
anfordert. Zuerst bekommt der Abnehmer seine 1000, dann füllt sich das Lager bis Höchst (1000 → 2000,
obwohl es schon über Mindest liegt), und der Rest geht ins Cleanup. Ein Fenster erklärt jeden Schritt,
und über den Bahnhöfen steht, was gerade in ihren Kisten liegt. Nach 20 Sekunden kommt die nächste Runde.

### UTL-Lager (zum Anschauen)

Ein Rundkurs mit zwei Zügen zeigt diese Funktionen nebeneinander. Ein Fenster erklärt jeden Teil; ein
Knopf springt zum nächsten, und eine Kamera folgt dem Zug, um den es geht:

- ein Lager mit Lade- und Entlade-Greifarmen an der Auftrags-Ausgabe,
- Annehmen und Abgeben am selben Bahnhof,
- ein Cleanup, das zurückgibt,
- vier kleine Beispiel-Strecken unter dem Rundkurs: zwei Lager, ein Lager mit Restladung, die drei
  Cleanup-Stufen nebeneinander und ein Lager mit zwei Waren in einer Fahrt.

Siehe [Lager](Lager) und [Cleanup gibt zurück](Tanken-Cleanup-und-Depots#cleanup-gibt-zurück).

### UTL-Planeten-Test (Space Age)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/vulcanus.jpg" width="700" alt="UTL-Planeten-Test auf Vulcanus">

Das Netz aus „UTL-Netzverbund“ auf Nauvis, Vulcanus und Gleba, überall mit gleichen Namen, zum
Ausprobieren der Planeten-Auswahl im UTL-Manager. Braucht Space Age; ohne baut das Szenario nichts und
sagt dir das.

### UTL-Lasttest (384 Züge)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/szenario-lasttest.jpg" width="700" alt="UTL-Lasttest">

Ein fertiges City-Block-Gitter, 12 × 12, mit 4 Gleisen je Korridor und Kreuzungen mit Kettensignalen:

- 5 Depots mit 72 Zügen, dazu „Depot Flüssig“ mit 24 Tankzügen,
- 496 Bahnhöfe mit Platz für je 3 Züge, Anbieter und Abnehmer gemischt, Rohöl und Petroleumgas mit
  Pumpen und Tanks,
- 16 Tankstellen, 9 Cleanups (sie bieten ihren Inhalt wieder an) und 8 Lager, gleichmäßig über die Karte
  verteilt,
- drei Netze nach Spalten, West, Mitte und Ost, wobei Mitte mit beiden anderen verbunden ist; Nachladen
  ist an,
- je Ware zwei Abnehmer, die eine Weile voll bleiben: Stahlkisten mit Abfluss über ein SR-Latch (ein
  Entscheider mit Rückkopplung), sie fordern erst fast leer wieder an,
- einige Abnehmer nehmen nur Züge einer Länge (2, 3, 4 oder 5 Teile, steht im Namen) und haben nur so
  viele Wagenplätze,
- Signale: in jeden Knoten ein Kettensignal, hinaus ein normales, und Blöcke lang genug für eine Lok mit
  4 Wagen,
- jede vierte Station ist eine normale Haltestelle mit UTL-Stations-Kombinator,
- Karten-Markierungen (M) zeigen Lager, Cleanups, SR-Latch-Abnehmer und Bahnhöfe mit fester Zuglänge.

Das Gleisnetz gehört zur Karte, beim Start setzt UTL also nur Bahnhöfe und Züge, und das dauert ein paar
Sekunden. Weitere Mods braucht es nicht.

## Tipps & Tricks im Spiel

Im Menü Tipps & Tricks gibt es eine eigene Kategorie Unified Train Logistics mit 19 Einträgen in vier
Gruppen: Grundlagen, besondere Stationen, Netze und Manager. Jeder hat eine laufende Beispielszene,
manche mit geöffnetem UTL-Fenster:

| Eintrag | Szene |
|---|---|
| Unified Train Logistics | UTL-Haltestellen mit Anbieter, Abnehmer und Depot, echte Lieferungen |
| Neu in UTL | das Wichtigste der aktuellen Version (die Chat-Zeile nach einem Update führt hierher) |
| UTL-Haltestelle | dazu das Stationsfenster am Abnehmer |
| UTL-Stations-Kombinator | dieselbe Strecke mit normalen Haltestellen und Kombinatoren, Kabel sichtbar |
| Rollen | alle Rollen nebeneinander, auch das Lager |
| Anforderungen | Zielbestand, zwei Waren in einem Zug |
| Werte und Netzwerk | der Reiter „Werte“ am Anbieter |
| Einstellungen kopieren und Blaupausen | Umschalt-Klick überträgt die Einstellungen |
| Depots | ein Zug an einer gleichnamigen Haltestelle ohne Depot-Rolle fährt ins echte Depot |
| Tanken | ein Zug mit wenig Brennstoff tankt erst und liefert dann |
| Cleanup | ein Zug mit Restladung wird erst am Cleanup geleert |
| Cleanup gibt zurück | ein Zug lädt Eisen und Kupfer am Cleanup ab; eine Lieferung holt nur das Kupfer wieder ab |
| Lager (für Fortgeschrittene) | ein Lager (Mindest 200, Höchst 600) beliefert den Abnehmer daneben; den anderen beliefert der nähere Anbieter |
| Netzwerke | zwei getrennte Netze nebeneinander, mit Kamerafahrt |
| Netze verbinden | zwei Netze im Stationsfenster verbinden |
| Netz-Kombinator | Modus „Fehlmenge“: Kupfer bietet keiner an, also leuchtet die Lampe |
| Manager und Warnungen | der Manager, Reiter für Reiter |
| Manager: Netzwerke | eine neue Verbindung im Manager |
| Manager: Inventar | ein Klick auf eine Ware zeigt ihre Stationen und Züge |

## Tipps für das eigene Netz

- Leg Bahnhöfe auf Nebengleise, damit wartende Züge die Strecke nicht blockieren.
- Bau Warteplätze vor viel genutzte Bahnhöfe und stell „max. Züge“ passend ein.
- Vor jeden Abzweig ein Kettensignal, und hinter jeder Einmündung Platz für einen ganzen Zug.
- Halte die Depots in einem Abstellbahnhof zusammen, alle mit Rolle Depot und gleichem Namen.
- Gleich lange Züge machen vieles einfacher. Sonst stell an Stationen und Depots Zuglängen ein.
- Wähl die Zielbestände so, dass die Züge gut voll losfahren, und vermeide mit den Stack-Schwellen
  winzige Fahrten.
