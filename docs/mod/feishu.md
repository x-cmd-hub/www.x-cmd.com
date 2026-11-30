---
url: /mod/feishu.md
---
# x feishu

Send Feishu messages using x feishu.


::: tip Webhook Bot (x feishu bot)
Use case: One-way notifications to groups, e.g., CI/CD build notifications (GitHub Actions), server monitoring alerts

Setup: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip Intelligent Bot (x feishu abot)
Use case: Send and receive messages via background listener service, e.g., integrate with x claw as private AI assistant

First-time setup requires app_id and app_secret (from Feishu Open Platform application creation)

Configuration command: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

Setup guide: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip There are two listening modes:
1. --admin — Private chat mode (default),

   listens to private chats between the bot creator and the bot

   First startup requires configuring owner chat_id

   Configuration command: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Group chat mode

   Without chat_id: automatically fetches all group list and listens to each group

   With chat_id: listens to the specified group
:::

::: tip
How to get chat_id: page -&gt; Top right corner settings -&gt; Bottom to find
:::

::: tip Integrate Feishu Intelligent Bot with claw as private AI assistant:
1. Configure app_id, app_secret, and owner chat_id
2. Start Feishu background listener service: x feishu abot service start
3. Start x claw to integrate with Feishu: x claw start --feishu
:::


## Examples

Initialize configuration in interactive mode

```sh
x feishu init
```

Send text type messages to Feishu group

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

Send text messages using intelligent bot

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Start intelligent bot listener service (private chat mode)

```sh
x feishu abot service start
```

Start in group chat mode, listen to all groups

```sh
x feishu abot service start --group
```

Start in group chat mode, listen to messages in specified group

```sh
x feishu abot service start --group <chat_id>
```

Stop listener service (private chat mode)

```sh
x feishu abot service stop
```

Stop group chat mode listener service

```sh
x feishu abot service stop --group
```

Restart listener service (private chat mode)

```sh
x feishu abot service restart
```

Check listener service status (private chat mode)

```sh
x feishu abot service status
```

View service logs for specified chat

```sh
x feishu abot service log <chat_id>
```

Start interactive REPL mode, executing messages as commands and returning output

```sh
x feishu react --runner repl
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu send](/mod/feishu/send.md) | Send messages using Feishu group bot (webhook) (equivalent to `x feishu bot send`) |
| [x feishu bot](/mod/feishu/bot.md) | Send messages using Feishu group bot (webhook) |
| [x feishu abot](/mod/feishu/abot.md) | Send messages and manage listener service using Feishu intelligent bot |
| [x feishu listen](/mod/feishu/listen.md) | Long-polling listener for Feishu messages |
| [x feishu group](/mod/feishu/group.md) | List Feishu groups, get group info and members |
| [x feishu parse](/mod/feishu/parse.md) | Parse Feishu messages, automatically download media files |
| [x feishu react](/mod/feishu/react.md) | Listen for Feishu messages and reply automatically based on the specified mode |
| [x feishu init](/mod/feishu/init.md) | Initialize the configuration using interactive mode |
| [x feishu login](/mod/feishu/login.md) | Login to create a Feishu bot via QR code scan |
| [x feishu --cur](/mod/feishu/--cur.md) | current session default value management |
| [x feishu --cfg](/mod/feishu/--cfg.md) | manage configuration for Feishu |
