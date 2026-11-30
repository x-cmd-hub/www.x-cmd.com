---
url: /de/mod/pkg/ls.md
---
# x pkg ls

Alle heruntergeladenen Software auflisten

## Beispiele

Die installierten Pakete und ihre Versionsnummern auflisten

```sh
x pkg ls
```

Alle herunterladbaren Versionen von java auflisten

```sh
x pkg ls -a java
```

Die heruntergeladenen Versionen von node auflisten

```sh
x pkg ls -i node
```

## Verwendung

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-a`, `--all` |  | Zum Download verfügbare Software oder Versionen auflisten |
| `-d`, `--downloaded` |  | Alle heruntergeladenen Kandidaten und Versionen auflisten |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-i`, `--installed` | Alle heruntergeladenen Kandidaten und Versionen auflisten |
