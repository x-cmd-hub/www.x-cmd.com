---
url: /mod/tping.md
---
# x tping

This module leverages the TCP protocol and utilizes curl to establish a straightforward, plain-text TCP connection from your local machine to the target host and port.


::: tip To address the issue where versions of curl prior to v8.4 and curl.exe on Windows require manual disconnection of the TCP connectionwhen retrieving data from the target host,
use 'x cosmo curl' to invoke cosmo's curl binary.

For information about cosmo, use 'x cosmo -h'
:::


## Examples

Output the results of ping using the default mode (verbose mode, port 80)

```sh
x tping bing.com
```

Show the ping results as a heatmap

```sh
x tping --heatmap bing.com
```

Show the ping results as a bar graph

```sh
x tping --bar bing.com:80
```

Ping 10 times then stop (limit number of pings)

```sh
x tping -n 10 bing.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tping run](/mod/tping/run.md) | Send a TCP connection |
