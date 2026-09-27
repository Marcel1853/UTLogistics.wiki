🇬🇧 [English version](Quick-start)

# Schnellstart

In fünf Schritten zum ersten automatischen Zug. Danach lohnt ein Blick auf
[Stationen und Rollen](Stationen-und-Rollen) und [Netzwerke](Netzwerke).

## Was du brauchst

- Factorio **2.1** und die Mod [flib](https://mods.factorio.com/mod/flib). Space Age ist nicht
  nötig, wird aber unterstützt.
- Die Forschung **„Unified Train Logistics“**. Sie kommt nach „Automatisierter Schienenverkehr“ und
  „Schaltungsnetze“ und schaltet die **UTL-Haltestelle** und den **UTL-Stations-Combinator** frei.
- Mindestens einen Zug, eine Kiste mit Ware und eine Kiste, in die geliefert werden soll.

> [!NOTE]
> Die Ausbaustufen **„UTL: Ladesteuerung“** (Wagenfilter, Auftrags-Ausgabe) und **„UTL: Netzverbund
> I–III“** brauchst du für den Anfang nicht. Mit der Map-Einstellung „UTL-Funktionen brauchen
> Forschung“ = aus ist alles sofort frei, siehe [Einstellungen](Einstellungen).

## 1. Depot bauen

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-stop.png" width="48" height="48" alt="">

Setze eine **UTL-Haltestelle** an ein Gleis, auf dem Züge warten können. Anklicken, im UTL-Fenster
links neben dem Haltestellenfenster die Rolle **Depot** wählen. Der Name ist egal, zum Beispiel
„Depot“.

## 2. Zug vorbereiten

- Der Zug bekommt einen Fahrplan mit **nur dem Depot-Halt**. Die Wartebedingung ist egal, zum
  Beispiel „Inaktivität 5 s“.
- Der Zug steht auf **Automatik** und ist **leer**. Ein Zug mit Ladung wird erst zu einem Cleanup
  geschickt (siehe [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots)).
- Sobald der Zug am Depot hält, gilt er als **frei** und wartet auf Aufträge.

> [!TIP]
> Mehrere Züge? Einfach weitere Züge mit demselben Fahrplan (nur „Depot“) ins Depot stellen. Mehrere
> Depot-Gleise dürfen gleich heißen – jedes braucht aber die Rolle Depot.

UTL überschreibt deinen Fahrplan nicht. Anbieter und Abnehmer werden später als **temporäre Halte**
eingefügt und verschwinden nach der Abfahrt wieder.

## 3. Anbieter bauen

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-anbieter.jpg" alt="Stationsfenster eines Anbieters">

- UTL-Haltestelle setzen, Rolle **Anbieter** anhaken.
- Eine Kiste mit der Ware per **rotem oder grünem Kabel an die Haltestelle** anschließen.
- Greifarme von der Kiste in den Wagen stellen – sie beladen den Zug, wenn er da ist.

Was in der Kiste liegt, bietet die Station an, sobald die Menge die **Angebots-Schwelle** erreicht
(Standard 1000, einstellbar im Reiter „Werte“).

## 4. Abnehmer bauen

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-abnehmer.jpg" alt="Abnehmer mit Anforderung">

- UTL-Haltestelle setzen, Rolle **Abnehmer** anhaken.
- Im Fenster unter **Anforderungen** einen Slot anklicken, die Ware wählen und die Menge eintragen,
  zum Beispiel 8000 Eisenplatten.
- Die Zielkiste per Kabel an die Haltestelle anschließen, damit UTL sieht, was schon da ist.
- Greifarme vom Wagen in die Kiste stellen – sie entladen den Zug.

> [!IMPORTANT]
> Die Menge ist ein **Zielbestand**, keine Bestellung: Geliefert wird nur, was bis dahin fehlt. Mehr
> dazu unter [Stationen und Rollen](Stationen-und-Rollen#anforderungen-zielbestand-keine-bestellung).

## 5. Zuschauen

Sobald beim Abnehmer genug fehlt (die **Bedarfs-Schwelle**, Standard 1000), fährt ein freier Zug
los: vom Depot zum Anbieter, lädt, bringt die Ware zum Abnehmer, entlädt und fährt zurück ins Depot
– oder gleich zum nächsten Auftrag.

Im Stationsfenster zeigt der Abschnitt **„Aktuell“**, was die Station anbietet (grün) oder braucht
(rot), und **„Unterwegs“**, was gerade auf dem Weg ist. Den Überblick über alles bekommst du im
[UTL-Manager](UTL-Manager-und-Warnungen) (Strg + Umschalt + U).

## Nächste Schritte

- **Einstellungen kopieren:** Shift + Rechtsklick auf eine fertige Station, Shift + Linksklick auf
  eine andere. Blaupausen und Strg + C / Strg + V nehmen die UTL-Einstellungen ebenfalls mit.
- **Bestehende Bahnhöfe weiterverwenden:** mit dem UTL-Stations-Combinator statt der UTL-Haltestelle,
  siehe [Stationen und Rollen](Stationen-und-Rollen).
- **Tanken und Restladung:** eine Tankstelle und ein Cleanup dazubauen, siehe
  [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots).
- **Getrennte Systeme:** Netzwerknamen vergeben, siehe [Netzwerke](Netzwerke).
- **Ausprobieren ohne Bauen:** die fertigen [Szenarien](Szenarien-und-Tipps) und die Tipps & Tricks im
  Spiel.

> [!IMPORTANT]
> **Stand der Tests.** UTL läuft durch einen automatischen Selbsttest und einen headless-Lasttest
> mit 384 Zügen; Updates werden mit einem Spielstand der Vorversion geprüft. Im echten Spiel ist UTL
> bisher in kleinen Netzen gelaufen. Vor dem Einsatz in einem gewachsenen Spielstand bitte sichern
> und Probleme in der [Diskussion](https://mods.factorio.com/mod/UTLogistics/discussion) melden.
