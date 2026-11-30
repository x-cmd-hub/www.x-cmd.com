---
url: /mod/gpu.md
---
# x gpu

GPU tool with three modes (sum/info/stat), cross-platform with unified output format


::: tip
Want a full snapshot? `x gpu` combines info (hardware capabilities) and stat (live load)
:::

::: tip
Scraping stats in a script? `x gpu stat` prints only live utilization/memory, pipe-friendly
:::

::: tip
Need Metal capability, display, refresh rate? `x gpu info` skips utilization
:::

::: tip
On macOS info is cached 1 day by default; add `--fresh` to rerun system_profiler/ioreg
:::

::: tip
Want just the basics? `x gpu info --simple` skips Metal API and IOKit extra fields
:::


## Examples

Example: Display full GPU overview (info + stat)

```sh
x gpu
```

Example: Show static GPU hardware info only

```sh
x gpu info
```

Example: Show basic GPU info

```sh
x gpu info --simple
```

Example: Force cache refresh, re-fetch GPU info

```sh
x gpu info --fresh
```

Example: Show real-time GPU utilization only

```sh
x gpu stat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gpu sum](/mod/gpu/sum.md) | Combines "x gpu info" and "x gpu stat" into a single output (same as running bare "x gpu") |
| [x gpu info](/mod/gpu/info.md) | Show static GPU hardware information only — no utilization stats |
| [x gpu stat](/mod/gpu/stat.md) | Show real-time GPU utilization and memory usage only — no hardware info |
