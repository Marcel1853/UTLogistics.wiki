🇬🇧 [English version](Network-combinator)

# Netz-Kombinator

> [!NOTE]
> Neu in 0.0.9. Braucht die Forschung **„UTL: Netz-Kombinator“** (nach „UTL: Ladesteuerung“, mit blauer Wissenschaft).

Der **UTL-Netz-Kombinator** gibt den Zustand eines UTL-Netzes als Signale aus. Er steuert selbst
nichts – was mit den Signalen passiert (Lampe, Anzeige, Frachtlandeplattform …), verdrahtest du.

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/netz-kombinator.jpg" width="760" alt="Fenster des Netz-Kombinators, Modus Bedarf">

## Einstellen

Klick auf den Kombinator öffnet sein Fenster:

| Feld | Wirkung |
|---|---|
| **Netz** | welches Netz er ausliest – auf seiner Oberfläche und für sein Team |
| **Mit verbundenen Netzen** | verbundene Netze (Stern) mitzählen, siehe [Netzwerke](Netzwerke) |
| **Ausgabe** | einer der vier Modi unten |
| **Unterwegs mitzählen** | beim Bestand auch Ware zählen, die gerade in Zügen zu Abnehmern fährt |

Unten zeigt das Fenster, was er gerade ausgibt.

## Die vier Modi

| Modus | Signale |
|---|---|
| **Bestand** | je Ware, was Anbieter im Netz anbieten (bei Lagern: was über Mindest liegt) |
| **Lagerbestand** | je Ware, was in den [Lagern](Lager) des Netzes liegt |
| **Fehlmenge** | je Ware, was Abnehmer brauchen und im Netz niemand anbietet |
| **Züge** | eigene UTL-Signale, siehe unten |

Im Modus **Züge** zählen die Züge, deren Heimatdepot in diesem Netz liegt:

| Signal | Bedeutung |
|---|---|
| UTL: Züge gesamt | alle Züge des Netzes |
| UTL: Züge frei im Depot | warten auf einen Auftrag |
| UTL: Züge unterwegs | fahren einen Auftrag |
| UTL: laufende Lieferungen | Aufträge im Netz |
| UTL: Züge knapp an Treibstoff | sollten bald tanken |
| UTL: Züge ohne Weg | finden keinen Weg |
| UTL: Züge aus verbundenen Netzen hier im Einsatz | fremde Züge helfen hier aus |
| UTL: Züge dieses Netzes in anderen Netzen | eigene Züge helfen anderswo aus |

Die Werte frischen sich etwa einmal pro Sekunde auf.

## Beispiele

- **Lampe:** Modus „Fehlmenge“, Lampe mit Bedingung **[Kupferplatte] > 0** – sie leuchtet, sobald
  Kupfer fehlt.
- **Zu wenige Züge:** Modus „Züge“, Bedingung **[UTL: Züge frei im Depot] = 0** – Zeit für mehr Züge.
- **Space Age:** Modus „Fehlmenge“ per Kabel an die **Frachtlandeplattform** und dort
  „Anforderungen setzen“ einschalten – was im Schienennetz fehlt, wird aus dem Orbit angefordert.
  UTL selbst schickt nichts an Plattformen.

## Zum Anschauen

- Szenario **„UTL-Beispiele“**: am Startplatz ein Netz-Kombinator im Modus „Züge“ mit Lampe – sie
  leuchtet, solange ein Zug einen Auftrag fährt.
- Tipps & Tricks: **„Netz-Kombinator“**.
