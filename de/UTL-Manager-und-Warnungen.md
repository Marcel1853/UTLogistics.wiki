🇬🇧 [English version](UTL-Manager-and-alerts)

# UTL-Manager und Warnungen

## Den Manager öffnen

- **Lok-Knopf** in der Shortcut-Leiste,
- oder **Strg + Umschalt + U**,
- oder **Strg + Alt + U** (unter Linux fängt IBus Strg + Umschalt + U manchmal ab).

> [!TIP]
> Die Tasten lassen sich unter Einstellungen → Steuerung ändern.

## Die Reiter

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-depots.jpg" width="760" alt="Manager, Reiter Depots">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-stationen.jpg" width="760" alt="Manager, Reiter Stationen">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-inventar.jpg" width="760" alt="Manager, Reiter Inventar mit angeklickter Ware">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-statistik.jpg" width="760" alt="Manager, Reiter Statistik">

| Reiter | Was er zeigt |
|---|---|
| **Depots** | alle Depots mit freien/gesamten Zügen; je Zug die Zusammensetzung (z. B. `<LCCL>` = Lok, zwei Wagen, Lok), den Zustand und die Ladung |
| **Stationen** | je Station Rolle, Angebot (grün) / Bedarf (rot), Unterwegs (blau = kommt, gelb = wird abgeholt) und Anzahl Züge |
| **Netzwerke** | alle Netzwerke der Karte mit Stationszahl, freien Zügen und laufenden Lieferungen; rechts die Partner des gewählten Netzes (hinzufügen, lösen) und die Stationen des Sterns |
| **Inventar** | alles, was im Netz angeboten, angefordert und unterwegs ist; ein Klick auf eine Ware zeigt die Stationen und Züge dazu |
| **Verlauf** | die letzten 100 Lieferungen mit Laufzeit; abgebrochene stehen rot mit Grund |
| **Statistik** | Durchsatz je Ware (geliefert in den letzten 10 Minuten und der letzten Stunde) und je Zug die Lieferungen und die Auslastung (Anteil der Zeit mit Auftrag); „Statistik zurücksetzen“ fängt neu an |
| **Alarme** | die letzten 100 Warnungen zum Nachlesen, gleiche zusammengefasst („×3“); „Zeigen“ springt zur Stelle – auch für Warnungen, die du als Factorio-Alarm ausgeschaltet hast |
| **Einstellungen** | die Lade-Werte (Inaktivität, Verknüpfung, Nachladen); Admins sehen darunter alle Kartenwerte, siehe [Einstellungen](Einstellungen) |

**Bedienung:**

- Die **Lupe** sucht nach Stationsnamen.
- Der **Waren-Knopf** links neben der Lupe filtert nach einer Ware (Gegenstand oder Flüssigkeit, jede Qualität): Stationen, Depot-Züge, Inventar, Verlauf und Statistik zeigen dann nur noch, was mit dieser Ware zu tun hat. Rechtsklick auf den Knopf leert den Filter. Er gilt zusammen mit Suche und Planeten-Auswahl.
- Ein Klick auf einen **Stationsnamen** zeigt die Station auf der Karte.
- Ein Klick auf einen **Zug** verfolgt ihn.
- Die **Nadel** oben rechts heftet den Manager an: Er bleibt offen, auch wenn du ein anderes Fenster öffnest.
- Lange Listen werden ab 200 Zeilen **geblättert** (Knöpfe unter der Liste).
- Das Netzwerk steht in eckigen Klammern hinter dem Stationsnamen, sobald es nicht `default` ist.

![Waren-Filter auf Kupferplatte: Der Reiter Stationen zeigt nur die zwei Stationen mit Kupferplatten](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-manager-ware-filter.png)

![Waren-Filter auf Kupferplatte: Das Inventar zeigt nur diese Ware, die Details sind gleich offen](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-manager-ware-filter-inventory.png)

### Zustände eines Zugs

