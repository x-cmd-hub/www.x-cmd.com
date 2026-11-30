---
url: /mod/dns/set.md
---
# x dns set

Set DNS servers (system-wide by default; per-target if a target is given)


::: tip Without target: system-wide.
macOS -&gt; scutil; Windows -&gt; every physical adapter;

  Linux -&gt; 3-tier fallback: NetworkManager -&gt; systemd-resolved -&gt; /etc/resolv.conf.

With target: per-target.

  macOS -&gt; networksetup; Linux -&gt; nmcli;

  Windows -&gt; Set-DnsClientServerAddress.

IPv4 / IPv6 auto-detected. Requires root (sudo).
:::


## Usage

```sh
x dns set [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--file` | Write directly to /etc/resolv.conf (Linux only; bypasses NetworkManager) |
| `--dry-run` | Print commands that would run, do not execute |
| `--no-ipv4` | Skip IPv4 servers |
| `--no-ipv6` | Skip IPv6 servers |
