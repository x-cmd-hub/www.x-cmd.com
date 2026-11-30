---
url: /de/mod/ohmyposh.md
---
# x ohmyposh

Oh-my-posh ist ein plattformübergreifendes Tool zum Rendern deiner Eingabeaufforderung.

Es kann überall dieselbe Konfiguration verwenden und so unabhängig vom Ort ein einheitliches Erlebnis bieten.

Eine ausführliche Einführung findest du in der Dokumentation unter https://ohmyposh.dev



Das ohmyposh-Modul ist eine leistungsstarke Erweiterung für oh-my-posh, die die Anpassung von Themes zum Kinderspiel macht. Damit kannst du Theme-Ressourcenpakete herunterladen und den Wechsel zwischen verschiedenen Erscheinungsbildern vereinfachen.

Dieses Modul bietet außerdem eine praktische Theme-Vorschau, mit der du verschiedene Themes direkt in der Befehlszeile ansehen kannst. Das macht die Auswahl und den Wechsel von Themes deutlich angenehmer.


::: tip
Die try/untry-Funktion dieses Moduls ist derzeit nur mit bash- und zsh-Umgebungen kompatibel.
:::

::: tip
Die Verwendung des ohmyposh-Modul-Themes überschreibt die Variable POSH_THEME der aktuellen Umgebung
:::

::: tip
Das 1_shell-Theme ist mit xonsh inkompatibel. Details findest du unter github.com/JanDeDobbeleer/oh-my-posh/issues/6282.
:::


## Beispiele

Der Befehl `x ohmyposh fz` ruft auf, um das oh-my-posh-Theme interaktiv anzusehen

```sh
x ohmyposh
```

Das montys-Theme global verwenden

```sh
x ohmyposh use montys
```

Ein benutzerdefiniertes Konfigurationstheme global verwenden

```sh
x ohmyposh use <custom file path>
```

Das derzeit global verwendete Theme aufheben

```sh
x ohmyposh unuse
```

Das agnoster-Theme in dieser aktuellen Shell ausprobieren

```sh
x ohmyposh try agnoster
```

Die derzeit verwendete Theme-Konfiguration anzeigen

```sh
x ohmyposh current
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ohmyposh ls](/de/mod/ohmyposh/ls.md) | Alle Themen auflisten |
| [x ohmyposh fz](/de/mod/ohmyposh/fz.md) | Eine interaktive Liste mit Vorschauen aller Themes |
| [x ohmyposh which](/de/mod/ohmyposh/which.md) | Pfad der Konfigurationsdatei für das angegebene Theme abrufen |
| [x ohmyposh update](/de/mod/ohmyposh/update.md) | Alle Theme-Konfigurationen und Vorschaudateien aktualisieren |
| [x ohmyposh use](/de/mod/ohmyposh/use.md) | Das angegebene Theme global anwenden |
| [x ohmyposh unuse](/de/mod/ohmyposh/unuse.md) | Das global verwendete Theme aufheben |
| [x ohmyposh try](/de/mod/ohmyposh/try.md) | Das angegebene Theme in dieser aktuellen Shell ausprobieren |
| [x ohmyposh untry](/de/mod/ohmyposh/untry.md) | Das von der aktuellen Shell ausprobierte Theme abbrechen |
| [x ohmyposh current](/de/mod/ohmyposh/current.md) | Das derzeit verwendete Prompt-Theme anzeigen |
| [x ohmyposh feature](/de/mod/ohmyposh/feature.md) | Features des aktuellen Themes verwalten |
| [x ohmyposh --](/de/mod/ohmyposh/--.md) | Die nativen Befehle von oh-my-posh verwenden |