| Anzeige | Bedeutung |
|---|---|
| Wartet im Depot | frei, wartet auf einen Auftrag |
| Fährt zu: … / Lädt bei: … | unterwegs zum Anbieter bzw. lädt dort |
| Liefert an: … / Entlädt bei: … | unterwegs zum Abnehmer bzw. entlädt dort |
| Fährt tanken | auf dem Weg zur Tankstelle |
| Fährt zum Cleanup (Restladung) | hat noch Ladung |
| Fährt zu passendem Depot | Depot passte nicht (Länge, fehlende Rolle) |
| Fährt zurück ins Depot | Auftrag erledigt |
| Handsteuerung | du fährst selbst |
| Kein Weg! | die Pfadsuche findet keine Strecke |
| Steckt seit … min fest, Ziel: … | Lieferzug steht zu lange ohne Fortschritt (siehe Warnungen) |

### Mehrere Planeten (nur Space Age)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-vulcanus.jpg" width="760" alt="Manager auf Vulcanus: zeigt nur diesen Planeten">

Eine Auswahl neben der Lupe legt fest, was angezeigt wird:

- **Automatisch** (Standard): der Planet, auf dem du bist oder den du dir ansiehst – leer, solange
  dort keine UTL-Station steht,
- **Alle Planeten**,
- oder ein bestimmter Planet (auch Planeten anderer Mods).

Gleichnamige Depots auf verschiedenen Planeten bleiben getrennt, das Inventar zählt nur den gewählten
Planeten. Ohne Space Age ist die Auswahl ausgeblendet.

### Teams

Mit mehreren Teams sieht jedes Team im Manager nur sich selbst, siehe
[Teams und Oberflächen](Teams-und-Oberflächen).

## Warnungen

UTL meldet Probleme als normale Factorio-Warnungen (rechts unten; anklicken zeigt die Stelle). Es gibt
drei Gruppen:

| Gruppe | Wann |
|---|---|
| **Kein passender Zug** | Anfragen warten seit **5 Minuten** (Map-Einstellung) auf einen Zug. Fehlen freie Züge, gibt es **eine Sammelwarnung je Netzwerk** („37 Anfragen warten …“); passt kein freier Zug (Länge oder Laderaum), warnt die einzelne Station. Solange ein Zug mit der Ware unterwegs ist, gilt die Anfrage als bedient. |
| **Restladung und Fehlmenge** | Zug mit Restladung im Depot, beim Abnehmer nicht leer geworden, beim Anbieter weniger geladen als bestellt. |
| **Zugprobleme** | Lieferzug findet keinen Weg, kein freies Depot gefunden, Tanken fehlgeschlagen, Lieferung abgebrochen, Zug steckt fest. |

- Jede Gruppe lässt sich **pro Spieler** abschalten: **Einstellungen → Mod-Einstellungen → Spieler**.
- Dieselbe Warnung kommt höchstens alle 10 Sekunden.
- Im Reiter **Alarme** des Managers bleiben die letzten 100 zum Nachlesen, auch ausgeschaltete.

### Was die Warnungen bedeuten

| Warnung | Was tun |
|---|---|
| „Netzwerk „…“: … Anfragen warten seit über … Minuten auf einen freien Zug“ | mehr Züge ins Depot dieses Netzes stellen, oder Depot im richtigen Netzwerk? |
| „… von … nach … – freie Züge im Netzwerk „…“ passen nicht“ | Zuglänge an Anbieter/Abnehmer prüfen, oder Güter- statt Flüssigkeitszug nötig |
| „… hat bei … nur … von … geladen“ | Anbieter hatte weniger in der Kiste, als angeboten war (Inaktivität lief ab) |
| „… ist bei … nicht leer geworden“ | Zielkiste voll; der Zug fährt zum Cleanup |
| „… findet keinen Weg nach …“ | Gleise, Signale, Fahrtrichtung der Haltestelle prüfen |
| „… steckt seit … Minuten fest (Ziel: …)“ | Der Lieferzug wartet an einem Signal, findet keinen Weg oder das Ziel ist voll – Signale, Gleise und Stau prüfen. UTL bricht nichts ab. Zeit einstellbar (Map-Einstellung, Standard 5 Minuten, 0 = aus). |
| „… konnte nicht volltanken“ | Tankstelle leer? |
| „… hat Restladung …, aber kein passendes Cleanup“ | ein Cleanup für diese Ware bauen oder freimachen |

## Der Befehl /utl-status

`/utl-status` in der Konsole zeigt die Version, den Takt, Stationen, Züge im Depot und laufende
Lieferungen – schnell, um zu sehen, ob UTL arbeitet. „schläft (keine Arbeit)“ heißt: Es gibt noch
keine Stationen und keine Lieferungen.
