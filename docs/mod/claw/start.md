---
url: /mod/claw/start.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> start

Start the x claw background service


::: tip Start only the x-claw-service daemon; no IM platform is connected automatically.
After startup, connect a platform with `x claw connect <im>`, e.g.:

  x claw connect weixin

  x claw connect telegram

  x claw connect qywx

  x claw connect feishu:groups

  x claw connect feishu:oc_xxx

If active IM chats exist, the service heartbeat will keep them alive.

Otherwise, a recommended ready platform will be logged.
:::


## Examples

Scenario: Start the claw background service

```sh
x claw start
```

Scenario: Manually connect WeChat after starting the service

```sh
x claw connect weixin
```

Scenario: Manually connect all Feishu groups after starting the service

```sh
x claw connect feishu:groups
```

## Usage

```sh
x claw start
```