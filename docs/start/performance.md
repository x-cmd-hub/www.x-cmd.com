---
url: /start/performance.md
---

# Performance

X-CMD's performance goals aim to balance functionality and efficiency:

::::ul
:::li Embedded System Compatibility
Ensures smooth operation on resource-constrained embedded Linux systems (such as Raspberry Pi 3/4), providing good user experience. This is the primary goal.
:::

:::li Fast Loading
Goals for quick startup:
- Full load time in interactive environments does not exceed 150ms
- Script environments do not exceed 30ms
- Ideally, 45ms and 15ms respectively on MacBook M3
:::
::::

Currently, embedded system testing is mainly conducted on Raspberry Pi 3/4 with relatively limited resources. After product stabilization, performance will be continuously optimized. X-CMD's goal is to run stably on various Linux embedded devices and provide a good CLI experience.

## Performance perspective: a few natural architectural wins

In the [Design Principles FAQ](/start/design-faq#pure-shell-and-awk-wont-performance-be-poor-and-wont-it-waste-power.md) we gave a short FAQ answer. Here we expand those points into full perspectives — they are architectural reasoning rather than benchmark data.

### Network IO dominates; shell's string work is not the bottleneck

Most of what x-cmd glues together is IO-bound, often network IO. On these tasks the network wait is the dominant cost (typically 200ms–2s); shell's string processing in the same path stays under 10ms — negligible next to the network wait.

### Startup overhead is sidestepped by pure shell

Even in domains where C and friends shine, shell isn't necessarily slower. Any task launched as a shell process pays a fork/exec cost (typically 3–10ms). But a trivial task written in pure shell can finish in under 1ms of compute. That's not shell beating C — it's that there's no per-call startup cost.

A concrete example: the `x date` module. We implemented it in pure shell — not to reinvent the wheel, but because in long-running logging scripts we don't want every line to pay 3ms for an external `date` invocation. `x date` returns millisecond precision in about 0.1ms end-to-end, which is especially economical when called repeatedly in multi-step pipeline scripts.

### Memory: short-lived processes vs long-running residents

x-cmd loads modules via `source` only on demand, so its resident footprint stays low. More importantly, when a shell process finishes its task and exits, the dynamically loaded libraries and the memory they occupied are released.

This is a fundamentally different paradigm from long-running JS / Python / Go / Rust applications — those processes often run for hours or even days, with memory creeping upward over time.

Compare [OpenClaw](https://github.com/openclaw/openclaw) with `x claw`: `x claw` gets the job done by composing short-lived processes, relying on the same stable mechanisms the OS has spent half a century polishing — process isolation, on-demand loading, and memory release when the process exits. The memory growth and accumulation that builds up in long-running processes like OpenClaw — and the cascading problems of memory compression and swap pressure that follow — are sidestepped by design in `x claw`'s path.

### CPU-heavy paths: x pkg picks up the slack

For CPU-heavy workloads, x-cmd leans on our personally curated [x pkg](/start/pkg-management.md) system — no root required, on-demand, every binary vetted by us. This gives x-cmd a clear boundary between "stay in the shell paradigm" and "go full native performance."

### Power consumption drops accordingly

Putting the points above together: faster startup, no unnecessary process forks, the fastest path chosen per scenario, and more thorough memory release — overall power consumption drops accordingly.

> The above is architectural reasoning, not rigorous benchmark data. Concrete numbers will be published separately once we have them.

## Git-Bash Performance Issues and Mitigation Strategies

Git Bash's subshell implementation has efficiency issues, particularly affecting [theme module](/mod/theme.md) theme rendering. Adaptations have been made to address this issue to ensure user experience.

::::ul
:::li Upgrade Git Bash
Using newer versions of Git Bash (Bash 5 and above) can effectively improve performance because new features reduce dependency on external commands.
:::
::::

The [theme module](/mod/theme.md) provides oh-my-zsh-like theme functionality, but theme rendering and terminal UI display on Git-Bash may still experience slight lag in resource-limited hardware environments.

Although WSL2 provides a better running environment and Windows resource interoperability, providing direct running solutions for native systems remains crucial. Continuous improvements will be made to provide a smoother experience for Git Bash users.
