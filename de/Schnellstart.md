🇬🇧 [English version](Quick-start)

# Schnellstart

In fünf Schritten zum ersten automatischen Zug. Danach geht es weiter mit
[Stationen und Rollen](Stationen-und-Rollen) und [Netzwerke](Netzwerke).

## Was du brauchst

- Factorio 2.1 und die Mod [flib](https://mods.factorio.com/mod/flib). Space Age geht, ist aber nicht nötig.
- Die Forschung „UTL: Stations-Kombinator“. Sie kommt nach „Automatisierter Schienenverkehr“ und
  „Schaltungsnetze“ und schaltet den UTL-Stations-Kombinator frei (75 rote und grüne Forschungspakete). Die
  UTL-Haltestelle kommt danach mit „Unified Train Logistics“, die auch blaue Forschung braucht (150 Pakete).
  Für den Start ohne Blau: normale Haltestelle mit einem Stations-Kombinator daneben.
- Einen Zug, eine Kiste mit Ware und eine Kiste, in die geliefert werden soll.

> [!TIP]
> Die UTL-Sachen findest du in der **Registerkarte „Züge“** im Crafting-Menü, zusammen mit Schienen, Signalen,
> Loks und Wagen (auch aus anderen Mods). Das Umsortieren lässt sich abschalten: Einstellungen →
> Mod-Einstellungen → Start → Registerkarte „Züge“ → Aus, siehe [Einstellungen](Einstellungen).

> [!NOTE]
> Die späteren Forschungen („UTL: Ladesteuerung“, „UTL: Netzverbund I–III“) brauchst du für den
> Anfang nicht. Schaltest du die Map-Einstellung „UTL-Funktionen brauchen Forschung“ aus, ist alles
> sofort frei, siehe [Einstellungen](Einstellungen).

## 1. Depot bauen

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-train-stop.png" width="48" height="48" alt="">

Setze eine **UTL-Haltestelle** an ein Gleis, auf dem Züge warten können. Öffne sie und wähle im
Stationsfenster die Rolle **Depot**. Der Name ist egal, zum Beispiel „Depot“.

## 2. Zug vorbereiten

- Gib dem Zug einen Fahrplan nur mit dem Depot-Halt. Die Wartebedingung ist egal, zum Beispiel
  „Inaktivität 5 s“.
- Stell ihn auf Automatik. Er muss leer sein; ein Zug mit Ladung fährt erst zu einem Cleanup (siehe
  [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots)).
- Sobald er am Depot hält, gilt er als frei und wartet auf Aufträge.

> [!TIP]
> Für mehr Züge stellst du einfach weitere Züge mit demselben Fahrplan ins Depot. Mehrere
> Depot-Gleise dürfen gleich heißen, jedes braucht aber die Rolle Depot.

UTL überschreibt deinen Fahrplan nicht. Anbieter und Abnehmer kommen später als vorübergehende Halte
dazu und verschwinden nach der Abfahrt wieder.

## 3. Anbieter bauen

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-anbieter.jpg" alt="Stationsfenster eines Anbieters">

- UTL-Haltestelle setzen, **Anbieter** anhaken.
- Die Kiste mit der Ware per rotem oder grünem Kabel an die Haltestelle anschließen.
- Greifarme zwischen Kiste und Wagen stellen. Sie beladen den Zug, wenn er da ist.

Was in der Kiste liegt, wird angeboten, sobald die Menge die Angebots-Schwelle erreicht (Standard 1000,
änderbar im Reiter „Werte“).

## 4. Abnehmer bauen

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/station-abnehmer.jpg" alt="Abnehmer mit Anforderung">

- UTL-Haltestelle setzen, **Abnehmer** anhaken.
- Unter „Anforderungen“ einen Slot anklicken, die Ware wählen und die Menge eintragen, zum Beispiel
  8000 Eisenplatten.
- Die Zielkiste per Kabel an die Haltestelle anschließen, damit UTL sieht, was schon da ist.
- Greifarme zwischen Wagen und Kiste stellen. Sie entladen den Zug.

> [!IMPORTANT]
> Die Menge ist der Bestand, den du haben willst, keine Bestellung. UTL liefert nur, was fehlt. Mehr
> dazu unter [Stationen und Rollen](Stationen-und-Rollen#anforderungen-zielbestand-keine-bestellung).

## 5. Zuschauen

Fehlt dem Abnehmer mindestens die Bedarfs-Schwelle (Standard 1000), fährt ein freier Zug los. Er fährt
vom Depot zum Anbieter, lädt, bringt die Ware zum Abnehmer, entlädt und fährt zurück ins Depot oder
gleich zum nächsten Auftrag.

Im Stationsfenster zeigt „Aktuell“, was die Station anbietet (grün) oder braucht (rot), und
„Unterwegs“, was gerade kommt. Den Überblick über alles hast du im
[UTL-Manager](UTL-Manager-und-Warnungen) (Strg + Umschalt + U).

## Nächste Schritte

- **Einstellungen kopieren:** Umschalt + Rechtsklick auf eine Station, dann Umschalt + Linksklick auf
  eine andere. Blaupausen und Strg + C / Strg + V behalten die UTL-Einstellungen auch.
- **Vorhandene Bahnhöfe nutzen:** einen UTL-Stations-Kombinator neben eine normale Haltestelle
  stellen, siehe [Stationen und Rollen](Stationen-und-Rollen).
- **Tanken und Restladung:** eine Tankstelle und ein Cleanup dazubauen, siehe
  [Tanken, Cleanup und Depots](Tanken-Cleanup-und-Depots).
- **Getrennte Systeme:** den Stationen Netzwerk-Namen geben, siehe [Netzwerke](Netzwerke).
- **Erst ausprobieren:** die [Szenarien](Szenarien-und-Tipps) und die Tipps & Tricks im Spiel.

> [!IMPORTANT]
> UTL hat einen automatischen Selbsttest und einen Lasttest mit 384 Zügen, und jedes Update wird mit
> einem Spielstand der Vorversion geprüft. Im echten Spiel lief es bisher in kleinen Netzen. Mach vor
> dem Einbau in einen großen Spielstand eine Sicherung und melde Probleme gern in der
> [Diskussion](https://mods.factorio.com/mod/UTLogistics/discussion).
