---
url: /de/mod/osv/q.md
---
# x osv q

Schwachstellen für ein angegebenes Paket und eine Version abfragen

## Beispiele

Schwachstellen der angegebenen Version der Software abfragen

```sh
x osv q -p jq -v 1.7.1
```

Schwachstellen des angegebenen Programms abfragen

```sh
x osv q -p OSS-Fuzz,jq
```

Schwachstellen im Zusammenhang mit dem angegebenen Commit abfragen

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Verwendung

```sh
x osv q|query [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | Angeben eines Pakets |
| `-c`, `--commit` |  | Angeben eines Commits |
| `-v`, `-version` |  | Angeben einer Version |
