---
url: /mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

Persistent configuration (written to file, cross-shell sessions)


::: info Key configuration options:
- zero_harness: Default AI tool (sometimes called "harness" internally)



Claude family: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

Others: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## Examples

Example: Set Claude as default AI tool

```sh
x agent --cfg zero_harness=claude
```

Example: View current configuration

```sh
x agent --cfg cat
```

Example: Reset all configuration

```sh
x agent --cfg clear
```

## Usage

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | `zero_harness=` |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | Clear all configuration, restore defaults |
| [x agent --cfg cat](#x-agent-cfg-cat) | View currently saved configuration values |


### x agent --cfg clear

Clear all configuration, restore defaults


- **Usage**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

View currently saved configuration values


- **Usage**:

```sh
x agent --cfg cat
```