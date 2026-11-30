---
url: /de/mod/neo.md
---
# x neo

Neofetch ist eine aktualisierte Version von screenfetch, wobei "neo" für "new" steht.

X-CMD versteht es als Neo (aus The Matrix). Der Standardbefehl

"fetch" bietet eine der neofetch ähnliche Funktionalität.



Langfristig wird sich neo zu einem KI-Agenten entwickeln, der Nutzer

auf Basis von Systeminformationen beim Verwalten und Verstehen ihres

Betriebssystems unterstützt. Wir werden bald "x neo chat" bereitstellen,

um interaktive Unterstützung des Betriebssystems zu bieten.



Derzeit zeigt es Betriebssystem, Kernel, Laufzeit, Pakete, Shell,

Desktop-Umgebung, Fenster-Manager, CPU, GPU, Speicher und weitere

Systeminformationen zusammen mit ASCII-Art-Logos der Distribution.

Es unterstützt sowohl Standard- als auch große ASCII-Art-Logos, mehrere

Anzeigemodi (mini/std/all/llm/ui) und anpassbare Info-Widgets.


::: tip Verwenden Sie 'x neo logo ls', um alle unterstützten Distributions-Logos zu sehen
Verwenden Sie 'x neo logo large &lt;name&gt;', um große ASCII-Kunst anzuzeigen

Verwenden Sie 'x neo --cfg', um das Startverhalten zu konfigurieren
:::


## Beispiele

Systeminformationen mit Standardeinstellungen anzeigen

```sh
x neo
```

Alle verfügbaren Systeminformationen anzeigen

```sh
x neo fetch --all
```

Alle unterstützten Distributions-Logos auflisten

```sh
x neo logo ls
```

Das ASCII-Art-Logo von Arch Linux drucken

```sh
x neo logo print arch
```

Das große Arch-Linux-Logo drucken

```sh
x neo logo large arch
```

Minimale Systeminformationen anzeigen

```sh
x neo fetch --mini
```

Systeminformationen ohne Logo anzeigen

```sh
x neo fetch --no-logo
```

Startverhalten konfigurieren

```sh
x neo --cfg
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x neo fetch](/de/mod/neo/fetch.md) | Systeminformationen anzeigen (Standardbefehl) |
| [x neo logo](/de/mod/neo/logo.md) | Logo-Operationen - ASCII-Art-Logos drucken |
| [x neo update](/de/mod/neo/update.md) | Das neo-Modul aktualisieren |
| [x neo boot](/de/mod/neo/boot.md) | Startvorgänge für die Anzeige beim Systemstart |
| [x neo fastfetch](/de/mod/neo/fastfetch.md) | fastfetch-Befehl ausführen |
| [x neo --cfg](/de/mod/neo/--cfg.md) | neo-Einstellungen konfigurieren (Start-, tmux- und ssh-Modi) |
