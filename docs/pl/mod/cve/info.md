---
url: /pl/mod/cve/info.md
---
# x cve info

Wyszukaj jeden lub więcej rekordów CVE po id (lekka pamięć podręczna roczników; tylko szybkie pola)

## Przykłady

Wyszukaj pojedynczą CVE

```sh
x cve info --yml CVE-2024-0001
```

Wyszukaj kilka CVE naraz; pliki roczne są pobierane równolegle

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

Wyjście jako surowy TSV (dobre do potoków)

```sh
x cve info --tsv CVE-2024-0001
```

## Użycie

```sh
x cve info
```