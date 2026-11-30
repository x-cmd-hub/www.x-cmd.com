---
url: /de/mod/sysctl.md
---
# x sysctl

Ein Erweiterungsmodul für sysctl, das darauf abzielt, eine intuitivere Möglichkeit zum Anzeigen von Kernelparametern zu bieten.

Es unterstützt einen interaktiven Modus, mehrere Ausgabeformate und flexible Filterfunktionen und vereinfacht dadurch das Anzeigen und Analysieren von Kernelparametern erheblich.

## Beispiele

Zeigt Kernelparameter in einer interaktiven TUI-App an, wenn die Ausgabe an ein Terminal geht, andernfalls im TSV-Format

```sh
x sysctl
```

Kernelparameter interaktiv mit fzf durchsuchen und anzeigen

```sh
x sysctl fz
```

Kernelparameter im TSV-Format (Tab-separated values) auflisten

```sh
x sysctl --tsv
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x sysctl fz](/de/mod/sysctl/fz.md) | Kernelparameter interaktiv mit fzf durchsuchen und anzeigen |
