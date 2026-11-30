---
url: /de/mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - Verschönere dein Terminal

## Interaktive Vorschau der Terminal-Themes

`x ohmyposh` ist ein erweitertes Modul für [oh-my-posh](https://ohmyposh.dev). Führe einfach den folgenden Befehl aus, um eine interaktive App zu öffnen, in der du mehrere Terminal-Themes vorab sehen kannst.

```sh
x ohmyposh
```

![x ohmyposh](/de/image/mod/ohmyposh.1_1.webp)

::: tip
In der interaktiven App zeigt die linke Seite die Theme-Namen und die rechte Seite die Effekt-Darstellungen der Themes. Nach der Auswahl und dem Drücken der Enter-Taste kannst du das gewählte Terminal-Theme verwenden
:::

## Aktuell verwendetes Theme ansehen

Mit dem folgenden Befehl siehst du das aktuell verwendete Terminal-Theme:
```sh
x ohmyposh current
```

![x ohmyposh current](/de/image/mod/ohmyposh.1_2.webp)

## Theme setzen

Das Modul `x ohmyposh` bringt `120+` eingebaute Terminal-Themes mit. Mit dem Befehl `x ohmyposh ls` siehst du alle verfügbaren Themes.

Wenn du das Terminal-Theme wechseln willst, wendest du mit dem Befehl `x ohmyposh use` ein neues Theme global an:

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## Unterschiedliche Themes in unterschiedlichen Umgebungen

`x ohmyposh` erlaubt es, für unterschiedliche Umgebungen unterschiedliche Terminal-Themes festzulegen – so bleibst du schnell auseinander, in welcher Umgebung du gerade arbeitest.

```sh
# half-life-Theme in der VSCode-Terminalumgebung setzen
x ohmyposh use --vscode half-life

# blueish-Theme in der Windows-Terminalumgebung setzen
x ohmyposh use --windows blueish
```

Ebenso kannst du für verschiedene Shell-Umgebungen unterschiedliche Themes setzen.
```sh
# 'montys'-Theme in der PowerShell-Umgebung setzen
x ohmyposh use --shell powershell montys

# 'half-life'-Theme in der Fish-Shell-Umgebung setzen
x ohmyposh use --shell fish half-life
```

## Terminal-Theme anpassen

Das Modul `x ohmyposh` unterstützt selbst erstellte Terminal-Themes. Du kannst eigene Themes bauen und sie mit dem Befehl `x ohmyposh use` anwenden.

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh unterstützt eigene Theme-Dateien im JSON-Format
:::

---
[Mehr] Um mehr über das Modul ohmyposh zu erfahren, besuche die offizielle x-cmd-Website - x-cmd.com/mod/ohmyposh
