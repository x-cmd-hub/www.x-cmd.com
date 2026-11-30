---
url: /de/mod/pkg/ll.md
---
# x pkg ll

Alle in den Metadaten verfügbaren Pakete auflisten

## Beispiele

Alle verfügbaren Pakete auflisten

```sh
x pkg ll
```

Alle Pakete im CSV-Format ausgeben

```sh
x pkg ll --csv
```

Pakete filtern, die zu 'jq' passen

```sh
x pkg ll --filter jq
```

## Verwendung

```sh
x pkg ll [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Paketliste im CSV-Format ausgeben |
| `--filter` | Paketliste nach Stichwort filtern (unscharfer Abgleich) |
