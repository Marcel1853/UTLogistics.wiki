🇬🇧 [English version](Storage)

# Lager (für Fortgeschrittene)

> [!NOTE]
> Braucht die Forschung „UTL: Lager“ (nach „UTL: Ladesteuerung“) und die Map-Einstellung
> „Lager-Stationen erlauben“ (Standard an).

Ein Lager ist ein Bahnhof, der Waren annimmt und wieder abgibt, ein Puffer nah bei den Verbrauchern.
Statt dass jeder Abnehmer bei einem weit entfernten Anbieter holt, füllen Züge ab und zu das Lager auf,
und die Abnehmer in der Nähe bekommen ihre Waren von dort.

## Mindest und Höchst

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/lager-zwei-spalten.jpg" width="380" alt="Lager mit mehr als acht Waren in zwei Spalten">

Wähl im Stationsfenster die Rolle Lager. Der Abschnitt Lager fasst bis zu acht Waren (12, 16 oder 20 mit
den Forschungen „UTL: Lager II–IV“; mehr als acht stehen in zwei Spalten), jede mit Mindest und Höchst:

| Bestand | Was das Lager macht |
|---|---|
| **unter Mindest** | es fordert bis Höchst an, damit es sich nicht in vielen kleinen Fahrten auffüllt |
| **zwischen Mindest und Höchst** | es bietet an, was über Mindest liegt |
| **über Höchst** | es bietet auch an, was über Mindest liegt |

Sein Angebot zählt wie das eines normalen Anbieters: Bei gleicher Menge liefert die nähere Station, bei
gleichem Abstand geht ein normaler Anbieter vor. Ein Lager nah bei den Verbrauchern schlägt also einen
weit entfernten Anbieter, und ist der Anbieter belegt, hilft das Lager aus.

> [!IMPORTANT]
> Mindest und Höchst sind die Schwellen des Lagers. Die normalen Angebots- und Bedarfs-Schwellen gelten
> hier nicht.

Zwei Lager schieben sich nie Ware hin und her: Das eine bietet nur an, was über seinem Mindest liegt,
das andere fordert nur an, wenn es unter seinem liegt.

## Restladung

Mit „Restladung annehmen“ (Standard an) dürfen Züge ihre Restladung hier abladen, wie an einem Cleanup.
Welche Waren, stellst du im Cleanup-Abschnitt desselben Fensters ein. Waren ohne Grenzen bietet das Lager
ganz an, aber nur als Reserve; normale Anbieter gehen vor.

## Greifarme in beide Richtungen

Ein Lager muss an derselben Haltestelle laden und entladen. Die übliche Vanilla-Bauweise, alles auf
einer Gleisseite, je Wagen:

Entlade-Greifarm (Wagen → Kiste) → Umlade-Greifarm (Kiste → Kiste) → Lade-Greifarm (Kiste → Wagen)

Verbinde die Auftrags-Ausgabe der Haltestelle (rotes Kabel) mit den Entlade- und Lade-Greifarmen und gib
ihnen diese Bedingungen:

| Greifarm | Bedingung |
|---|---|
| Lade-Greifarm | **[UTL: Zug lädt hier] > 0** |
| Entlade-Greifarm | **[UTL: Zug lädt hier] = 0** |

Die Auftrags-Ausgabe sendet „UTL: Zug lädt hier“ und „UTL: Zug entlädt hier“, solange ein Lieferzug an
der Haltestelle steht (siehe [Auftrags-Ausgabe](Gemischte-Anbieter-und-Auftrags-Ausgabe#2-die-auftrags-ausgabe)).
Restladung hat keinen Auftrag, also wird sie mit „= 0“ auch entladen. Der Umlade-Greifarm läuft immer.
Verbinde alle Kisten (grün) mit Haltestelle bzw. Kombinator, damit das Lager seinen Bestand kennt.

Genauso baust du ein [Cleanup, das zurückgibt](Tanken-Cleanup-und-Depots#cleanup-gibt-zurück).

## Zum Anschauen

- Szenario „UTL-Lager“: ein Lager auf einem Rundkurs mit zwei Zügen, ein Cleanup, das zurückgibt, und
  vier kleine Beispiel-Strecken (zwei Lager, ein Lager mit Restladung, Cleanup-Stufen nebeneinander, ein
  Lager mit zwei Waren). Ein Fenster erklärt jeden Teil.
- Tipps & Tricks: „Lager (für Fortgeschrittene)“.
