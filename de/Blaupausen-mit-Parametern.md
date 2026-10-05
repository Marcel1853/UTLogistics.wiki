🇬🇧 [English version](Blueprints-with-parameters)

# Blaupausen mit Parametern

Eine Blaupause, die beim Platzieren fragt, welche Ware, wie viel und welche Rolle eine Station haben
soll – zwei Wege.

## 1. Wie im Basisspiel

In der Blaupause (Reiter **Parameter**) Ware, Menge oder Rolle zum Parameter machen; beim Platzieren
fragt Factorio die Werte ab. Damit das bei UTL geht, liegt an jeder Station ein unsichtbarer
Kombinator **„UTL-Einstellungen“**: Er enthält die Anforderungen, die Rolle (Signal **„UTL: Rolle“**:
1 Anbieter, 2 aktiver Anbieter, 3 Abnehmer, 4 Anbieter + Abnehmer, 5 Depot, 6 Tankstelle, 7 Cleanup,
8 Lager, 9 aktiver Anbieter + Abnehmer) und alle Werte, die vom Standard abweichen. Nach dem Bau
übernimmt UTL, was du gewählt hast.

> [!IMPORTANT]
> Factorio ordnet Zahl-Parameter **über den Wert** zu: Jede gleiche Zahl wird derselbe Parameter.
> Vorher im Stationsfenster unterschiedliche Zahlen eintragen (auch die Rolle beachten).

## 2. UTL-Parameter-Planer

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/parameter-allgemein.jpg" width="300" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/parameter-waren.jpg" width="300" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/parameter-werte.jpg" width="300" alt="">

Knopf **UTL-Parameter-Planer** in der Shortcut-Leiste (UTL-Logo mit Parameter-Zeichen):

1. Über die Station(en) ziehen – das Werkzeug verschwindet aus der Hand.
2. Ankreuzen, was beim Platzieren gefragt werden soll → **Blaupause erstellen**. Sie liegt in der
   Hand und in der Zwischenablage (**Strg + V**).
3. Platzieren: Die Blaupause verschwindet aus der Hand, ein kleines Fenster öffnet sich mit den
   Reitern **Allgemein**, **Waren**, **Werte**. Es zeigt nur, was zur gewählten Rolle gehört; die Rolle
   umzustellen baut es passend um.
4. **Übernehmen** – gilt für alle Stationen, die mit dieser Blaupause gesetzt wurden.

Abfragbar: Rolle, Netzwerk (vorhandenes oder neues), Anforderungen (mehrere Waren, **+** / **−**, Menge
mit einem Stapel vorbelegt), Zuglängen, max. Züge, Auftrags-/Depot-Ausgabe, Schwellen, Prioritäten,
gesperrte Slots, „Nur den Auftrag laden“, Tankstelle „Treibstoff anfordern“, Cleanup (alle/einzelne
Waren, Inhalt wieder anbieten), Lager (Grenzen, Restladung).

Die Fragen reisen mit der Blaupause, auch in der Bibliothek. Eine normale Blaupause einer so gebauten
Station fragt nicht – dafür wieder den Planer nehmen.
