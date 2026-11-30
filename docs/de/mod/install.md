---
url: /de/mod/install.md
---
# x install

Plattformübergreifender Installer — Software und Skills suchen und installieren, mit interaktiver Auswahl, automatisierter Best-Match-Auswahl für CI/CD oder strukturierter Ausgabe für KI-Agenten


::: tip x i ist eine Kurzform von x install — in jeder Hinsicht identisch.
x i bun ist dasselbe wie x install bun.
:::

::: tip Empfohlener Erkundungsweg:
1. x install --ls — alle erfasste Software auflisten (unterstützt --tsv-Ausgabe)
2. x install — ohne Argumente öffnet die interaktive fzf-Oberfläche zum Durchsuchen aller Software und Skills
3. x install &lt;Name&gt; — listet alle Installationsmethoden für die Software auf, interaktive Auswahl
4. x install &lt;Präfix&gt;/&lt;Name&gt; — Auswahl mit Präfix überspringen (z. B. brew/jq, best/bun)
:::

::: tip Präfixformat: Paketmanager/Software
brew/jq, apt/git, npm/express, pip/httpie, cargo/ripgrep

sys/bun — Systempaketmanager

best/jq — beste Methode automatisch wählen

skill/anthropics/pptx — allgemeiner Skill

clawhub/skill-vetter — Skill der Plattform clawhub.ai
:::

::: tip Nicht-interaktive Installation (CI, Skripte) mit --best, --sys, --withtool:
x install --best bun — automatische Auswahl nach Priorität

x install --sys bun — Systempaketmanager verwenden

x install --withtool brew bun — angegebenen Paketmanager verwenden

x install --best --priority brew,apt bun — benutzerdefinierte Priorität

Alle drei unterstützen Stapelinstallation und --printcmd (nur drucken, nicht ausführen):

x install --best --printcmd bun vim
:::

::: tip Skills mit dem Präfix skill/ oder clawhub/ installieren:
x install skill/anthropics/pptx

x install clawhub/skill-vetter

Standardmäßig werden Skills in die globale Umgebung installiert. Für Versionskontrolle oder Projektisolation x skill verwenden: https://x-cmd.com/mod/skill
:::

::: tip Arbeitsablauf für KI-Agenten (Claude Code, OpenClaw usw.):
1. x install --search &lt;Suchbegriff&gt; — aggregierte Suche über apt, brew, npm, skills.sh, clawhub.ai
2. x install --printinfo &lt;Software&gt; — Details und alle Installationsmethoden anzeigen
3. x install --best --printcmd &lt;Software&gt; — Installationsbefehl ansehen, dann ausführen

Die Ausgabe unterstützt --json, --tsv, --csv.
:::

::: tip Umgebungserkundung für KI-Agenten (Claude Code, OpenClaw usw.):
x install --env — Plattform-, Architektur- und Distributionsinformationen abrufen

x install --available-tool — alle unterstützten Paketmanager auflisten

x install --available-tool --installed — nur installierte Paketmanager anzeigen

Beide unterstützen die Ausgabe --json, --tsv, --csv.
:::


## Beispiele

Interaktive Oberfläche öffnen, um Software und Skills zu suchen, zu durchsuchen und zu installieren

```sh
x install
```

bun und vim interaktiv auswählen und installieren

```sh
x install bun vim
```

