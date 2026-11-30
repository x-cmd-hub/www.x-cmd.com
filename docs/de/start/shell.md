---
url: /de/start/shell.md
---

# X-CMD-Laufzeitmodi in POSIX- und Nicht-POSIX-Shells

🎯 Dieses Dokument beschreibt, wie x-cmd in Shells wie `dash`, `bash`, `zsh`, `fish`, `nushell` und `elvish` läuft.

## POSIX-Shell

x-cmd nutzt POSIX-kompatible Shell-Syntax, um auf den meisten Systemen so schlank und effizient wie möglich zu laufen.

:::tip Über POSIX-Standards
Dieses Dokument verwendet die Unterscheidung zwischen POSIX-Shell und Nicht-POSIX-Shell als leicht verständliche Erklärung für Nutzer, ohne in die Details der POSIX-Spezifikation einzusteigen.
:::

Während der Entwicklung achtet x-cmd darauf, die Gemeinsamkeiten gängiger POSIX-Shell-Implementierungen zu nutzen. Das Schlüsselwort `local` gehört zwar nicht zum POSIX-Standard, wird aber von den meisten POSIX-Shells unterstützt -- einzige Ausnahme ist `KSH AJM 93` (eine ksh-Variante). Um die Entwicklungskapazitäten und die Laufzeiteffizienz zu verbessern, setzt x-cmd daher breit auf `local` und nimmt die Möglichkeit in Kauf, unter KSH AJM 93 als Bibliothek zu laufen.

## Zwei Laufzeitmodi

::::ul
:::li Bibliotheksfunktionsmodus
Führe x-cmd direkt als Funktionen in der Shell aus.

**Vorteile:**
- **Geringer Startaufwand**: Der x-cmd-Code läuft direkt im aktuellen Shell-Prozess, ohne zusätzliche Prozesse zu starten
- **Bequemes Teilen von Zuständen**: Änderungen, die die Anwendungsmodule von x-cmd vornehmen, lassen sich direkt über Shell-Variablen weitergeben, ohne Interprozesskommunikation
:::

:::li Externer Befehlsmodus
Starte eine `POSIX-Shell` als Laufzeitumgebung, um x-cmd zu nutzen.

Bei `Nicht-POSIX-Shells` wird, da sie den x-cmd-Code nicht direkt ausführen können, die Systemshell benutzt, um x-cmd als externen Befehl aufzurufen.

**Praktische Erfahrungen:**
- Die Systemshell (/bin/sh) startet und läuft sehr schnell. x-cmd ist streng nach dem Prinzip des verzögerten Ladens (Lazy Loading) aufgebaut, was zu minimaler Latenz führt
- Die meisten x-cmd-Anwendungsfälle sind TUI-Anwendungen (wie `x ollama`, `x gh`, `x ls`), die im externen Befehlsmodus voll funktionieren
- Verglichen mit der Netzwerklatenz ist der Prozessstartaufwand vernachlässigbar
:::
::::

## POSIX-Shell -- Standardmäßig im Bibliotheksfunktionsmodus

In bash, dash, ash und zsh läuft x-cmd standardmäßig im **Bibliotheksfunktionsmodus**.

::::ul
:::li Bash
`Bash` ist die verbreitetste `POSIX-Shell` und wird in Linux- und Unix-ähnlichen Umgebungen breit eingesetzt.

**Bash 4/5**
- Gängige Linux-Distributionen und WSL liefern standardmäßig Bash 4 oder Bash 5
- `Git for Windows` verwendet seit 2023 standardmäßig Bash 5
- Bash im `cosmo`-Ökosystem ist ebenfalls Bash 5

**Bash 3**
- Das standardmäßige `/bin/sh` von MacOS basiert weiterhin auf Bash 3. Wegen der GPLv3-Lizenzbeschränkungen wird es voraussichtlich nicht bald aktualisiert
- x-cmd hat im Code entsprechende Workarounds und Anpassungen vorgenommen
:::

:::li Zsh
Sowohl MacOS als auch Kali Linux bringen `zsh` als Standard-Login-Shell mit, die leistungsfähige interaktive Fähigkeiten und reichhaltige Erweiterungsfunktionen bietet.

zsh verhält sich in einigen Punkten anders als bash, ash und dash. x-cmd passt sich diesen Unterschieden an, indem es die Stärken nutzt und die Schwächen vermeidet.
:::

:::li Dash
Debian und seine Derivate (Ubuntu, Kali, Manjaro usw.) verwenden `dash` standardmäßig als `/bin/sh`. dash ist eine typische schlanke Shell, die äußerst schnell läuft, aber einige fortgeschrittene Funktionen vermissen lässt.
:::

:::li Ash
Die Standard-Shell von `BusyBox` und `Alpine`, die in Docker und schlanken Linux-Distributionen weit verbreitet ist. Sie ist die bevorzugte Shell für minimale Linux-Systeme.
:::
::::

## Nicht-POSIX-Shell -- Standardmäßig im externen Befehlsmodus

x-cmd unterstützt die folgenden Shells im **externen Befehlsmodus**, wobei an jede Shell die Besonderheiten ihrer jeweiligen Gestaltung angepasst wurden:

::::ul
:::li [nushell](/de/start/nushell.md)
Verwendet ein datengetriebenes Pipeline-Konzept mit hervorragenden Datenverarbeitungsfähigkeiten, die gut zur Datenfluss-Philosophie von x-cmd passen.
:::
:::li [elvish](/de/start/elvish.md)
Eine funktionale Shell mit `Lisp`-ähnlicher Syntax, einzigartig und innovativ.
:::
:::li [xonsh](/de/start/xonsh.md)
Eine Shell, die Python-Syntax mit den Fähigkeiten einer Shell verbindet und sowohl Shell-Komfort als auch die direkte Ausführung von Python-Code bietet.
:::
:::li [fish](/de/start/fish.md)
Hervorragende Design-Abwägungen, die von Haus aus reichhaltige Vervollständigungen und ein effizientes interaktives Erlebnis liefern.
:::
:::li [tcsh](/de/start/tcsh.md)
Die Standard-Login-Shell von FreeBSD, die sich durch eine auf Wörtern basierende Verarbeitung von Datenströmen auszeichnet.
:::
:::li [powershell](/de/start/powershell.md)
Die vorinstallierte Shell von Windows mit Unterstützung für die Übergabe von Objekten in Pipelines. Mehr dazu unter [Module](/de/mod/.md)
:::
::::

## FAQ

:::details Unterstützungsstatus von Ksh {open}
x-cmd unterstützt Ksh (KornShell) derzeit nur eingeschränkt, insbesondere PD Ksh (die Standard-Shell von OpenBSD).

- Da Ksh 93 das Schlüsselwort `local` nicht unterstützt, wirkt das Kompatibilitätsproblem stark auf die Codebasis ein -- kurzfristig ist die Unterstützung daher keine Priorität
- KSH AJM 93u hat Probleme mit dem Gültigkeitsbereich von Funktionsvariablen, wodurch der Bibliotheksmodus unwahrscheinlich ist; der externe Befehlsmodus könnte dagegen kompatibel sein
- OpenBSD wurde nicht vollständig getestet, und das PKG-System wurde weder nach OpenBSD noch nach FreeBSD portiert -- eine Anpassung an PD Ksh hat daher derzeit keine Priorität

Wenn du Anforderungen hast, [reiche bitte ein Issue ein oder schreibe eine E-Mail](/de/start/community.md).
:::
