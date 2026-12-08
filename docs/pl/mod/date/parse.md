---
url: /pl/mod/date/parse.md
---
# x date parse

Sparsuj sformatowany ciąg czasu na znacznik czasu epoch (domyślne fmt='%Y-%m-%dT%H:%M:%S%z', bez przesunięcia używana jest strefa systemowa)

## Użycie

```sh
x date parse <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ciąg czasu (wymagany) |
| `#2` | Niestandardowy format fmt, opcjonalnie; obsługuje %Y %y %m %d %H %M %S %z %:z %% |
