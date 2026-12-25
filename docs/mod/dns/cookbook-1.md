---
url: /mod/dns/cookbook-1.md
---

# x dns - Domain Name System (DNS) Manager

The `x dns` module provides a set of convenient command-line tools for managing your Domain Name System (DNS) configuration. You can quickly view current DNS configuration, list available DNS addresses, and refresh DNS cache through simple commands.

## View Current DNS Configuration

Use the `x dns` or `x dns current` command to quickly view your system's current DNS configuration:

```bash
x dns
```

Or

```bash
x dns current
```

This command displays information such as the DNS server addresses currently in use by your system.


## List Available DNS Addresses

Use the `x dns ls` command to list all available DNS addresses in the system:

```bash
x dns ls
```

This command displays results in table format by default. You can use the following parameters to output results in different formats:

:::::ul
::::li `--json`: Output results in JSON format.
::::
::::li `--yml`: Output results in YAML format.
::::
::::li `--csv`: Output results in CSV format.

For example, to output results in JSON format:

```bash
x dns ls --json
```

::: tip
Using the `--json` parameter makes it convenient to process results in scripts.
:::
::::
:::::

## Refresh DNS Cache

Use the `x dns refresh` command to refresh the system DNS cache:

```bash
x dns refresh
```

This operation ensures your system uses the latest DNS records.


## Set DNS Configuration (TODO)

The `x dns set` command is currently under development. Future versions will support the functionality to set DNS configuration.


## More Information

Please visit our homepage for more information: [https://x-cmd.com](https://x-cmd.com)


## Examples

Here are some `x dns` command examples and their output (output may vary by system):

**(Assuming the system currently uses 8.8.8.8 and 8.8.4.4 as DNS servers)**

**`x dns` or `x dns current`:**

```
Current DNS Servers:
  8.8.8.8
  8.8.4.4
```

**`x dns ls:`**

```
+-----------------+-----------------+
| Name            | Address          |
+-----------------+-----------------+
| Google Public DNS | 8.8.8.8         |
| Google Public DNS | 8.8.4.4         |
| ...             | ...              |
+-----------------+-----------------+
```

**`x dns ls --json`:**

```json
[
  {
    "Name": "Google Public DNS",
    "Address": "8.8.8.8"
  },
  {
    "Name": "Google Public DNS",
    "Address": "8.8.4.4"
  },
  // ...
]
```


**(Note: The example outputs above are for reference only. Actual output may vary depending on your system configuration.)**
