---
url: /mod/gram/cookbook-1.md
---

# `x gram` - Install an "Emergency Brake" for AI, Building the Final Security Barrier for Developers

As AI Agent penetration in development environments continues to increase, we are facing unprecedented security challenges.

::: danger
Imagine this nightmare scenario:
- 7x24 hour uninterrupted background processes
- Capable of self-replication and wake-up
- Unrestricted network access permissions
- System-level tool invocation permissions
:::

While we hope events like "moltbook" remain just hype, open-source models with safety restrictions removed (such as the dolphin series) already exist. **While enjoying the convenience brought by AI, we must prepare for the worst-case scenario.**

`x gram` is such a "last resort" tool—when agents behave abnormally, lose control, or even show signs of self-replication, it can forcefully terminate related processes and safely handle sensitive data.

## Level 0: Daily Control and Quick Cleanup

Suitable for environment reset after development work ends, preventing background residues.

```bash
# Terminate all known agent processes
x gram stop 0
```

> **Scope:** One-click kill mainstream agents like OpenClaw, Claude, Cursor, Windsurf, Devin and their derived network request processes.

## Level 1: Deep Cleanup (Including Runtimes)

When agents start "messing around" through scripting languages, you need to kill not just the Agent but also the tools it invokes.

```bash
# Terminate Python, Node.js, Deno and other runtimes simultaneously
x gram stop 1
```

> **Scope:** Ensure related interpreter processes are completely terminated, preventing residual scripts from continuing to run in the background.

## Level 2: Network Isolation (Pull the Plug)

Prevent malicious agents from "calling for help" through the network or uploading your local privacy.

```bash
# Cut off all processes connecting to ports 80/443
x gram stop 2
```

> **Scope:** Physical-level disconnection of HTTP/HTTPS connections, achieving complete network-level isolation.

## Level 8+: Memory Data "Safe House"

When performing higher-level cleanup (Level 8+), `x gram stop` refuses crude deletion. We adopt a **"isolate first, cleanup later"** strategy:

::::ol
:::li Automatic Identification
Locate agent memory files (such as `soul.md`, `memory.md`)
:::

:::li Safe Archiving
Package and move to `~/.x-cmd.gram/` isolation zone
:::

:::li Thorough Cleanup
Shred sensitive data at the original location
:::

:::li Permission Lockdown
Restrict access permissions to archived files
:::
::::

```bash
# Cleanup all agent memories in user directory
x gram stop 8

# System-level thorough cleanup (high-risk operation, use with caution)
x gram stop 9
```

## FAQ

### Q1: Why do I need this tool?

::: tip
Like preparing a fire extinguisher for a fire. Although large-scale AI shīkòng (失控 / AI out of control) has not yet broken out, the speed of technological evolution requires us to prepare for a rainy day. `x gram stop` is an emergency response tool specifically designed for AI safety.
:::

### Q2: Will this harm my normal development?

::: warning
This tool is positioned as a "last resort". In normal development workflows, you should rely on permission management; only use this tool when suspecting agent anomalies or needing to completely reset the environment.
:::

### Q3: How to recover isolated data?

Data is safe, just locked up.

```bash
# View isolation zone
ls ~/.x-cmd.gram/

# Restore access permissions (operate after confirming file safety)
chmod +r ~/.x-cmd.gram/[archive_file].tar
```

## Conclusion

> **We are not against AI development. X-CMD itself is committed to promoting command-line AIization.**

But while enjoying the benefits of technology, maintaining necessary vigilance and holding the right to "emergency brake" is the performance of every developer being responsible for themselves and their systems.

::: info
In this era of rapid AI advancement (kuángbēn (狂奔) / AI advancing wildly), let us both look up at the stars and hold tight the reins in our hands.
:::
