---
url: /mod/dbnomics/cookbook-1.md
---

# OpenClaw Falls Short on Economic Data? Fix That with x dbnomics

You ask OpenClaw to analyze US inflation. It fires back a long response — sharp reasoning, flawless logic — but the moment it gets to actual numbers, it starts hedging.

It's not that it lacks the ability. You're asking it to do something it's fundamentally bad at: hunting down data scattered across the internet. Economic data lives on nearly a hundred platforms: CPI belongs to BLS, GDP growth is buried at the IMF, exchange rates hide at BIS. Every source has its own format, its own definitions, its own release cadence. Sure, OpenClaw can write scripts to scrape them — but think about it: would you ask a top-tier analyst to spend most of their time copy-pasting?

x dbnomics cuts that step out entirely. 96 data platforms, one entry point. You just say "compare the GDP growth rate trends of the US, China, Japan, and Germany over the past decade." Don't worry about which website hosts the data or what each field is called — everything gets pulled and aligned onto a single timeline in seconds. OpenClaw handles the rest.

![dbnomics1](/image/mod/dbnomics.1_1.webp)
![dbnomics2](/image/mod/dbnomics.1_2.webp)

## Quick Start

Open OpenClaw and send it this message. Send it once, and it remembers forever:

```bash
Remember: whenever you need to fetch, compare, or analyze economic data, use x dbnomics to get it.
```

Then just chat as usual:

```bash
Compare the GDP growth rate trends of the US, China, Japan, and Germany over the past decade
```

## FAQ

### Q: What is x dbnomics?

x dbnomics is a module in the x-cmd ecosystem that provides a CLI wrapper around the DBnomics economic data platform (v22 API), with a built-in easy-to-remember alias system designed for both humans and AI agents. It's written in shell script, lightweight with no additional runtime dependencies.

### Q: Is it paid? Do I need to register?

Completely free, no registration required, no API key needed. The DBnomics platform itself is an open data aggregation project. x dbnomics simply provides a more user-friendly command-line interface and alias mapping on top of it. All API requests are cached for 1 hour via `x ccmd` to avoid excessive remote requests.

### Q: Which AI agents are supported?

Any AI agent that can execute shell commands is supported, including Claude Code, OpenClaw, Cursor, Copilot, CodeBuddy, and more. Agents simply need to call `x dbnomics data <alias>` or `x dbnomics align <id1> <id2>` whenever they need economic data. For OpenClaw users, the one-line prompt in this article is all it takes to configure.

### Q: What data sources are available?

Covers 96 data providers, including IMF (World Economic Outlook WEO), BIS (Bank for International Settlements exchange rates and interest rates), ECB (European Central Bank), World Bank (World Development Indicators and commodity prices), Eurostat, OECD, UNCTAD, BLS (US Bureau of Labor Statistics CPI/employment), FED (Federal Reserve H.15 interest rates), and more. Approximately 43,000 datasets in total.

### Q: How is this different from going directly to BLS/IMF websites?

Three key differences: (1) No need to remember URLs and ID formats for each platform — a single alias does it all; (2) Cross-platform, cross-frequency data is automatically aligned on a unified time axis — no manual VLOOKUP needed; (3) Three output formats (CSV/TSV/JSON) that can be piped directly to awk/Python/R or analyzed instantly within an AI conversation.

### Q: How do I install it?

`x dbnomics` is a module of x-cmd. Run `x dbnomics --help` to view the full documentation.

### Q: Is the data real-time?

Data comes from the DBnomics aggregation platform. Update frequency depends on the original data sources — monthly indicators (such as CPI) are typically updated within 1–2 days after release, while annual indicators (such as GDP) update within their release cycle. The DBnomics platform itself does not produce data; it only aggregates and standardizes it. To check the last update date for a specific indicator, use `x dbnomics lastupdate`.
