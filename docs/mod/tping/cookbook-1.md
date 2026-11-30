---
url: /mod/tping/cookbook-1.md
---

# x tping - TCP Port Ping Testing with Visual Output, No Installation Required

The `ping` command uses the ICMP protocol and cannot directly test TCP ports. That's where `x tping` comes in.

`x tping` provides a simple solution for testing TCP port connectivity and latency on remote hosts, with three visualization modes: heatmap, bar chart, and detailed view.

## Heatmap Mode Output

This mode generates a heatmap based on latency time. Lighter colors indicate lower latency, while darker colors indicate higher latency (XXX indicates pending requests).

Run the following command to quickly test connectivity to port 80 on `bing.com` and display results as a heatmap:

```sh
x tping -m bing.com
```

![x tping -m](/image/mod/tping.1_m.webp)

::: tip
In addition to the heatmap, the output includes the target host's IP address, number of connection attempts, average connection time, and other statistics
:::

## Detailed Mode Output

For more detailed list data, use the detailed mode to output ping results.

```sh
x tping bing.com
```

![x tping](/image/mod/tping.1.webp)

This command outputs ping results for port 80 on `bing.com` in list format.

Besides the default port 80, you can specify a different port by adding `:` followed by the port number after the target host. For example:

```sh
x tping bing.com:443
```

## Bar Chart Mode Output

Bar chart mode uses bar height and color to represent latency time. Lower latency produces taller, lighter-colored bars, while higher latency produces shorter, darker bars (X indicates pending requests).

```sh
x tping -b bing.com
```

![x tping -b](/image/mod/tping.1_b.webp)

::: info
x tping supports three visualization output modes: heatmap, bar chart, and detailed view
:::

---
[More] To learn more about the tping module, visit x-cmd.com/mod/tping
