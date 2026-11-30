---
url: /de/start/linux.md
---

# Linux und macOS

🎯 Dieses Dokument beschreibt, wie du `x-cmd` auf `macOS`-Systemen und auf Linux-Distributionen wie `Ubuntu`, `Debian`, `Fedora` und `Alpine` installierst.

Nach erfolgreicher Installation lies gerne den [Einsteigerguide](/de/start/get-started.md) ~ Dieser Guide hilft dir, die Kernfunktionen von x-cmd schnell zu beherrschen: Autovervollständigung, Theme-Anpassung, Modulverwaltung und Paketverwaltung.

## Installation in einer POSIX-Shell

Wenn du eine POSIX-kompatible Shell (`bash`, `zsh`, `ash`, `dash`) nutzt, kannst du die Installation direkt mit den folgenden Befehlen erledigen.

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## Installation in einer Nicht-POSIX-Shell

### Empfohlene Lösung

Es empfiehlt sich, x-cmd in der System-Shell (z. B. bash) zu installieren und danach die Unterstützung für die gewünschte Nicht-POSIX-Shell zu aktivieren:

```bash
# Zuerst x-cmd installieren
eval "$(curl https://get.x-cmd.com)"

# fish-Unterstützung aktivieren
x fish --setup

# fish neu öffnen, damit die rc-Dateien neu geladen werden
fish
```

### Direkte Installation in einer Nicht-POSIX-Shell

```bash
## x-cmd installieren
curl https://get.x-cmd.com | sh -i

## x-cmd-Unterstützung für die fish-Shell aktivieren
~/.x-cmd.root/bin/x-cmd fish --setup
```

### Dokumentation zu verwandten Shells

- [fish](/de/start/fish.md)
- [elvish](/de/start/elvish.md)
- [nushell](/de/start/nushell.md)
- [xonsh](/de/start/xonsh.md)
- [tcsh](/de/start/tcsh.md)

## Installation in einer Linux-Container-Umgebung

Für `CentOS`, `Fedora` und Linux-Distributionen, in denen `curl` oder `wget` schon vorinstalliert sind, kannst du die oben beschriebenen Methoden direkt verwenden.

### Sonderfall für schlanke Container-Umgebungen

Einigen schlanken Linux-Containern fehlen die nötigen Werkzeuge:

- Container auf Basis von `Debian` (z. B. `Debian`, `Ubuntu`) bringen `wget` und `curl` standardmäßig nicht mit
- `Alpine`-Container haben `wget` eingebaut, ältere Versionen unterstützen aber möglicherweise kein `https`

Deshalb bieten wir eine Installationsmethode auf Basis von `docker cp` an:

```bash
# Methode 1: Einen neuen Container starten und x-cmd installieren
x docker run -x -it <container name or id>

# Methode 2: x-cmd für einen vorhandenen Container installieren
x docker setup <container name or id>
```

- Referenz: [docker-Modul](/de/mod/docker.md)

## Installation über SSH

:::warning
TODO: Wird noch ergänzt
:::
