---
url: /pl/mod/dbnomics/code.md
---
# x dbnomics code

Pokaż tabele referencyjne kodów do tworzenia dynamicznych aliasów. Szczegóły: x dbnomics code --help

## Przykłady

Kody krajów (2-litery na 3-litery MFW WEO, dla aliasów imf.&lt;cc&gt;.*)

```sh
x dbnomics code region2
```

Sufiksy wskaźników MFW WEO (dla aliasów imf.*.&lt;suffix&gt;)

```sh
x dbnomics code weoseries
```

Kody walut (ISO 4217 na parę BIS, dla aliasów bis.&lt;currency&gt;)

```sh
x dbnomics code currency
```

Kody krajów dla stóp banków centralnych (dla aliasów bis.rate.&lt;cc&gt;)

```sh
x dbnomics code cbpol
```

Kody grup gospodarczych (dla aliasów imf.&lt;group&gt;.*, np. eu, g7, asean)

```sh
x dbnomics code weoagg
```

## Użycie

```sh
x dbnomics code <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa tabeli kodów (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
