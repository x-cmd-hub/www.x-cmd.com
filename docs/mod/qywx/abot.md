---
url: /mod/qywx/abot.md
---
# x qywx abot

Send messages and manage listener service using WXwork intelligent bot

## Examples

Send text messages using intelligent bot

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Start intelligent bot listener service

```sh
x qywx abot service start
```

Show data file path for specified chat

```sh
x qywx abot data which <chat_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | Send messages using WXwork intelligent bot |
| [x qywx abot service](#x-qywx-abot-service) | Manage intelligent bot listener service |
| [x qywx abot data](#x-qywx-abot-data) | Manage intelligent bot data files |


### x qywx abot send

Send messages using WXwork intelligent bot


- **Examples**:

Send text message to specified chat

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Send image message to specified chat

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

Send file to specified chat

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | Send text messages |
| [x qywx abot send --image](#x-qywx-abot-send-image) | Send image messages |
| [x qywx abot send --file](#x-qywx-abot-send-file) | Send files |


### x qywx abot send --text

Send text messages


- **Usage**:

```sh
x qywx abot send --text [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Chat ID |
| `--chat_type` 0&#124;1&#124;2 | Chat type. 1: private; 2: group; 0 or empty: compatible |


### x qywx abot send --image

Send image messages


- **Usage**:

```sh
x qywx abot send --image [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Chat ID |
| `--chat_type` 0&#124;1&#124;2 | Chat type. 1: private; 2: group; 0 or empty: compatible |


### x qywx abot send --file

Send files


- **Usage**:

```sh
x qywx abot send --file [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Chat ID |
| `--chat_type` 0&#124;1&#124;2 | Chat type. 1: private; 2: group; 0 or empty: compatible |


### x qywx abot service

Manage intelligent bot listener service


- **Examples**:

Start listener service

```sh
x qywx abot service start
```

Stop listener service

```sh
x qywx abot service stop
```

Check service status

```sh
x qywx abot service status
```

View service logs

```sh
x qywx abot service log <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | Start intelligent bot listener service |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | Stop intelligent bot listener service |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | Restart intelligent bot listener service |
| [x qywx abot service status](#x-qywx-abot-service-status) | Show intelligent bot listener service status |
| [x qywx abot service log](#x-qywx-abot-service-log) | Show intelligent bot listener service logs |


### x qywx abot service start

Start intelligent bot listener service


- **Usage**:

```sh
x qywx abot service start
```

### x qywx abot service stop

Stop intelligent bot listener service


- **Usage**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

Restart intelligent bot listener service


- **Usage**:

```sh
x qywx abot service restart
```

### x qywx abot service status

Show intelligent bot listener service status


- **Usage**:

```sh
x qywx abot service status
```

### x qywx abot service log

Show intelligent bot listener service logs


- **Usage**:

```sh
x qywx abot service log
```

### x qywx abot data

Manage intelligent bot data files


- **Examples**:

Show data file path for specified chat

```sh
x qywx abot data which <chat_id>
```

- **Usage**:

```sh
x qywx abot data
```