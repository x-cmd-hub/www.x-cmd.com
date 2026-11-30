---
url: /mod/shodan/cookbook-1.md
---

# x shodan - Shodan Command Line Interface

`x shodan` is a Shodan command-line interface based on `x-cmd`, allowing you to conveniently use the Shodan API to search and analyze network information. It is primarily implemented using posix shell, awk, and curl.

## Initial Configuration and API Key

Before starting to use `x shodan`, you need a Shodan API key. You can obtain your API key from the [Shodan official website](https://account.shodan.io/).

After obtaining the key, you can configure it in two ways:

**Method 1: Interactive Initialization**

Run the `x shodan init` command, and the program will guide you to enter the API key and save it to the local configuration file.

```bash
x shodan init
```

**Method 2: Command Line Configuration**

Use the `--cfg` parameter to directly specify the API key:

```bash
x shodan --cfg key=<your_API_key>
```

You can also use the `--cfg` parameter to configure a proxy:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

View current configuration:

```bash
x shodan --cfg cat
```

## Main Features

`x shodan` provides rich functionality, covering most of the Shodan API features, including but not limited to:

### Search Host Information

Use the `host` command to search for host information. You can specify various search criteria:

```bash
x shodan host <search_keyword>
```

For example, to search for all hosts with port 22 open:

```bash
x shodan host port:22
```

Use the `--|search` command as a shorthand for `x shodan host search`:

```bash
x shodan --|search port:22
```

You can use the `--facet` parameter to specify attributes for which you want to get summary information:

```bash
x shodan --|search --facet country,os port:22
```

List all search facets:

```bash
x shodan --|search facet
```

List all filterable options for searching:

```bash
x shodan --|search filter
```

### Get Current IP Address

Use the `ip` or `myip` command to get the current host's external IP address:

```bash
x shodan ip
```

### Query Internet Database (InternetDB)

Use the `idb` or `internetdb` command to query information for a given IP address from the Shodan Internet database:

```bash
x shodan idb <IP_address>  # e.g.: x shodan idb 8.8.8.8
```

If no IP address is provided, the program will automatically use `x shodan ip` to get the current host's external IP and query it.

### DNS Query

Use the `dns` command to query the IP address corresponding to a domain name:

```bash
x shodan dns res <domain>  # e.g.: x shodan dns res google.com
```

### Use DuckDuckGo to Search Shodan

`x shodan` provides two shortcut commands to use DuckDuckGo to search for information on the Shodan official website:

- `x shodan :|ddgo <keyword>`: Search for related information on the Shodan official website.
- `x shodan ::|ddai <keyword>`: Use DuckDuckGo and the AI module to summarize content related to Shodan software.

### Other Features

`x shodan` also provides many other features, such as:

::::ul
:::li Scan Management (scan)
Create, manage, and view Shodan scan tasks
:::

:::li Network Alert Management (alert)
Create, manage, and view network alerts
:::

:::li Trend Analysis (trend)
View month-by-month analysis of Shodan historical results
:::

:::li CVE Check (cve)
Check if a specific product has vulnerabilities
:::

:::li CPE Query (cpe)
Retrieve CPE 2.3 dictionary based on specified products
:::

:::li Geolocation Information (geo)
Ping or DNS query from different geographic locations
:::

:::li Query Search (query)
Perform advanced search queries
:::

:::li Account Management (account management)
View account status, configure proxies, etc.
:::
::::

## More Information

For more detailed usage methods and examples, please refer to the `x shodan --help` command or visit [x-cmd documentation](https://x-cmd.com/) (to be added).

::: warning
Please note that using the Shodan API requires compliance with its terms of service and policies
:::
