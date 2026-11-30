---
url: /de/mod/ossinsight/trend.md
---
# x ossinsight trend

Trend-Repositories abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | Trend-Repositories auflisten |


### x ossinsight trend ls

Trend-Repositories auflisten


- **Beispiele**:

Trend-Repositories auflisten (interaktive Standardtabelle)

```sh
x ossinsight trend ls
```

Trend-Repositories für 7 Tage abrufen

```sh
x ossinsight trend ls --period 7d
```

Trend-Repositories für 30 Tage abrufen

```sh
x ossinsight trend ls --period 30d
```

Nach Python-Sprache filtern

```sh
x ossinsight trend ls --language python
```

Trend-Repositories im CSV-Format auflisten

```sh
x ossinsight trend ls --csv
```

Trend-Repositories im JSON-Format auflisten

```sh
x ossinsight trend ls --json
```

Zweite Seite der Trend-Repositories abrufen

```sh
x ossinsight trend ls --page 2
```

- **Verwendung**:

```sh
x ossinsight trend ls
```