---
url: /mod/dns.md
---
# x dns

DNS (Domain Name System) configuration management utilities.

View current DNS settings, list available DNS servers,

and refresh DNS cache on the system.

## Examples

Example: Show current DNS configuration

```sh
x dns
```

Example: View detailed current DNS settings

```sh
x dns current
```

Example: List all available DNS servers

```sh
x dns ls
```

Example: List DNS servers in JSON format

```sh
x dns ls --json
```

Example: Pipe the list (auto-falls back to TSV when stdout is not a TTY)

```sh
x dns ls | cat
```

Example: Refresh DNS cache on the system

```sh
x dns refresh
```

Example: Reload DNS configuration (re-read config without changing it)

```sh
x dns reload
```

Example: Set system-wide DNS (default behavior; scutil / all interfaces / Linux 3-tier fallback)

```sh
x dns set 8.8.8.8 1.1.1.1
```

Example: Set DNS for a specific service / connection / interface

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

Example: Write directly to /etc/resolv.conf (Linux only; containers, chroots)

```sh
x dns set --file 8.8.8.8
```

Example: Preview the commands without executing them

```sh
x dns set --dry-run 8.8.8.8
```

Example: Revert system-wide DNS to DHCP

```sh
x dns reset
```

Example: Revert a specific service / connection / interface to DHCP

```sh
x dns reset Wi-Fi
```

Example: Save current DNS state as 'home-router'

```sh
x dns backup home-router
```

Example: Restore DNS from the 'home-router' backup

```sh
x dns restore home-router
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dns current](/mod/dns/current.md) | View the current DNS configuration information |
| [x dns ls](/mod/dns/ls.md) | List available DNS server addresses |
| [x dns refresh](/mod/dns/refresh.md) | Flush the DNS response cache |
| [x dns reload](/mod/dns/reload.md) | Reload the DNS configuration (make the service re-read config) |
| [x dns set](/mod/dns/set.md) | Set DNS servers (system-wide by default; per-target if a target is given) |
| [x dns reset](/mod/dns/reset.md) | Revert DNS to automatic / DHCP defaults (system-wide; per-target if a target is given) |
| [x dns backup](/mod/dns/backup.md) | Save current DNS state to a named backup |
| [x dns restore](/mod/dns/restore.md) | Restore DNS from a previous backup |
