---
url: /mod/route/cookbook-1.md
---

# x route - View Routing Table

The `x route` command is used to view system routing table information. It provides multiple output formats, allowing users to choose the appropriate display method as needed.

## Quick Start

The simplest usage is to run the `x route` command directly:

```bash
x route
```

This will display routing table information in the default format (usually table format).

## Output Format Options

The `x route` command supports multiple output formats, which can be specified through the following options:

::::ul
:::li `-c` or `--csv`
Output routing table in CSV (Comma Separated Values) format. CSV format is convenient for importing into spreadsheet software for processing and analysis
```bash
x route --csv
```
:::

:::li `-t` or `--tsv`
Output routing table in TSV (Tab Separated Values) format. TSV format is similar to CSV but uses tabs as separators
```bash
x route --tsv
```
:::

:::li `-r` or `--raw`
Output routing table in raw data format. This displays the raw data structure of routing table information, suitable for programming processing
```bash
x route --raw
```
:::
::::

## Examples

Here are some examples of `x route` commands and their outputs:

**Default Output (Table Format):**

```bash
x route
```

**(Sample Output)**

```
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
10.0.0.0        10.0.0.1        255.255.0.0     UG    100    0   0   eth1
```

**CSV Output:**

```bash
x route --csv
```

**(Sample Output)**

```csv
Destination,Gateway,Genmask,Flags,Metric,Ref,Use,Iface
0.0.0.0,192.168.1.1,0.0.0.0,UG,0,0,0,eth0
192.168.1.0,0.0.0.0,255.255.255.0,U,0,0,0,eth0
10.0.0.0,10.0.0.1,255.255.0.0,UG,100,0,0,eth1
```

**Raw Data Output:**

```bash
x route --raw
```

**(Sample Output - specific format depends on underlying implementation, shown here for example only)**

```json
[
  {"Destination": "0.0.0.0", "Gateway": "192.168.1.1", ...},
  {"Destination": "192.168.1.0", "Gateway": "0.0.0.0", ...},
  ...
]
```

## Notes

::: tip
- This command depends on the routing table information acquisition interface provided by the operating system.
- The specific content of output formats may vary by operating system.
:::
