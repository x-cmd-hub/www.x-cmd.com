---
url: /mod/host/cookbook-1.md
---

# x host - Local Host Table Management

The `x host` module is used to manage the mapping relationship between local hostnames and IP addresses, facilitating local domain name resolution and testing. It provides functions to view, add, modify, and delete hostname mappings.

::: warning
Note:
1. All current operations of `x host` are centered around the `/etc/hosts` file; some systems may use other files to take over hostname resolution, in which case the `x host` module may not take effect.
2. Modifying the `/etc/hosts` file affects the entire system and therefore requires sudo permissions.
:::

## View Hostname Mappings

Use the `cat` command to view all current hostname to IP address mappings:

```bash
x host cat
```

Can be abbreviated as

```bash
x host
```

## Get IP Address for Specified Hostname

Use the `get` command to get the IP address mapped to a specified hostname in the local configuration:

```bash
x host get localhost
```

This returns the IP address corresponding to `localhost`. You can replace `localhost` with any hostname you want to query. If the hostname doesn't have a mapping, no result will be returned. The command will prompt you to enter a hostname, and you can use `___x_cmd_host___advise_get_candidate` to get a list of candidate hostnames.

## Edit Hostname Mappings

Use the `ed` command to add, modify, or delete hostname mappings.

### Add or Modify Mappings

Use the `=` symbol to connect hostname and IP address, for example:

```bash
x host ed hub.x-cmd.com=192.168.3.1
```

This adds or modifies the mapping for `hub.x-cmd.com` to point to `192.168.3.1`. If `hub.x-cmd.com` already exists, its IP address will be updated; otherwise, a new mapping will be added.

### Delete Mappings

Use the `-` prefix to delete the mapping for a specified hostname:

```bash
x host ed -hub.x-cmd.com
```

This deletes the mapping for `hub.x-cmd.com`.

## Usage Examples

Here are some `x host` command examples:

::::ul
:::li View all mappings
`x host cat`
:::

:::li Get localhost IP
`x host get localhost`
:::

:::li Add mapping for hub.x-cmd.com
`x host ed hub.x-cmd.com=192.168.3.1`
:::

:::li Delete mapping for hub.x-cmd.com
`x host ed -hub.x-cmd.com`
:::
::::

Through the `x host` module, you can conveniently manage local hostname to IP address mappings, thereby simplifying the configuration of local development and testing environments.
