---
url: /de/mod/rg.md
---
# x rg

rg (ripgrep) ist ein modernes Suchwerkzeug, das grep ähnelt und das rekursiv nach Zeilen durchsuchen kann, die einem Regex-Muster im aktuellen Verzeichnis entsprechen.

`x rg` ist ein Erweiterungsmodul auf Basis des rg-Befehls, das entwickelt wurde, um die Benutzererfahrung von rg zu verbessern. Die konkreten Erweiterungen sind wie folgt:
1. Vereinfachte Installation von rg: Wenn rg in der aktuellen Umgebung nicht gefunden wird, lädt `x rg` rg über das x-cmd-pkg-System herunter und installiert es, ohne die Umgebung des Benutzers zu beeinflussen.
2. Bietet den Befehl `--fzfapp`: Dies bietet eine interaktive Möglichkeit, den rg-Befehl mit fzf zu verwenden.


::: tip Tastenkürzel im interaktiven Modus:
`alt-a`: Alle Übereinstimmungen auswählen

`alt-d`: Alle ausgewählten Elemente abwählen

`ctrl-/`: Vorschaufenster ein-/ausblenden

`ctrl-o`: Ausgewählte Elemente mit einem Editor bearbeiten

`ctrl-t`: Zwischen Ripgrep- und Fzf-Suchmodus wechseln
:::


## Beispiele

Verwendung von fzf, um eine interaktive App-Suche für rg im aktuellen Verzeichnis bereitzustellen

```sh
x rg
```

Verwendung von fzf, um eine interaktive App für rg bereitzustellen, um die Ergebnisse des Befehls `x ascii` zu verarbeiten.

```sh
x ascii | x rg
```

Verwenden Sie fzf, um eine interaktive App-Suche mit rg für ein angegebenes Verzeichnis oder eine angegebene Datei bereitzustellen

```sh
x rg --fzfapp ~/.x-cmd.root
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x rg --fzfapp](/de/mod/rg/--fzfapp.md) | Verwendung von fzf, um eine interaktive App für rg bereitzustellen |
| [x rg --cmd](/de/mod/rg/--cmd.md) | Den rg-Befehl direkt ausführen |
