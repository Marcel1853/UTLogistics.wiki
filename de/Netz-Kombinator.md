🇬🇧 [English version](Network-combinator)

# Netz-Kombinator

> [!NOTE]
> Braucht die Forschung „UTL: Netz-Kombinator“ (nach „UTL: Ladesteuerung“, mit blauer Wissenschaft).

Der UTL-Netz-Kombinator gibt den Zustand eines UTL-Netzes als Signale aus. Er selbst steuert nichts; was
mit den Signalen passiert (Lampe, Anzeige, Frachtlandeplattform …), bestimmst du mit deiner Verkabelung.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/netz-kombinator.jpg" width="760" alt="Fenster des Netz-Kombinators, Modus Bedarf">

## Einstellen

Ein Klick auf den Kombinator öffnet sein Fenster:

| Feld | Was es macht |
|---|---|
| **Netz** | welches Netz er ausliest, auf seiner eigenen Oberfläche und für sein eigenes Team |
| **Mit verbundenen Netzen** | zählt verbundene Netze (Stern) mit, siehe [Netzwerke](Netzwerke) |
| **Ausgabe** | einer der fünf Modi unten |
| **Unterwegs mitzählen** | beim Bestand auch Ware mitzählen, die gerade in Zügen zu Abnehmern fährt |

Unten zeigt das Fenster, was er gerade ausgibt.

## Die fünf Modi

| Modus | Signale |
|---|---|
| **Bestand** | je Ware, was Anbieter im Netz anbieten (bei Lagern: was über Mindest liegt) |
| **Lagerbestand** | je Ware, was in den [Lagern](Lager) des Netzes liegt |
| **Bedarf** | je Ware, was Abnehmer im Netz gerade anfordern, egal ob es angeboten wird |
| **Fehlmenge** | je Ware, was Abnehmer brauchen und im Netz keiner anbietet |
| **Züge** | UTL-Signale, siehe unten |

Im Modus Züge zählt er die Züge, deren Heimatdepot in diesem Netz liegt:

| Signal | Was es heißt |
|---|---|
| UTL: Züge gesamt | alle Züge des Netzes |
| UTL: Züge frei im Depot | warten auf einen Auftrag |
| UTL: Züge unterwegs | fahren einen Auftrag |
| UTL: laufende Lieferungen | Aufträge im Netz |
| UTL: Züge knapp an Treibstoff | sollten bald tanken |
| UTL: Züge ohne Weg | finden keinen Weg |
| UTL: Züge aus verbundenen Netzen hier im Einsatz | Züge anderer Netze helfen hier aus |
| UTL: Züge dieses Netzes in anderen Netzen | eigene Züge helfen woanders aus |

Die Werte werden etwa einmal pro Sekunde neu berechnet.

## Beispiele

- **Lampe:** Modus „Fehlmenge“ und eine Lampe mit der Bedingung **[Kupferplatte] > 0**. Sie leuchtet,
  sobald Kupfer fehlt.
- **Zu wenige Züge:** Modus „Züge“ mit der Bedingung **[UTL: Züge frei im Depot] = 0**. Zeit für mehr
  Züge.
- **Space Age:** Modus „Fehlmenge“ per Kabel an eine Frachtlandeplattform und dort „Anforderungen
  setzen“ einschalten. Was im Schienennetz fehlt, wird dann aus dem Orbit angefordert. UTL selbst
  schickt nie etwas an Plattformen.

## Zum Anschauen

- Szenario „UTL-Beispiele“: Am Start steht ein Netz-Kombinator im Modus Züge mit einer Lampe. Sie
  leuchtet, solange ein Zug einen Auftrag fährt.
- Tipps & Tricks: „Netz-Kombinator“.
