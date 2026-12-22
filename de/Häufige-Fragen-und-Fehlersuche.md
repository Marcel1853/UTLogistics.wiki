🇬🇧 [English version](FAQ-and-troubleshooting)

# Häufige Fragen und Fehlersuche

> [!TIP]
> Wenn etwas nicht klappt, schau zuerst auf `/utl-status` in der Konsole und den Reiter Alarme im
> [UTL-Manager](UTL-Manager-und-Warnungen). Meistens ist es ein falsches Netz, eine fehlende Rolle oder
> eine Zuglänge, die nicht passt.

## Es fährt gar kein Zug

1. **Ist der Zug frei?** Er muss an einer Haltestelle mit der Rolle Depot halten, leer sein und auf
   Automatik stehen. Im Reiter Depots des Managers steht er dann als „Wartet im Depot“.
2. **Stimmt das Netz?** Depot, Anbieter und Abnehmer brauchen denselben Netzwerk-Namen (oder einen
   [Netzverbund](Netzwerke)).
3. **Gibt es einen Bedarf?** Im Stationsfenster des Abnehmers muss die Ware unter „Aktuell“ rot stehen.
   Wenn nicht: Ist die Bedarfs-Schwelle erreicht, hängt die Zielkiste am Kabel, und ist der Zielbestand
   vielleicht schon da?
4. **Gibt es ein Angebot?** Beim Anbieter muss die Ware grün stehen. Wenn nicht: Hängt die Kiste per
   Kabel an der Haltestelle (bzw. am Eingang des Kombinators), und ist die Angebots-Schwelle erreicht?
5. **Passt die Zuglänge?** Prüf min./max. Zuglänge bei Anbieter und Abnehmer. Passt sie nicht, kommt
   nach 5 Minuten die Warnung „freie Züge … passen nicht“.
6. **Hat der Zug wenig Brennstoff?** Gibt es im Netz eine UTL-Tankstelle, schickt UTL solche Züge erst
   dorthin. Erreicht der Zug die Tankstelle nicht oder passt die Länge nicht, wartet er.

Am schnellsten hilft das Stationsfenster des Abnehmers: Unter der Zustandszeile steht, **warum** eine Ware wartet
(kein Anbieter, Angebot unter der Bedarfs-Schwelle, kein Weg, kein freier Zug, Mindestladung nicht erreicht …),
und ein **nächster Schritt**, solange etwas Grundlegendes fehlt (keine Rolle, Kisten ohne Kabel, nichts
angefordert, kein Depot im Netz). Die nächsten Schritte lassen sich abschalten: Einstellungen →
Mod-Einstellungen → Pro Spieler → „Hilfen anzeigen“.

Zwei Warnungen sagen dir genauer, was los ist:

- **„… hat nur …, weniger als die Bedarfs-Schwelle …“:** Züge wären frei, aber kein Anbieter hat genug für eine
  Fahrt. Ein Zug fährt erst ab der Bedarfs-Schwelle oder wenn er ganz voll wird. Senk die Schwelle, wenn kleinere
  Fahrten in Ordnung sind (oft bei seltenen Qualitäten).
- **„… die freien Züge finden keinen Weg zu …“:** Die Station ist vom Depot aus nicht erreichbar. Prüf dort Gleise und
  Signale.

## Es fährt nur ein Zug

Wahrscheinlich reicht einer. Der Zielbestand ist ein Bestand, keine Bestellung: Schafft ein Zug den
ganzen Bedarf, fährt nur einer. Für mehrere Züge gleichzeitig stellst du einen höheren Zielbestand ein.
Oder es gibt keine freien Züge mehr; `/utl-status` zeigt „Züge im Depot“.

## Ein Zug im Depot wird nicht benutzt

- Hat die Haltestelle die Rolle Depot? Der Name allein reicht nicht.
- Ist der Zug leer und auf Automatik? Ein Zug mit Ladung fährt erst zum Cleanup.
- Passt seine Länge zu Anbieter und Abnehmer?
- Ist es ein Tankzug, obwohl Gegenstände gebraucht werden, oder umgekehrt?

## Ein Zug fährt nicht tanken

Gibt es im selben Netz eine Tankstelle, die der Zug erreicht und deren Zuglänge passt? Und steht „Tanken
unter (%)“ nicht auf 0?

## Ein Zug steht am Anbieter und fährt nicht los

