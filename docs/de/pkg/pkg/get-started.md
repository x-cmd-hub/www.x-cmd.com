---
url: /de/pkg/get-started.md
---

# X-CMD Package – Schnellstart

## Zweck

Das X-CMD-pkg-System ist entstanden, um folgende Probleme zu lösen:

1. X-CMD-Module bekommen eine sichere, zuverlässige und effiziente Unterstützung durch Binärtools
2. Ingenieure ohne Privilegien (root-Zugriff) bekommen eine leichtgewichtige Möglichkeit, Binärtools herunterzuladen und zu installieren
3. Verfügbarkeit für chinesische Nutzer in China wird garantiert -- mit eigener Hosting- und Beschleunigungslösung

## `env`-Modul

Bei der Umsetzung haben wir einen Großteil der Installations- und Verwaltungslogik für Pakete in das `pkg`-Modul gelegt. Zusätzlich haben wir in `pkg` viele Funktionen eingeführt. Das Konzept `sphere` (pkgsphere, angelehnt an Biosphere II) erlaubt es dir zum Beispiel, `pkg` in unterschiedlichen `spheres` zu installieren.
<br>Du kannst je nach Arbeitsbedarf die passende `sphere`-Umgebung aktivieren -- dieses Feature wird in kommenden Modulen wie [`ws`](/de/mod/ws.md) besser unterstützt.

**Das `pkg`-Modul ist relativ komplex -- deshalb haben wir das [env](/de/mod/env.md)-Modul eingeführt, das eine einfachere Schnittstelle und einfachere Konzepte hat:**

<div style="white-space: nowrap;">

| Beschreibung | Befehl |
|-------------|---------|
| Interaktiv installierbare Pakete ansehen | [x env](/de/mod/env.md) |
| Installierte Pakete ansehen | [x env ls](/de/mod/env/ls.md) |
| Paket installieren | [x env use](/de/mod/env/use.md) &lt;package> |
| Paket deinstallieren<br>Speicher freigeben | [x env unuse](/de/mod/env/unuse.md) &lt;package> <br> [x env gc](/de/mod/env/gc.md) &lt;package> |
| Paket nur in der aktuellen Shell installieren und nutzen | [x env try](/de/mod/env/try.md) &lt;package> <br> [x env untry](/de/mod/env/untry.md) &lt;package> |

</div>

## Allgemeine Nutzung

Für häufig genutzte Pakete, z. B. [jq](/de/pkg/jq.md) :

1. **Direkte Nutzung** : Direkt mit `x jq` ausführen
2. **Globale Installation** : Nach `x env use jq` den Befehl `jq` verwenden
3. **Temporäre Installation** : Nach `x env try jq` den Befehl `jq` verwenden (durch Ändern der Umgebungsvariable PATH wird er in der Shell der aktuellen Sitzung wirksam)

## Hinweise zur Nutzung

1. Grundsätzlich brauchst du weder `env` noch `pkg`, um Software zu installieren; du nutzt einfach `x <package_name>`, und x-cmd **lädt das Paket bei Bedarf herunter** und führt es direkt aus. <br> **Beachte aber, dass dabei keine Installation stattfindet**, das heißt, du kannst es nicht direkt unter `<package_name>` aufrufen. In diesem Modus lässt sich die Software nur über `x <package_name>` starten, <u>und dieser Modus ist bequem und verunreinigt deine Umgebung nicht</u>.
2. Du kannst die Software auch installieren. Am Beispiel jq: `x env try jq` installiert `jq` in der aktuellen Umgebung, sodass du `jq` als `<package_name>` verwenden kannst. So installierte Software verändert die Umgebungsvariablen der aktuellen Shell, wirkt sich aber nicht auf andere Shells aus.
3. Die globale Installation mit `x env use jq` legt das Binary von `jq` im bin-Verzeichnis von x-cmd ab (dieses Verzeichnis wird beim Laden von x-cmd automatisch zu `$PATH` hinzugefügt), sodass es ab diesem Punkt auch andere Shells nutzen können.

Im oben beschriebenen Fall 3 gibt es nur sehr wenige Ausnahmen -- Software, die nach der Installation noch <u>Umgebungsvariablen benötigt</u>.
<br>Zum Beispiel verlangen frühere Versionen der Java-Umgebung, dass `JAVA_HOME` gesetzt wird.
<br>Dann laden nur die aktuelle Shell (die Shell, die `x env use` aufgerufen hat) und alle danach gestarteten Shell-Umgebungen die betreffenden Umgebungsvariablen; andere Shell-Umgebungen bemerken zwar, dass das Java-Binary existiert, haben aber `JAVA_HOME` nicht konfiguriert. In diesem Fall kannst du die entsprechende Shell-Umgebung neu starten oder `x env boot java` verwenden.

Der beschriebene Entwurfsprozess ist komplex, aber nicht zu vermeiden. Für die meisten Nutzer reicht `x <package_name>`. Wer mehrere Versionen mehrerer Software verwalten muss und dabei auch Umgebungsvariablen braucht (das sind nicht viele), wird sehen, dass x-cmd dieses Problem richtig angeht: Es macht es offengelegt und löst es auf die effizienteste und klarste Weise teilweise. Die verbleibende Komplexität (Flexibilität), die Anpassung und Entscheidungen von dir braucht, liegt weiterhin bei dir.

---

**Für manche `pkg` bieten wir sogar gleichnamige Module zur Erweiterung an:**

- Wir wollen jq zum Beispiel mit KI erweitern, deshalb gibt es das [jq](/de/mod/jq.md)-Modul.
- Du kannst das jq-Modul direkt mit `x jq` aufrufen; es nutzt das pkg-System von x-cmd, um das jq-Paket bei Bedarf herunterzuladen, und erweitert das jq-Binary im Rahmen der Fähigkeiten von x-cmd.
- Wenn du direkt das native jq aufrufen willst, installierst du einfach das Paket und rufst `jq` direkt auf. Falls eine Installation nötig ist:
    - Du kannst `x env use jq` oder `x env try jq` verwenden
    - Oder du nutzt [`x install jq`](/de/install/jq.md): x-cmd tut sein Bestes, um dir mit dem [install](/de/mod/install.md)-Modul die passendste Installationsmethode zu finden.
