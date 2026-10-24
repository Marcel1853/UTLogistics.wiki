🇬🇧 [English version](Settings)

# Einstellungen

Alle Einstellungen findest du unter **Einstellungen → Mod-Einstellungen**. Die meisten wirken auf
die ganze Karte („Karte“), einige nur für dich („Spieler“), eine beim Start des Spiels („Start“).

## Karte (Map-Einstellungen)

> [!NOTE]
> Ändern darf sie im Mehrspieler nur ein Admin.

| Einstellung | Standard | Wirkung |
|---|---|---|
| Takt (Ticks) | 10 | Alle wie viele Ticks UTL arbeitet (1–60). Jeder Schritt macht nur eine kleine, feste Menge Arbeit. Höher = weniger CPU, aber langsamere Reaktion. |
| Stationen pro Takt | 20 | So viele Stationen werden pro Takt gelesen; alle kommen reihum dran. |
| Neue Lieferungen pro Durchlauf | 2 | Höchstens so viele Züge pro Dispatcher-Durchlauf (alle 3 Takte, also bis zu 4 pro Sekunde). Kleiner = gleichmäßigere CPU-Last. |
| Direkt der nächste Auftrag | an | Ein Zug übernimmt nach dem Entladen (oder nach Tankstelle/Cleanup) gleich eine passende Lieferung, statt erst ins Depot zu fahren. |
| Nur den Auftrag laden (Wagenfilter) | an | Wagenfilter während einer Lieferung, siehe [Gemischte Anbieter](Gemischte-Anbieter-und-Auftrags-Ausgabe). Je Station abschaltbar. |
| Auftrags-Ausgabe an der Haltestelle | an | Der kleine Ausgang neben jeder Haltestelle. Aus: Er verschwindet. |
| UTL-Funktionen brauchen Forschung | an | Ladesteuerung, Netzverbund und Lager erst nach der Forschung. Aus: alles sofort frei, bis zu 3 Partner je Netz. |
| Tanken unter (%) | 40 | Liegt eine Lok darunter, fährt der Zug zur Tankstelle. 0 = aus. |
| Mindest-Treibstoff (%) | 10 | Darunter fährt ein Zug keinen Auftrag mehr (außer mit Tankhalt) und bleibt im Depot, mit Warnung. 0 = aus. |
| Warnung „kein Zug“ nach (Minuten) | 5 | So lange darf eine Anfrage unbedient sein, bevor gewarnt wird. 0 = sofort. |
| Warnung „Zug steckt fest“ nach (Minuten) | 5 | Steht ein Lieferzug so lange ohne Fortschritt (Signal, kein Weg, Ziel voll), kommt eine Warnung. UTL bricht nichts ab. 0 = aus. Neu in 0.0.10. |
| Standard-Angebots-Schwelle | 1000 | Startwert für neue Stationen. |
| Standard-Bedarfs-Schwelle | 1000 | Startwert für neue Stationen. |
| Inaktivität beim Laden (s) | 30 | Sekunden ohne Änderung an der Ladung beim Anbieter, 0 = keine Bedingung. |
| Inaktivität beim Entladen (s) | 30 | Dasselbe beim Abnehmer. |
| Fracht und/oder Inaktivität | oder | „oder“: auch fahren, wenn so lange nichts passiert ist – mit dem, was drin ist. „und“: erst fahren, wenn voll bzw. leer **und** so lange nichts passiert ist. |
| Nachladen, während der Zug lädt | aus | siehe [Wie die Züge fahren](Wie-die-Züge-fahren#nachladen-standard-aus) |
| Mindestladung je Fahrt (% des Zugs) | 0 | Ein Zug fährt erst, wenn mindestens so viel Prozent seines Laderaums voll werden – alle Waren, die derselbe Anbieter mitgibt, zählen mit. Keine Fahrten für kleine Restmengen. 0 = aus. Neu in 0.0.11. |
| Zweiter Anbieter | aus | Reicht ein Anbieter nicht, holt der Zug den Rest bei einem zweiten, siehe [Wie die Züge fahren](Wie-die-Züge-fahren#zweiter-anbieter-standard-aus). Neu in 0.0.10. |
| Zweiter Anbieter: höchster Umweg (%) | 50 | Nur wenn der Umweg über den zweiten Anbieter höchstens so viel Prozent der direkten Strecke ausmacht (Luftlinie). 0 = jeder Umweg. Neu in 0.0.10. |
| Cleanup darf Inhalt wieder anbieten | an | Erlaubt das Häkchen „Inhalt wieder anbieten“ an Cleanups, siehe [Cleanup gibt zurück](Tanken-Cleanup-und-Depots#cleanup-gibt-zurück). Aus: kein Cleanup bietet etwas an. |
| Lager-Stationen erlauben | an | Erlaubt die Rolle [Lager](Lager). Aus: Lager bieten nichts an und fordern nichts an. |
| Team-Leiter abgeben nach … Tagen offline | 3 | Ein Leiter, der so lange nicht online war, verliert die Rechte. 0 = nie. |
| Debug-Protokoll | aus | Zusätzliche Meldungen in `factorio-current.log`. Nur zur Fehlersuche. |

Was Inaktivität genau bewirkt, steht unter [Wie die Züge fahren](Wie-die-Züge-fahren#wann-der-zug-abfährt-inaktivität).

Spielstände, in denen „Unified Train Logistics“ schon erforscht war, bekommen neu hinzugekommene
UTL-Forschungen automatisch.

## Spieler

| Einstellung | Standard | Wirkung |
|---|---|---|
| Warnung: kein passender Zug | an | Warnung, wenn eine Station etwas braucht, ein Anbieter es hat, aber kein freier oder passender Zug da ist. |
| Warnung: Restladung und Fehlmenge | an | Zug mit Restladung im Depot, beim Abnehmer nicht leer, beim Anbieter weniger geladen. |
| Warnung: Zugprobleme | an | Kein Weg, kein freies Depot, Tanken fehlgeschlagen, Lieferung abgebrochen, Zug steckt fest. |
| Update-Hinweise im Chat | an | Nach einem Update von UTL eine kurze Chat-Zeile, was neu ist, mit Link auf die Tipps-&-Tricks-Seite „Neu in UTL“. |

## Start

| Einstellung | Standard | Wirkung |
|---|---|---|
| Registerkarte „Züge“ | Automatisch | **Automatisch:** Schienen, Hochbahn, Signale, Haltestellen, Loks, Wagen und Zug-Kombinatoren – auch aus anderen Mods – bekommen eine eigene Registerkarte im Crafting-Menü. Hat eine andere Mod schon eine eigene Zug-Registerkarte, kommen die UTL-Sachen dort hinein, und UTL sortiert nichts um. **Immer UTL-Registerkarte:** UTL holt alle Zug-Sachen in seine Registerkarte. **Aus:** nichts umsortieren. Der frühere Schalter „Eigene Registerkarte“ zählt nicht mehr. |
| Stil der UTL-Signale | Klassisch | **Klassisch:** die bisherigen Symbole (Vanilla-Bild mit kleinem Zeichen). **Flach:** eigene flache Symbole im Stil der Vanilla-Signale. Nur das Aussehen ändert sich. |
| Farbige Haltestellen-Lampen | aus | Die zwei kleinen Lampen oben an UTL-Haltestellen leuchten in der Farbe der Zustandsanzeige, siehe [Stationen und Rollen](Stationen-und-Rollen#zustandsanzeige-an-der-station). Sie sitzen an der Stelle der Vanilla-Haltestelle, passen also zum Vanilla-Aussehen. |
| Aussehen der UTL-Haltestelle | Vanilla | **Vanilla:** Grafik der normalen Haltestelle. **UTL:** eigenes Modell mit Gittermast, Steuerschrank und Kabeln, siehe [Stationen und Rollen](Stationen-und-Rollen#aussehen-der-haltestelle). Die Stationsfarbe bleibt frei wählbar. |

## Lade-Werte im UTL-Manager

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-einstellungen.jpg" width="760" alt="Manager, Reiter Einstellungen">
<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-einstellungen-unten.jpg" width="760" alt="Reiter Einstellungen, nach unten gescrollt: alle Kartenwerte (nur Admins)">

Die drei **Lade-Werte** (Inaktivität beim Laden, Inaktivität beim Entladen, Fracht und/oder
Inaktivität) und das Nachladen lassen sich auch im **UTL-Manager, Reiter „Einstellungen“** ändern –
ohne das Spiel zu verlassen. Darunter sehen **Admins** auch alle übrigen Kartenwerte („Karte /
Server“); andere Spieler sehen diesen Teil nicht.

### Ohne Teams

Alle Spieler sind in einem Team. Der Reiter zeigt die Werte für alle; ändern darf sie nur ein Admin.
Ein dort geänderter Wert gilt statt des Werts aus den Mod-Einstellungen (der Reiter zeigt beide);
ändert man ihn danach im Einstellungsmenü, gewinnt wieder das Menü.

### Mit Teams

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/manager-einstellungen-team.jpg" width="760" alt="Reiter Einstellungen mit Teams: eigenes Team und Team-Leiter">

Sobald Spieler auf mehreren Forces sind (oder in einer eigenen), hat **jedes Team eigene Werte**.

- Wer als Erster ins Team kommt, ist **Team-Leiter**.
- Leiter (und Admins) dürfen die Werte ändern, weitere Leiter bestimmen und Rechte wieder wegnehmen –
  einer bleibt immer.
- Verlässt der letzte Leiter das Team, übernimmt das dienstälteste Mitglied.
- Ein Leiter, der **3 Tage** nicht online war (Einstellung „Team-Leiter abgeben nach … Tagen
  offline“; Spielzeit, solange der Server läuft; 0 = nie), verliert die Rechte, und das
  dienstälteste aktive Mitglied übernimmt.
- Ohne eigenen Wert gilt der Kartenwert.

### Für Admins: /utl-admin

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/admin-fenster.jpg" width="760" alt="Fenster /utl-admin mit Team rot">

Der Befehl **`/utl-admin`** öffnet ein Fenster, in dem ein Admin jedes Team wählen und dessen Leiter
und Werte ändern kann – falls ein Team mal hängt.

## Befehle

| Befehl | Wer | Wirkung |
|---|---|---|
| `/utl-status` | alle | Version, Takt, Stationen, Züge im Depot, laufende Lieferungen |
| `/utl-admin` | Admins | Fenster für Team-Leiter und Team-Werte |

## Leistung

Gemessen mit dem Lasttest-Szenario, headless (ohne Grafik, also ohne FPS):

| Netz | Messung | UTL pro Tick (Schnitt) | ganzes Spiel pro Tick (Schnitt) | Ticks unter 60 UPS |
|---|---|---|---|---|
| 9 × 9, 180 Züge, 340 Bahnhöfe | 40 min, ~1300 Lieferungen | 0,045 ms | – | 0 |
| 12 × 12, 384 Züge (davon 24 Flüssigkeit), 496 Bahnhöfe | 10 min | 0,067 ms | 3,6 ms | 36 von 36 000 |

UTL selbst hat Spitzen bis etwa 15 ms, wenn es Züge losschickt (das Losschicken löst die Pfadsuche
des Spiels aus). Den größten Teil der Zeit brauchen die Züge des Spiels selbst.

> [!IMPORTANT]
> Die Testkarte ist sonst **fast leer** – keine Fabrik, keine Beißer. In einem echten Spielstand
> kostet die Fabrik zusätzlich; die Zahlen zeigen, was UTL und die Züge selbst brauchen.

> [!TIP]
> **Stellschrauben bei sehr großen Netzen:** „Takt“ höher (z. B. 20) und „Neue Lieferungen pro
> Durchlauf“ niedrig lassen verteilt die Arbeit noch gleichmäßiger – UTL reagiert dann etwas langsamer.
