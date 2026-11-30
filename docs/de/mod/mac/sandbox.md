---
url: /de/mod/mac/sandbox.md
---
# x mac sandbox

Sandbox, ein Wrapper für das macOS-sandbox-exec; Benutzer können jetzt mit `-0|-1|-3|-5|-9` grundlegende Berechtigungen setzen sowie Berechtigungen hinzufügen/entfernen.

## Beispiele

claudecode öffnen, Zugriff verweigern auf: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

Regelsatz 9 erlaubt standardmäßig alle Berechtigungen. Um curl vom Internet abzuhalten, müssen Sie --no-net angeben

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

Regelsatz 0 verweigert standardmäßig alle Berechtigungen. Um einen Befehl wie /bin/echo auszuführen, müssen Sie --init und die Ausführungsberechtigung für die Datei /bin/echo angeben

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

Regelsatz 1 bietet Standardberechtigungen für den Zugriff auf System-bin-Ordner und das Ausführen einfacher Befehle wie echo

```sh
x mac sb -1 /bin/echo hi
```

Regelsatz 3 bietet Standardberechtigungen zum Ausführen nicht interaktiver Kommandozeilenwerkzeuge wie ls

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

Regelsatz 3 bietet Standardberechtigungen zum Ausführen nicht interaktiver Kommandozeilenwerkzeuge wie ls, der Benutzer muss dem Zielverzeichnis aber weiterhin Berechtigungen erteilen

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

Regelsatz 5 bietet Standardberechtigungen zum Ausführen interaktiver CLI-Anwendungen wie bash

```sh
x mac sb -5 bash
```

Regelsatz 5 bietet Standardberechtigungen zum Ausführen von Terminal-Anwendungen wie `x-cmd ls`

```sh
x mac sb -5 x-cmd ls
```

Schreibzugriff auf /tmp verweigern. Der Befehl `touch /tmp/test.txt` sollte fehlschlagen.

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

Lesezugriff auf eine bestimmte Datei `/etc/hosts` erlauben. Der Befehl `cat /etc/hosts` sollte erfolgreich sein.

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

Gesamten Dateisystemzugriff auf `/tmp` verweigern. Der Befehl `ls /tmp` sollte fehlschlagen.

```sh
x mac sb -0 -d /tmp ls /tmp
```

## Verwendung

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | Zugriff auf das angegebene Arbeitsverzeichnis erlauben |
| `--wf`, `--workfile` |  | Zugriff auf die angegebene Arbeitsdatei erlauben |
| `--trace` |  | Debug-Informationen in die angegebene Datei schreiben |
| `-c`, `--code` |  | Eigenen Sandbox-Regelcode hinzufügen |
| `-q` |  | Schnell Sandbox-Regelcode hinzufügen (Kurzform) |
| `-a` |  | Operationen auf einer Datei oder einem Pfad erlauben. Format: `[rwx]:Pfad`. `r` lesen, `w` schreiben, `x` ausführen. `p` Datei oder Unterverzeichnis (Standard). Zum Beispiel: `r:/pfad/zur/datei` (Datei lesen), `w:/pfad/zum/verzeichnis` (Verzeichnis schreiben), `x:/bin/bash` (ausführen), `d:/tmp` (Verzeichnis und Unterverzeichnisse), `f:/etc/hosts` (bestimmte Datei) |
| `-d` |  | Operationen auf einer Datei oder einem Pfad verbieten. Format wie -a |
| `-F` |  | Dateisystemzugriff auf den angegebenen Pfad verweigern (x-denyfs) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--dryrun` | Nur das erzeugte Sandbox-Profil ausgeben, den Befehl nicht ausführen |
| `--pp`, `--print-policy` | Generierte Sandbox-Richtlinie ausgeben |
| `-9` | Standardmäßig alle Operationen erlauben (allow default); Benutzer können Berechtigungen einschränken, um versehentliche Fehler zu verhindern oder die泄露 von Datenschutzinformationen zu schützen; so lässt sich eine sichere Sandbox nach dem Blacklist-Ansatz aufbauen |
| `-1` | Regelsatz 1 verwenden (x-ruleset-1); erlaubt den Zugriff auf System-bin-Ordner und das Ausführen grundlegender Befehle |
| `-3` | Regelsatz 3 verwenden (x-ruleset-3); erlaubt das Ausführen nicht interaktiver Kommandozeilenwerkzeuge |
| `-5` | Regelsatz 5 verwenden (x-ruleset-5); erlaubt das Ausführen interaktiver CLI-Anwendungen |
| `-8` | Regelsatz 8 verwenden (x-ruleset-8); erlaubt den Zugriff auf die Zwischenablage |
| `--init` | Initialisierungsvorgänge erlauben (x-init) |
| `--all` | Gesamten Dateisystemzugriff erlauben (x-allow-rwx "/") |
| `--allrx` | Lese- und Ausführungsberechtigungen erlauben (x-allow-allrx) |
| `--tty` | TTY-Zugriff erlauben (x-allow-tty) |
| `--no-tty` | TTY-Zugriff verweigern (x-deny-tty) |
| `--homebin` | Zugriff auf das Benutzer-Home-bin-Verzeichnis erlauben |
| `--sysbin` | Zugriff auf das System-bin-Verzeichnis erlauben |
| `--home` | Zugriff auf das Home-Verzeichnis des Benutzers erlauben |
| `--no-home` | Zugriff auf das Home-Verzeichnis des Benutzers verweigern |
| `--pwd` | Zugriff auf das aktuelle Arbeitsverzeichnis erlauben |
| `--no-pwd` | Zugriff auf das aktuelle Arbeitsverzeichnis verweigern |
| `--ws` | Zugriff auf das Arbeitsverzeichnis erlauben (das neueste Verzeichnis mit .x-cmd) |
| `--no-ws` | Zugriff auf das Arbeitsverzeichnis verweigern (das neueste Verzeichnis mit .x-cmd) |
| `--fork` | Prozess-Forking erlauben (x-allow-fork) |
| `--no-fork` | Prozess-Forking verweigern (x-deny-fork) |
| `--net` | Netzwerkzugriff erlauben (x-allow-net) |
| `--no-net` | Netzwerkzugriff verweigern (x-deny-net) |
| `--e` | Prüfung auf Dateiexistenz erlauben (x-allow-file-existence-check) |
| `--no-e` | Prüfung auf Dateiexistenz verbieten (x-deny-file-existence-check) |
| `--ioctl` | ioctl-Operationen erlauben (x-allow-ioctl) |
| `--no-ioctl` | ioctl-Operationen verbieten (x-deny-ioctl) |
| `--pb` | Zugriff auf die Zwischenablage erlauben (x-allow-pb) |
| `--no-pb` | Zugriff auf die Zwischenablage verweigern (x-deny-pb) |
| `--root` | Zugriff auf das Root-Dateisystem erlauben (x-allow-rwx "/") |
| `--no-root` | Zugriff auf das Root-Dateisystem verweigern (x-denyfs "/") |
