---
url: /mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

Temporary configuration (current shell only, not written to file)


::: info `--cur` lets you temporarily switch AI tools for the current terminal session only.
It overrides --cfg without changing your saved defaults.

Example: `x agent --cur set zero_harness=codex` then `x agent request "test"` — uses codex without changing defaults
:::


## Examples

Example: Temporarily switch to kimi-cli (current terminal only)

```sh
x agent --cur set zero_harness=kimi-cli
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | Set temporary configuration values |


### x agent --cur set

Set temporary configuration values


- **Usage**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | Temporary default AI tool |


### x agent --cur set zero_harness=

Temporary default AI tool


- **Usage**:

```sh
x agent --cur set zero_harness=
```