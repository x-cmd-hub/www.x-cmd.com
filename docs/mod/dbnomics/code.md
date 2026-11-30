---
url: /mod/dbnomics/code.md
---
# x dbnomics code

View code reference tables for building dynamic aliases. Details: x dbnomics code --help

## Examples

Country codes (2-letter to IMF WEO 3-letter, for imf.&lt;cc&gt;.* aliases)

```sh
x dbnomics code region2
```

IMF WEO indicator suffixes (for imf.*.&lt;suffix&gt; aliases)

```sh
x dbnomics code weoseries
```

Currency codes (ISO 4217 to BIS pair, for bis.&lt;currency&gt; aliases)

```sh
x dbnomics code currency
```

Central bank rate country codes (for bis.rate.&lt;cc&gt; aliases)

```sh
x dbnomics code cbpol
```

Economic group codes (for imf.&lt;group&gt;.* aliases, e.g. eu, g7, asean)

```sh
x dbnomics code weoagg
```

## Usage

```sh
x dbnomics code <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Code table name (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
