---
url: /mod/coin.md
---
# x coin

View the top 100 cryptocurrencies by market cap from the CoinPaprika public API


::: tip Market data is sourced from the CoinPaprika public API (no API key required).
Results are cached for 60s to stay well within the free-tier rate limit.
:::


## Examples

Example: View top 100 cryptocurrencies by market cap

```sh
x coin
```

Example: View market data in interactive app

```sh
x coin --app
```

Example: Output market data in CSV format

```sh
x coin --csv
```

Example: Output market data in JSON format

```sh
x coin --json
```
## Introduction



The coin module is a CoinCap CLI module encapsulated using Shell and AWK based on the CoinCap API by the x-cmd team. It aims to obtain real-time information from the CoinCap platform in a lightweight and efficient manner.



## Main Features
- As a module of x-cmd, the coin module provides complete out-of-the-box functionality and friendly command-line completion.
- The coin module follows the design philosophy of the x-cmd CLI in its command design, thus maintaining consistency with other x-cmd CLIs.
- Uses x-cmd's TUI system to provide a consistent and easy-to-use command-line interface.
- Combined with the jo module of x-cmd, the returned information is filtered and integrated, and then converted into a more readable presentation method to improve user experience.

## Usage

```sh
x coin
```