Er wartet, bis die bestellte Menge geladen ist. Ist die Kiste leer geworden (weil die Ware woanders
verbraucht wurde), fährt er nach der Lade-Inaktivität (Standard 30 s) mit dem, was er hat. Außer du hast
„Fracht und Inaktivität“ eingestellt oder die Inaktivität auf 0 gesetzt. Siehe
[Wie die Züge fahren](Wie-die-Züge-fahren#wann-der-zug-abfährt-inaktivität).

## Ein Zug steckt fest

Die Warnung „… steckt seit … Minuten fest“ kommt, wenn ein Lieferzug zu lange an einem Signal wartet,
keinen Weg findet oder sein Ziel voll ist. Meist ist es ein Stau vor einer Station (Zuglimit, zu kurze
Blöcke), ein fehlendes Gleisstück oder ein Signal in der falschen Richtung. UTL bricht die Lieferung
nicht ab; ist das Hindernis weg, fährt der Zug weiter. Die Zeit stellst du in den Map-Einstellungen ein
(0 = aus).

## Ein Zug wird beim Abnehmer nicht leer

Die Zielkiste ist voll. Nach der Entlade-Inaktivität fährt der Zug mit dem Rest zum Cleanup. Größere
Kisten oder ein kleinerer Zielbestand helfen.

## Der Zug fährt die falsche Haltestelle an

UTL setzt vor jede Haltestelle einen Wegpunkt, damit der Zug genau die richtige anfährt, auch bei
gleichen Namen. Fährt er trotzdem woandershin, hat wahrscheinlich ein Interrupt in seinem Fahrplan
übernommen.

## Kein passendes Cleanup

Bei der Warnung „… hat Restladung …, aber kein passendes Cleanup ist frei oder erreichbar“: Bau ein
Cleanup im selben Netz, das diese Ware annimmt (Abschnitt „Cleanup: was hier hin darf“), oder leer ein
volles Cleanup.

## Wagenfilter, Auftrags-Ausgabe oder Netzverbund fehlen

Die brauchen Forschung: „UTL: Ladesteuerung“ für Wagenfilter und Auftrags-Ausgabe, „UTL: Netzverbund
I–III“ für Partner. Oder du schaltest die Map-Einstellung „UTL-Funktionen brauchen Forschung“ aus.

## Die Registerkarte „Züge“ im Crafting-Menü

UTL sortiert Schienen, Signale, Haltestellen, Loks, Wagen und Zug-Kombinatoren, auch aus anderen Mods, in eine
eigene Registerkarte „Züge“. Hat eine andere Mod schon eine Zug-Registerkarte, kommen die UTL-Sachen dort hinein,
und UTL sortiert sonst nichts um. Du willst die Registerkarte nicht, oder eine andere Mod sortiert anders?
Einstellungen → Mod-Einstellungen → Start → **Registerkarte „Züge“**:

- **Automatisch** (Standard): wie oben beschrieben.
- **Immer UTL-Registerkarte:** UTL holt alle Zug-Sachen in seine Registerkarte, auch wenn eine andere Mod eine hat.
- **Aus:** nichts wird umsortiert, nur die UTL-Sachen selbst liegen in der UTL-Registerkarte.

Es ist eine Start-Einstellung, das Spiel startet nach dem Ändern neu. Mehr: [Einstellungen](Einstellungen).

## Strg + Umschalt + U geht nicht

Unter Linux fängt IBus die Taste manchmal ab. Nimm dann Strg + Alt + U oder den Lok-Knopf in der
Shortcut-Leiste.

## Kann ich UTL in einen vorhandenen Spielstand einbauen?

Ja. Stell einen UTL-Stations-Kombinator neben deine Bahnhöfe oder bau eine UTL-Haltestelle über die
alte. Gib deinen Zügen einen Fahrplan nur mit dem Depot. Mach vorher eine Sicherung.

## Kann ich UTL wieder entfernen?

Ja, aber die UTL-Haltestellen und -Kombinatoren verschwinden dann samt Einstellungen, und Züge verlieren
ihre vorübergehenden Halte. Mach vorher eine Sicherung.

## Darf ich mitmachen oder etwas vorschlagen?

Ja, gerne! Jeder darf auf [GitHub](https://github.com/Marcel1853/UTLogistics) einen Pull-Request oder ein Issue
aufmachen oder in die [Diskussion](https://mods.factorio.com/mod/UTLogistics/discussion) auf der Mod-Seite schreiben.
Ich überlege ständig, was man an UTL ändern, vereinfachen oder ergänzen kann, sehe aber selbst nicht alles.

## Fehler melden

Im Spiel: UTL-Manager → Reiter **Alarme** → **Fehler melden**, oder `/utl-report` tippen.

1. Das Fenster zeigt zuerst, was oft nur eine Einstellung ist (fehlendes Kabel, Bedarf unter der Schwelle, kein
   Weg, Netz ohne Depot …). Bitte das zuerst prüfen.
2. Häkchen „Ich habe die Hinweise und das FAQ geprüft“ setzen. Dann erscheint der Bericht, schon markiert –
   Strg + C kopiert ihn. Hinein kommt nur, was du anhakst, nie Spielernamen oder Pfade.
3. Den Link darunter in den Browser kopieren. Er öffnet ein GitHub-Formular; dort den Bericht einfügen.
4. `factorio-current.log` und wenn möglich den Spielstand (die .zip aus dem Ordner `saves`) anhängen.
5. Züge warten oder hängen? `/utl-log` tippen (oder im selben Fenster „Log schreiben“). UTL schreibt alle Züge mit
   Auftrag in eine Datei in `script-output` – worauf sie warten, ihre Ladung und was der Anbieter hat. Die bitte auch
   anhängen. Darin stehen Haltestellennamen, aber keine Spielernamen.

Kein GitHub-Konto? Die [Diskussion auf dem Mod-Portal](https://mods.factorio.com/mod/UTLogistics/discussion)
geht auch. Mit der Map-Einstellung „Debug-Protokoll“ schreibt UTL zusätzliche Meldungen ins Log.

### Nach einem Absturz

Hält das Spiel mit einem Fehler an, in dem UTL vorkommt, kann UTL selbst nichts mehr tun. Dann:

- Den Fehlertext aus dem Factorio-Fenster kopieren.
- Nach dem Neustart steht der Absturz in **`factorio-previous.log`** (nicht in `factorio-current.log`).
- Ordner: Windows `%APPDATA%\Factorio`, Linux `~/.factorio`, macOS `~/Library/Application Support/factorio`.
- Das [Absturz-Formular](https://github.com/Marcel1853/UTLogistics/issues/new?template=crash_report.yml) nehmen
  und das Log und wenn möglich einen Spielstand von kurz vor dem Absturz anhängen.
