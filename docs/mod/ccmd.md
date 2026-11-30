---
url: /mod/ccmd.md
---
# x ccmd

Cache command execution results to avoid re-running time-consuming commands.

Supports cache expiration time (n[smhdw] format), automatic cache invalidation and updates.

Ideal for caching slow operations like curl, complex queries, etc.


::: tip **Default execution**: `x ccmd -- <command>` directly caches command output
**Time units**: s(second), m(minute), h(hour), d(day), w(week) - default 1d

**Example**: `x ccmd 1h -- curl https://api.example.com/data`



**Note**: The -- separator is required when using exec subcommand
:::


## Examples

Example: cache ls command result (default 1 day)

```sh
x ccmd -- ls -la
```

Example: cache HTTP request for 1 hour

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

Example: cache IP geo query for 30 minutes

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

Example: view cache path for curl command

```sh
x ccmd which curl
```

Example: clear cache for curl command

```sh
x ccmd invalidate curl
```

Example: clear all caches

```sh
x ccmd clear
```

Example: use custom cache directory

```sh
x ccmd setup /tmp/my-cache
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ccmd which](/mod/ccmd/which.md) | View cache file path for specified command |
| [x ccmd clear](/mod/ccmd/clear.md) | Clear all cache files |
| [x ccmd invalidate](/mod/ccmd/invalidate.md) | Invalidate specified command's cache, will regenerate on next run |
| [x ccmd setup](/mod/ccmd/setup.md) | Set custom cache directory (default uses system temp directory) |
| [x ccmd teardown](/mod/ccmd/teardown.md) | Clean up and remove custom cache directory setting |
| [x ccmd exec](/mod/ccmd/exec.md) | Execute command and cache result (default subcommand) |
| [x ccmd v1](/mod/ccmd/v1.md) | v1 API interface (internal use) |
| [x ccmd _x_cmd_advise_json](/mod/ccmd/_x_cmd_advise_json.md) | Generate advise JSON (internal use) |
