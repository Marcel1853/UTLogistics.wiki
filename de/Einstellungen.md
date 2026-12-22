🇬🇧 [English version](Settings)

# Einstellungen

Alle Einstellungen findest du unter Einstellungen → Mod-Einstellungen. Die meisten gelten für die ganze
Karte („Karte“), ein paar nur für dich („Spieler“), und einige nur beim Start des Spiels („Start“).

## Karte (Map-Einstellungen)

> [!NOTE]
> Im Mehrspieler darf sie nur ein Admin ändern.

| Einstellung | Standard | Was sie macht |
|---|---|---|
| Takt (Ticks) | 10 | Ticks zwischen den Arbeitsschritten von UTL (1–60). Jeder Schritt macht nur eine kleine, feste Menge Arbeit. Höher heißt weniger CPU, aber langsamere Reaktion. |
| Stationen pro Takt | 20 | So viele Stationen werden je Takt gelesen; alle kommen reihum dran. |
| Neue Lieferungen pro Durchlauf | 2 | Höchstens so viele Züge je Dispatcher-Durchlauf (alle 3 Takte, also bis zu 4 je Sekunde). Kleiner heißt gleichmäßigere CPU-Last. |
| Direkt der nächste Auftrag | an | Nach dem Entladen (oder nach Tankstelle oder Cleanup) nimmt ein Zug gleich eine passende Lieferung, statt erst ins Depot zu fahren. |
| Nur den Auftrag laden (Wagenfilter) | an | Wagenfilter während einer Lieferung, siehe [Gemischte Anbieter](Gemischte-Anbieter-und-Auftrags-Ausgabe). Lässt sich auch je Station abschalten. |
| Auftrags-Ausgabe an der Haltestelle | an | Die kleine Ausgabe neben jeder Haltestelle. Aus: Sie verschwindet. |
| UTL-Funktionen brauchen Forschung | an | Ladesteuerung, Netzverbund und Lager brauchen erst Forschung. Aus: alles sofort frei, mit bis zu 3 Partnern je Netz. |
| Tanken unter (%) | 40 | Fällt eine Lok darunter, fährt der Zug zur Tankstelle. 0 = aus. |
| Tanken bis (%) | 100 | An der Tankstelle fährt der Zug weiter, sobald seine leerste Lok so viel hat. 100 = volltanken. Immer mindestens „Tanken unter“ + 10. |
| Mindest-Treibstoff (%) | 10 | Darunter nimmt ein Zug keinen Auftrag mehr an (außer er kann unterwegs tanken) und bleibt mit einer Warnung im Depot. 0 = aus. |
| Warnung „kein Zug“ nach (Minuten) | 5 | So lange darf eine Anfrage warten, bevor eine Warnung kommt. 0 = sofort. |
| Warnung „Zug steckt fest“ nach (Minuten) | 5 | Steht ein Lieferzug so lange, ohne weiterzukommen (Signal, kein Weg, Ziel voll), kommt eine Warnung. UTL bricht nichts ab. 0 = aus. |
| Standard-Angebots-Schwelle | 1000 | Startwert für neue Stationen. |
| Standard-Bedarfs-Schwelle | 1000 | Startwert für neue Stationen. |
| Inaktivität beim Laden (s) | 30 | Sekunden ohne Änderung an der Ladung beim Anbieter. 0 = keine Bedingung. |
| Inaktivität beim Entladen (s) | 30 | Dasselbe beim Abnehmer. |
| Fracht und/oder Inaktivität | oder | „oder“: Der Zug fährt auch, wenn so lange nichts passiert ist, mit dem, was drin ist. „und“: Er fährt erst, wenn er voll (oder leer) ist und so lange nichts passiert ist. |
| Nachladen, während der Zug lädt | aus | siehe [Wie die Züge fahren](Wie-die-Züge-fahren#nachladen-standard-aus) |
| Mindestladung je Fahrt (% des Zugs) | 0 | Ein Zug fährt erst, wenn mindestens dieser Anteil seines Laderaums voll wird; alles, was derselbe Anbieter mitgibt, zählt mit. So gibt es keine Fahrten für kleine Reste. Zusätzlich hat jeder Bahnhof einen eigenen, getrennten Wert (siehe [Stationen und Rollen](Stationen-und-Rollen)). 0 = aus. |
| Zweiter Anbieter | aus | Hat ein Anbieter nicht genug, holt der Zug den Rest bei einem zweiten, siehe [Wie die Züge fahren](Wie-die-Züge-fahren#zweiter-anbieter-standard-aus). |
| Zweiter Anbieter: höchster Umweg (%) | 50 | Nur wenn der Umweg über den zweiten Anbieter höchstens dieser Anteil der direkten Strecke ist (Luftlinie). 0 = jeder Umweg. |
| Cleanup darf Inhalt wieder anbieten | an | Erlaubt „Inhalt wieder anbieten“ an Cleanups, siehe [Cleanup gibt zurück](Tanken-Cleanup-und-Depots#cleanup-gibt-zurück). Aus: Kein Cleanup bietet etwas an. |
| Lager-Stationen erlauben | an | Erlaubt die Rolle [Lager](Lager). Aus: Lager bieten nichts an und fordern nichts an. |
| Team-Leiter abgeben nach … Tagen offline | 3 | Ein Leiter, der so lange nicht online war, verliert die Rechte. 0 = nie. |
| Bestellung bei Ankunft auf den Bestand senken | aus | Kommt ein Zug beim Anbieter an und ist weniger da als bestellt, nimmt er, was da ist, statt auf den Rest zu warten; der Abnehmer bestellt den Rest neu. Gesenkt wird nicht, wenn keine Ware mehr die Bedarfs-Schwelle erreicht oder die Mindestladung fehlt. |
| Warnung bei ungleich beladenen Wagen | aus | Fährt ein Zug beim Anbieter ab und hat ein Güterwagen mehr als einen Slot weniger von einer Ware als ein anderer, obwohl er noch Platz hatte, warnt die Station – meist fehlt ein Greifarm oder eine Kiste ist leer. |
| Debug-Protokoll | aus | Zusätzliche Meldungen in `factorio-current.log`. Nur zur Fehlersuche. |

Wie die Inaktivität genau funktioniert, steht unter
[Wie die Züge fahren](Wie-die-Züge-fahren#wann-der-zug-abfährt-inaktivität).

In Spielständen, in denen „Unified Train Logistics“ schon erforscht ist, kommen neue UTL-Forschungen
automatisch dazu.

## Spieler

| Einstellung | Standard | Was sie macht |
|---|---|---|
| Warnung: kein passender Zug | an | Warnung, wenn eine Station etwas braucht und ein Anbieter es hat, aber kein freier oder passender Zug da ist. |
| Warnung: Restladung und Fehlmenge | an | Ein Zug mit Restladung im Depot, beim Abnehmer nicht leer oder beim Anbieter weniger geladen. |
| Warnung: Zugprobleme | an | Kein Weg, kein freies Depot, Tanken fehlgeschlagen, Lieferung abgebrochen, Zug steckt fest. |
| Update-Hinweise im Chat | an | Nach einem UTL-Update eine kurze Chat-Zeile, was neu ist, mit Link auf die Tipps-&-Tricks-Seite „Neu in UTL“. |
| Hilfen anzeigen | an | Hinweise „Nächster Schritt“ im Stationsfenster und Warnzeichen im Reiter Netzwerke des Managers. Warum ein Zug nicht kommt, steht immer da. |
| UTL-Manager: Breite | 1040 | Breite des UTL-Managers in Pixeln (bei 100 % UI-Skalierung). Kleiner, wenn er nicht auf den Bildschirm passt. |
| UTL-Manager: Höhe | 620 | Höhe des UTL-Managers in Pixeln (bei 100 % UI-Skalierung). Kleiner, wenn er nicht auf den Bildschirm passt. |

## Start

| Einstellung | Standard | Was sie macht |
|---|---|---|
| Registerkarte „Züge“ | Automatisch | **Automatisch:** Schienen, Hochbahn, Signale, Haltestellen, Loks, Wagen und Zug-Kombinatoren, auch aus anderen Mods, bekommen eine eigene Registerkarte im Crafting-Menü. Hat eine andere Mod schon eine Zug-Registerkarte, kommen die UTL-Sachen dort hinein, und UTL sortiert nichts um. **Immer UTL-Registerkarte:** UTL holt alle Zug-Sachen in seine Registerkarte. **Aus:** nichts wird umsortiert. Der alte Schalter „Eigene Registerkarte“ macht nichts mehr. |
| Stil der UTL-Signale | Klassisch | **Klassisch:** die ursprünglichen Symbole (Vanilla-Bild mit kleinem Zeichen). **Flach:** flache Symbole im Stil der Vanilla-Signale. Nur das Aussehen ändert sich. |
| Farbige Haltestellen-Lampen | aus | Die zwei kleinen Lampen oben an UTL-Haltestellen leuchten in der Farbe der Zustandsanzeige, siehe [Stationen und Rollen](Stationen-und-Rollen#zustandsanzeige-an-der-station). Sie sitzen dort, wo die Vanilla-Haltestelle sie hat, das passt also zum Vanilla-Aussehen. |
| Aussehen der UTL-Haltestelle | Vanilla | **Vanilla:** die Grafik der normalen Haltestelle. **UTL:** ein Gittermast mit Schaltschrank und Kabeln, siehe [Stationen und Rollen](Stationen-und-Rollen#aussehen-der-haltestelle). Die Stationsfarbe bleibt frei wählbar. |

## Lade-Werte im UTL-Manager

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-einstellungen.jpg" width="760" alt="Manager, Reiter Einstellungen">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-einstellungen-unten.jpg" width="760" alt="Reiter Einstellungen, nach unten gescrollt: alle Kartenwerte (nur Admins)">

Die drei Lade-Werte (Inaktivität beim Laden, Inaktivität beim Entladen, Fracht und/oder Inaktivität)
und das Nachladen kannst du auch im UTL-Manager im Reiter „Einstellungen“ ändern, ohne das Spiel zu
verlassen. Admins sehen darunter auch alle anderen Kartenwerte („Karte / Server“); andere Spieler sehen
diesen Teil nicht.

### Ohne Teams

Alle sind in einem Team. Der Reiter zeigt die Werte für alle, und nur ein Admin darf sie ändern. Ein dort
geänderter Wert gilt statt dem aus den Mod-Einstellungen (der Reiter zeigt beide). Änderst du ihn danach
wieder im Einstellungsmenü, gewinnt das Menü.

### Mit Teams

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-einstellungen-team.jpg" width="760" alt="Reiter Einstellungen mit Teams: eigenes Team und Team-Leiter">

Sobald Spieler auf mehreren Forces sind (oder einer eine eigene hat), hat jedes Team eigene Werte.

- Wer als Erster ins Team kommt, wird Team-Leiter.
- Leiter (und Admins) dürfen die Werte ändern, andere zu Leitern machen und die Rechte wieder wegnehmen.
  Einer bleibt immer Leiter.
- Verlässt der letzte Leiter das Team, übernimmt das Mitglied, das am längsten dabei ist.
- Ein Leiter, der 3 Tage nicht online war, verliert die Rechte, und das dienstälteste aktive Mitglied
  übernimmt. Das ist die Einstellung „Team-Leiter abgeben nach … Tagen offline“; sie zählt Spielzeit,
  solange der Server läuft, 0 = nie.
- Hat ein Team keinen eigenen Wert, gilt der Kartenwert.

### Für Admins: /utl-admin

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/admin-fenster.jpg" width="760" alt="Fenster /utl-admin mit Team rot">

Der Befehl `/utl-admin` öffnet ein Fenster, in dem ein Admin jedes Team wählen und dessen Leiter und
Werte ändern kann, falls ein Team mal festhängt.

## Befehle

| Befehl | Wer | Was er macht |
|---|---|---|
| `/utl-status` | alle | Version, Takt, Stationen, Züge in Depots, laufende Lieferungen |
| `/utl-admin` | Admins | Fenster für Team-Leiter und Team-Werte |
| `/utl-report` | alle | Fenster „Fehler melden“ |
| `/utl-log` | alle | schreibt alle Züge deines Teams mit Auftrag in eine Datei für ein GitHub-Issue, siehe [FAQ](Häufige-Fragen-und-Fehlersuche#fehler-melden) |
| `/utl-debug` | Admins | Fenster „Debug-Log“: dasselbe live im Spiel, hängende und wartende Züge zuerst |

## Leistung

Gemessen mit dem Lasttest-Szenario, headless (ohne Grafik, also ohne FPS):

| Netz | Messung | UTL pro Tick (Schnitt) | ganzes Spiel pro Tick (Schnitt) | Ticks unter 60 UPS |
|---|---|---|---|---|
| 9 × 9, 180 Züge, 340 Bahnhöfe | 40 min, ~1300 Lieferungen | 0,045 ms | – | 0 |
| 12 × 12, 384 Züge (davon 24 Flüssigkeit), 496 Bahnhöfe | 10 min | 0,067 ms | 3,6 ms | 36 von 36 000 |

UTL hat Spitzen bis etwa 15 ms, wenn es Züge losschickt, weil das die Wegsuche des Spiels startet. Die
meiste Zeit brauchen die Züge des Spiels selbst.

> [!IMPORTANT]
> Außer den Zügen ist die Testkarte fast leer: keine Fabrik, keine Beißer. In einem echten Spielstand
> kostet die Fabrik extra. Die Zahlen zeigen, was UTL und die Züge selbst brauchen.

> [!TIP]
> Bei sehr großen Netzen verteilt ein höherer „Takt“ (etwa 20) und eine niedrige Zahl bei „Neue
> Lieferungen pro Durchlauf“ die Arbeit noch gleichmäßiger. UTL reagiert dann etwas langsamer.
