---
url: /mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Telegram message query tools

## Examples

Scenario: Send a text message to the Telegram chat with chatid mychatid

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

Scenario: Batch review messages line 100-200 for chatid mychatid

```sh
x claw telegram get-msg mychatid 100:200
```

Scenario: After processing 100 messages, update read offset for this chatid

```sh
x claw telegram update-offset mychatid 100
```

Scenario: Get unread count for chatid to decide whether to spawn an Agent

```sh
x claw telegram unread-count mychatid
```

Scenario: Conditional read — fetch messages only when unread detected (has-unread uses exit code 0/1)

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | Get messages by line range |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | Show unread message count (outputs number to stdout) |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | Show all recent unread messages |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts. |
| [x claw telegram send](#x-claw-telegram-send) | Send text/image/file/video messages |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | Update the read offset to the specified line number, marking messages up to that line as read |


### x claw telegram get-msg

Get messages by line range


- **Usage**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |
| `#2` | Line range (e.g. 100:200) or start line |
| `#3` | End line number (optional, used with start line) |


### x claw telegram unread-count

Show unread message count (outputs number to stdout)


- **Usage**:

```sh
x claw telegram unread-count <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram recent-msg

Show all recent unread messages


- **Usage**:

```sh
x claw telegram recent-msg <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram has-unread

Check if there are unread messages. Exit code 0 means yes, 1 means no. No stdout output; consume the exit code with if or &&/&#124;&#124; in scripts.


- **Examples**:

Scenario: Poll and read only when unread exists, avoiding empty runs

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **Usage**:

```sh
x claw telegram has-unread <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |


### x claw telegram send

Send text/image/file/video messages


- **Examples**:

Send a text message to the specified chat

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

Send an image message to the specified chat

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

Send a file to the specified chat

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

Send a video message to the specified chat

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | Send a text message to the specified chat |
| [x claw telegram send --image](#x-claw-telegram-send-image) | Send an image message to the specified chat |
| [x claw telegram send --file](#x-claw-telegram-send-file) | Send a file to the specified chat |
| [x claw telegram send --video](#x-claw-telegram-send-video) | Send a video message to the specified chat |


### x claw telegram send --text

Send a text message to the specified chat


- **Examples**:

Send a text message to the specified chat

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **Usage**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Text message content |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --image

Send an image message to the specified chat


- **Examples**:

Send an image message to the specified chat

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **Usage**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the image file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --file

Send a file to the specified chat


- **Examples**:

Send a file to the specified chat

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **Usage**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram send --video

Send a video message to the specified chat


- **Examples**:

Send a video message to the specified chat

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Usage**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Path to the video file |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram chatid |


### x claw telegram update-offset

Update the read offset to the specified line number, marking messages up to that line as read


- **Examples**:

Scenario: Mark first 100 messages for chatid as read; start from 101 next time

```sh
x claw telegram update-offset mychatid 100
```

- **Usage**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chatid |
| `#2` | The line number to update the offset to |
