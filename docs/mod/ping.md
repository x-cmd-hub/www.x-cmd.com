---
url: /mod/ping.md
---
# x ping

Ping network connectivity testing tool to test if a host is reachable.

Supports multiple visualization output modes including heatmap, bar chart, etc.

## Examples

Example: Ping bing.com by default

```sh
x ping
```

Example: Ping bing.com

```sh
x ping bing.com
```

Example: Send 4 ping packets to 8.8.8.8

```sh
x ping -c 4 8.8.8.8
```

Example: Show ping results as heatmap

```sh
x ping --heatmap 8.8.8.8
```

Example: Show ping results as bar chart

```sh
x ping --bar bing.com
```

Example: Process ping output and display as heatmap

```sh
ping bing.com | x ping vis --heatmap
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ping --run](/mod/ping/--run.md) | Run the ping command and display the results graphically |
| [x ping vis](/mod/ping/vis.md) | Visualize the results of the inputted ping command |
| [x ping --](/mod/ping/--.md) | Run the ping command directly |
