---
url: /mod/free/cookbook-4.md
---

# macOS Memory Analysis Toolkit | Complete Toolchain from System to Process

While `x free` provides a clear system-level memory overview, x-cmd offers a suite of professional tools for deeper, more detailed analysis. This article guides you through selecting the right tool for your needs, from system-level to process-level analysis.

## Tool Positioning Matrix

| Tool | Positioning | Best For | Interactive |
|------|-------------|----------|-------------|
| **x free** | System overview | Quick understanding of overall memory status | No |
| **x btop** | Single process details | Examining specific process memory usage | Yes |
| **x btm** | Process tree stats | Viewing merged parent-child process memory | Yes |
| **x ps** | Quick query | Command-line quick process memory check | No |
| **m mem** | Low-level raw | Viewing all vm_statistics64 counters | No |

## x free: System Overview First Choice

Already covered in detail, its features include:
- Dual-layer architecture (Detail + vm_stat) helps understand memory allocation
- Color coding for instant identification of reclaimable vs non-reclaimable memory
- Ideal as the **first step** in analysis

```bash
# Quick check
x free

# CSV output for scripting
x free --csv

# Continuous monitoring
x free -s 2
```

## x btop: Process-Level Analysis Powerhouse

`x btop` is the most comprehensive resource monitor, especially useful for **identifying which specific process is consuming memory**.

### Quick Launch (Process-Focused View)

```bash
x btop -p 1
```

The `-p 1` parameter launches directly into process-focused view, showing:
- RSS (Resident Set Size) for each process
- VMS (Virtual Memory Size) for each process
- Real-time memory trend graphs

### Core Operations

| Shortcut | Function | Memory Analysis Scenario |
|----------|----------|--------------------------|
| `m` | Sort by memory | Quickly find memory hogs |
| `/` | Search filter | Type 'chrome' to view Chrome processes |
| `p` | Next preset | Switch view layout |
| `Shift+p` | Previous preset | Switch view layout |
| `?` | Help panel | View all shortcuts |
| `q` | Quit | |

### 4 Preset Views

```bash
x btop -p 0  # Default: balanced display of all resources
x btop -p 1  # Process-focused: largest area for process list (recommended for memory analysis)
x btop -p 2  # CPU-focused: largest area for CPU graphs
x btop -p 3  # Network-focused: largest area for network traffic
```

## x btm: Process Tree Merged Statistics

`x btm` is similar to `x btop` but provides a **process tree view**, ideal for analyzing **parent-child process relationships**.

### Core Feature: Tree Mode

Press `t` to toggle Tree Mode, displaying processes in parent-child hierarchy:

```
chrome (parent)
├── chrome Helper (GPU)      234 MiB
├── chrome Helper (Renderer) 189 MiB
├── chrome Helper (Renderer) 156 MiB
├── chrome Helper (Plugin)    89 MiB
└── ...
```

**Value**: See Chrome's **total memory consumption** including all child processes, rather than scattered individual processes.

### Use Cases

- Analyze total browser (Chrome/Safari) memory consumption
- Analyze IDE (VS Code) and its plugin processes total memory
- Analyze microservice architecture related process group memory

## x ps: Lightweight Quick Query

When you don't want to launch an interactive interface and just want a **quick command-line glance** at process memory:

```bash
# Display Top 10 processes sorted by memory
x ps -m | head -10

# View specific process
x ps -p chrome

# Concise format
x ps --no-header -o pid,comm,rss
```

**Features**:
- Instant startup (no UI initialization)
- Suitable for calling in scripts
- Combine with `watch` for simple monitoring: `watch -n 2 'x ps -m | head -5'`

## m mem: Low-Level Data Expert

`m mem` displays all fields of the **vm_statistics64** structure, the lowest-level raw data.

```bash
m mem
```

Sample output:
```
Size Per Page                 :       16384 (       16.000 KB )
Pages free                    :      131234 (        2.001 GB )
Pages active                  :      599703 (        9.145 GB )
Pages inactive                :      595135 (        9.078 GB )
Pages speculative             :         254 (        3.969 MB )
...
```

**Use Cases**:
- Raw data reference when debugging memory issues
- Verifying `x free` calculation logic
- Obtaining precise page-level statistics

**Note**: Output is raw numbers, requires manual interpretation and calculation.

## Tool Combination Workflow

### Scenario 1: Discovering Memory Shortage

```bash
# 1. Check system overview first (confirm memory is actually tight)
x free

# 2. Find memory-heavy processes
x btop -p 1
# Press 'm' to sort, see who's consuming

# 3. If multi-process app like browser, use btm for total consumption
x btm
# Press 't' to enter tree mode
```

### Scenario 2: Script Automation

```bash
# Get system memory status (CSV format for scripting)
x free --csv --no-header

# Get process memory (Top 5)
x ps -m | head -5
```

### Scenario 3: Deep Debugging

```bash
# View multiple data sources simultaneously
x free &      # Terminal 1: Overview
x btop -p 1   # Terminal 2: Process details
m mem         # Terminal 3: Raw data reference
```

## Selection Guide

| Your Need | Recommended Tool | Reason |
|-----------|------------------|--------|
| Quick check if memory is sufficient | `x free` | Most concise, high information density |
| Find which process uses memory | `x btop -p 1` | Sort by memory most intuitive |
| View Chrome/VS Code total memory | `x btm` | Tree mode merged statistics |
| Script memory data extraction | `x free --csv` / `x ps` | Non-interactive, stable output format |
| Debug memory issues | `m mem` | Lowest-level raw data |

## Summary

x-cmd provides a **layered progressive** memory analysis toolchain:

1. **x free** - Answers "where did memory go" at system level
2. **x btop/x btm** - Answers "who is using memory" at process level
3. **x ps** - Quick lightweight query
4. **m mem** - Raw data expert mode

Choose the right tool for your scenario to efficiently locate and resolve memory issues.
