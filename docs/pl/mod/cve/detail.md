---
url: /pl/mod/cve/detail.md
---
# x cve detail

Pobierz PEŁNY rekord źródłowy z CVEProject/cvelistV5 (dotknięte produkty, CWE, referencje, metryki, oś czasu, ADP)

## Przykłady

Pobierz pełny rekord nadrzędny — blok yml: metadane, opisy, produkty dotknięte, CWE, CVSS, odwołania, oś czasu, ADP

```sh
x cve detail --yml CVE-2024-0001
```

Strumuj surowy JSON z upstream

```sh
x cve detail --json CVE-2024-0001
```

Jeden wiersz TSV na każdą dotkniętą parę produktu/wersji (id / state / vendor / product / version / cwe / score / vector / desc)

```sh
x cve detail --tsv CVE-2024-0001
```

Pobierz wiele rekordów w jednym wywołaniu

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## Użycie

```sh
x cve detail
```