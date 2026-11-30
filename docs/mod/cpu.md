---
url: /mod/cpu.md
---
# x cpu

CPU tool with three modes:
- "x cpu" (default = sum): static info + real-time load, all in one view
- "x cpu info": static hardware info only (model, cache, ARM features, etc.)
- "x cpu stat": real-time CPU load only (overall + per-core usage)

Also supports endianness detection. Cross-platform with unified output.


::: tip
On Apple Silicon Macs (e.g. M1/M2/M3), the first 2 cores (cpu0, cpu1) are efficiency cores (E-cores), while the remaining 8 are performance cores (P-cores). Run `x cpu` or `x cpu stat` to see per-core real-time load and core type.
:::


## Examples

Example: Display full CPU overview (info + stat)

```sh
x cpu
```

Example: Show static CPU hardware info only

```sh
x cpu info
```

Example: Show basic CPU info

```sh
x cpu info --simple
```

Example: Show real-time CPU load only

```sh
x cpu stat
```

Example: Detect system endianness

```sh
x cpu endianness
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cpu sum](/mod/cpu/sum.md) | First shows all static hardware fields, then appends real-time CPU load stats (same as running bare "x cpu") |
| [x cpu info](/mod/cpu/info.md) | Show static CPU hardware information only — no load stats. |
| [x cpu stat](/mod/cpu/stat.md) | Show real-time CPU load statistics only — no hardware info. |
| [x cpu endianness](/mod/cpu/endianness.md) | Detect system endianness (l for little, b for big) |
