---
url: /mod/coin/cookbook-1.md
---

# x coin - CoinCap Platform Information Viewer

The `x coin` module is a powerful command-line tool for conveniently accessing and viewing cryptocurrency information from the CoinCap platform. Without tedious web operations, you can get the data you need with simple commands.

::: tip
Due to the unavailability of the dependent Public API, the coin module is currently unavailable. We are looking for alternative solutions, please stay tuned
:::

## Quick Start

After installing `x-cmd`, you can directly use the `x coin` command. This module provides multiple ways to view CoinCap platform information: interactive application, CSV format, and JSON format.

### Interactive Application (`--app`)

Want to view data more intuitively? Use the `--app` parameter to launch the interactive application:

```bash
x coin --app
```

This application provides a friendly interface for you to easily browse real-time information of various cryptocurrencies.


### CSV Format (`--csv`)

If you need to import data into spreadsheets or other data analysis tools, you can use the `--csv` parameter to export data in CSV format:

```bash
x coin --csv > coin_data.csv
```

This saves CoinCap platform cryptocurrency information to the `coin_data.csv` file.


### JSON Format (`--json`)

If you prefer JSON format data, you can use the `--json` parameter:

```bash
x coin --json
```

This outputs CoinCap platform cryptocurrency information in JSON format, convenient for programmatic processing.


## Advanced Usage (May Be Supported in Future)

Future versions may add more advanced features, such as:

:::: ul
::: li **Filtering and sorting**
Narrow or order rows by metrics such as market cap or price.
:::
::: li **Custom fields**
Choose which columns to print so the table stays compact.
:::
::: li **Refresh cadence**
Let heavy users tune how often quotes refresh.
:::
::::

## Error Handling and Prompts

The `x coin` module strives to handle various error situations and provides friendly prompt messages. For example, network connection failures or API request errors will have corresponding prompts.


## More Information

Please visit our homepage for more information: [https://x-cmd.com](https://x-cmd.com)


Hope this brief introduction helps you quickly get started with the `x coin` module. If you have any questions or suggestions, please feel free to contact us.
