---
url: /de/mod/abox.md
---
# x abox

abox ist ein Kommandozeilenwerkzeug zur Verwaltung von AI-Agent-Docker-Containern.

Es bietet die Möglichkeit, Container schnell zu starten, zu stoppen und neu zu starten,

sowie über tmux, ssh, exec usw. mit ihnen zu interagieren.

Geeignet für die lokale Entwicklung und das Testen von KI-Programmieragenten (z. B. Claude Code, Codex, OpenCode).


::: tip Schnellstart:
1. Container starten: `x abox start`
2. Mit dem Container verbinden und die tmux-Sitzung claude öffnen: `x abox tmux :claude`
3. Container stoppen: `x abox stop`
:::


## Beispiele

Standard-Container starten (ohne SSH)

```sh
x abox start
```

Container mit SSH starten (Zufallspasswort)

```sh
x abox start --pass - --port 2222
```

Benannten Container mit SSH-Schlüssel starten

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

Standard-Container entfernen

```sh
x abox rm
```

Alle abox-Container auflisten

```sh
x abox ls
```

Über tmux mit dem Standard-Container verbinden

```sh
x abox t
```

tmux-Sitzung namens 'claude' im Container starten

```sh
x abox tmux :claude
```

Standard-Container stoppen

```sh
x abox stop
```

Standard-Container pausieren

```sh
x abox pause
```

Standard-Container fortsetzen

```sh
x abox resume
```

Interaktive bash im Standard-Container starten

```sh
x abox cmdi bash
```

Alle abox-Container und -Images aufräumen

```sh
x abox clearall
```

Sicherstellen, dass das abox-Image existiert (bei Bedarf automatisch neu bauen)

```sh
x abox prepare
```

abox-Image erzwingend neu bauen (ohne Cache)

```sh
x abox rebuild
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x abox start](/de/mod/abox/start.md) | Einen neuen abox-Container starten |
| [x abox stop](/de/mod/abox/stop.md) | Den angegebenen abox-Container stoppen |
| [x abox restart](/de/mod/abox/restart.md) | Den angegebenen abox-Container neu starten |
| [x abox pause](/de/mod/abox/pause.md) | Den angegebenen abox-Container pausieren |
| [x abox resume](/de/mod/abox/resume.md) | Den angegebenen abox-Container fortsetzen |
| [x abox rm](/de/mod/abox/rm.md) | Den angegebenen abox-Container entfernen |
| [x abox ls](/de/mod/abox/ls.md) | Alle abox-Container auflisten |
| [x abox fz](/de/mod/abox/fz.md) | abox-Container interaktiv mit FZF auswählen |
| [x abox tmux](/de/mod/abox/tmux.md) | Über tmux mit dem Container verbinden |
| [x abox cmd](/de/mod/abox/cmd.md) | Befehl im Container ausführen (nicht interaktiv) |
| [x abox cmdi](/de/mod/abox/cmdi.md) | Befehl im Container ausführen (interaktiv) |
| [x abox login](/de/mod/abox/login.md) | Beim Container anmelden (bash starten) |
| [x abox clearall](/de/mod/abox/clearall.md) | Alle abox-Container und -Images stoppen und entfernen |
| [x abox prepare](/de/mod/abox/prepare.md) | Sicherstellen, dass das abox-Image existiert, und es bei Bedarf neu bauen |
| [x abox rebuild](/de/mod/abox/rebuild.md) | abox-Image aus ubuntu-Basis ohne Cache neu bauen |
