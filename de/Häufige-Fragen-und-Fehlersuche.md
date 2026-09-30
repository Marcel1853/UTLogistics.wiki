🇬🇧 [English version](FAQ-and-troubleshooting)

# Häufige Fragen und Fehlersuche

> [!TIP]
> Erster Blick bei Problemen: **`/utl-status`** in der Konsole und der Reiter **Alarme** im
> [UTL-Manager](UTL-Manager-und-Warnungen). Die meisten Fehler sind ein falsches Netzwerk, eine
> fehlende Rolle oder eine unpassende Zuglänge.

## Es fährt gar kein Zug

1. **Ist der Zug frei?** Er muss an einer Haltestelle mit Rolle **Depot** halten, **leer** sein und
   auf **Automatik** stehen. Der Reiter „Depots“ im Manager zeigt ihn dann als „Wartet im Depot“.
2. **Stimmt das Netzwerk?** Depot, Anbieter und Abnehmer brauchen denselben Netzwerknamen (oder
   einen [Netzverbund](Netzwerke)).
3. **Gibt es einen Bedarf?** Im Stationsfenster des Abnehmers unter „Aktuell“ muss die Ware **rot**
   stehen. Wenn nicht: Ist die Bedarfs-Schwelle erreicht? Hängt die Zielkiste am Kabel? Ist der
   Zielbestand vielleicht schon da?
4. **Gibt es ein Angebot?** Beim Anbieter muss die Ware **grün** stehen. Wenn nicht: Kiste per Kabel
   an der Haltestelle (bzw. am Kombinator-**Eingang**)? Angebots-Schwelle erreicht?
5. **Passt die Zuglänge?** Min./max. Zuglänge an Anbieter und Abnehmer prüfen. Dann kommt nach
   5 Minuten die Warnung „freie Züge … passen nicht“.
6. **Ist der Zug knapp an Treibstoff?** Gibt es im Netzwerk eine UTL-Tankstelle, schickt UTL knappe
   Züge erst tanken; ist die Tankstelle nicht erreichbar oder passt die Länge nicht, wartet der Zug.

## Es fährt nur ein Zug

Wahrscheinlich reicht einer: Der Zielbestand ist ein **Bestand, keine Bestellung**. Fasst ein Zug den
ganzen Bedarf, fährt eben nur einer. Für mehrere Züge gleichzeitig einen höheren Zielbestand
einstellen. Oder es gibt keine weiteren freien Züge – `/utl-status` zeigt „Züge im Depot“.

## Ein Zug im Depot wird nicht benutzt

- Hat die Haltestelle die Rolle **Depot**? Der Name allein reicht nicht.
- Ist der Zug **leer** und in **Automatik**? Ein Zug mit Ladung fährt erst zum Cleanup.
- Passt seine **Länge** zu Anbieter und Abnehmer?
- Ist er ein **Flüssigkeitszug**, obwohl Items gebraucht werden (oder umgekehrt)?

## Ein Zug fährt nicht tanken

Gibt es eine Tankstelle im **selben Netzwerk**, deren **Zuglänge** passt und die **erreichbar** ist?
Ist „Tanken unter (%)“ nicht auf 0?

## Ein Zug steht am Anbieter und fährt nicht los

Er wartet, bis die bestellte Menge geladen ist. Ist die Kiste leer geworden (Ware woanders
verbraucht), fährt er nach der **Lade-Inaktivität** (Standard 30 s) mit dem, was er hat – außer du
hast „Fracht **und** Inaktivität“ eingestellt oder die Inaktivität auf 0 gesetzt. Siehe
[Wie die Züge fahren](Wie-die-Züge-fahren#wann-der-zug-abfährt-inaktivität).

## Ein Zug steckt fest

Die Warnung „… steckt seit … Minuten fest“ kommt, wenn ein Lieferzug zu lange an einem Signal
wartet, keinen Weg findet oder sein Ziel voll ist. Meist: Stau vor einer Station (Zuglimit, zu kurze
Blöcke), ein fehlendes Gleisstück oder ein Signal in falscher Richtung. UTL bricht die Lieferung
nicht ab – ist das Hindernis weg, fährt der Zug weiter. Die Zeit stellst du in den Map-Einstellungen
ein (0 = aus).

## Ein Zug wird beim Abnehmer nicht leer

Die Zielkiste ist voll. Nach der **Entlade-Inaktivität** fährt der Zug mit dem Rest zum Cleanup.
Größere Kisten oder ein kleinerer Zielbestand helfen.

## Der Zug fährt die falsche Haltestelle an

UTL setzt vor jede Haltestelle einen Wegpunkt, damit der Zug genau die richtige anfährt – auch bei
gleichen Namen. Fährt er trotzdem woandershin, hat vermutlich ein **Interrupt** in seinem Fahrplan
übernommen.

## Kein passendes Cleanup

Warnung „… hat Restladung …, aber kein passendes Cleanup ist frei oder erreichbar“: Ein Cleanup im
selben Netzwerk bauen, das diese Ware annimmt (Abschnitt „Cleanup: was hier hin darf“), oder ein
volles Cleanup leeren.

## Wagenfilter, Auftrags-Ausgabe oder Netzverbund fehlen

Die Ausbaustufen brauchen Forschung: „UTL: Ladesteuerung“ für Wagenfilter und Auftrags-Ausgabe,
„UTL: Netzverbund I–III“ für Partner. Oder die Map-Einstellung „UTL-Funktionen brauchen Forschung“
ausschalten.

## Die Tastenkombination Strg + Umschalt + U geht nicht

Unter Linux fängt IBus sie manchmal ab. Dann **Strg + Alt + U** oder den Lok-Knopf in der
Shortcut-Leiste nehmen.

## Kann ich UTL in einen bestehenden Spielstand einbauen?

Ja. Bestehende Bahnhöfe bekommen einen **UTL-Stations-Kombinator** daneben, oder du baust eine
UTL-Haltestelle über die alte. Züge bekommen einen Fahrplan nur mit dem Depot. Vorher den Spielstand
sichern.

## Kann ich UTL wieder entfernen?

Ja, aber UTL-Haltestellen und -Kombinatoren verschwinden dann mit ihren Einstellungen, und Züge
verlieren ihre temporären Halte. Vorher sichern.

## Fehler melden

Bitte in der [Diskussion auf dem Mod-Portal](https://mods.factorio.com/mod/UTLogistics/discussion),
am besten mit **Spielstand**, der **Mod-Liste** und dem, was du gemacht hast. Hilfreich ist auch die
Datei `factorio-current.log`; mit der Map-Einstellung „Debug-Protokoll“ schreibt UTL zusätzliche
Meldungen hinein.
