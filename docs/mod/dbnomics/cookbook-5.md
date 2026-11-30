---
url: /mod/dbnomics/cookbook-5.md
---

# Codex — Track the Latest Economic Data Releases

Economic data follows a fixed rhythm — BLS releases CPI early each month, IMF publishes WEO twice a year, and central banks update interest rates after each policy meeting. But different institutions have different schedules, and you can't possibly remember them all.

Let Codex track it for you with `x dbnomics`.

## Quick Start

```bash
Use x dbnomics to check what important economic data has been released recently — I need to track the latest macro economic developments
```

Codex returns a list of recently updated datasets, including data source name, release time, and coverage scope. If any important GDP, CPI, or interest rate data has just been released, Codex pulls it directly and tells you the key numbers, e.g. "US Q3 2024 GDP growth is 2.8%".

## FAQ

### Q: How do I use the lastupdate command?

```bash
x dbnomics lastupdate
```

Returns a list of recently updated datasets, including data source name (provider), release time, and coverage scope.

### Q: Which data sources does Codex track?

By default, it tracks the most important ones:
- **IMF WEO** — typically released in April and October
- **BLS** — US employment and inflation data, released on the first Friday of each month
- **FED** — interest rate decisions, released after each FOMC meeting
- **World Bank** — commodity prices, updated weekly
- **BIS** — global central bank rates, updated after each central bank policy meeting

You can also tell Codex to focus on tracking a specific data source, e.g. "only use x dbnomics to track IMF updates".

### Q: How do I get notified when new data is released?

Tell Codex specific rules:
- "Use x dbnomics to track BLS CPI data and notify me after each release"
- "Tell me immediately when IMF WEO is published"
- "When the Federal Reserve meeting results come out, use x dbnomics to analyze the interest rate changes"

### Q: Is there any delay in data updates?

The DBnomics platform synchronizes updates within a few hours after the source data is published. If you query immediately, you may see "data not yet updated" — try again later.

### Q: Can I track specific countries only?

Yes. Tell Codex "only use x dbnomics to track data releases for China and the US" and it filters out updates from other countries.
