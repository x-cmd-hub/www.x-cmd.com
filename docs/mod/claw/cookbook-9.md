---
url: /mod/claw/cookbook-9.md
---

# Auto-fetch Financial News Daily, AI Provides Investment Advice Based on My Positions

For professional investors, information is money. Every day they face massive amounts of financial news, social media discussions, and research reports — how to efficiently filter truly valuable information instead of being drowned in noise?

## My Pain Point

Manually browsing financial websites, Weibo, Xueqiu, WeChat public accounts takes a lot of time and energy with low efficiency. More critically, **information divorced from your positions is meaningless**. The same policy tailwind, for me heavily invested in new energy versus an empty portfolio, has vastly different value.

I wanted an assistant that could:

- Real-time capture latest financial news from my followed media
- Combine with my stock positions and investment habits
- Automatically analyze sentiment and technicals
- Generate investment recommendations, pushed to my Feishu spreadsheet

## My Solution

With x claw's IM platform integration and AI Agent execution capabilities, I built an **automated investment research assistant**.

::::ul
:::li Data Collection
Through scheduled tasks, automatically capture financial hotspots from X, Reddit, Xueqiu before market open each day
:::

:::li AI Analysis
Let AI filter news related to my positions (new energy, semiconductors, consumer), filtering out irrelevant noise
:::

:::li Investment Recommendation Generation
AI combines sentiment and technical patterns, giving tiered recommendations: "Worth a closer look / Watch / Ignore for now"
:::

:::li Feishu Archive
Final results automatically written to Feishu multi-dimensional table, including stock name, event description, sentiment score, recommended action
:::
::::

## Core Configuration

x claw supports multiple IM platforms. Please refer to [Telegram Integration](/mod/claw/2-en.md) for basic setup.

### Configure AI Agent Engine

```bash
x agent --cfg zero_harness=claude
```

### Set up scheduled capture task
Use system cron or x claw's task scheduling to trigger capture and analysis at 9:00 AM daily before market open
