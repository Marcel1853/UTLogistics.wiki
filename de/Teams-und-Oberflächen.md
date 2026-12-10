🇬🇧 [English version](Teams-and-surfaces)

# Teams und Oberflächen

UTL hält Teams und Oberflächen auseinander.

## Teams (Forces)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/admin-fenster.jpg" width="760" alt="Fenster /utl-admin: Team wählen, Leiter und Werte setzen">

Jedes Team arbeitet für sich:

- Züge, Depots, Tankstellen und Cleanups arbeiten nur mit Stationen des eigenen Teams.
- Netzverbindungen gelten je Team. Ein Stern von Team Rot hat mit Team Blau nichts zu tun.
- Der UTL-Manager zeigt nur dein eigenes Team.
- Zwei Teams dürfen dieselben Netz- und Stationsnamen benutzen, ohne sich zu stören. Das ist wichtig,
  weil Fahrpläne im Spiel nur Namen kennen, keine Teams.
- Ein Zug, der am Depot eines anderen Teams landet, gilt dort nicht als frei. Er fährt zu einem Depot
  seines eigenen Teams.
- Team-Leiter geben Mitgliedern Rechte (pausieren, Netze verbinden, Team-Werte) im Reiter Rechte des Managers,
  siehe [UTL-Manager](UTL-Manager-und-Warnungen#rechte). „Alles pausieren“ gilt nur fürs eigene Team.
- Jedes Team kann eigene Lade-Werte haben, verwaltet von seinen Team-Leitern, siehe
  [Einstellungen](Einstellungen#mit-teams).

> [!NOTE]
> Die Team-Trennung ist mit Tests und dem Szenario „UTL-Teams“ geprüft, aber noch nicht in einem echten
> Mehrspieler-Spiel ausprobiert. Rückmeldungen sind willkommen.

Zum Ausprobieren gibt es das Szenario „UTL-Teams (vier Teams)“: vier Teams mit gleichen Stationsnamen.
Das Team wechselst du mit `/utl-team rot` (nur in diesem Szenario), siehe
[Szenarien und Tipps](Szenarien-und-Tipps).

## Oberflächen (Space Age)

<img src="https://raw.githubusercontent.com/wiki/Marcel1853/UTLogistics/images/shots/de/vulcanus.jpg" width="760" alt="Dasselbe Netz auf Vulcanus">

Jede Oberfläche arbeitet für sich. Zusammen kommt nur, was auf derselben Oberfläche steht:

- Nauvis und Vulcanus brauchen jeweils eigene Depots und Züge.
- Netzverbindungen gelten je Oberfläche, auch wenn die Netze gleich heißen.
- Tankstellen und Cleanups auf einer anderen Oberfläche zählen nicht.
- Im UTL-Manager wählst du den Planeten neben der Lupe, siehe
  [UTL-Manager und Warnungen](UTL-Manager-und-Warnungen#mehrere-planeten-nur-space-age).

> [!IMPORTANT]
> Mit Space Age gibt es keine Lieferungen zwischen Oberflächen, weil Züge den Planeten nicht wechseln
> können. Mit Space Exploration fahren Züge dagegen durch den Weltraumaufzug zwischen Planet und Orbit,
> siehe [Weltraumaufzug](Weltraumaufzug).
