---
url: /de/mod/onsh.md
---
# x onsh

xonsh ist eine Python-gesteuerte Shell, die es Benutzern ermöglicht, Python- und Shell-Befehle in der Befehlszeile zu mischen.

Dieses Modul bietet hauptsächlich Unterstützung für den Aufruf des x-cmd-Werkzeugsatzes in xonsh und fügt Funktionen hinzu wie die Suche auf der offiziellen Website ( xon.sh ) , die Nutzung ohne Installation und die Erzeugung von xonsh-Befehlen mit einem LLM.


::: tip In xonsh wird `@<name>` als Annotation interpretiert, daher wartet xonsh bei fehlenden Argumenten (z. B. `@gemini`) darauf, dass die Funktion dekoriert wird.
Benutzer können ein `;` eingeben, um dieses Problem zu vermeiden, etwa `@gemini ;`.
:::


## Beispiele

Die Datei $HOME/.xonshrc ändern, um das x-cmd-Werkzeug (einschließlich des Befehls x, des Befehls c, @gpt, des Komma-Befehls usw.) in die xonsh-Umgebung einzuführen.

```sh
x onsh setup
```

Die Website xon.sh nach Inhalten zu "alias" durchsuchen und die Ergebnisse in einer interaktiven Tabelle anzeigen.

```sh
x onsh : alias
```

xonsh starten. Falls xonsh lokal noch nicht installiert ist, wird es automatisch über das x-cmd-pkg-System installiert und verwendet (dieser Vorgang wirkt sich weder auf Ihre Umgebungsvariablen noch auf Ihre Abhängigkeiten aus).

```sh
x onsh
```

## Verwendung

```sh
x onsh [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Erweitert den Unterbefehl oder die Optionen von `xonsh` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | Die Datei $HOME/.xonshrc ändern, um das x-cmd-Werkzeug in die xonsh-Umgebung einzuführen |
| [x onsh ddgo](#x-onsh-ddgo) | Die Website xon.sh nach dem angegebenen Inhalt durchsuchen |


### x onsh setup

Die Datei $HOME/.xonshrc ändern, um das x-cmd-Werkzeug in die xonsh-Umgebung einzuführen


- **Verwendung**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

Die Website xon.sh nach dem angegebenen Inhalt durchsuchen


- **Verwendung**:

```sh
x onsh ddgo|: <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Inhalt |
