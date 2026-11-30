---
url: /mod/gddy.md
---
# x gddy

Managing the Godaddy website via terminal commands


::: tip Get godaddy api key and secret key: https://developer.godaddy.com/keys
- Interactive env use `x gddy init` to initialize configuration. The configure will be saved locally.
- Run command `x gddy --cfg key=<key> secret=<secret>` to add access token.
- - Set the key and secret for the production environment
- x gddy &lt;subcmd&gt;, if subcmd is not a valid subcmd, subcmd will be regarded as a domain name, and then x will look up whether subcmd is available
:::


## Examples

List all domains under current account

```sh
x gddy domain ls
```

Check if the domain google.com is available for purchase

```sh
x gddy search google.com
```

Add a DNS record named "hjj" with data "114.34.18.48" to the specified domain x-net.org

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

Remove the DNS record named "hjj" from the specified domain x-net.org

```sh
x gddy domain record rm --name hjj  x-net.org
```

Remove the DNS record named "hjj" from the specified domain x-net.org

```sh
x gddy domain info x-net.org
```
## Introduction

The gddy module is an encapsulation of the Godaddy API by X-CMD, implemented using posix shell, awk, and curl.



## Overview of Features

The gddy module primarily provides commonly used functions for domain information retrieval and management of domain DNS records, including adding, deleting, and modifying DNS settings.

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gddy domain](/mod/gddy/domain.md) | Management domain |
| [x gddy search](/mod/gddy/search.md) | Determine whether or not the specified domain is available(At least 20 domain are required under the account to use this API) |
| [x gddy init](/mod/gddy/init.md) | Initialize configuration |
| [x gddy --cfg](/mod/gddy/--cfg.md) | manage configuration for godaddy |
