---
url: /mod/sysctl/cookbook-1.md
---

# x sysctl | Enhanced Kernel Parameter Viewer

`sysctl` is the command for viewing and modifying kernel parameters, but the native command output is verbose and hard to read. **x sysctl** provides a more intuitive interactive interface, making kernel parameter inspection simple and efficient.

## Quick Start

### Interactive Browsing (Default)

```bash
x sysctl
```

Launches an interactive TUI interface in the terminal:
- Navigate with keyboard arrow keys
- Real-time display of parameter names and current values
- Press `q` to exit

### Search for Specific Parameters

```bash
x sysctl fz
```

Launches fzf interactive search:
- Type keywords to filter in real-time (e.g., `vm` for VM-related parameters)
- Supports fuzzy matching
- Press Enter to view selected parameter details

### Script Processing (TSV Format)

```bash
x sysctl --tsv
```

Output in TSV format, suitable for scripting:
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## Common Scenarios

### View Memory-Related Parameters

```bash
x sysctl fz
# Then type: memsize
```

Quickly find memory-related parameters like `hw.memsize`, `hw.memsize_usable`.

### Check System Version Info

```bash
x sysctl | grep kern.osrelease
```

### Export All Parameters to File

```bash
x sysctl --tsv > sysctl_all.txt
```

## Output Format Comparison

| Format | Command | Use Case |
|--------|---------|----------|
| **TUI** | `x sysctl` | Interactive browsing |
| **TSV** | `x sysctl --tsv` | Script processing |
| **CSV** | `x sysctl --csv` | Spreadsheet import |
| **Raw** | `x sysctl --raw` | Raw format |

## Comparison with Native sysctl

| Feature | Native sysctl | x sysctl |
|---------|---------------|----------|
| Interactive browsing | ❌ | ✅ TUI interface |
| Fuzzy search | ❌ | ✅ fzf support |
| Structured output | ❌ | ✅ TSV/CSV |
| View all parameters | `sysctl -a` | `x sysctl --tsv` |

## Notes

- **Read-only mode**: x sysctl is mainly for viewing parameters; modifying still requires native `sysctl`
- **Permissions**: Some sensitive parameters require root privileges to view
- **macOS vs Linux**: Parameter names differ, x sysctl adapts automatically
