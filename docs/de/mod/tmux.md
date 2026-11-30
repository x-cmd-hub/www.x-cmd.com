---
url: /de/mod/tmux.md
---
# x tmux

Ein verbesserter Wrapper um tmux, der gängige Abläufe vereinfacht. Er bietet bequemere Befehle und sinnvolle Voreinstellungen zum Erstellen, Verwalten und Wechseln von Sessions, Fenstern und Panes im Terminal.


::: info Erweitert die Optionen von 'tmux'.
Weitere Informationen siehe `tmux --help`.
:::

::: tip
Ohne Argumente oder mit `:session` wird quickenter verwendet — es wird nichts automatisch angelegt; existiert es, wird direkt angehängt.
:::


## Verwendung

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--setup` | Initialisiere die x-cmd-tmux-Konfiguration (einmalig bei der ersten Verwendung ausführen) |
| `--clear` | Entfernt die x-cmd-Bootstrap-Zeile aus ~/.tmux.conf |
| `--man` | tmux-Handbuch anzeigen |
| `--runmain` | Übergibt die restlichen Argumente unverändert an das System-tmux |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tmux :](/de/mod/tmux/:.md) | Schnell in eine tmux-Session wechseln (z. B. `:<session>`) |
| [x tmux load](/de/mod/tmux/load.md) | tmux-Layout aus einer JSON/YAML-Konfigurationsdatei laden (Standard: ws.{yml,json} / tmux.{yml,json}) |
| [x tmux theme](/de/mod/tmux/theme.md) | tmux-Themen verwalten (ls / use / unuse / current / --app) |
| [x tmux msg](/de/mod/tmux/msg.md) | Kurzform für das native tmux 'display-message' |
| [x tmux pop](/de/mod/tmux/pop.md) | Kurzform für das native tmux 'display-popup' |
| [x tmux src](/de/mod/tmux/src.md) | Kurzform für das native tmux 'source-file' |
| [x tmux prompt](/de/mod/tmux/prompt.md) | Kurzform für das native tmux 'command-prompt' |
| [x tmux confirm](/de/mod/tmux/confirm.md) | Kurzform für das native tmux 'confirm-before' |
