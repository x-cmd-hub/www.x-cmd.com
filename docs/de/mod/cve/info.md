---
url: /de/mod/cve/info.md
---
# x cve info

Ein oder mehrere CVE-Datensätze nach id nachschlagen (schlanker Jahres-Cache; nur Schnellfelder)

## Beispiele

Eine einzelne CVE nachschlagen

```sh
x cve info --yml CVE-2024-0001
```

Mehrere CVEs gleichzeitig nachschlagen; die Jahresdateien werden parallel heruntergeladen

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

Als rohes TSV ausgeben (gut für Pipes)

```sh
x cve info --tsv CVE-2024-0001
```

## Verwendung

```sh
x cve info
```