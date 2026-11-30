---
url: /mod/dbnomics/data.md
---
# x dbnomics data

Directly fetch observations for a single series


::: tip
Only single series supported. Use align for multiple series.
:::

::: tip
Without a format flag, interactive terminals open csv app; pipe or redirect outputs TSV.
:::

::: tip
Aliases: IDs without / match dynamic patterns first, then alias table. See x dbnomics --help
:::


## Examples

Fetch China GDP growth rate; interactive terminal opens csv app, pipe outputs TSV

```sh
x dbnomics data imf.cn.gdp.growth
```

CSV format: US GDP, suitable for database import, spreadsheets, or scripting

```sh
x dbnomics data --csv imf.us.gdp
```

TSV format: Thailand GDP growth rate, suitable for piping with awk/grep

```sh
x dbnomics data --tsv imf.th.gdp.growth
```

JSON format: India GDP per capita, full API response for programmatic use

```sh
x dbnomics data --json imf.in.gdp.pc
```

[IMF] Korea unemployment rate

```sh
x dbnomics data imf.kr.unemployment
```

[IMF] Japan inflation rate

```sh
x dbnomics data imf.jp.inflation
```

[IMF] US core inflation (excl. food & energy)

```sh
x dbnomics data imf.us.core.inflation
```

[IMF] US output gap

```sh
x dbnomics data imf.us.output.gap
```

[IMF] US government debt (% GDP)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

[IMF] Japan government revenue (% GDP)

```sh
x dbnomics data imf.jp.gov.revenue.gdp
```

[IMF] Germany government expenditure (% GDP)

```sh
x dbnomics data imf.de.gov.expenditure.gdp
```

[IMF] US government net lending (% GDP)

```sh
x dbnomics data imf.us.gov.net.lending.gdp
```

[IMF] US employment (millions)

```sh
x dbnomics data imf.us.employment
```

[IMF] China population (millions)

```sh
x dbnomics data imf.cn.population
```

[IMF] Japan national savings (% GDP)

```sh
x dbnomics data imf.jp.savings
```

[IMF] Korea investment (% GDP)

```sh
x dbnomics data imf.kr.investment
```

[IMF] Germany current account balance (% GDP)

```sh
x dbnomics data imf.de.ca
```

[IMF] US exports growth

```sh
x dbnomics data imf.us.exports
```

[IMF] China imports growth

```sh
x dbnomics data imf.cn.imports
```

[IMF] US goods exports growth

```sh
x dbnomics data imf.us.goods.exports
```

[IMF] US GDP deflator

```sh
x dbnomics data imf.us.gdp.deflator
```

[IMF] China share of world GDP (PPP)

```sh
x dbnomics data imf.cn.ppp.share
```

[IMF] US real GDP per capita PPP (2017 intl $)

```sh
x dbnomics data imf.us.ppp.pc.real
```

[IMF] US government net debt (% GDP)

```sh
x dbnomics data imf.us.gov.net.debt.gdp
```

[IMF] US government fiscal balance (% GDP)

```sh
x dbnomics data imf.us.gov.balance.gdp
```

[IMF] US core CPI index level

```sh
x dbnomics data imf.us.cpi.core
```

[BIS FX] EUR/USD exchange rate

```sh
x dbnomics data bis.eur
```

[BIS FX] CNY/USD exchange rate

```sh
x dbnomics data bis.cny
```

[BIS Rate] US Fed policy rate

```sh
x dbnomics data bis.rate.us
```

[BIS Rate] ECB policy rate

```sh
x dbnomics data bis.rate.eu
```

[BIS Rate] BOJ policy rate

```sh
x dbnomics data bis.rate.jp
```

[BLS] US CPI monthly

```sh
x dbnomics data bls.cpi
```

[BLS] US unemployment rate monthly

```sh
x dbnomics data bls.unemployment
```

[BLS] US nonfarm payrolls monthly

```sh
x dbnomics data bls.payrolls
```

[FED] US 10Y Treasury yield

```sh
x dbnomics data fed.10y
```

[FED] US 2Y Treasury yield

```sh
x dbnomics data fed.2y
```

[WB] Gold price annual

```sh
x dbnomics data wb.gold
```

[WB] Crude oil price annual

```sh
x dbnomics data wb.oil
```

[WB] Copper price annual

```sh
x dbnomics data wb.copper
```

[Full ID] Korea GDP

```sh
x dbnomics data IMF/WEO:2024-10/KOR.NGDPD.us_dollars
```

## Usage

```sh
x dbnomics data [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Series ID or alias (single series only) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | Output in CSV format |
| `--tsv` | Output in TSV format |
| `--json` | Output in JSON format |
| `--raw` | Raw API JSON response |
| `--limit` | Number of observations to return |
| `--offset` | Number of observations to skip |
