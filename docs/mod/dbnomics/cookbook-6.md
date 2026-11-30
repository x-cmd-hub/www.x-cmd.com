---
url: /mod/dbnomics/cookbook-6.md
---

# Codex — Query Central Bank Interest Rates Worldwide

"Did China's central bank cut rates recently?" — answering this requires fetching historical central bank rate data to see if there's been any reduction lately. Previously, you'd have to visit the central bank website to browse announcements or manually check data on the BIS website.

Just tell Codex, and `x dbnomics` gives you the answer directly.

## Quick Start

```bash
Use x dbnomics to check if China's central bank cut rates recently — I need to understand the latest monetary policy trends
```

Codex fetches historical Chinese central bank rate data via the `bis.rate.cn` alias and analyzes whether there have been recent adjustments. If there was a recent rate cut, Codex marks the timing and magnitude of each cut; if unchanged, it tells you "unchanged for the past X months".

## FAQ

### Q: How do I use BIS central bank rate aliases?

Format is `bis.rate.<country code>`:

- `bis.rate.us` — Fed policy rate
- `bis.rate.cn` — PBOC policy rate
- `bis.rate.eu` — ECB policy rate
- `bis.rate.jp` — BOJ policy rate
- `bis.rate.gb` — Bank of England policy rate

Look up all central bank codes: `x dbnomics code cbpol`

### Q: What specific information does Codex provide?

For the question "Did the central bank cut rates?", Codex provides:
- **Rate trend chart** — central bank rate time series for the past 1-2 years
- **Most recent adjustment** — timing and magnitude (e.g. "rate cut of 10 basis points in September 2024")
- **Current rate level** — latest value
- **Trend judgment** — e.g. "unchanged for the past half year"

### Q: Can I compare with other central banks?

Yes:
- "Use x dbnomics to check if the Fed raised rates recently"
- "Use x dbnomics to compare US and China interest rate trends over the past three years"
- "Use x dbnomics to see when Japan's central bank ended negative interest rates"

Use the `align` command to compare multiple countries' rates:
```bash
x dbnomics align bis.rate.us bis.rate.cn bis.rate.eu
```

### Q: What other data does BIS provide?

BIS also provides exchange rate data in the format `bis.<currency code>`:
- `bis.eur` — EUR/USD exchange rate
- `bis.cny` — CNY/USD exchange rate
- `bis.jpy` — JPY/USD exchange rate

### Q: How often is rate data updated?

Updated after each central bank's policy meeting. The Fed has 8 FOMC meetings per year (roughly every 6-8 weeks), the ECB about 8-10, and the People's Bank of China about 10-12.
