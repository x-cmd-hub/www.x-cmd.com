---
url: /de/mod/ssh.md
---
# x ssh

Bietet erweiterte SSH-Verbindungen mit Bereitstellung des x-cmd-Werkzeugs auf entfernten Hosts.

## Beispiele

Beispiel: x-cmd-Werkzeug auf einem entfernten Host bereitstellen

```sh
x ssh setup user@hostname
```

## Verwendung

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Host |
| `#n` | erweitert `ssh`-Unterbefehl oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ssh setup](/de/mod/ssh/setup.md) | x-cmd-Werkzeug auf einem entfernten Host bereitstellen |
