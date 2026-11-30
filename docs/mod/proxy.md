---
url: /mod/proxy.md
---
# x proxy

Setting proxy

## Examples

Set all proxy related environment variables to 127.0.0.1:7070

```sh
x proxy set 127.0.0.1:7070
```

Unset all proxy in the shell environment

```sh
x proxy unset
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x proxy set](/mod/proxy/set.md) | Set the proxy in the shell environment, if no parameter is given, the current settings will be displayed (such as http_proxy, https_proxy) |
| [x proxy unset](/mod/proxy/unset.md) | Unset all proxy in the shell environment |
| [x proxy ls](/mod/proxy/ls.md) | Show all proxy related environment variables |
