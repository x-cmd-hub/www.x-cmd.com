---
url: /mod/claw/disconnect.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> disconnect

Disconnect from IM platform(s) and stop the message listener. Supports multiple platforms at once.

## Examples

Scenario: Temporarily disconnect WeChat, Telegram, and Feishu groups while keeping the service running

```sh
x claw disconnect weixin telegram feishu:groups
```

Scenario: Disconnect only a specific Feishu group without affecting others

```sh
x claw disconnect feishu:oc_xxx
```

Scenario: Disconnect all WeChat connections entirely

```sh
x claw disconnect weixin
```

## Usage

```sh
x claw disconnect <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | IM platform identifier, multiple allowed. Same format as connect: `im` or `im:chatid`.
Omitting chatid disconnects all connections for that platform.
<br>`weixin` &#124; `telegram` &#124; `qywx` &#124; `feishu` &#124; `feishu:groups` |
