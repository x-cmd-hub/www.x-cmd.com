---
url: /de/mod/cve/detail.md
---
# x cve detail

Den VOLLSTÄNDIGEN Upstream-Datensatz von CVEProject/cvelistV5 holen (betroffene Produkte, CWE, Referenzen, Metriken, Zeitlinie, ADP)

## Beispiele

Vollständigen Upstream-Datensatz abrufen — yml-Block: Metadaten, Beschreibungen, betroffene Produkte, CWE, CVSS, Referenzen, Zeitverlauf, ADP

```sh
x cve detail --yml CVE-2024-0001
```

Rohes Upstream-JSON streamen

```sh
x cve detail --json CVE-2024-0001
```

Eine TSV-Zeile je betroffenem Produkt/Version-Paar (id / state / vendor / product / version / cwe / score / vector / desc)

```sh
x cve detail --tsv CVE-2024-0001
```

Mehrere Datensätze in einem Aufruf abrufen

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## Verwendung

```sh
x cve detail
```