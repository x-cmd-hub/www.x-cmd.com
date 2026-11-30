---
url: /de/mod/eget/cookbook-1.md
---
# Die unverzichtbaren Open-Source-KI-Tools von 2026 — alle mit x eget installiert

Es ist 2026, und KI-Coding-Tools sind überall. Claude Code, Codex CLI, OpenCode – für viele Entwickler sind sie zum Alltag geworden. Die Werkzeuge selbst sind großartig, aber nach einiger Zeit tauchen ein paar Schmerzpunkte auf: Tokens verbrauchen sich zu schnell, man jongliert mehrere Agents gleichzeitig, und man weiß nie genau, was jeder Agent gerade treibt. Im Folgenden schauen wir uns die Werkzeuge an, die genau diese Schmerzpunkte angehen:

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```

## rtk: Das sollte jeder Entwickler mit KI-Fokus installieren

[rtk-ai/rtk](https://github.com/rtk-ai/rtk), 68k Stars.

```bash
x eget use rtk
```

Ganz einfach gesagt: Es ist ein CLI-Proxy – er sitzt zwischen deinem KI-Agenten und der Shell und komprimiert die Kommandoausgabe, bevor sie an das Modell geht.

Stell dir vor: Du bittest Claude Code, beim Debuggen zu helfen. Es führt `ls`, `cat`, `grep`, `git diff`, `cargo test` hintereinander aus. Die Ausgabe jedes Befehls landet im Kontextfenster, und das meiste davon ist Rauschen, das das Modell gar nicht braucht. rtk filtert und komprimiert diese Ausgaben intelligent. Die offizielle Zahl lautet: 60–90 % Token-Ersparnis.

Aus eigener Erfahrung gilt: **Die Token-Ersparnis ist nett, der eigentliche Gewinn sind aber schnellere Antworten**. Wenn das Kontextfenster nicht bis unters Limit vollgepackt ist, antwortet der Agent spürbar schneller und vergisst auch eher einmal den früheren Kontext mitten im Gespräch. Bei Rust-Projekten ist das besonders deutlich: Die Fehlerausgaben von `cargo test` können hunderte Zeilen lang sein, und rtk reduziert sie auf das, was wirklich zählt.

Es ist eine einzelne Rust-Binärdatei mit einem Overhead von unter 10 ms und unterstützt Filterregeln für über 100 Befehle. Damit ist praktisch jedes CLI-Werkzeug abgedeckt, das du im Alltag der Entwicklung anfasst.

## abtop: Auf einen Blick sehen, was deine Agents tun

[graykode/abtop](https://github.com/graykode/abtop), 3,200+ Stars.

```bash
x eget use abtop
```

Wenn du btop oder htop kennst, fühlt sich die Oberfläche von abtop sofort vertraut an – gleicher TUI-Stil, nur dass sie deine KI-Agenten-Sitzungen überwacht statt Systemprozesse.

Sie erkennt automatisch laufende Claude-Code-, Codex-CLI- und OpenCode-Sitzungen auf deinem Rechner und zeigt dir für jeden Agenten den Token-Verbrauch, die verbleibende Kontextfenster-Ratio, den Rate-Limit-Status, Kindprozesse und belegte Ports an – alles in Echtzeit.

Ich habe es zuerst installiert, weil ich drei Claude-Code-Fenster gleichzeitig laufen hatte – eines refaktorierte das Backend, eines baute das Frontend und eines reparierte die CI-Konfiguration. Wenn ich zwischen ihnen wechselte, verlor ich schnell den Überblick, welches auf Eingabe wartete, welches im Rate-Limit steckte und welches fertig war. abtop bündelt all das auf einem Bildschirm. Der Status der Agenten ist sofort klar: arbeitet, wartet auf Eingabe, im Rate-Limit, fertig.

## herdr: tmux für KI-Agents

[ogulcancelik/herdr](https://github.com/ogulcancelik/herdr), 10k+ Stars.

```bash
x eget use ogulcancelik/herdr
```

Wenn abtop dir hilft, alle Agents zu _sehen_, hilft dir herdr, sie zu _verwalten_. Es ist ein Agent-Multiplexer für das Terminal – denk an tmux, nur für Agents.

Jeder Agent läuft in einem echten Terminal-Panel (kein emuliertes Pseudoterminal, sodass selbst vollflächige TUIs korrekt dargestellt werden), mit einer Seitenleiste, die den Status jedes Agenten markiert: 🔴 blockiert / 🟡 arbeitet / 🔵 fertig / 🟢 untätig. Du kannst Panels teilen, Tabs und Workspaces verwenden und mit der Maus ziehen – genau wie in tmux.

Was mich an herdr überzeugt hat, ist die **Sitzungspersistenz**. Schließ dein Terminal, fahr den Laptop herunter – die Agents sterben nicht. Ein Server im Hintergrund läuft weiter, und du kannst dich aus einem anderen Terminal (oder sogar per SSH vom Handy aus) wieder verbinden und genau dort weitermachen, wo du aufgehört hast, mit intaktem Zustand aller Agenten. Bei langleitigen Aufgaben wie großen Refactorings musst du nicht mehr fürchten, dass deine Terminal-Verbindung abbricht.

Anders als viele Agent-Verwaltungswerkzeuge ist herdr keine GUI-App. Es ist eine einzelne Rust-Binärdatei (rund 10MB), keine Electron-Hülle, keine OS-Einschränkungen, keine Kontoregistrierung, kein Telemetrie. Es läuft in deinem Terminal und fühlt sich so natürlich an wie tmux.

## x eget: Open-Source-KI-Tools installieren

Dir ist wahrscheinlich aufgefallen: Alle drei Werkzeuge teilen exakt dasselbe Installationsmuster – `x eget use` gefolgt von einem Repo-Namen.

[x eget](https://x-cmd.com) macht etwas Einfaches: Es holt die vorkompilierte Binärdatei des Autors von der offiziellen Release-Seite bei GitHub / GitLab / Codeberg, entpackt sie und legt sie unter `~/.local/bin` ab. Damit löst es ein echtes Problem: **Viele schnell wachsende neue Werkzeuge sind noch nicht in Homebrew oder apt gelandet, und das Warten auf die Aufnahme in einen Paketmanager kann Wochen oder sogar Monate dauern**. x eget zieht direkt vom offiziellen Release, du nutzt also die neueste Version, sobald ein KI-Tool erscheint.

Ein weiterer Punkt, den ich schätze: GitHub-Downloads sind aus manchen Netzwerkumgebungen oft quälend langsam. Hängt ein Download, wechselt `x eget` automatisch auf das beschleunigte Hosting von x-cmd – Proxys oder Mirrors musst du dir nicht selbst einrichten.

Im Alltag kommt man mit zwei Befehlen aus:

- `x eget use <repo>` — installiert nach `~/.local/bin`
- `x eget upgrade --all` — aktualisiert jedes über x eget installierte Werkzeug mit einem einzigen Befehl auf die neueste Version

Das Beste von allem: x eget ist ein Submodul im x-cmd-Werkzeugkasten, in reinem Shell-Code implementiert – kein sudo, keine Abhängigkeiten. Es funktioniert auf deinem lokalen Rechner, auf einem Server, in einem Container oder in einer CI-Pipeline.

## Fazit

Diese vier Werkzeuge sind mein aktuelles Setup: rtk für die Token-Ersparnis, abtop fürs Monitoring, herdr für die Agentenverwaltung und x eget für die Installationen. Wenn du sie noch nicht ausprobiert hast, gib ihnen eine Chance.

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```
