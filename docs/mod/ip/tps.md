---
url: /mod/ip/tps.md
---
# x ip tps

Discover port using tcp request in parallel

## Examples

Scan localhost for open ports in the range of 1-10000, equivalent to 'x ip tps'

```sh
x ip tps
```

Scan localhost for open ports in the range of 1-65535, equivalent to 'x ip tps'

```sh
x ip tps -a
```

Scan bing.com for open ports in the range of 1-10000

```sh
x ip tps bing.com
```

Scan localhost for open ports in the range of 10000-20000

```sh
x ip tps 127.0.0.1 10000-20000
```

Scan the local host for odd open ports in the range of 1-10000, open ports in the range of 30000-40000, and the port 55555.

```sh
x ip tps 127.0.0.1 1-10000:2 30000-40000 55555
```

## Usage

```sh
x ip tps|tcp-portscan [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-a` | Scan all ports (1-65535) |
| `-c` | max concurrency, default is 10000; this is just the max concurrency, the actual concurrency will increase according to network conditions |
| `-t`, `--timeout` | timeout, default is 0.5s for non-internal network addresses, and 0.1s for internal network addresses |
| `-r`, `--retry` | retry times, default is 0 times |
