---
url: /de/mod/eget/classify.md
---
# x eget classify

Release-JSON von stdin lesen, jedes Asset mit seinem Fit labeln (reiner stdin-Operator)


::: tip Gleiche stdin-Quelle wie `x eget parse`: liest Release-JSON und gibt pro Asset ein Fit-Label aus.
Die Label-Formen entsprechen `x eget assetfit`:
  - `platform/<os>/<arch>` — einzelne Plattform
  - `platform/<os>/universal` — echtes fat-/Universal-Binary
  - `runtime/<type>` oder `runtime/<type>/<arch>` — Paket-/Interpreter-Format

`--json` / `--yml` fügen zwei optionale Felder hinzu: `sha256` (aus dem Geschwister-Asset `<name>.sha256`), `sig` (aus `<name>.sig` / `.asc` / `.minisig`).

`--tsv` hat nur 5 Spalten (ohne sha256/sig), ideal zum Weiterleiten an `awk` / `column`; nimm `--json` / `--yml`, wenn du Signatur- oder Hash-Abdeckung brauchst.
:::

::: tip Führt exakt denselben awk-Klassifizierer aus wie `x eget assetfit` (`lib/awk/share.awk` + `lib/awk/assetfit.awk`) — nur die Eingabequelle wechselt von der GitHub-API zu rohem JSON auf stdin.
Daher erzeugt `x eget classify --json < release.json` dieselbe Struktur (ohne Envelope) wie `x eget assetfit --json --yml` — es ist das Abgleichsziel für das TypeScript-Port von `lib/ts/AssetReport.ts`.
:::


## Beispiele

Jedes Asset mit seinem Fit labeln (5-spaltiges TSV: name / url / size / digest / fit)

```sh
< release.json x eget classify --tsv
```

Verkettung: asset liefert JSON, classify ergänzt fit + sha256/sig

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

Alle Assets im Runtime-Format finden (rpm/deb/whl/wasm usw.)

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## Verwendung

```sh
x eget classify [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Ein Objekt pro Asset: `{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | 5-spaltiges TSV: `name \t url \t size \t digest \t fit` (mit Kopfzeile) |
| `--yml` | Flaches yml-Array, dieselbe Struktur wie --json |
| `--tty` | Standard, wenn stdout ein tty ist: Tabelle mit 5 Spalten |
| `--auto` | Automatisch tty oder tsv anhand von stdout wählen |
