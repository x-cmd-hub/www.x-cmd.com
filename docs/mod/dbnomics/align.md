---
url: /mod/dbnomics/align.md
---
# x dbnomics align

Fetch multiple series aligned to a unified time axis


::: tip
Without a format flag, interactive terminals open csv app; pipe or redirect outputs TSV.
:::

::: tip
Internally uses JSON API (align_periods=1) for true alignment, missing values filled with null.
:::

::: tip
Align series from the same provider with the same frequency to avoid excessive nulls.
:::

::: tip
See x dbnomics --help for alias and full ID lookup methods
:::


## Examples

Compare US/Germany/Japan CPI; interactive terminal opens csv app, pipe outputs TSV

```sh
x dbnomics align imf.us.cpi imf.de.cpi imf.jp.cpi
```

CSV format: Compare US/China GDP, suitable for database import, spreadsheets, or scripting

```sh
x dbnomics align --csv imf.us.gdp imf.cn.gdp
```

TSV format: Compare US Treasury yield curve, suitable for piping with awk/grep

```sh
x dbnomics align --tsv fed.10y fed.2y fed.3m
```

JSON format: Compare US/China/Germany CPI, full API response for programmatic use

```sh
x dbnomics align --json imf.us.cpi imf.cn.cpi imf.de.cpi
```

Compare US CPI vs PPI (BLS monthly)

```sh
x dbnomics align bls.cpi bls.ppi
```

Compare China/Germany/Japan GDP growth (IMF annual)

```sh
x dbnomics align imf.cn.gdp.growth imf.de.gdp.growth imf.jp.gdp.growth
```

Compare China/India/Vietnam GDP growth (emerging Asia)

```sh
x dbnomics align imf.cn.gdp.growth imf.in.gdp.growth imf.vn.gdp.growth
```

Compare US government revenue vs expenditure (% GDP)

```sh
x dbnomics align imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Compare US/Japan/Germany government debt (% GDP)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.jp.gov.debt.gdp imf.de.gov.debt.gdp
```

Compare US/China/India PPP GDP

```sh
x dbnomics align imf.us.ppp imf.cn.ppp imf.in.ppp
```

Compare US/Singapore/Korea GDP per capita PPP

```sh
x dbnomics align imf.us.ppp.pc imf.sg.ppp.pc imf.kr.ppp.pc
```

Compare Fed/ECB/BOJ policy rates

```sh
x dbnomics align bis.rate.us bis.rate.eu bis.rate.jp
```

Compare US/Germany/France unemployment rate

```sh
x dbnomics align imf.us.unemployment imf.de.unemployment imf.fr.unemployment
```

Compare US/Japan/Germany national savings (% GDP)

```sh
x dbnomics align imf.us.savings imf.jp.savings imf.de.savings
```

Compare US/Germany core inflation

```sh
x dbnomics align imf.us.core.inflation imf.de.core.inflation
```

Compare US/Germany/Japan current account balance (% GDP)

```sh
x dbnomics align imf.us.ca imf.de.ca imf.jp.ca
```

Compare US/China/India share of world GDP (PPP)

```sh
x dbnomics align imf.us.ppp.share imf.cn.ppp.share imf.in.ppp.share
```

