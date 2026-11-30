---
url: /de/mod/get-started.md
---

# Was ist ein Modul (mod) in x-cmd

In **X-CMD** ist die Funktionalität in **Module (mod)** organisiert. Jedes Modul ist eine eigenständige Funktionseinheit mit relativ klarer Eingabe und Ausgabe. Du musst dich nicht mit der internen Implementierungslogik befassen; du rufst es einfach auf. Zum Beispiel:

```bash
x path   # Öffne das von X-CMD bereitgestellte PATH-Verwaltungs-TUI
x ip     # Ermittle lokale und öffentliche IP-Adressen
x ascii  # Zeige die ASCII-Tabelle an
```

So kannst du Module wie „Bausteine“ flexibel kombinieren und schnell Workflows bauen, die zu deinen Bedürfnissen passen.

---

**Sowohl Menschen als auch KI-Agenten können diese Module über eine einzige Schnittstelle `x <mod>` aufrufen. Das ist im Zeitalter der KI besonders wichtig:**

::::ul
:::li Eine gemeinsame Sprache für Menschen und KI
Klassische CLI-Werkzeuge haben völlig unterschiedliche Syntaxen und Argumentkonventionen — Menschen tun sich schwer, sie sich zu merken, und KI macht beim Generieren von Befehlen leicht Fehler.<br>
`x <mod>` bietet eine einheitliche Grammatik, die Menschen und KI-Agenten gleichermaßen verstehen und nutzen können — derselbe Befehl lässt sich von Hand tippen oder von KI erzeugen und ausführen, ganz ohne Übersetzung.
:::

:::li Automatische Installation bei Bedarf, null manuelle Einrichtung
KI-Agenten brauchen häufig Werkzeuge wie jq, python oder ffmpeg, um Aufgaben zu erledigen. Fehlen sie, stockt der Ablauf.<br>
X-CMD-Module laden die benötigten Werkzeuge beim ersten Aufruf automatisch herunter — ganz ohne root-Rechte. Die KI muss nicht herausfinden, „wie man installiert“; es funktioniert einfach.
:::

:::li Plattformübergreifend dasselbe Verhalten
Derselbe Befehl `x <mod>` verhält sich auf macOS, Linux und in Containern identisch.<br>
Für die KI heißt das: einmal einen Befehl erzeugen und überall ausführen — plattformspezifische Logik ist nicht nötig.
:::

:::li Alles dabei
Ein einzelnes Installationsskript entsperrt mehr als 100 Module: Cloud-API-Aufrufe, Paketverwaltung, Git-Operationen, Datenverarbeitung und mehr.<br>
Gib einem KI-Agenten eine frische Maschine, installiere X-CMD, und er hat eine vollständige Toolchain — Werkzeuge musst du nicht einzeln installieren und konfigurieren.
:::
::::

## Modulkategorien und Funktionsumfang

Die von X-CMD bereitgestellten Module lassen sich grob in folgende Kategorien einteilen:

::::ul
:::li KI-Agenten und große Sprachmodelle
Rufe gängige große Sprachmodelle, lokale Inferenz-Engines oder KI-Agenten für Coding-Aufgaben direkt aus der Kommandozeile auf.

- **KI-Agenten**: [openclaw](/de/mod/openclaw), [claude](/de/mod/claude), [codex](/de/mod/codex)
- **Sprachmodelle in der Cloud**: [openai](/de/mod/openai), [gemini](/de/mod/gemini), [moonshot](/de/mod/moonshot)
- **Lokale Sprachmodelle**: [llmf](/de/mod/llmf), [ollama](/de/mod/ollama), [whisper](/de/mod/whisper)
:::

:::li Basisfunktionen und Kapselung
Diese Module bieten häufig genutzte **shell/awk Basisfunktionen**, die das Schreiben von Skripten und die tägliche Entwicklung erleichtern.

- **String-Verarbeitung**: Modul [str](/de/mod/str)
- **Test-Assertions**: Modul [assert](/de/mod/assert)
:::

:::li Systembefehle verbessern
Bestehende Systemwerkzeuge werden ergänzt und umgebaut, damit sie intuitiver und benutzerfreundlicher werden.

- **Erweiterungen der Paketverwaltung**: [apt](/de/mod/apt), [apk](/de/mod/apk), [dnf](/de/mod/dnf), [pacman](/de/mod/pacman), [brew](/de/mod/brew)
- **Erweiterungen bei Systemwerkzeugen**: wie [ps](/de/mod/ps), [id](/de/mod/id)
- **Packen und Entpacken**: [z/uz](/de/mod/zuz)
:::

:::li Kommandozeilen-Werkzeuge herunterladen und erweitern
X-CMD bietet einen einheitlichen Mechanismus, um vorhandene Werkzeuge zu holen und zu erweitern:

- **Erweiterungen auf Basis von pkg**: wie [jq](/de/mod/jq), [python](/de/mod/python), [ffmpeg](/de/mod/ffmpeg)
- **Erweiterungen auf Basis offizieller Skripte**: wie [asdf](/de/mod/asdf), [brew](/de/mod/brew)
:::

:::li Leichtgewichtige Clients für Cloud-Dienste
Leichtgewichtige Clients, implementiert mit shell/awk/curl, um Cloud-Dienste oder APIs schnell aufzurufen.

- **Code-Hosting**: [GitHub](/de/mod/gh), [Gitee](/de/mod/gt), [GitLab](/de/mod/gl)
- **Cloud-Dienste**: [gddy](/de/mod/gddy) für GoDaddy, [bwh](/de/mod/bwh) für Bandwagon
- **SaaS/Datendienste**: [shodan](/de/mod/shodan), [hn](/de/mod/hn), [cht](/de/mod/cht), [tldr](/de/mod/tldr)
:::

:::li Module für Entwicklung, Test und Betrieb
Diese Module richten sich an professionelle Anwender und decken viele Ebenen ab, von der Umgebungsverwaltung bis zur Verschönerung des Terminals:

- **Entwicklungswerkzeuge**: [git](/de/mod/git), [gitconfig](/de/mod/gitconfig), [githook](/de/mod/githook)
- **Umgebungsverwaltung**: Paketverwaltung ohne Root-Rechte mit [pkg](/de/pkg/), [env](/de/mod/env)
- **Betrieb und Verschönerung**: Terminal-Themenmodule für Umgebungen mit mehreren Servern: [theme](/de/mod/theme)
- **Hilfswerkzeuge**: [ascii](/de/mod/ascii)
:::
::::
