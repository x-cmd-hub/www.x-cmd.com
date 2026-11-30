---
url: /mod/btop.md
---
# x btop

btop (https://github.com/aristocratos/btop) is a resource monitor that shows

usage and stats for processor, memory, disks, network and processes.

This module prioritizes using the local btop command. If it's not available,

it will download and run via pixi (Linux/macOS) without installation,

ensuring no impact on your environment. For Windows, it installs via scoop.



Key features for memory analysis:
- Preset 1: Process-focused view with detailed memory per process
- Interactive filtering: Filter processes by name or PID
- Sort by memory: Press 'm' to sort processes by memory usage
- Shortcut keys: 'p' / 'Shift+p' to cycle through 4 preset views
- Help panel: Press '?' for full keyboard shortcuts


::: tip 【btop Preset View Quick Switch】
btop provides 4 preset views, switchable via:


1. Launch with preset: x btop -p &lt;num&gt;

   -p 0: Default view (all resources)

   -p 1: Process-focused view (best for memory analysis)

   -p 2: CPU-focused view

   -p 3: Network-focused view


2. Runtime switching:
   - Press 'p': Next preset
   - Press 'Shift+p': Previous preset



【Memory Analysis Best Practices】


1. Launch with: x btop -p 1 (process-focused view)
2. Press 'm' to sort by memory usage
3. Filter by process name (e.g., 'chrome')
4. Press '?' for more shortcuts



Common shortcuts:

  m     - Sort by memory

  c     - Sort by CPU

  n     - Sort by process name

  /     - Search filter

  f     - Freeze updates

  ?     - Help panel

  q     - Quit
:::


## Examples

Launch btop to view real-time system resources

```sh
x btop
```

Launch with process-focused view (best for memory analysis)

```sh
x btop -p 1
```

Show btop help

```sh
x btop -- -h
```

Launch with CPU-focused preset

```sh
x btop -- --preset 2
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x btop --](/mod/btop/--.md) | Run the 'btop' command directly |
