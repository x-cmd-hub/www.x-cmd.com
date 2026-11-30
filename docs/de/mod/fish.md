---
url: /de/mod/fish.md
---
# x fish

fish (Friendly Interactive Shell) ist eine intelligente und benutzerfreundliche Kommandozeile-Shell.

Dieses Modul bietet hauptsächlich Unterstützung für den Aufruf des x-cmd-Toolsets unter fish; und fügt Funktionen hinzu wie die Suche auf der offiziellen Website ( fishshell.com ) , die Nutzung ohne Installation (TODO) und die Erzeugung von fish-Befehlen mit einem LLM.

## Beispiele

Inhalte über alias auf der offiziellen Website fishshell.com suchen und die Suchergebnisse anzeigen

```sh
x fish : alias
```

Die Datei $HOME/.config/fish/config.fish ändern, um das x-cmd-Toolset in die fish-Umgebung einzuführen ; Nach Abschluss können Benutzer das x-cmd-Toolset in fish verwenden (x-Befehl, c-Befehl, @gpt, Komma-Befehl usw.)

```sh
x fish setup
```

## Verwendung

```sh
x fish [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert `fish`-Unterbefehle oder -Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | x-cmd in die fish-Umgebung einbinden |
| [x fish ddgo](#x-fish-ddgo) | Relevante Informationen auf der Website fishshell.com suchen |


### x fish setup

x-cmd in die fish-Umgebung einbinden


- **Verwendung**:

```sh
x fish setup|--setup
```

### x fish ddgo

Relevante Informationen auf der Website fishshell.com suchen


- **Verwendung**:

```sh
x fish ddgo|: <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Inhalt |
