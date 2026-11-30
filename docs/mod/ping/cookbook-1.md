---
url: /mod/ping/cookbook-1.md
---

# x ping - Bring Your Ping Tests to Life!

The `ping` command is the Swiss Army knife of network diagnostics—almost everyone who works with computers has used it. But have you ever felt that its decades-unchanged text output is a bit monotonous and not intuitive enough? `x ping` will inject new vitality into your `ping` tests, giving you a clear picture of network conditions through colorful, visual means.

Imagine upgrading from a black-and-white TV to a color ultra-HD screen—that's the leap in experience `x ping` delivers!

## Basic Strike: Smarter Ping Experience

The most basic usage is as simple as your usual `ping`. `x ping` will intelligently select a default target (if not provided), or you can explicitly specify the target host.

```sh
x ping bing.com
```

![ping_1](/data-image/mod/ping_1.webp)

When you execute this command, `x ping` will start and output results in an enhanced "verbose mode". You'll see each ping reply marked with colors, with response time, TTL, byte count, and other information clearly arranged—much easier to read and analyze than native `ping`.

## Data Visualization: Ping Results at a Glance

The real power of `x ping` lies in its diverse visualization modes. Let's look at two of the most popular modes: heatmap and bar chart.

::::ul
:::li Heatmap Mode (`--heatmap`): Insight into Network Jitter Trends
If you want to quickly understand the stability of your network connection over time, heatmap mode is your best choice.

```sh
x ping --heatmap x-cmd.com
```

![ping_m](/data-image/mod/ping_m.webp)

This command will display the results of `ping x-cmd.com` in heatmap form. Each small square represents a `ping`, with colors representing response times: typically green indicates low latency, while yellow, orange, and red indicate progressively higher latency, and timeouts or errors are displayed prominently (such as in dark colors or special markers).

Through the heatmap, you can not only see each data point but also grasp macro trends in network jitter, periodic issues, or network quality changes during specific time periods.
:::

:::li Bar Chart Mode (`--bar`): Intuitively Feel Latency Fluctuations
Bar chart mode draws a colored bar block for each ping's response time.

```sh
x ping --bar bing.com
```

![ping_b](/data-image/mod/ping_b.webp)

In this mode, each ping packet's response time becomes a vivid color block, typically vertically arranged character blocks (like `▂▃▅▆▇█`). Colors also change based on latency levels. This approach allows you to very intuitively see the latency of each ping, quickly identifying sudden spikes or consistently high latency.
:::
::::

## Embrace Standards: The Magic of the `vis` Subcommand

One of `x ping`'s design philosophies is good integration with existing toolchains. If you're used to using the system-native `ping` command, or have specific native `ping` parameters you need to use, `x ping` can still serve you!

Through the `vis` (visualize) subcommand, you can pipe the output of native `ping` commands to `x ping vis` for visualization processing.

```sh
ping bing.com | x ping vis --heatmap
```

This command will first execute the system-native `ping bing.com`, then pass its standard output in real-time to `x ping vis`. After receiving this raw data, `x ping vis` will parse it and display it in heatmap form.

This means you can completely continue using your familiar native `ping` command parameters (e.g., `ping -c 10 -i 0.2 bing.com`), then pipe the results to `x ping vis`, and specify any visualization mode you like (such as `--bar`, `--verbose`, etc.).

## More Exploration

In addition to the core features mentioned above, `x ping` provides other practical options, such as:

::::ul
:::li `-c <count>`
Specify the number of ping requests to send.
:::

:::li `-w <seconds>`
Specify the timeout for waiting for replies (on different systems, native ping timeout parameters may vary, and `x ping` will try to adapt).
:::

:::li `--raw`
Output in raw data form for further script processing.
:::

:::li `--csv` / `--tsv`
Output in CSV or TSV format for easy import into spreadsheets or other data analysis tools.
:::
::::

::: tip
`x ping` is not just a simple wrapper for the `ping` command—it's a powerful network diagnostic assistant that helps you understand network conditions faster and more accurately through intuitive visualization.
:::

Try `x ping` now and experience smarter, more efficient command-line network diagnostics!
