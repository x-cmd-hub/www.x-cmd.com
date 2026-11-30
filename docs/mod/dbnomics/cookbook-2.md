---
url: /mod/dbnomics/cookbook-2.md
---

# x dbnomics: Compress Data Hunting & Cleaning into a Single Command

You want to figure out whether US inflation is actually cooling and whether the job market is weakening. You need four data points: CPI, unemployment rate, job openings, and the 10-year Treasury yield.

Four data points, four different websites, four different formats. Some are monthly, some are annual. You end up doing VLOOKUP gymnastics in Excel just to get everything on the same timeline. Data prep alone takes over half an hour.

x dbnomics solves this with a single `align` command — it fetches everything at once and automatically aligns time axes, filling missing values across different frequencies. What used to be 40 minutes of data wrangling now takes 30 seconds.

## Quick Start

```bash
# Query a single indicator
x dbnomics data bls.cpi --csv

# Align multiple indicators
x dbnomics align --csv bls.cpi bls.unemployment fed.10y bis.eur

# Write to a file
x dbnomics align --csv bls.cpi bls.unemployment fed.10y > weekly-report.csv
```

---

## FAQ

### Q: What is the difference between align and data?

`data` fetches a single series. `align` fetches multiple series simultaneously and auto-aligns time axes — when data sources have different time granularities (monthly, quarterly, annual), the server automatically unifies them and fills missing values. Use `align` for any comparative analysis.

### Q: What if data from different websites have different frequencies?

align handles it automatically. For example, BLS CPI is monthly while WB gold price is annual — after alignment, everything is unified to monthly, and months without annual data are filled with null.

### Q: What ready-to-use aliases are available?

Inflation (`bls.cpi`, `imf.us.inflation`), Growth (`imf.cn.gdp.growth`), Employment (`bls.unemployment`, `bls.payrolls`), Interest Rates (`fed.10y`, `bis.rate.us`), Exchange Rates (`bis.eur`, `bis.cny`), Commodities (`wb.gold`, `wb.oil`), Fiscal (`imf.us.gov.debt.gdp`). Run `x dbnomics alias` for the full list.

### Q: Can I run this on a schedule?

Yes. Put the `align` command in crontab to run periodically, write results to a fixed path, and pair with Excel or Python scripts to auto-generate charts.

### Q: How do I find the data I need?

`x dbnomics search "GDP"` for full-text search → `x dbnomics dataset ECB` to browse datasets → `x dbnomics series ECB MIR` to inspect a specific series → once you find a usable ID, add it to your script.
