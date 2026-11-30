---
url: /de/mod/install/--search.md
---
# x install --search

[EXPERIMENTELL] Software und Skills über mehrere Paketquellen und Skill-Plattformen hinweg suchen

## Beispiele

Über alle Quellen nach Software und Skills suchen, die zu "ppt" passen

```sh
x install --search ppt
```

Nur in Paketquellen nach PDF-Software suchen

```sh
x install --search --package pdf
```

Nur auf Skill-Plattformen nach PPT-Skills suchen

```sh
x install --search --skill ppt
```

Suchen und Ergebnisse im JSON-Format ausgeben

```sh
x install --search --json ppt
```

## Verwendung

```sh
x install --search [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchbegriff |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--package` | Nur in Paketquellen suchen (apt, brew, pixi, npm usw.) |
| `--skill` | Nur auf Skill-Plattformen suchen (skills.sh, clawhub.ai usw.) |
| `--json` | Ausgabe im JSON-Format (für KI-Agenten) |
| `--tsv` | Ausgabe im TSV-Format |
| `--csv` | Ausgabe im CSV-Format |
