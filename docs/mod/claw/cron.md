---
url: /mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

Scheduled task management (wraps x cron)


::: tip 'x claw cron' wraps 'x cron'.
All subcommands except 'add' are passed through directly.

'add' performs basic validation: warns if command does not start with 'x claw agentrequest'.

The namespace is managed internally; do NOT attempt to override it.
:::

::: tip
Before adding your first task, confirm the user's timezone and use the tz subcommand if needed.
:::


## Examples

Example: Send morning report via WeChat daily at 9 AM (message includes Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Example: Set timezone to UTC+8 (CST-8)

```sh
x claw cron tz CST-8
```

Example: Run an agent-generated backup script daily at 2 AM

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Example: Push Guangzhou Baiyun weather forecast daily at 8 AM

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Example: Remove the morning-report task

```sh
x claw cron rm --name "morning-report"
```

Example: List all scheduled tasks

```sh
x claw cron ls
```

Example: Test if the expression matches current time

```sh
x claw cron match "0 9 * * *"
```

Example: Execute the morning-report task immediately

```sh
x claw cron exec --name "morning-report"
```

Example: Set timezone to Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | Add a scheduled task. The 2nd argument MUST be an executable command string. |
| [x claw cron rm](#x-claw-cron-rm) | Remove a scheduled task |
| [x claw cron ls](#x-claw-cron-ls) | List all tasks |
| [x claw cron match](#x-claw-cron-match) | Test if a given time matches a cron expression |
| [x claw cron run](#x-claw-cron-run) | Run the cron daemon in foreground |
| [x claw cron exec](#x-claw-cron-exec) | Execute a task's command directly (ignore schedule, for testing) |
| [x claw cron tz](#x-claw-cron-tz) | Set or view the timezone |
| [x claw cron history](#x-claw-cron-history) | View task execution details (omitting timestamp shows the most recent run) |


### x claw cron add

Add a scheduled task. The 2nd argument MUST be an executable command string.



::: tip The 2nd argument (command) MUST be an executable string, not an interactive TTY command.
To notify the user or spawn an AI Agent: use 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;''.

&lt;msg&gt; goes to a NEW agent with ZERO memory, so it MUST include: Goal, Tools, Steps, Output, and Delivery.

For standalone tasks (no Agent/message): use any executable command, e.g. 'bash /path/to/agent-generated-backup.sh'.
:::

::: tip
Before adding your first task, confirm the user's timezone and use the tz subcommand if needed.
:::


- **Examples**:

Example: Send morning report via WeChat daily at 9 AM (message includes Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Example: Run an agent-generated backup script daily at 2 AM

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Example: Push Guangzhou Baiyun weather forecast daily at 8 AM

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

- **Usage**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Cron expression (e.g. '0 9 * * *') |
| `#2` | Command to execute. Usually 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"'
to spawn an AI Agent and notify the user. If no Agent/message needed, must still be an executable command (not interactive).
 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` | Task name (must be unique) |
| `--desc` | Task description |
| `--once` | Run once and auto-delete after execution |


### x claw cron rm

Remove a scheduled task


- **Examples**:

Example: Remove the morning-report task

```sh
x claw cron rm --name "morning-report"
```

- **Usage**:

```sh
x claw cron rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` | Task name |


### x claw cron ls

List all tasks


- **Examples**:

Example: List all scheduled tasks

```sh
x claw cron ls
```

- **Usage**:

```sh
x claw cron ls
```

### x claw cron match

Test if a given time matches a cron expression


- **Examples**:

Example: Test if the expression matches current time

```sh
x claw cron match "0 9 * * *"
```

- **Usage**:

```sh
x claw cron match
```

### x claw cron run

Run the cron daemon in foreground


- **Examples**:

Example: Start cron daemon in foreground

```sh
x claw cron run
```

- **Usage**:

```sh
x claw cron run
```

### x claw cron exec

Execute a task's command directly (ignore schedule, for testing)


- **Examples**:

Example: Execute the morning-report task immediately

```sh
x claw cron exec --name "morning-report"
```

- **Usage**:

```sh
x claw cron exec [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--name` | Task name |


### x claw cron tz

Set or view the timezone


- **Examples**:

Example: Set timezone to Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

- **Usage**:

```sh
x claw cron tz
```

### x claw cron history

View task execution details (omitting timestamp shows the most recent run)


- **Examples**:

Example: View the most recent execution details of the morning-report task

```sh
x claw cron history morning-report
```

Example: View execution details of morning-report at the specified timestamp

```sh
x claw cron history morning-report 1752300000
```

- **Usage**:

```sh
x claw cron history <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Task name |
| `#2` | Execution timestamp (unix epoch), omit to show the most recent run |
