---
url: /mod/dbnomics/cookbook-3.md
---

# No API Key Needed — One Command to Give Your Agent an Economic Brain

You're adding economic data analysis capabilities to your agent. It needs to answer questions like "What impact would a 50bp Fed rate cut have on emerging market currencies?"

You need an economic data source. A few common options:

- **Bloomberg API**: Starts at $20,000/year. Most comprehensive data, but out of reach for small teams.
- **FRED API**: Free, but requires filling out a form and waiting days for key approval. Mostly US-centric data.
- **DIY scraping of IMF / BIS / ECB websites**: Every platform has different formats. Parsing, cleaning, and aligning time axes — you write all of it yourself.

None of them are ideal. Too expensive, too slow, or too much glue code.

## DBnomics

x dbnomics takes a different approach. DBnomics itself is an open data aggregation platform — no paywalls, no registration required, no API key needed. 96 data platforms and 43,000 datasets are all openly accessible. x dbnomics wraps a CLI around it, compressing the work of finding data, pulling data, and aligning time axes into a single command.

For developers, this means three things.

### No authentication to manage

No API keys to apply for, no tokens to refresh, no registration forms to fill out. If your agent can run a shell, it can get data.

### No glue code to write

Output comes directly as CSV or JSON — no need to parse each platform's bespoke response format. Multiple series with mismatched time axes? `align` auto-aligns them and fills gaps with null. No custom merge logic required.

### Agents can explore data on their own

Grant your agent access to `x dbnomics search` and `x dbnomics index ls`, and it can search datasets, locate indicators, and retrieve results by itself. You don't need to pre-enumerate every available indicator.

Bloomberg is too expensive, FRED is too slow, DIY scraping is too painful. x dbnomics fills exactly this gap — an economic data layer that doesn't require a key.

---

## FAQ

### Q: It's free — is the data quality reliable?

Data comes from official institutions such as IMF, BIS, ECB, and World Bank. DBnomics is one of the largest open economic data aggregation platforms globally, widely used in academia and finance. x dbnomics only standardizes and caches — it does not alter the original data.

### Q: How often is the data updated?

Depends on the original data source. Monthly indicators (CPI, employment) are typically updated within 1–2 days after release. Annual indicators update within their release cycle. Use `x dbnomics lastupdate` to check the latest update.

### Q: How is this different from using the DBnomics REST API directly?

x dbnomics adds three layers on top of the API:

1. Alias system — `bls.cpi` instead of `BLS/cu/CUSR0000SA0`, making it easier for agents to understand and remember;
2. `align` command auto-aligns multi-series time axes, no custom merge logic needed;
3. Built-in 1-hour cache so identical requests don't repeatedly hit the remote API.

### Q: How do I let the Agent know what data is available?

Simple approach: put the output of `x dbnomics alias` into the system prompt — the agent sees the full alias list and knows what it can query. Advanced approach: grant the agent access to `x dbnomics search` and `x dbnomics index ls` so it can explore on demand.
