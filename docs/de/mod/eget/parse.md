---
url: /de/mod/eget/parse.md
---
# x eget parse

Rohes Release-JSON von stdin lesen, Zeilen pro Asset ausgeben (reiner stdin-Operator)


::: tip Reiner Pipe-Operator: liest Release-JSON von stdin (GitHub / GitLab / Codeberg) und führt keinen API-Aufruf aus.
Die Eingabe kann von `x eget asset --json`, `x eget lsasset --json` oder `curl .../releases/<tag>` stammen.

Drei Formen:
  - `--tsv`  →  `name\turl\tsize\tdigest` Zeilen (Kopfzeile + eine Zeile pro Asset)
  - `--json` →  Release-Objekt direkt durchgereicht (release-report-envelope entfernt), als Eingabe für `x eget classify` oder jq
  - `--yml`  →  `{release-report: {collectedAt, release: ...}}` envelope, zur Aggregation durch Stat-Tools

Standard `auto`: wenn stdout ein tty ist, wird `--tty` (Tabelle mit Kopfzeile) benutzt, sonst `--tsv`.
:::

::: tip
Bildet mit `x eget classify` ein Paar grundlegender Operatoren — `parse` extrahiert die Struktur, `classify` beschriftet jedes Asset; zusammen decken sie alles ab, was Release-JSON benötigt.
:::


## Beispiele

asset-JSON in eine 4-spaltige TSV extrahieren

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl holt das rohe Release, jq extrahiert die Namen (parse entfernt dazwischen den Envelope)

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

yml-Envelope-Ausgabe (mit collectedAt) zur Aggregation durch Stat-Tools

```sh
< release.json x eget parse --yml
```

## Verwendung

```sh
x eget parse [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Das Release-Objekt (ohne Envelope) als einzeiliges JSON ausgeben |
| `--tsv` | 4-spaltiges TSV ausgeben: `name \t url \t size \t digest` (mit Kopfzeile) |
| `--yml` | Envelope `{release-report: {collectedAt, release}}` als yml ausgeben |
| `--tty` | Standard, wenn stdout ein tty ist: Tabelle mit 4 Spalten und Kopfzeile |
| `--auto` | Automatisch tty oder tsv anhand von stdout wählen |