Skills im Format skill/* oder clawhub/* installieren

```sh
x install skill/anthropics/pptx clawhub/skill-vetter
```

Beste Methode zur Installation von bun automatisch auswählen

```sh
x install --best bun
```

bun mit brew priorisiert installieren, andernfalls xpkg

```sh
x install --best --priority brew,xpkg bun
```

vim und bun mit brew installieren

```sh
x install --withtool brew vim bun
```

Den besten Installationsbefehl für bun ansehen, ohne ihn auszuführen

```sh
x install --best --printcmd bun
```

brew-Installationsbefehl für bun ansehen, ohne ihn auszuführen

```sh
x install --withtool brew --printcmd bun
```

Detaillierte Informationen und alle Installationsmethoden für bun ausgeben

```sh
x install --printinfo bun
```

bun-Informationen im JSON-Format für KI-Agenten ausgeben

```sh
x install --printinfo --json bun
```

Neueste Projektkarte für jq darstellen (Beliebtheit, letzte Aktivität, Scorecard)

```sh
x install --report jq
```

Installationsmethoden und Projektkarte für jq zusammen anzeigen

```sh
x install --info jq
```

Software und Skills über mehrere Quellen hinweg suchen

```sh
x install --search ppt
```

Informationen zur aktuellen Systemumgebung ausgeben

```sh
x install --env
```

Alle im install-Modul erfasste Software auflisten

```sh
x install --ls
```

Alle in der aktuellen Umgebung unterstützten Paketmanager auflisten

```sh
x install --available-tool
```

Die Ressourcendateien von x install aktualisieren

```sh
x install --update
```
## Einführung



install ist ein Modul, das Nutzern hilft, schnell verschiedene Software zu installieren. Es findet schnell den zum aktuellen System passenden Installationsbefehl und führt ihn aus, um die Software zu installieren.

Das Modul soll die Suche nach Installationsbefehlen vereinfachen. So musst du nicht in komplexen Webseiten herumklicken und springst nicht ständig zwischen Browser und Entwicklungsumgebung hin und her, sondern kannst dich mehr auf das Entwickeln konzentrieren.



## Hauptmerkmale


1. **Einfach und klar**: Es nennt direkt den Installationsbefehl und die Quelle der Software, ohne weitere überflüssige Informationen.
2. **Schnell**: Der Installationsbefehl stammt aus einem vorbereiteten install-Ressourcenpaket statt aus dem Netz. Du bist daher nicht von der Netzwerkgeschwindigkeit abhängig.
3. **Umfassend**: Für eine angegebene Software werden so viele Installationswege wie möglich angeboten, um unterschiedliche Einsatzszenarien möglichst gut abzudecken. Zugleich wird das install-Ressourcenpaket regelmäßig gepflegt und aktualisiert.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x install --ls](/de/mod/install/--ls.md) | Alle vom install-Modul unterstützten Software auflisten |
| [x install --report](/de/mod/install/--report.md) | Die neueste Projektkarte (Beliebtheit, letzte Aktivität, Scorecard) für eine Software darstellen |
| [x install --info](/de/mod/install/--info.md) | Installationsanleitung und Projektkarte einer Software gemeinsam ausgeben |
| [x install --fzf](/de/mod/install/--fzf.md) | Die interaktive fzf-Oberfläche für das install-Modul aktivieren |
| [x install --printinfo](/de/mod/install/--printinfo.md) | Detaillierte Informationen und alle Installationsmethoden für eine Software ausgeben (ohne Ausführung) |
| [x install --printcmd](/de/mod/install/--printcmd.md) | Nur die Installationsbefehle für eine Software ausgeben (ohne Ausführung) |
| [x install --available-tool](/de/mod/install/--available-tool.md) | In der aktuellen Umgebung verfügbare Paketmanager abfragen |
| [x install --run](/de/mod/install/--run.md) | Den Installationsbefehl ausführen, um Software zu installieren (standardmäßig interaktive Auswahl) |
| [x install --best](/de/mod/install/--best.md) | Die beste Installationsmethode anhand der Priorität automatisch auswählen |
| [x install --sys](/de/mod/install/--sys.md) | Mit dem Systempaketmanager installieren (brew, apt, dnf, apk usw.) |
| [x install --withtool](/de/mod/install/--withtool.md) | Mit einem angegebenen Paketmanager installieren |
| [x install --search](/de/mod/install/--search.md) | [EXPERIMENTELL] Software und Skills über mehrere Paketquellen und Skill-Plattformen hinweg suchen |
| [x install --env](/de/mod/install/--env.md) | Informationen zur aktuellen Systemumgebung ausgeben |
| [x install --update](/de/mod/install/--update.md) | Indexinformationen aktualisieren |
