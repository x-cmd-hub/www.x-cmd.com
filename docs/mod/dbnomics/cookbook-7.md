---
url: /mod/dbnomics/cookbook-7.md
---

# Codex — Tell Data Stories from 43K Datasets

"Help me tell a data story about global climate change" — give Codex a topic, and it searches through 43,000 datasets, selects the most compelling data, constructs a narrative, and generates a richly illustrated visualization report.

Previously, this kind of work took a data analyst several days. Now just tell Codex what you need, and `x dbnomics` handles it.

## Quick Start

```bash
Use x dbnomics to tell a data story about China's economic miracle over the past 40 years — I need to understand the key drivers of China's economic growth
```

Codex autonomously searches multi-dimensional data including GDP, per capita income, trade volume, and industrialization progress, selecting the most compelling indicators to build the narrative. The report includes: China's GDP growth curve, per capita income changes, trade scale expansion, key industry industrialization progress, and provides analytical textual interpretation.

## FAQ

### Q: How do I use the search command?

`x dbnomics search` performs full-text search across 43,000 datasets:

```bash
x dbnomics search "climate change"
x dbnomics search "population aging"
x dbnomics search "income inequality"
```

Codex filters the most representative data series based on search results.

### Q: How does Codex construct the narrative?

Typically follows this structure:
1. **Background introduction** — sets the scene with macro data, e.g. "China's GDP was only $191.1 billion in 1980"
2. **Trend presentation** — reveals changes through time series data, such as GDP growth curves and trade volume expansion
3. **Comparative analysis** — compares with other countries during the same period, e.g. "China's GDP growth far exceeded the global average"
4. **Deep insights** — analyzes key drivers of growth, such as industrialization and export-oriented urbanization

### Q: Can I specify a narrative style?

Yes. Tell Codex the style you want:
- "Academic style" — rigorous, data-intensive
- "Popular science style" — plain language for general readers
- "Journalistic style" — structure similar to feature articles

### Q: Can I add my own perspectives?

Yes. After the report is generated, tell Codex what you want to add, e.g. "include the perspective of China's manufacturing transformation" and Codex adjusts the narrative to incorporate your perspective.

### Q: Can the report be exported as PDF?

Yes. Use your browser's built-in print function to export as PDF, or ask Codex for the raw data file to use with other tools.
