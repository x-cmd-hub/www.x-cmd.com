---
url: /de/mod/eget/detect-test.md
---
# x eget detect-test

Scoring-Algorithmus mit ausführlicher Ausgabe ausführen, ohne Download

## Beispiele

Scoring-Ausgabe für ripgrep auf dem aktuellen System anzeigen

```sh
x eget detect-test burntsushi/ripgrep
```

Scoring für cli/cli auf linux/amd64 anzeigen

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## Verwendung

```sh
x eget detect-test [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Zielplattform (Standard: aktuelles System) |
| `-t`, `--tag` |  | Release-Versions-Tag angeben |
