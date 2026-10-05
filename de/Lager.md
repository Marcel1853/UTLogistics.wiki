🇬🇧 [English version](Storage)

# Lager (für Fortgeschrittene)

> [!NOTE]
> Neu in 0.0.8. Braucht die Forschung **„UTL: Lager“** (nach „UTL: Ladesteuerung“) und die
> Map-Einstellung **„Lager-Stationen erlauben“** (Standard: an).

Ein **Lager** ist ein Bahnhof, der annimmt **und** abgibt – ein Puffer nahe bei den Verbrauchern.
Statt dass jeder Abnehmer bei einem weit entfernten Anbieter holt, füllen Züge ab und zu das Lager
auf, und die Abnehmer in der Nähe werden von dort beliefert.

## Mindest und Höchst

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/lager-zwei-spalten.jpg" width="380" alt="Lager mit mehr als acht Waren in zwei Spalten">

Im Stationsfenster die Rolle **Lager** wählen. Der Abschnitt **Lager** hat bis zu acht Waren – mit den Forschungen **„UTL: Lager II–IV“** 12, 16
oder 20 (ab mehr als acht in zwei Spalten) –, je mit
**Mindest** und **Höchst**:

| Bestand | Was das Lager tut |
|---|---|
| **unter Mindest** | es fordert an – **bis Höchst**, damit es sich nicht in vielen kleinen Fahrten auffüllt |
| **zwischen Mindest und Höchst** | es bietet an, was über dem Mindest liegt |
| **über Höchst** | es bietet ebenso an, was über dem Mindest liegt |

Das Angebot zählt **wie bei einem normalen Anbieter**: Bei gleicher Menge liefert der nähere, bei
gleichem Abstand geht ein normaler Anbieter vor. Ein Lager nahe bei den Verbrauchern gewinnt also
gegen einen weit entfernten Anbieter – und ist der Anbieter belegt, hilft das Lager aus.

> [!IMPORTANT]
> Mindest und Höchst sind die Schwellen eines Lagers – die allgemeinen Angebots- und
> Bedarfs-Schwellen gelten hier nicht.

**Zwei Lager schieben sich Ware nie hin und her:** Das eine bietet nur an, was über seinem Mindest
liegt, das andere fordert nur unter seinem Mindest an.

## Restladung

**„Restladung annehmen“** (Standard: an): Züge mit Restladung dürfen sie hier abladen, wie an einem
Cleanup. Welche Waren, stellt der Cleanup-Abschnitt im selben Fenster ein. Waren ohne Grenzen bietet
das Lager ganz an, aber nur als Reserve – normale Anbieter gehen vor.

## Greifarme in beide Richtungen

Ein Lager muss an derselben Haltestelle laden **und** entladen. Die übliche Vanilla-Bauweise, alles
auf einer Gleisseite, je Wagen:

**Entlade-Greifarm** (Wagen → Kiste) → **Umlade-Greifarm** (Kiste → Kiste) → **Lade-Greifarm**
(Kiste → Wagen)

Die **Auftrags-Ausgabe** der Haltestelle (rotes Kabel) an Entlade- und Lade-Greifarme verdrahten und
als Bedingung setzen:

| Greifarm | Bedingung |
|---|---|
| Lade-Greifarm | **[UTL: Zug lädt hier] > 0** |
| Entlade-Greifarm | **[UTL: Zug lädt hier] = 0** |

Die Auftrags-Ausgabe meldet **„UTL: Zug lädt hier“** und **„UTL: Zug entlädt hier“**, solange ein
Lieferzug an der Haltestelle steht (siehe
[Auftrags-Ausgabe](Gemischte-Anbieter-und-Auftrags-Ausgabe#2-die-auftrags-ausgabe)). Restladung hat
keinen Auftrag und wird mit „= 0“ ebenfalls entladen. Der Umlade-Greifarm läuft immer. Alle Kisten
(grün) an Haltestelle bzw. Kombinator verdrahten, damit das Lager seinen Bestand kennt.

Dieselbe Bauweise passt für einen [Cleanup, der zurückgibt](Tanken-Cleanup-und-Depots#cleanup-gibt-zurück).

## Zum Anschauen

- Szenario **„UTL-Lager“**: ein Lager auf einem Rundkurs mit zwei Zügen, ein Cleanup, der zurückgibt,
  und vier kleine Beispiel-Strecken (zwei Lager, Lager nimmt Restladung, Cleanup-Stufen im Vergleich,
  Lager mit zwei Waren). Ein Fenster erklärt jeden Teil.
- Tipps & Tricks: **„Lager (für Fortgeschrittene)“**.
