---
url: /mod/claw/cookbook-6.md
---

# Automated WeChat Public Account: AI Handles Topic Research and Publishing, Saving 2 Hours Daily

For a WeChat public account creator who needs to post daily, not using AI means browsing X, Reddit, GitHub, Weibo, Zhihu, Xiaohongshu, and Bilibili multiple times a day to filter valuable trends and think about angles and titles. This process used to take 2-3 hours, eating into time for actual projects and product exploration.

## Automated Content Pipeline

With x claw, you can build an **automated content pipeline**. For example, create three bots in Feishu and add them to the same group chat, each with its own workspace:

::::ul
:::li Topic Bot (1 Agent, 3 Skills)
The first AI captures latest trends from X, Reddit, and GitHub, filtering by topic keywords (AI, new energy, consumer, etc.)

- **Info Crawl Skill**: Capture latest trends from X, Reddit, GitHub
- **Topic Filter Skill**: Generate TOP10 worth-following topics with event description, core angle, and recommended title
- **Quality Audit Skill**: Apply fixed methodology to audit topics, filtering out unoriginal or outdated angles
:::

:::li Article Generation Bot
The second AI acts as an "editor," generating complete article drafts based on topic list and writing style
:::

:::li Publish Bot
The third AI uses Agent Browser to automatically log into WeChat public account platform and publish generated articles as drafts
:::
::::

The final output is **ready-to-publish WeChat public account articles**.

## Core Config

x claw supports multiple IM platforms. Refer to [Feishu AI Agent](/mod/claw/2-cn.md) for basic setup.
