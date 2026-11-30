---
url: /de/start/design.md
---

# X-CMD Design Überblick

X-CMD ist ein modulares Kommandozeilen-Toolset, entwickelt mit **POSIX Shell** und **AWK**, optimiert auf die Anforderungen des Cloud-Zeitalters.
Es enthält einen [Paketmanager](/de/pkg/.md), der keine root-Rechte benötigt und Binärwerkzeuge aus Open-Source on demand herunterlädt und einbindet, um die Funktionalität zu erweitern und die Performance zu verbessern.

Das Entwurfsziel von X-CMD: **Kommandozeilen-Fähigkeiten erweitern statt vorhandene Werkzeuge vollständig zu ersetzen** — Erweiterbarkeit durch flexible Modularität.


## Erweiterte Kernfunktionen


::::ul
:::li Klassische Befehle verbessert
Erweiterungen als Wrapper für gängige POSIX-Befehle:
- [`x uname`](/de/mod/uname.md) - Hübsch formatierte Ausgabe für bessere Lesbarkeit
- [`x cd`](/de/mod/cd.md) - [cd-Modul](/de/mod/cd.md), verbessertes Verzeichniswechseln mit Schnellsprung
:::
:::li Werkzeuge on demand laden
Der eingebaute Paketmanager deckt gängige Szenarien ab:
- [`x jq`](/de/mod/jq.md) - Interaktive JSON-Verarbeitung in Kombination mit [fzf](/de/pkg/fzf.md)
:::
:::li Cloud-Dienste und KI-Zugriff
Zugriff auf Cloud-Dienste, umgesetzt mit Wrappern um `curl`:
- [`x gh`](/de/mod/gh.md) - [gh-Modul](/de/mod/gh.md), GitHub-Verwaltung mit freundlicher UI
- [`x gl`](/de/mod/gl.md), [`x gt`](/de/mod/gt.md), [`x cb`](/de/mod/cb.md) - [gl-Modul](/de/mod/gl.md), [gt-Modul](/de/mod/gt.md), [cb-Modul](/de/mod/cb.md) für GitLab, Gitee, Codeberg
- [`x tldr`](/de/mod/tldr.md) - [tldr-Modul](/de/mod/tldr.md), schnelle Abfrage von Befehlsbeispielen
- [`x openai`](/de/mod/openai.md), [`x gemini`](/de/mod/gemini.md) - [openai-Modul](/de/mod/openai.md), [gemini-Modul](/de/mod/gemini.md) für den Zugriff auf LLMs
:::
::::


## Fallstudie: tping-Modul

Das [tping-Modul](/de/mod/tping.md) ist ein typisches Beispiel für die Entwurfsphilosophie von X-CMD.

### Modulstruktur
`tping` besteht aus drei Teilen:
1. **Datenerhebung (run)**: Nutzt `curl`, um Telnet-Verbindungsdaten zu holen, behandelt Fehler und unterstützt alternative Downloads.
2. **Datenparsing (parse)**: Verarbeitet die Daten mit AWK, vereinheitlicht die Formate und sorgt für plattformübergreifende Kompatibilität.
3. **Datenvisualisierung (vis)**: Unterstützt CSV, TSV, JSON, Heatmaps, Balkendiagramme und weitere Formate zur Analyse durch den Nutzer.

