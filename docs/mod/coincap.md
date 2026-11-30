---
url: /mod/coincap.md
---
# x coincap

CoinCap is a platform that provides real-time pricing for over 1,000 cryptocurrencies.

Powered by the CoinCap API, this module brings CoinCap's extensive data sources directly to the terminal.

It offers users an immersive interactive experience (TUI) and flexible data querying capabilities, with support for JSON/CSV output to facilitate script development and automated analysis.


::: tip
Get CoinCap apikey: https://pro.coincap.io/dashboard
:::


## Examples

Example: Fetch real-time crypto market data from CoinCap

```sh
x coincap
```

Example: View real-time data in interactive app

```sh
x coincap --app
```

Example: Output market data in JSON format

```sh
x coincap --json
```

Example: Output market data in CSV format

```sh
x coincap --csv
```

Example: Initialize API config interactively

```sh
x coincap init
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x coincap init](/mod/coincap/init.md) | Initialize the configuration using interactive mode |
| [x coincap --cfg](/mod/coincap/--cfg.md) | Manage config item like apikey, etc |
| [x coincap --cur](/mod/coincap/--cur.md) | current session default value management |
