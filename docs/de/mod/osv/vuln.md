---
url: /de/mod/osv/vuln.md
---
# x osv vuln

Informationen zu einer angegebenen Schwachstellen-ID abrufen

## Beispiele

Informationen zu OSV-2020-111 abrufen.

```sh
x osv vuln OSV-2020-111
```

Informationen zu OSV-2020-111 abrufen und im JSON-Format ausgeben.

```sh
x osv vuln --json OSV-2020-111
```

## Verwendung

```sh
x osv vuln [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Schwachstellen-ID |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | In YAML-Format ausgeben |
| `--json` | In JSON-Format ausgeben |
