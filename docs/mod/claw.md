---
url: /mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

Connect your AI (Claude, Kimi, Codex, etc.) to WeChat, Qywx, Feishu, Telegram.

Mention the bot in a group chat and the AI will search, code, and process data autonomously, sending results back.

Just type x claw to talk to the AI admin — manage platforms, browse chat history, and set up scheduled tasks.


::: tip Type x claw to talk to the AI admin — manage IM platforms, browse chat history, and set up scheduled tasks.
x claw start starts the background service; then use x claw connect &lt;im&gt; to connect a platform.

x claw 'msg' for quick queries or one-off tasks without entering interactive mode.
:::


## Examples

Example: Talk to the AI admin

```sh
x claw
```

Example: Start the claw background service

```sh
x claw start
```

Example: Connect WeChat after starting the service

```sh
x claw connect weixin
```

Example: Quick chat history query for a summary

```sh
x claw '今天飞书群有什么重要消息'
```

Example: Summarize a discussion and extract action items in one sentence

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

Example: Start the service and connect all Feishu groups

```sh
x claw start && x claw connect feishu:groups
```

Example: Check service, IM connections, and scheduled task status

```sh
x claw status
```

Example: View claw service logs

```sh
x claw log
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw start](/mod/claw/start.md) | Start the x claw background service |
| [x claw stop](/mod/claw/stop.md) | Stop the x claw background service, bot stops receiving and replying |
| [x claw restart](/mod/claw/restart.md) | Restart the x claw background service and reconnect IM platforms |
| [x claw service](/mod/claw/service.md) | Manage the x claw background service |
| [x claw status](/mod/claw/status.md) | Show gateway service status |
| [x claw log](/mod/claw/log.md) | Show gateway service log (sorted by timeline) |
| [x claw connect](/mod/claw/connect.md) | Connect to IM platform(s) and activate message listener channel. Supports multiple platforms at once. |
| [x claw disconnect](/mod/claw/disconnect.md) | Disconnect from IM platform(s) and stop the message listener. Supports multiple platforms at once. |
| [x claw agentrequest](/mod/claw/agentrequest.md) | Send a message request to the AI Agent, triggering it to execute a task and reply to the specified IM session. |
| [x claw weixin](/mod/claw/weixin.md) | WeChat message query tools |
| [x claw telegram](/mod/claw/telegram.md) | Telegram message query tools |
| [x claw feishu](/mod/claw/feishu.md) | Feishu message query tools |
| [x claw cron](/mod/claw/cron.md) | Scheduled task management (wraps x cron) |
| [x claw harness](/mod/claw/harness.md) | Show or switch the default agent harness used by claw (e.g., claude, codex, kimi-cli). |
| [x claw manager](/mod/claw/manager.md) | Default subcommand of x claw. Talk to the core administrator to manage IM platforms, chat history, and scheduled tasks. |
| [x claw workspace](/mod/claw/workspace.md) | Manually check and update workspace templates |
| [x claw init](/mod/claw/init.md) | Initialize the AI Agent configuration required by claw (runs x agent init internally) |
| [x claw qywx](/mod/claw/qywx.md) | Qywx message query tools |
