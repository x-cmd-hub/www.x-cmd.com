---
url: /mod/feishu/abot.md
---
# x feishu abot

Send messages and manage listener service using Feishu intelligent bot

## Examples

Send text messages using intelligent bot

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Reply to a specified message using intelligent bot

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Add an emoji reaction to a specified message

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Remove an emoji reaction from a specified message

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

Start the intelligent bot listener service

```sh
x feishu abot service start
```

Show data file path for specified chat

```sh
x feishu abot data which <chat_id>
```

Get basic information of the current app

```sh
x feishu abot info
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Get basic information of the Feishu app |
| [x feishu abot send](#x-feishu-abot-send) | Send messages using Feishu intelligent bot |
| [x feishu abot reply](#x-feishu-abot-reply) | Reply to a specified message using Feishu intelligent bot |
| [x feishu abot reaction](#x-feishu-abot-reaction) | Manage emoji reactions on messages |
| [x feishu abot service](#x-feishu-abot-service) | Manage intelligent bot listener service |
| [x feishu abot data](#x-feishu-abot-data) | Manage intelligent bot data files |


### x feishu abot info

Get basic information of the Feishu app



::: tip app_id is the unique identifier of a Feishu app (format: cli_xxxxx), obtained when creating the app on the Feishu Open Platform
Omit --appid to use me, equivalent to querying the currently configured app

Querying other apps requires the "Get app info" scope (admin:app.info:readonly)
:::

::: tip open_id (default) — identifies a user within the current app; same user has different open_ids across apps
--id_type specifies the ID type for user fields in the response (e.g. creator_id, owner_id)


union_id — identifies a user within the app vendor's apps, useful for correlating the same user across apps from the same vendor

user_id — identifies a user within a tenant; shared across all apps in the tenant (requires the contact:user.employee_id:readonly scope)

Keep the default open_id in most cases; only switch when you need to correlate users across apps or tenants
:::


- **Examples**:

Get current app info (equivalent to --appid me)

```sh
x feishu abot info
```

Get info of a specific app

```sh
x feishu abot info --appid <app_id>
```

- **Usage**:

```sh
x feishu abot info [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | App ID (defaults to me, the current app) |
| `--lang` &lt;lang&gt; |  | Language (zh_cn / en_us / ja_jp, default zh_cn) |
| `--id_type` &lt;id_type&gt; |  | User ID type (open_id / union_id / user_id, default open_id) |


### x feishu abot send

Send messages using Feishu intelligent bot


- **Examples**:

Send text message to specified chat

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Send image message to specified chat

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Send file to specified chat

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Send a Markdown card from a file (full Markdown including code blocks and tables)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | Send text messages to specified chat |
| [x feishu abot send --image](#x-feishu-abot-send-image) | Send image messages to specified chat |
| [x feishu abot send --file](#x-feishu-abot-send-file) | Send files to specified chat |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Send a Markdown card message (Feishu Schema 2.0 interactive card, supports full Markdown including code blocks and tables) |


### x feishu abot send --text

Send text messages to specified chat


- **Examples**:

Send text message to specified chat

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

With --messageid, reply to that message instead of sending

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

Send text message and save it to the data file

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **Usage**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | Target message ID; when set, delivers as a reply to that message (uses the reply API; --chatid can be omitted) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | Record sent message content to the data file |


### x feishu abot send --image

Send image messages to specified chat


- **Examples**:

Send image message to specified chat

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Send image and save it to the data file

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **Usage**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | Target message ID; when set, delivers as a reply to that message (uses the reply API; --chatid can be omitted) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | Save a local copy of the image, and record its path to the data file |


### x feishu abot send --file

Send files to specified chat


- **Examples**:

Send file to specified chat

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Send file and save it to the data file

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **Usage**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | Target message ID; when set, delivers as a reply to that message (uses the reply API; --chatid can be omitted) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | Save a local copy of the file, and record its path to the data file |


### x feishu abot send --card

Send a Markdown card message (Feishu Schema 2.0 interactive card, supports full Markdown including code blocks and tables)


- **Examples**:

Send a Markdown file as a card (most common)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

Send a single-line Markdown string (bold, links, emoji supported)

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

Pipe command output from stdin as the card body

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **Usage**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | Target message ID; when set, delivers as a reply to that message (uses the reply API; --chatid can be omitted) |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | Read Markdown content from a file |
| `--fp` | Record sent card content to the data file |
| `-j`, `--json` | Output raw JSON response from Feishu API |


### x feishu abot reply

Reply to a specified message using Feishu intelligent bot


- **Examples**:

Reply to the specified message

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Reply to the specified message in thread form

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **Usage**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Reply text content (Markdown supported) |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | Message ID to reply to |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--thread` | Reply in thread form |
| `-j`, `--json` | Output raw JSON response from Feishu API |


### x feishu abot reaction

Manage emoji reactions on messages



::: tip For available emoji_type values, see the Feishu emoji reference:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

Common values: SMILE, THUMBSUP, DONE, OK, HEART, etc.

add returns a reaction_id needed by rm; you can only remove reactions you added yourself
:::


- **Examples**:

Add a THUMBSUP reaction to the specified message

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Remove the specified emoji reaction from the message

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | Add an emoji reaction to a specified message |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | Remove an emoji reaction from a specified message |


### x feishu abot reaction add

Add an emoji reaction to a specified message


- **Examples**:

Add a THUMBSUP reaction to the specified message

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Add a SMILE reaction to the specified message

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **Usage**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Emoji type (e.g. SMILE, THUMBSUP, DONE) |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | Target message ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | Output raw JSON response from Feishu API |


### x feishu abot reaction rm

Remove an emoji reaction from a specified message


- **Examples**:

Remove the specified emoji reaction from the message

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Usage**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Reaction ID to delete (returned by reaction add) |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | Target message ID |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | Output raw JSON response from Feishu API |


### x feishu abot service

Manage intelligent bot listener service



::: tip There are two listening modes:
1. --admin — Private chat mode (default), listens to private chats between the bot creator and the bot

   First startup requires configuring owner chat_id, service name: x-feishu-admin-listener

   Configuration command: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Group chat mode

   Without chat_id: automatically fetches all group list and listens to each group, service name: x-feishu-group-listener

   With chat_id: listens to the specified group, service name: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
How to get chat_id: page -&gt; Top right corner settings -&gt; Bottom to find
:::


- **Examples**:

Start listener service (private chat mode)

```sh
x feishu abot service start
```

Start in private chat mode

```sh
x feishu abot service start --admin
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

Check listener service status (private chat mode)

```sh
x feishu abot service status
```

Check group chat mode service status

```sh
x feishu abot service status --group
```

Restart listener service (private chat mode)

```sh
x feishu abot service restart
```

View service logs for specified chat

```sh
x feishu abot service log <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | Start intelligent bot listener service |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | Stop intelligent bot listener service |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | Restart intelligent bot listener service |
| [x feishu abot service status](#x-feishu-abot-service-status) | Show intelligent bot listener service status |
| [x feishu abot service log](#x-feishu-abot-service-log) | Show intelligent bot listener service logs |


### x feishu abot service start

Start intelligent bot listener service


- **Examples**:

Start intelligent bot listener service (private chat mode)

```sh
x feishu abot service start
```

Start in private chat mode

```sh
x feishu abot service start --admin
```

Start in group chat mode, listen to all groups

```sh
x feishu abot service start --group
```

Start in group chat mode, listen to messages in specified group

```sh
x feishu abot service start --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | Start in group chat mode, listens to all groups if chat_id not provided |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | Start in private chat mode |


### x feishu abot service stop

Stop intelligent bot listener service


- **Examples**:

Stop listener service (private chat mode)

```sh
x feishu abot service stop
```

Stop private chat mode listener service

```sh
x feishu abot service stop --admin
```

Stop group chat mode listener service

```sh
x feishu abot service stop --group
```

Stop listener service for specified group

```sh
x feishu abot service stop --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | Stop group chat mode listener service |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | Stop private chat mode listener service |


### x feishu abot service restart

Restart intelligent bot listener service


- **Examples**:

Restart listener service (private chat mode)

```sh
x feishu abot service restart
```

Restart in private chat mode

```sh
x feishu abot service restart --admin
```

Restart in group chat mode

```sh
x feishu abot service restart --group
```

Restart in group chat mode for specified group

```sh
x feishu abot service restart --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | Restart in group chat mode |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | Restart in private chat mode |


### x feishu abot service status

Show intelligent bot listener service status


- **Examples**:

Check listener service status (private chat mode)

```sh
x feishu abot service status
```

Check private chat mode service status

```sh
x feishu abot service status --admin
```

Check group chat mode service status

```sh
x feishu abot service status --group
```

Check listener service status for specified group

```sh
x feishu abot service status --group <chat_id>
```

- **Usage**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | Check group chat mode service status |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | Check private chat mode service status |


### x feishu abot service log

Show intelligent bot listener service logs


- **Usage**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Chat ID, get via `x feishu group ls` |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-n` | Show last n lines |
| `-f` | Follow log output |


### x feishu abot data

Manage intelligent bot data files


- **Examples**:

Show data file path for specified chat

```sh
x feishu abot data which <chat_id>
```

Output sent message records

```sh
x feishu abot data get <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | Output sent message records |


### x feishu abot data get

Output sent message records


- **Examples**:

Output sent message records for the specified chat

```sh
x feishu abot data get <chat_id>
```

- **Usage**:

```sh
x feishu abot data get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Chat ID |
