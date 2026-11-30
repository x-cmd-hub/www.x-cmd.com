---
url: /de/mod/starship.md
---
# x starship

Starship ist ein minimalistischer, blitzschneller und unendlich anpassbarer Prompt für jede Shell!

Eine ausführliche Einführung finden Sie in der Dokumentation unter https://starship.rs



Das starship-Modul ist ein Erweiterungsmodul für Starship, mit dem Benutzer ganz einfach Themes wechseln können.

Es enthält außerdem eine Theme-Vorschau, mit der sich verschiedene Themes direkt in der Befehlszeile ansehen lassen – das vereinfacht die Auswahl und den Wechsel von Themes.


::: tip
Die try/untry-Funktion dieses Moduls ist derzeit nur mit bash- und zsh-Umgebungen kompatibel.
:::

::: tip
Die Verwendung des Themes des starship-Moduls überschreibt die Variable STARSHIP_CONFIG der aktuellen Umgebung
:::


## Beispiele

Den Befehl `x starship fz` aufrufen, um das starship-Theme interaktiv anzusehen

```sh
x starship
```

Das Theme 'gruvbox-rainbow' global verwenden

```sh
x starship use gruvbox-rainbow
```

Ein benutzerdefiniertes Konfigurationsthema global verwenden

```sh
x starship use path/to/custom.toml
```

Das global verwendete Theme entfernen

```sh
x starship unuse
```

Das Theme 'pastel-powerline' in dieser aktuellen Shell versuchsweise verwenden

```sh
x starship try pastel-powerline
```

Einstellungen des aktuell verwendeten Themes anzeigen

```sh
x starship current
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x starship ls](/de/mod/starship/ls.md) | Alle Themes auflisten |
| [x starship fz](/de/mod/starship/fz.md) | Eine interaktive Liste mit Vorschauen aller Themes |
| [x starship which](/de/mod/starship/which.md) | Pfad der Konfigurationsdatei für das angegebene Theme abrufen |
| [x starship update](/de/mod/starship/update.md) | Alle Theme-Konfigurationen und Vorschau-Dateien aktualisieren |
| [x starship use](/de/mod/starship/use.md) | Das angegebene Theme global anwenden |
| [x starship unuse](/de/mod/starship/unuse.md) | Das global verwendete Theme entfernen |
| [x starship try](/de/mod/starship/try.md) | In dieser aktuellen Shell das angegebene Theme versuchsweise verwenden |
| [x starship untry](/de/mod/starship/untry.md) | Das in dieser aktuellen Shell versuchsweise verwendete Theme abbrechen |
| [x starship current](/de/mod/starship/current.md) | Das aktuell verwendete Prompt-Theme anzeigen |
| [x starship feature](/de/mod/starship/feature.md) | Funktionen des aktuellen Themes verwalten |
| [x starship --](/de/mod/starship/--.md) | Die nativen Befehle von starship verwenden |