Details zur Umsetzung: [tping-Quellcode](https://github.com/x-cmd/x-cmd/tree/main/mod/tping).

### Ist POSIX SHELL ineffizient? Warum shell/awk? Warum nicht mit Rust/Go entwickeln?

Viele fragen sich nach der Effizienz von shell/awk, aber bei Werkzeugen wie `tping` liegen die Performance-Engpässe hauptsächlich in der Geschwindigkeit des Verbindungsaufbaus, nicht in der Datenverarbeitung. Das von awk verarbeitete Datenvolumen ist meist gering, und sein Performance-Overhead ist auf modernen Rechnern vernachlässigbar.

Verglichen mit kompilierten Sprachen hat shell/awk weitere Vorteile:

- Binärdateien sind durch Befehlssatzarchitektur und Systemabhängigkeiten begrenzt und müssen für unterschiedliche Systeme, Befehlssätze und Abhängigkeitsbibliotheken verteilt werden, während shell/awk-Code auf fast allen Systemen läuft.
- Auf den Zielplattformen ist Textcode transparenter als ausführbare Binärdateien: Nutzer verstehen ihn leichter, Manipulationen lassen sich leichter erkennen, und Parameter lassen sich — oder sogar das Verhalten — durch direktes Ändern des Codes anpassen.

#### Warum nicht JS/TS/Python und andere Skriptsprachen

- **Geringe Rate vorinstallierter Software:** shell/awk bringt das Betriebssystem meist schon mit, JavaScript/TypeScript/Python müssen dagegen zusätzlich installiert werden.
- **Lange Startzeit:** Die Laufzeitumgebungen dieser drei haben längere Startzeiten als shell/awk, was in Szenarien mit schneller Reaktion zum Engpass werden kann.
- **Kompatibilitätsprobleme:** Python- und JavaScript-Laufzeiten laufen auf musl-basierten Linux-Distributionen nicht gut.
- **Effizienz bei der Textverarbeitung:** awk ist bei der Textverarbeitung sehr effizient.


## Mehrsprachigkeitsstrategie

Der Kern von X-CMD ist Shell/AWK, darauf beschränkt er sich aber nicht.
Für unterschiedliche Szenarien wählt X-CMD die passendste Implementierungssprache:
- Binärwerkzeuge: werden über [pkg](/de/pkg/.md) heruntergeladen und ausgeführt.
- Komplexe Szenarien: Die HTML-Bereinigung nutzt Deno (TypeScript), um Korrektheit und Effizienz zu gewährleisten.
- Modulentwicklung: verbindet Shell/AWK mit anderen Sprachen und balanciert damit Performance und Wartbarkeit.

### Beispiel
`x html clean` nutzt Deno, weil:
- die Verarbeitung mit regulären Ausdrücken an Grenzen stößt.
- HTML-Datenmengen groß sind und effizient verarbeitet werden müssen.
- Deno bessere Laufzeitsicherheit bietet.


## X-CMD als Shell-Werkzeugbibliothek: fehlende Funktionen für moderne SHELL-Skripte

X-CMD ist außerdem eine moderne Shell-Werkzeugbibliothek und bietet:
- JSON/YAML-Parsing.
- Terminal-UI-Komponenten.
- Eine einheitliche Schnittstelle zum Aufrufen von Befehlen.

> Hinweis: Vor v1 ist die Stabilität der Schnittstelle nicht garantiert. Empfehlenswert ist, den Fokus auf die Nutzung der Module zu legen, statt eine direkte Abhängigkeit von der Bibliotheksschnittstelle aufzubauen.


## Entwurfsprinzipien

Das Moduldesign von X-CMD folgt drei Prinzipien:

::::ul
:::li UI-orientiert
Verbesserte Kommandointeraktion, etwa [`ps`](/de/mod/ps.md), [`docker`](/de/mod/docker.md)
:::
:::li KI-orientiert
Integriertes LLM für intelligente Interaktion, siehe [AI-LLM](/de/start/ai-llm.md)
:::
:::li Kontinuierliches Erkunden
Befehle und Module werden laufend optimiert
:::
::::


## Kernkomponenten

### Leichtgewichtiger Paketmanager [pkg](/de/pkg/.md)
Unterstützt die Installation von:
- gängigen CLI-Werkzeugen (jq, busybox, ffmpeg usw.)
- moderner CLI (yq, exa, bat usw.)
- verschiedenen Laufzeiten (python, node, java usw.)
- verschiedenen Anwendungen und Werkzeugen

Rund 570 Werkzeuge wurden zusammengestellt und werden laufend aktualisiert. Volle Rücksicht auf die Netzwerkumgebung in China: alle Ressourcen liegen sowohl in China als auch international bereit, damit das Nutzererlebnis einheitlich bleibt.

### Cloud-Dienste und KI-CLI

::::ul
:::li Git-Plattform-CLI
- [`gh`](/de/mod/gh.md) - GitHub CLI, kleiner und mächtiger als die offizielle Go-Version
- [`gt`](/de/mod/gt.md) - Gitee-Unterstützung
- [`gl`](/de/mod/gl.md), [`cb`](/de/mod/cb.md) - GitLab, Codeberg (fertig, Veröffentlichung nach Tests ausstehend)
:::
:::li KI-Module
- [`openai`](/de/mod/openai.md), [`gemini`](/de/mod/gemini.md) - Zugriff auf LLMs
- [`txt`](/de/mod/txt.md), [`tran`](/de/mod/tran.md), [`co`](/de/mod/co.md) - Integration in den Kommandozeilen-Prozess
:::
:::li Öffentliche Cloud-API-CLI
In Entwicklung, vor der Veröffentlichung noch umfangreich zu testen
:::
::::


### Erweiterungen gängiger Befehle

- [`x git`](/de/mod/git.md), [`x githook`](/de/mod/githook.md), [`x gitconfig`](/de/mod/gitconfig.md)
- [`x cd`](/de/mod/cd.md) - [cd-Modul](/de/mod/cd.md), ähnlich wie `autojump`, `z`, aber in shell/awk geschrieben

### Weitere Module

- [`x theme`](/de/mod/theme.md) - [theme-Modul](/de/mod/theme.md), leichtgewichtiger Theme-Manager für bash/dash/ash/zsh
- [`x hub`](/de/mod/hub.md) - [hub-Modul](/de/mod/hub.md), Plattform für Skript-Veröffentlichung und -Deployment (demnächst)
- [`x ws`](/de/mod/ws.md) - [ws-Modul](/de/mod/ws.md), Projekt-Umgebungsverwaltung, die [env](/de/mod/env.md)/[pkg](/de/pkg/.md) kombiniert


## Erweiterung statt Ersetzung: Zusammenarbeit mit nativen Befehlen

X-CMD-Module sollen native Befehle nicht vollständig ersetzen, sondern sie erweitern und ergänzen. X-CMD konzentriert sich darauf, die Nutzung häufiger Funktionen über flexible Erweiterungsmechanismen zu verbessern — bequemere Interaktion und mächtigere Funktionen.

x-cmd versucht aus folgenden Gründen nicht, native Befehle vollständig zu ersetzen:

- **Unvollständige Funktionsabdeckung:** Jedes Versionsupdate der nativen Befehle kann Inkompatibilitäten mit sich bringen. Obwohl x-cmd häufiger aktualisiert wird, kapselt es nicht (und muss nicht) alle Funktionen der nativen Befehle. x-cmd konzentriert sich darauf, die Nutzung häufiger Funktionen (etwa 20 %) zu verbessern, statt eine vollständige funktionale Replikation anzustreben.
- **Die Stabilität nativer Befehle lässt sich nicht vollständig ersetzen:** Systemweit installierte native Befehle setzen in der Regel auf Stabilität. x-cmd legt mehr Wert auf bequemere Interaktion und ein besseres Nutzererlebnis, was aber nicht bedeutet, dass es die Stabilitätsvorteile nativer Befehle vollständig ersetzen könnte.

Hier, **am Beispiel des [docker](/de/mod/docker.md)-Moduls:**

- `x docker` kann alle docker-Subbefehle ausführen, das Modul konzentriert sich aber vor allem auf die Verwaltung gängiger Funktionen wie Images, Container, Netzwerke und Logs.
- Für diese gängigen Szenarien bietet x-cmd kürzere Aliase (z. B. zeigt `img` auf `image`; in interaktiven Umgebungen lässt sich `x docker` zu `xd` abkürzen) und reichhaltigere Visualisierungen.
- Für Skript-Szenarien bleiben die nativen `docker`-Befehle unter gleichen Bedingungen die erste Wahl.

**Der Wert von `x docker`:**

1. **Freundlichere interaktive Nutzung:** x-cmd bietet kürzere Befehle, Aliase und Visualisierungen, was gängige Operationen vereinfacht.
2. **Druck auf den nativen Befehlen nehmen:** Systemweit installierte native Befehle werden meist seltener aktualisiert, um Stabilität zu gewährleisten. x-cmd kann häufiger aktualisiert werden und nicht zwingende Verbesserungen der Nutzungserfahrung sowie Skript-Optimierungen liefern, ohne die Stabilität der nativen Befehle zu beeinträchtigen.
3. **Externe Befehlserweiterungen on demand herunterladen und nutzen:** x-cmd kann die Vorteile von Shell-Skripten nutzen, um externe Befehle bequem aufzurufen und die eigene Funktionalität zu erweitern. Solche Funktionen lassen sich wegen der begrenzten Binärgröße schwer in native Befehle integrieren. x-cmd kann die entsprechenden externen Befehle on demand herunterladen und so die Funktionen erweitern.

Zusammengefasst sind `x docker` und `docker` zwei verschiedene Werkzeuge. Obwohl wir beim Entwurf von `x docker` großen Wert auf die begriffliche Ausrichtung legen und vermeiden, dass ein und dasselbe Konzept unterschiedliche Implementierungen bekommt, hoffen wir, dass Nutzer es nicht als Ersatz für das Original ansehen.

Genauso lassen sich die genannten Prinzipien und Überlegungen auf andere Module übertragen, etwa `x git` <sup><code>xg</code></sup> vs `git`, `x lua` vs `lua`

## [Unterstütze uns](/de/start/support-us.md)

- X-CMD ist eine große und interessante Sammlung von Werkzeugen nach Unix-Philosophie.
- Mein Ziel ist, daraus eine sichere, transparente und mächtige Werkzeugsammlung zu machen.
- Sie begann mit Bash, nahm aber in shell/awk seine endgültige Form an und fügt sich nahtlos in moderne Skript-Ökosysteme, Binärwerkzeuge aus Open-Source, Cloud-Dienste und KI/LLM ein.
- Auf Unix/POSIX-Umgebungen aufbauend wird X-CMD zu einem unverzichtbaren Helfer für Open-Source-Entwickler werden, die kollektive Weisheit bündeln, um der Vorstellungskraft und Kreativität den Weg zu ebnen und unendliche Möglichkeiten zu eröffnen.

Jetzt laden wir alle ein:

- Schnelle Installation: `eval "$(curl https://get.x-cmd.com)"`
- Ausführlichere Installationsinfos: [start/install](/de/start/.md)
- Unterstütze uns [mehr](/de/start/support-us.md) (empfehle uns Freunden, gib uns einen Stern, kaufe unsere Hub-Services)

Danke für deine Unterstützung!
