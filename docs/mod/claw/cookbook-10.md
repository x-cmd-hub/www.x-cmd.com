---
url: /mod/claw/cookbook-10.md
---

# Server Down? x claw Analyzes Root Cause Instantly, Pushes to Feishu

For SREs, DevOps engineers, or indie developers managing server stability, nothing is worse than getting an alert at 3 AM or having a service go down with no clue where to start debugging. Traditional monitoring is either too late — users are already affected — or the alerts are too bare to give any useful context.

## AI Monitoring & Alerting System

With x claw, you can turn Feishu into a **smart monitoring hub** — letting x claw watch your systems, analyze issues.

::::ul
:::li Automatic Anomaly Detection
A background script runs on your server; x claw continuously monitors CPU, memory, disk, API response times — triggering alerts the moment something goes wrong
:::

:::li Intelligent Log Analysis
Once an anomaly is detected, x claw grabs the relevant log slices before and after, calls in a large language model for root cause analysis — determining whether it's an OOM, traffic spike, or infinite loop
:::

:::li Feishu Rich Card Notifications
x claw compiles the analysis into a structured card: affected service, timestamp, core error message, x claw's conclusion, and recommended action — everything at a glance
:::

:::li Remote Control from Your Phone
When the alert fires, no need to open a laptop — just reply with an command or tap a button in Feishu group to trigger a server-side script for restart or other operations
:::
::::

## Core Config

x claw supports multiple IM platforms. Refer to [Feishu AI Agent](/mod/claw/2-cn.md) for basic setup.

## Results

**Fault Response Time: Hours → Minutes**

1. OOM occurs — x claw detects it within 30 seconds
2. x claw captures relevant logs and analyzes: high concurrency caused memory overflow
3. Feishu group receives a rich alert card with full context and action plan
4. SRE handles it from phone with one-tap restart; service recovers in 2 minutes

**Human-in-the-Loop Safety**

- x claw provides analysis, humans make final decisions — avoiding the data corruption risk of blind automated restarts
- All remote operations are logged in the group — traceable and auditable
