---
url: /start/airgap.md
---

# Air-Gap Installation

To install x-cmd without internet access, you have two options:

- **Option 1**: SSH one-click deployment (x-cmd installed on external machine)
- **Option 2**: Manual installation package (x-cmd not installed on external machine)

## Option 1: SSH One-Click Deployment

If you're already using x-cmd, this is the quickest method.

::::ol
:::li Run the deployment command
Push from external machine to internal target:

```bash
x ssh setup user@hostname
```

This automatically: packages x-cmd code → uploads via SSH/SCP → runs install → configures startup.
:::

:::li Verify installation
SSH into target machine and check:

```bash
ssh user@hostname
x version
```
:::
::::

:::tip Prerequisites
- External machine has x-cmd installed
- Can SSH into target machine
- Only code is transferred, **not** custom configurations
:::

## Option 2: Manual Installation Package

If you don't have x-cmd yet, or can't SSH into internal machines, use the installation package.

::::ol
:::li Download, transfer and install
Download on external machine, transfer to internal and install:

```bash
# 1. Download on external machine
curl --fail -L https://raw.githubusercontent.com/x-cmd/release/main/dist/latest.tgz > latest.tgz

# 2. Copy latest.tgz to internal machine, then extract and install
mkdir -p ./tmp/latest
tar -zxf latest.tgz -C ./tmp/latest/
./tmp/latest/mod/boot/lib/setup-x-cmd.sh
```
:::

:::li Verify installation
Reload shell config:

```bash
source ~/.bashrc
x version
```
:::
::::

## Comparison

| Aspect | Option 1: SSH Deployment | Option 2: Manual Package |
|--------|-------------------------|--------------------------|
| Prerequisite | External machine **has** x-cmd | External machine **does not need** x-cmd |
| Network | Requires SSH | Completely offline |
| Steps | One command | Download → Transfer → Extract → Install |
| Use case | Internal machines accessible via SSH | Fully air-gapped environments |

## Available Features After Installation

The following features work fully offline:

::::ul
:::li Shell Experience
[theme](/mod/theme.md) customization, smart Tab completion, syntax highlighting, enhanced history, quick directory jump
:::

:::li File & System Tools
Enhanced file listing ([ls](/mod/ls.md)), path operations ([path](/mod/path.md)), process viewing ([ps](/mod/ps.md)), disk usage ([df](/mod/df.md))
:::

:::li Development Tools
Git enhancement ([git](/mod/git.md)), Git config ([gitconfig](/mod/gitconfig.md)), Git hooks ([githook](/mod/githook.md)), Docker shortcuts ([docker](/mod/docker.md))
:::

:::li AI & Local LLM
Local LLM framework support ([llmf](/mod/llmf.md)) — call locally deployed open-source models
:::
::::

:::warning Limited Features
These require internet access:
- Package installation ([env](/mod/env.md), [install](/mod/install.md))
:::

## Further Reading

- [Module Get Started](/mod/get-started.md) — Learn about x-cmd modules
- [Theme Module](/mod/theme.md) — Configure terminal appearance
- [LLMF Module](/mod/llmf.md) — Local LLM framework support
