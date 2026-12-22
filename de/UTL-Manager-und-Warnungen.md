🇬🇧 [English version](UTL-Manager-and-alerts)

# UTL-Manager und Warnungen

## Den Manager öffnen

- mit dem Lok-Knopf in der Shortcut-Leiste,
- oder mit Strg + Umschalt + U,
- oder mit Strg + Alt + U (unter Linux fängt IBus Strg + Umschalt + U manchmal ab).

> [!TIP]
> Die Tasten kannst du unter Einstellungen → Steuerung ändern.

## Die Reiter

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-depots.jpg" width="760" alt="Manager, Reiter Depots">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-stationen.jpg" width="760" alt="Manager, Reiter Stationen">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-inventar.jpg" width="760" alt="Manager, Reiter Inventar mit angeklickter Ware">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-statistik.jpg" width="760" alt="Manager, Reiter Statistik">

| Reiter | Was er zeigt |
|---|---|
| **Depots** | alle Depots mit freien und gesamten Zügen; je Zug seine Zusammensetzung (z. B. `<LCCL>` = Lok, zwei Wagen, Lok), was er gerade macht und seine Ladung |
| **Stationen** | Knöpfe oben zeigen nur bestimmte Rollen (Anbieter, Abnehmer, Depot …); je Station die Rolle, was sie anbietet (grün) und anfordert (rot), was unterwegs ist (blau = kommt, gelb = wird abgeholt) und die Zahl der Züge |
| **Netzwerke** | alle Netze der Karte mit Stationszahl, freien Zügen und laufenden Lieferungen; rechts die Partner des gewählten Netzes (hinzufügen, lösen) und die Stationen seines Sterns |
| **Inventar** | alles, was im Netz angeboten, angefordert und unterwegs ist; Klick auf eine Ware zeigt ihre Stationen und Züge |
| **Verlauf** | die letzten 500 Lieferungen und wie lange sie gedauert haben, 100 je Seite; abgebrochene rot mit Grund. Blenden Filter oder Suche Einträge aus, steht das im Reiter („Filter aktiv“), und „Filter löschen“ entfernt beides |
| **Statistik** | Durchsatz je Ware (geliefert in den letzten 10 Minuten und der letzten Stunde) und je Zug die Lieferungen und die Auslastung (Anteil der Zeit mit Auftrag); „Statistik zurücksetzen“ fängt neu an |
| **Alarme** | die letzten 100 Warnungen, gleiche zusammengefasst („×3“); „Zeigen“ springt zur Stelle, auch bei Warnungen, die du als Factorio-Alarm ausgeschaltet hast |
| **Einstellungen** | die Lade-Werte (Inaktivität, Verknüpfung, Nachladen); Admins sehen darunter alle Kartenwerte, siehe [Einstellungen](Einstellungen) |
| **Rechte** | nur für Admins und Team-Leiter: die Team-Leiter, und welche Mitglieder pausieren, Netze verbinden oder Team-Werte ändern dürfen, siehe [unten](#rechte) |

So bedienst du ihn:

- Die Lupe sucht nach Stationsnamen.
- Der Filter-Knopf links neben der Lupe filtert nach einer Ware (Gegenstand oder Flüssigkeit, jede
  Qualität). Stationen, Depot-Züge, Inventar, Verlauf und Statistik zeigen dann nur noch, was mit dieser
  Ware zu tun hat. Rechtsklick auf den Knopf leert den Filter. Er gilt zusammen mit Suche und
  Planeten-Auswahl.
- Die Fenstergröße stellst du unter Einstellungen → Mod-Einstellungen → Spieler ein („UTL-Manager:
  Breite“ und „Höhe“). Passt das Fenster nicht auf den Bildschirm, wird es kleiner.
- Klick auf ein Waren-Symbol (Stationen, Depots, Verlauf, Statistik) filtert nach dieser Ware.
- Die Pipette (Q) auf einem Waren-Symbol gibt dir die Ware in die Hand. Klick damit auf den Filter-Knopf, und der
  Manager filtert danach. Hast du schon etwas in der Hand, legt Q es erst ab.
  Hast du die Ware nicht dabei, bekommst du wie sonst auch einen Geist in die Hand, bei Flüssigkeiten nur das
  Symbol – für Filter und Anforderungs-Slots reicht beides. Das geht auch im Stationsfenster
  und im Netz-Kombinator.
- Reiter, Filter und Suche bleiben beim Schließen gemerkt.
- Klick auf einen Stationsnamen zeigt die Station auf der Karte. Der Tooltip zeigt ihre Koordinaten, im Reiter
  Stationen stehen sie unter dem Namen.
- Im Reiter Netzwerke markiert ein Warnzeichen Netze ohne Depot, ohne Züge oder mit angeforderten Waren, die
  niemand anbietet; der Kasten oben rechts sagt, was fehlt (abschaltbar über „Hilfen anzeigen“).
- Im Reiter Alarme hilft **Fehler melden** beim Melden eines Fehlers, siehe [Häufige Fragen](Häufige-Fragen-und-Fehlersuche#fehler-melden).
- Klick auf einen Zug verfolgt ihn.
- Die Nadel oben rechts heftet den Manager an. Dann bleibt er offen, auch wenn du ein anderes Fenster
  öffnest.
- Lange Listen werden in Seiten zu 200 Zeilen geteilt (Verlauf: 100), mit Knöpfen unter der Liste.
- Ist das Netz einer Station nicht `default`, steht es in eckigen Klammern hinter dem Namen.

![Waren-Filter auf Kupferplatte: Der Reiter Stationen zeigt nur die zwei Stationen mit Kupferplatten](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-manager-ware-filter.png)

![Waren-Filter auf Kupferplatte: Das Inventar zeigt nur diese Ware, die Details sind gleich offen](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-manager-ware-filter-inventory.png)

![Pipette im Manager: Q auf die Eisenplatte beim Zug, dann Klick auf den Filter – nur dieser Zug bleibt in der Liste](https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/utl-pipette-filter.png)

### Zustände eines Zugs

| Anzeige | Was sie heißt |
|---|---|
| Wartet im Depot | frei, wartet auf einen Auftrag |
| Fährt zu: … / Lädt bei: … | unterwegs zum Anbieter oder lädt dort |
| Liefert an: … / Entlädt bei: … | unterwegs zum Abnehmer oder entlädt dort |
| Fährt tanken | auf dem Weg zur Tankstelle |
| Fährt zum Cleanup (Restladung) | hat noch Ladung |
| Fährt zu passendem Depot | das Depot passte nicht (Länge, fehlende Rolle) |
| Fährt zurück ins Depot | Auftrag erledigt |
| Handsteuerung | du fährst selbst |
| Kein Weg! | die Wegsuche findet keine Strecke |
| Steckt seit … min fest, Ziel: … | ein Lieferzug steht zu lange, ohne weiterzukommen (siehe Warnungen) |

### Mehrere Planeten (nur Space Age)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-vulcanus.jpg" width="760" alt="Manager auf Vulcanus: zeigt nur diesen Planeten">

Eine Auswahl neben der Lupe legt fest, was du siehst:

- **Automatisch** (Standard): der Planet, auf dem du bist oder den du dir ansiehst. Leer, solange dort
  keine UTL-Station steht.
- **Alle Planeten**.
- Oder ein bestimmter Planet, auch Planeten aus anderen Mods.

Gleichnamige Depots auf verschiedenen Planeten bleiben getrennt, und das Inventar zählt nur den gewählten
Planeten. Ohne Space Age ist die Auswahl ausgeblendet.

### Rechte

Admins und Team-Leiter („Verwalter“) dürfen alles. Alle anderen nutzen die normalen UTL-Funktionen, bis ein
Verwalter ihnen ein Recht gibt. Den Reiter **Rechte** sehen nur Verwalter:

- **Team-Leiter:** hier ernennen und entfernen (stand früher im Reiter Einstellungen). Leiter gibt es nur mit
  Teams; ohne Teams verwalten nur Admins.
- **Team** (nur Admins): auswählen, welches Team verwaltet wird.
- **Mitglieder:** links ein Mitglied wählen, rechts die Rechte setzen:

| Recht | Bedeutung |
|---|---|
| Netze pausieren | Netze pausieren und fortsetzen – alle Netze oder bestimmte |
| Alle Lieferungen pausieren | den Pause-Knopf in der Shortcut-Leiste für das ganze Team benutzen |
| Netze verbinden | Netze im Manager und im Stationsfenster verbinden und trennen – alle oder bestimmte |
| Team-Werte ändern | die Lade-Werte im Reiter Einstellungen ändern |

Rechte gehören zu einem Team: Sie verfallen, wenn ein Spieler das Team wechselt oder das Spiel verlässt.
Stationseinstellungen sind nicht betroffen; wer welches Fenster öffnen darf, regeln Factorios Berechtigungsgruppen.

### Teams

Mit mehreren Teams sieht jedes Team im Manager nur sich selbst, siehe
[Teams und Oberflächen](Teams-und-Oberflächen).

## Warnungen

UTL meldet Probleme als normale Factorio-Warnungen (rechts unten; ein Klick zeigt die Stelle). Es gibt
drei Gruppen:

| Gruppe | Wann |
|---|---|
| **Kein passender Zug** | Anfragen warten seit 5 Minuten (Map-Einstellung) auf einen Zug. Fehlen freie Züge, kommt eine Warnung je Netz („37 Anfragen warten …“). Gibt es freie Züge, aber keiner passt (Länge oder Laderaum), wird die einzelne Station genannt. Solange ein Zug mit der Ware unterwegs ist, gilt die Anfrage als bedient. |
| **Restladung und Fehlmenge** | Ein Zug mit Restladung steht im Depot, ein Zug ist beim Abnehmer nicht leer geworden, oder er hat beim Anbieter weniger geladen als bestellt. |
| **Zugprobleme** | Ein Lieferzug findet keinen Weg, es gibt kein freies Depot, Tanken hat nicht geklappt, eine Lieferung wurde abgebrochen, oder ein Zug steckt fest. |

- Jeder Spieler kann jede Gruppe abschalten: Einstellungen → Mod-Einstellungen → Spieler.
- Dieselbe Warnung kommt höchstens alle 10 Sekunden.
- Im Reiter Alarme des Managers bleiben die letzten 100 stehen, auch die ausgeschalteten.

### Was die Warnungen bedeuten

| Warnung | Was tun |
|---|---|
| „Netzwerk „…“: … Anfragen warten seit über … Minuten auf einen freien Zug“ | mehr Züge ins Depot dieses Netzes stellen, oder prüfen, ob das Depot im richtigen Netz ist |
| „… von … nach … – freie Züge im Netzwerk „…“ passen nicht“ | Zuglänge bei Anbieter und Abnehmer prüfen, oder es braucht einen Güterzug statt eines Tankzugs (oder umgekehrt) |
| „… hat bei … nur … von … geladen“ | der Anbieter hatte weniger in der Kiste, als er angeboten hat (Inaktivität lief ab) |
| „… ist bei … nicht leer geworden“ | die Zielkiste ist voll; der Zug fährt zum Cleanup |
| „… findet keinen Weg nach …“ | Gleise, Signale und die Richtung der Haltestelle prüfen |
| „… steckt seit … Minuten fest (Ziel: …)“ | der Zug wartet an einem Signal, findet keinen Weg oder sein Ziel ist voll. Prüf Signale, Gleise und Stau. UTL bricht nichts ab. Die Zeit stellst du in den Map-Einstellungen ein (Standard 5 Minuten, 0 = aus). |
| „… konnte nicht volltanken“ | ist die Tankstelle leer? |
| „… hat Restladung …, aber kein passendes Cleanup“ | ein Cleanup für diese Ware bauen oder freimachen |

## Der Befehl /utl-status

Mit `/utl-status` in der Konsole siehst du Version, Takt, Stationen, Züge in Depots und laufende
Lieferungen. So prüfst du schnell, ob UTL arbeitet. „schläft (keine Arbeit)“ heißt nur, dass es noch
keine Stationen oder Lieferungen gibt.
