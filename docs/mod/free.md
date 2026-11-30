---
url: /mod/free.md
---
# x free

Show memory overview + top 10 memory consumers (smart grouping by default). Linux uses PSS to avoid double-counting shared memory; macOS uses footprint for accurate memory usage


::: tip 【Linux Memory Model】
Basic equation:

  total = used + free + buff/cache



Column meanings:

  total     : Total physical memory

  used      : Used memory (= total - free - buff/cache)

  free      : Completely free memory

  shared    : tmpfs/shm shared memory (subset of buff/cache, usually not reclaimable)

  buff/cache: File cache pages (reclaimable, but shared portion is usually not reclaimable)

  available : Estimated available memory (≈ free + reclaimable cache, calculated by kernel)
:::

::: tip 【macOS Memory Model】
Detail layer fields:

  hardware   : Hardware reserved (= hw.memsize - hw.memsize_usable)

  wired      : Kernel reserved (= Pages wired down), cannot be swapped/compressed

  compressed : Compressed data (= Pages occupied by compressor)

  app        : Application working set (= Anonymous - purgeable)

  purgeable  : Reclaimable cache (= Pages purgeable)

  cache      : File cache (= File-backed pages)

  available  : Free memory (= Pages free + throttled, no speculative)



Key identity (Detail layer = vm_stat layer):

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【Related Tools】Process-level analysis: x btop, x btm, x ps; Raw data: m mem, vm_stat
:::


## Examples

Display memory usage (human-readable)

```sh
x free
```

Output in CSV format (single line, for processing)

```sh
x free --csv
```

Output in TSV format without header

```sh
x free --tsv --no-header
```

Refresh every 2 seconds

```sh
x free -s 2
```

Refresh every second, 10 times

```sh
x free -s 1 -c 10
```

Show memory overview + top 5 memory processes

```sh
x free --top 5
```

No grouping, show individual processes

```sh
x free --group none
```

Group by process name

```sh
x free --group cmd
```

Show all processes (no limit)

```sh
x free --top all
```

Show only processes matching chrome

```sh
x free --filter chrome
```

Match multiple keywords, show all

```sh
x free --filter "chrome|node" --top all
```

Precise mode, cross-process memory dedup for multi-process groups (macOS, slower but accurate)

```sh
x free --precise
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x free run](/mod/free/run.md) | Display memory usage |
| [x free top](/mod/free/top.md) | Show top memory-consuming processes (equivalent to --top) |
