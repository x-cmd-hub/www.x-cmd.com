---
url: /de/mod/rfc/ls.md
---
# x rfc ls

Alle RFC-Dokumente auflisten


::: tip
Durch grep/awk/jq leiten? Die Standardausgabe ist TSV
:::

::: tip
Import nach Excel/pandas für Analysen? CSV mit --csv beziehen
:::

::: tip
Interaktives Browsen im tty gewünscht? Lassen Sie das Flag weg — TUI ist der tty-Standard
:::


## Beispiele

CSV für den Import nach Excel/pandas ausgeben

```sh
x rfc ls --csv
```

Interaktive TUI zum Browsen im tty öffnen

```sh
x rfc ls --app
```

## Verwendung

```sh
x rfc ls [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Als CSV ausgeben (für Tabellenkalkulation oder Pandas-Import) |
| `--tsv` | Als TSV ausgeben — Standard für die Pipe-Nutzung, zur Klarheit explizit beibehalten |
| `--app` | Interaktive TUI öffnen (eben der tty-Standard) |
