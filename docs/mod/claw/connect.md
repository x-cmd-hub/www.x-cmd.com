---
url: /mod/claw/connect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> connect

Connect to IM platform(s) and activate message listener channel. Supports multiple platforms at once.


::: tip
Automatically ensures the corresponding IM background service is started before connecting. The background service is auto-started on connect and stopped on disconnect.
:::

::: tip
When connecting to a Feishu group, the chatid is the group ID starting with oc_. Use `x feishu group ls` to list available groups and their IDs. Make sure Feishu app is configured first (x feishu init).
:::

::: tip
View active connections with `x claw connect --ls`
:::


## Examples

Scenario: After service is up, connect WeChat, Telegram, and all Feishu groups at once

```sh
x claw connect weixin telegram feishu:groups
```

Scenario: Connect to a specific Feishu group on demand (e.g. for a particular discussion)

```sh
x claw connect feishu:oc_xxx
```

Scenario: Connect WeChat alone, suitable for single-platform-only setups

```sh
x claw connect weixin
```

Scenario: Check which IM connections are currently active

```sh
x claw connect --ls
```

## Usage

```sh
x claw connect [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | IM platform identifier, multiple allowed. Format is `im` or `im:chatid`.
weixin, telegram, qywx can be used directly; feishu requires chatid, e.g. `feishu:groups` or `feishu:oc_xxx`.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ls` | List currently activated connections |
