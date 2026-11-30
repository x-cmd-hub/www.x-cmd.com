---
url: /de/mod/dbnomics/code.md
---
# x dbnomics code

Code-Referenztabellen zum Erstellen dynamischer Aliase ansehen. Details: x dbnomics code --help

## Beispiele

Ländercodes (2-Buchstaben zu IMF WEO 3-Buchstaben, für Aliase im Format imf.&lt;cc&gt;.*)

```sh
x dbnomics code region2
```

IMF-WEO-Indikatorsuffixe (für Aliase im Format imf.*.&lt;suffix&gt;)

```sh
x dbnomics code weoseries
```

Währungscodes (ISO 4217 zu BIS-Paar, für Aliase im Format bis.&lt;currency&gt;)

```sh
x dbnomics code currency
```

Ländercodes für Notenbanksätze (für Aliase im Format bis.rate.&lt;cc&gt;)

```sh
x dbnomics code cbpol
```

Wirtschaftsgruppencodes (für Aliase im Format imf.&lt;group&gt;.*, z. B. eu, g7, asean)

```sh
x dbnomics code weoagg
```

## Verwendung

```sh
x dbnomics code <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der Code-Tabelle (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
