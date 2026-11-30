---
url: /de/mod/cwe/info.md
---
# x cwe info

Eine oder mehrere CWE-Datensätze über die ID nachschlagen (vollständige Beschreibung, verwandte Schwachstellen, Gegenmaßnahmen, Auswirkungen usw.)

## Beispiele

Den vollständigen Datensatz für CWE-79 (XSS) als YAML-Block ausgeben

```sh
x cwe info CWE-79
```

Bare-id-Form (das Präfix `CWE-` ist optional)

```sh
x cwe info 79
```

Mehrere CWE-Ids in einem Aufruf nachschlagen

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

Eine JSON-Zeile pro Id ausgeben

```sh
x cwe info CWE-79 --json
```

Nur die kanonische Id ausgeben (ideal für Pipelines)

```sh
x cwe info CWE-79 --raw
```

## Verwendung

```sh
x cwe info
```