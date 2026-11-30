---
url: /mod/dbnomics/cookbook-4.md
---

# Codex — Fetch IMF WEO Data for Academic Papers

Writing economics papers often requires IMF WEO data for charts. Previously, that meant searching the IMF website for datasets, creating an account, downloading CSV, then using Python or Excel to draw charts. Just finding the right dataset could take hours.

Now just tell Codex what you need, and `x dbnomics` handles it directly.

## Quick Start

```bash
Use x dbnomics to find IMF WEO US GDP growth data — I need a time series chart for a course paper
```

Codex uses the alias `imf.us.gdp` to directly locate IMF WEO US GDP growth data, generates an academic-standard time series line chart, and outputs a CSV file for import into Stata, R, or Python for further analysis.

## FAQ

### Q: How do I use IMF WEO dynamic aliases?

Format is `imf.<country code>.<indicator suffix>`:

- `imf.us.gdp` — US GDP (USD)
- `imf.us.gdp.growth` — US GDP growth (% change)
- `imf.us.gdp.ppp` — US PPP GDP
- `imf.cn.gdp.growth` — China GDP growth

Look up all indicator suffixes: `x dbnomics code weoseries`

Common indicator suffixes:
- `gdp` — GDP (USD)
- `gdp.growth` — GDP growth (%)
- `cpi` — CPI
- `inflation` — Inflation rate
- `unemployment` — Unemployment rate

### Q: Does the generated chart meet academic standards?

Yes. Charts include axis labels, legends, and data source citations. Tell Codex "for a course paper" and it generates according to academic standards. IMF WEO data unit annotations: persons (millions), us_dollars (billions), pcent_change (% change).

### Q: Which statistical software can import this data?

CSV files can be directly imported into:
- Stata: `insheet using "data.csv"`
- R: `read.csv("data.csv")`
- Python: `pandas.read_csv("data.csv")`
- Excel: open directly

### Q: How do I write the citation?

Suggested citation format: "Source: International Monetary Fund (IMF), World Economic Outlook (WEO) Database, accessed via DBnomics platform." Codex-generated data files include complete source information.

### Q: What if I need multi-country data for panel analysis?

Tell Codex "I need GDP growth data for China, India, Brazil, Russia, and South Africa from 2000 to 2023 for panel regression" and Codex pulls and outputs the data in panel format.
