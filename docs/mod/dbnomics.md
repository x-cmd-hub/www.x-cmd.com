---
url: /mod/dbnomics.md
---
# x dbnomics

DBnomics is one of the world's largest economic data aggregators, covering free data from IMF, World Bank, ECB, and more.

This module is x-cmd's lightweight CLI wrapper for the DBnomics Web API (v22).


::: tip No authentication required. All API requests are cached for 1 hour via x ccmd.
Docs: https://api.db.nomics.world/v22
:::

::: tip Recommended exploration path:
1. x dbnomics alias — check pre-defined aliases (us.cpi, bis.eur, etc.)
2. x dbnomics search &lt;keyword&gt; — full-text search datasets
3. x dbnomics provider — browse data providers
4. x dbnomics dataset &lt;provider&gt; — browse specific datasets
5. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — list series
:::

::: tip How to find a full series ID:
1. x dbnomics provider — find provider_code (e.g. IMF, BIS)
2. x dbnomics dataset &lt;provider&gt; — find dataset_code (e.g. WEO:2024-10)
3. x dbnomics series &lt;provider&gt; &lt;dataset&gt; — find series_code

Full ID format: provider_code/dataset_code/series_code
:::

::: tip
The data subcommand only supports single series. Use align for multi-series aligned output.
:::

::: tip IMF WEO unit notes: persons = millions, us_dollars = billions, pcent_change = percent change.
DBnomics API does not provide magnitude info; refer to each data source's official docs.
:::

::: tip IMF WEO dynamic alias — imf.&lt;cc&gt;.&lt;suffix&gt;
Examples: imf.th.gdp (Thailand GDP), imf.kr.cpi (Korea CPI), imf.cn.gdp.growth (China GDP growth)

Country codes: x dbnomics code region2

Indicator suffixes: x dbnomics code weoseries
:::

::: tip IMF WEO economic group alias — imf.&lt;group&gt;.&lt;suffix&gt;
Examples: imf.eu.gdp (EU GDP), imf.g7.gdp.growth (G7 growth), imf.asean.ppp (ASEAN PPP)

Groups: eu (EU), euro (Euro area), g7, asean, world, advanced, emerging, latam, mideast, devasia, africa, deveur

Full list: x dbnomics code weoagg
:::

::: tip BIS exchange rate dynamic alias — bis.&lt;currency&gt; (monthly vs USD)
Examples: bis.eur (Euro), bis.cny (CNY), bis.jpy (JPY)

Currency codes: x dbnomics code currency
:::

::: tip BIS central bank rate dynamic alias — bis.rate.&lt;cc&gt; (monthly policy rate)
Examples: bis.rate.us (Fed), bis.rate.eu (ECB), bis.rate.jp (BOJ)

Country codes: x dbnomics code cbpol
:::

::: tip Pre-configured aliases (bls.cpi, fed.10y, wb.gold, etc.) managed by x dbnomics alias.
IDs without / match dynamic patterns first, then pre-configured alias table.
:::

::: tip gov.* indicators distinguish absolute vs ratio: gov.revenue is national currency, gov.revenue.gdp is % of GDP.
ppp.share is the country's share of world GDP (PPP basis).
:::


## Examples

Fetch China GDP growth rate (IMF WEO annual)

```sh
x dbnomics data imf.cn.gdp.growth
```

Fetch US PPP GDP (purchasing power parity)

```sh
x dbnomics data imf.us.ppp
```

Fetch US government debt (% GDP)

```sh
x dbnomics data imf.us.gov.debt.gdp
```

Fetch US government revenue (% of GDP)

```sh
x dbnomics data imf.us.gov.revenue.gdp
```

Fetch US core inflation (excl. food & energy)

```sh
x dbnomics data imf.us.core.inflation
```

Fetch US output gap (% of potential GDP)

```sh
x dbnomics data imf.us.output.gap
```

Fetch Japan employment (millions)

```sh
x dbnomics data imf.jp.employment
```

Fetch Korea national savings (% GDP)

```sh
x dbnomics data imf.kr.savings
```

Fetch Germany current account balance (% GDP)

```sh
x dbnomics data imf.de.ca
```

Fetch China share of world GDP (PPP basis)

```sh
x dbnomics data imf.cn.ppp.share
```

Fetch US GDP deflator

```sh
x dbnomics data imf.us.gdp.deflator
```

Fetch Japan government net debt (% GDP)

```sh
x dbnomics data imf.jp.gov.net.debt.gdp
```

Fetch EU GDP growth rate

```sh
x dbnomics data imf.eu.gdp.growth
```

Fetch G7 inflation rate

```sh
x dbnomics data imf.g7.inflation
```

Fetch US CPI (BLS monthly)

```sh
x dbnomics data bls.cpi
```

Fetch EUR/USD exchange rate

```sh
x dbnomics data bis.eur
```

Fetch US Fed policy rate

```sh
x dbnomics data bis.rate.us
```

Fetch gold price (WB annual)

```sh
x dbnomics data wb.gold
```

Compare US/Germany/Japan CPI (IMF WEO annual)

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

Compare US fiscal revenue, expenditure, and net lending (% of GDP)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp imf.us.gov.net.lending.gdp
```

Compare US Treasury yield curve

```sh
x dbnomics align fed.10y fed.2y fed.3m
```

Compare China/US/Japan PPP GDP (purchasing power parity)

```sh
x dbnomics align imf.cn.ppp imf.us.ppp imf.jp.ppp
```

List all pre-configured aliases

```sh
x dbnomics alias
```

List all IMF WEO indicator suffixes

```sh
x dbnomics code weoseries
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dbnomics provider](/mod/dbnomics/provider.md) | Query data providers |
| [x dbnomics dataset](/mod/dbnomics/dataset.md) | Query datasets |
| [x dbnomics series](/mod/dbnomics/series.md) | Query time series |
| [x dbnomics search](/mod/dbnomics/search.md) | Full-text search datasets |
| [x dbnomics lastupdate](/mod/dbnomics/lastupdate.md) | List recently updated datasets and providers |
| [x dbnomics index](/mod/dbnomics/index.md) | Generate and query local dataset index |
| [x dbnomics alias](/mod/dbnomics/alias.md) | View pre-defined indicator alias table |
| [x dbnomics data](/mod/dbnomics/data.md) | Directly fetch observations for a single series |
| [x dbnomics align](/mod/dbnomics/align.md) | Fetch multiple series aligned to a unified time axis |
| [x dbnomics code](/mod/dbnomics/code.md) | View code reference tables for building dynamic aliases. Details: x dbnomics code --help |
