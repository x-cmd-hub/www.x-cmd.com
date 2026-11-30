---
url: /mod/claw/status.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> status

Show gateway service status


::: tip Defaults to a human-friendly block format with Overview / Heartbeat / IM Connections / Cron Jobs.
Use `x claw status --yaml` for machine-readable output.
:::


## Examples

Scenario: Quickly check if the gateway is running and review IM connections and Agent status

```sh
x claw status
```

Scenario: Output YAML for script parsing

```sh
x claw status --yaml
```

## Usage

```sh
x claw status [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yaml` | Output machine-readable YAML (same as the legacy x claw status behavior) |
