---
url: /de/mod/starship/cookbook-1.md
---

# x starship - Verschönere dein Terminal

## Interaktive Vorschau der Terminal-Themes

`x starship` ist ein erweitertes Modul für [starship](https://starship.rs). Führe einfach den folgenden Befehl aus, um eine interaktive APP zu öffnen, in der du mehrere Terminal-Themes ansehen kannst.

```sh
x starship
```

![x starship](/de/image/mod/starship.1_1.webp)

::: tip
In der interaktiven APP zeigt die linke Seite die Theme-Namen und die rechte Seite die Darstellung der Styles. Nach der Auswahl mit Enter kannst du das gewählte Terminal-Theme verwenden
:::

## Aktuell verwendetes Theme ansehen

Mit dem folgenden Befehl siehst du das aktuell verwendete Terminal-Theme:

```sh
x starship current
```

![x starship current](/de/image/mod/starship.1_2.webp)

## Theme setzen

Das Modul `x starship` bringt mehrere eingebaute Terminal-Themes mit. Mit dem Befehl `x starship ls` siehst du alle verfügbaren Themes.

Willst du das Terminal-Theme wechseln, wendest du mit dem Befehl `x starship use` ein neues Theme global an:

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## Unterschiedliche Themes in unterschiedlichen Umgebungen

`x starship` erlaubt es, für verschiedene Terminal-Umgebungen unterschiedliche Themes festzulegen, damit du die Umgebungen leichter auseinanderhältst.

```sh
# Jetpack-Theme für die VSCode-Terminalumgebung setzen
x starship use --vscode jetpack

# pastel-powerline-Theme für die Windows-Terminal-Umgebung setzen
x starship use --windows pastel-powerline
```

Du kannst auch für verschiedene Shell-Umgebungen unterschiedliche Themes setzen.

```sh
# 'pastel-powerline'-Theme für die PowerShell-Umgebung setzen
x starship use --shell powershell pastel-powerline

# 'jetpack'-Theme für die Fish-Shell-Umgebung setzen
x starship use --shell fish jetpack
```

## Terminal-Theme anpassen

Das Modul `x starship` unterstützt selbst angepasste Terminal-Themes. Du kannst eigene Terminal-Themes anlegen und sie mit dem Befehl `x starship use` anwenden.

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship unterstützt eigene Theme-Dateien im JSON-Format
:::

---
[Mehr] Weitere Informationen zum Modul starship findest du auf der offiziellen x-cmd Website - x-cmd.com/mod/starship