Compare US gross vs net government debt (% GDP)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.net.debt.gdp
```

Compare US goods exports vs imports growth

```sh
x dbnomics align imf.us.goods.exports imf.us.goods.imports
```

Compare EUR/CNY/JPY exchange rate trends

```sh
x dbnomics align bis.eur bis.cny bis.jpy
```

Compare gold/oil/copper price trends

```sh
x dbnomics align wb.gold wb.oil wb.copper
```

Compare EU/US/ASEAN GDP growth

```sh
x dbnomics align imf.eu.gdp.growth imf.us.gdp.growth imf.asean.gdp.growth
```

Compare advanced vs emerging inflation

```sh
x dbnomics align imf.advanced.inflation imf.emerging.inflation
```

Compare EU/US/Euro area unemployment

```sh
x dbnomics align imf.eu.unemployment imf.us.unemployment imf.euro.unemployment
```

Phillips Curve: US inflation vs unemployment

```sh
x dbnomics align imf.us.inflation imf.us.unemployment
```

Okun's Law: US GDP growth vs unemployment

```sh
x dbnomics align imf.us.gdp.growth imf.us.unemployment
```

BRICS Growth: China/Brazil/India/Russia GDP growth

```sh
x dbnomics align imf.cn.gdp.growth imf.br.gdp.growth imf.in.gdp.growth imf.ru.gdp.growth
```

Beveridge Curve: US unemployment vs job openings

```sh
x dbnomics align bls.unemployment bls.jolts
```

Fiscal Sustainability: US debt, revenue, expenditure (% GDP)

```sh
x dbnomics align imf.us.gov.debt.gdp imf.us.gov.revenue.gdp imf.us.gov.expenditure.gdp
```

Sovereign Debt: Italy/Greece/Spain/Germany government debt (% GDP)

```sh
x dbnomics align imf.it.gov.debt.gdp imf.gr.gov.debt.gdp imf.es.gov.debt.gdp imf.de.gov.debt.gdp
```

S-I Balance: US savings vs investment (% GDP)

```sh
x dbnomics align imf.us.savings imf.us.investment
```

Trade Dynamics: US exports vs imports growth

```sh
x dbnomics align imf.us.exports imf.us.imports
```

Export Competitiveness: Germany/China/Japan exports growth

```sh
x dbnomics align imf.de.exports imf.cn.exports imf.jp.exports
```

Investment-Led Growth: Korea GDP growth vs investment rate

```sh
x dbnomics align imf.kr.gdp.growth imf.kr.investment
```

Term Premium: US 10Y vs 30Y Treasury spread

```sh
x dbnomics align fed.10y fed.30y
```

Global Economic Landscape: China/US/EU/Japan world GDP share (IMF PPP)

```sh
x dbnomics align imf.cn.ppp.share imf.us.ppp.share imf.eu.ppp.share imf.jp.ppp.share
```

Transatlantic Labor: US/UK/France unemployment

```sh
x dbnomics align imf.us.unemployment imf.uk.unemployment imf.fr.unemployment
```

Global Imbalances: US/China/Germany/Japan current account balance

```sh
x dbnomics align imf.us.ca imf.cn.ca imf.de.ca imf.jp.ca
```

Precious Metals: Gold vs silver price trends

```sh
x dbnomics align wb.gold wb.silver
```

Commodity Cycle: Oil vs copper prices (economic cycle barometer)

```sh
x dbnomics align wb.oil wb.copper
```

US vs World: US vs global GDP growth

```sh
x dbnomics align imf.us.gdp.growth imf.world.gdp.growth
```

Emerging Inflation: Latam/Middle East/Africa inflation

```sh
x dbnomics align imf.latam.inflation imf.mideast.inflation imf.africa.inflation
```

Expenditure GDP: Germany consumption/investment/exports/imports in CSV for spreadsheets (Eurostat annual)

```sh
x dbnomics align --csv "Eurostat/nama_10_gdp/A.CLV05_MEUR.P3.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P51G.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.P6.DE" "Eurostat/nama_10_gdp/A.CLV05_MEUR.B1G.DE"
```

Output GDP: Germany value added by industry in CSV for spreadsheets (agr/industry/constr/services, Eurostat annual)

```sh
x dbnomics align --csv "Eurostat/nama_10_a10/A.CLV05_MEUR.A.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.B-E.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.F.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.G-I.B1G.DE" "Eurostat/nama_10_a10/A.CLV05_MEUR.J.B1G.DE"
```

Expenditure GDP: US GDP and consumption in CSV for spreadsheets (OECD annual, USD)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.USA.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

Expenditure GDP: China GDP and consumption in CSV for spreadsheets (OECD annual, CNY)

```sh
x dbnomics align --csv "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.B1GQ._Z._Z._Z.XDC.V.N.T0102" "OECD/DSD_NAMAIN10@DF_TABLE1_EXPENDITURE/A.CHN.S1.S1.P3._Z._Z._T.XDC.V.N.T0102"
```

Expenditure GDP: China consumption/investment/exports/imports % of GDP in CSV (UNCTAD annual)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp consumption=unctad.cn.consumption investment=unctad.cn.investment exports=unctad.cn.exports imports=unctad.cn.imports
```

Expenditure GDP: Japan consumption/investment/exports/imports % of GDP in CSV (UNCTAD annual)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp consumption=unctad.jp.consumption investment=unctad.jp.investment exports=unctad.jp.exports imports=unctad.jp.imports
```

Expenditure GDP: Europe consumption/investment/exports/imports % of GDP in CSV (UNCTAD annual)

```sh
x dbnomics align --csv gdp=unctad.eu.gdp consumption=unctad.eu.consumption investment=unctad.eu.investment exports=unctad.eu.exports imports=unctad.eu.imports
```

Expenditure GDP: US consumption/investment/exports/imports % of GDP in CSV (UNCTAD annual)

```sh
x dbnomics align --csv gdp=unctad.us.gdp consumption=unctad.us.consumption investment=unctad.us.investment exports=unctad.us.exports imports=unctad.us.imports
```

Output GDP: China mining/services/agriculture/other % of GDP in CSV (UNCTAD annual, sum=100%)

```sh
x dbnomics align --csv gdp=unctad.cn.gdp mining=unctad.cn.mining services=unctad.cn.services agriculture=unctad.cn.agri other=unctad.cn.other total=unctad.cn.total-va
```

Output GDP: France manufacturing/services/agriculture/other % of GDP in CSV (UNCTAD annual, sum=100%)

```sh
x dbnomics align --csv gdp=unctad.fr.gdp manufacturing=unctad.fr.manufacturing services=unctad.fr.services agriculture=unctad.fr.agri other=unctad.fr.other total=unctad.fr.total-va
```

Output GDP: US manufacturing/services/agriculture/other % of GDP in CSV (UNCTAD annual, sum=100%)

```sh
x dbnomics align --csv gdp=unctad.us.gdp manufacturing=unctad.us.manufacturing services=unctad.us.services agriculture=unctad.us.agri other=unctad.us.other total=unctad.us.total-va
```

Output GDP: Japan manufacturing/services/agriculture/other % of GDP in CSV (UNCTAD annual, sum=100%)

```sh
x dbnomics align --csv gdp=unctad.jp.gdp manufacturing=unctad.jp.manufacturing services=unctad.jp.services agriculture=unctad.jp.agri other=unctad.jp.other total=unctad.jp.total-va
```

Output GDP: Germany manufacturing/services/agriculture/other % of GDP in CSV (UNCTAD annual, sum=100%)

```sh
x dbnomics align --csv gdp=unctad.de.gdp manufacturing=unctad.de.manufacturing services=unctad.de.services agriculture=unctad.de.agri other=unctad.de.other total=unctad.de.total-va
```

## Usage

```sh
x dbnomics align [FLAGS] <#1> <#2> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | First series ID or alias |
| `#2` | Second series ID or alias |
| `#n` | Additional series IDs or aliases (same provider and frequency recommended) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | Output in CSV format (default) |
| `--tsv` | Output in TSV format |
| `--json` | Output in JSON format |
| `--raw` | Raw API JSON response |
| `--limit` | Number of observations to return |
| `--offset` | Number of observations to skip |
