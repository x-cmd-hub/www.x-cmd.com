---
url: /mod/claw/restart.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> restart

Restart the x claw background service and reconnect IM platforms


::: tip Restart the x-claw-service daemon and restore all active IM connections.
If no IM chat is active, no platform will be connected automatically.

Use `x claw connect <im>` / `x claw disconnect <im>` to manage connections.
:::


## Examples

Scenario: Restart service and restore active IM connections

```sh
x claw restart
```

Scenario: Restart the gateway after configuration changes

```sh
x claw restart
```

## Usage

```sh
x claw restart
```