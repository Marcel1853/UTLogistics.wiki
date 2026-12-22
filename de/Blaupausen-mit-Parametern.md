🇬🇧 [English version](Blueprints-with-parameters)

# Blaupausen mit Parametern

Du kannst eine Blaupause bauen, die beim Platzieren fragt, welche Ware, wie viel und welche Rolle eine
Station bekommen soll. Dafür gibt es zwei Wege.

## 1. Wie im Basisspiel

Mach im Reiter Parameter der Blaupause Ware, Menge oder Rolle zum Parameter; beim Platzieren fragt
Factorio die Werte ab. Damit das mit UTL klappt, hat jede Station einen unsichtbaren Kombinator
„UTL-Einstellungen“. Darin stehen die Anforderungen, die Rolle und alle Werte, die vom Standard
abweichen. Die Rolle ist das Signal „UTL: Rolle“: 1 Anbieter, 2 aktiver Anbieter, 3 Abnehmer, 4 Anbieter
+ Abnehmer, 5 Depot, 6 Tankstelle, 7 Cleanup, 8 Lager, 9 aktiver Anbieter + Abnehmer. Nach dem Bau
übernimmt UTL, was du gewählt hast.

> [!IMPORTANT]
> Factorio ordnet Zahl-Parameter über den Wert zu, gleiche Zahlen werden also derselbe Parameter. Trag
> vorher im Stationsfenster unterschiedliche Zahlen ein und denk auch an die Zahl der Rolle.

## 2. UTL-Parameter-Planer

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/parameter-allgemein.jpg" width="300" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/parameter-waren.jpg" width="300" alt=""> <img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/parameter-werte.jpg" width="300" alt="">

Einfacher geht es mit dem UTL-Parameter-Planer, einem Knopf in der Shortcut-Leiste (UTL-Logo mit
Parameter-Zeichen):

1. Zieh über die Station oder die Stationen. Das Werkzeug verschwindet aus der Hand.
2. Kreuz an, was beim Platzieren gefragt werden soll, und klick „Blaupause erstellen“. Die Blaupause
   liegt jetzt in der Hand und in der Zwischenablage (Strg + V).
3. Platzier sie. Die Blaupause verschwindet aus der Hand, und ein kleines Fenster mit den Reitern
   Allgemein, Waren und Werte geht auf. Es zeigt nur, was zur gewählten Rolle gehört; stellst du die
   Rolle um, passt sich das Fenster an.
4. Klick „Übernehmen“. Das gilt für alle Stationen, die mit dieser Blaupause gesetzt wurden. Die Haltestellen behalten ihre Namen.

Abfragen kannst du: Rolle, Netzwerk (vorhanden oder neu), Anforderungen (mehrere Waren mit + / −, Menge
mit einem Stapel vorbelegt), Zuglängen, max. Züge, Auftrags-/Depot-Ausgabe, Schwellen, Prioritäten,
gesperrte Slots, „Nur den Auftrag laden“, „Treibstoff anfordern“ bei Tankstellen, Cleanup-Waren (alle
oder einzeln, Inhalt wieder anbieten) sowie Lager-Grenzen und Restladung.

Die Fragen bleiben bei der Blaupause, auch in der Bibliothek. Eine normale Blaupause einer so gebauten
Station fragt nichts; dafür nimmst du wieder den Planer.
